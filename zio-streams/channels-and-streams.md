# Channels and streams

## `ZStream#flatMap` is a `concatMap`: every chunk pays for it

`ZStream.succeed(x).flatMap(x => ...)` and `ZStream.fromZIO(zio).flatMap(f)` look like one-time setup, but the
executor re-emits **every chunk** of the inner stream through the `concatMap` layer. Six operators paid for such a
layer per chunk only to read their by-name parameters once (#11726), and more did it around a `Ref.make` or a buffer
allocation (#11732).

- To read by-name parameters once per run: `ZStream.suspend` / `ZChannel.suspend`.
- To run an effect once, then stream: `ZStream.unwrap(zio.map(f))`, a single fold with no per-chunk cost. But not when
  `zio` is an effect of the user: see "`unwrap` doesn't close the resources opened downstream" below.
- To hold a resource open while the stream runs: `ZChannel.acquireReleaseWith(acquire)(release)(use)`. It releases
  when the channel ends (success, failure or interruption) and adds no per-chunk layer. `ZStream.acquireReleaseWith(..)
  .flatMap` and `ZStream.scoped(..).flatMap` are `concatMap`s too: they do not need the layer to keep the scope open
  (#11732; an earlier version of this note said they did, which was wrong).
- If the effect only allocates (a buffer, a `Promise`, a `Queue`), it is not needed at all: `ZStream.suspend` with
  `Promise.unsafe.make(FiberId.None)` / `Queue.unsafe.bounded(n, FiberId.None)`. A `flatMap` lambda already runs once
  per run, so a `suspend` inside it is redundant.
- From a platform file, `new ZStream(channel)` does not compile (private constructor): use `ZStream.fromChannel`.

## Per-pull effects add up

A stream constructor built from combinators can run several effects per pull. `repeatZIO` ran `mapError(Some(_))`,
`map(Chunk.single)`, a `foldZIO` and a `map`, plus a `Some` and a tuple, per pull, because each `repeatZIO*` variant was
built on the next. A direct channel loop does one `foldZIO` per pull:

```scala
ZChannel.suspend {
  val fa0 = fa
  lazy val pull: ZChannel[...] = fa0.foldZIO(...)  // refers to loop
  lazy val loop: ZChannel[...] = ZChannel.unwrap(pull)
  loop
}
```

(The `lazy val`s build the mutually recursive pair once per run; see
[allocation](../zio-core/allocation-and-boxing.md).)

## Pure per-element operators should loop over the chunk

`mapAccum`, `scan`, `scanReduce`, `zipWithIndex`, `changesWith`, `zipWithNext` used per-element effects or tuples.
Rewriting them as plain loops over each chunk, with the state in a local `var` passed on to the next channel step
(as a `val`, see [boxing](../zio-core/allocation-and-boxing.md)), made them several times faster (#11728, #11733).
User functions must still run at the same point, and once per element.

A filter that usually keeps every element should write the input chunk as it is. On #11733, `changesWith` scans the
chunk until the first repeated element; if there is none, it writes the chunk itself. Only then does a second loop
copy the kept prefix into a `ChunkBuilder` and filter the rest. `changes` over distinct elements became 32% to 62%
faster at chunk sizes 16 and 4,096. Two single-loop versions, which copied the prefix at the first repeat with
`chunk.take(index)` or element by element, made `changes` at chunk size 16 7% to 10% slower.

## Reading from blocking sources

- `fromReader`: allocate the buffer and build the chunk inside the one `attemptBlockingIO` that reads; don't wrap
  them in separate `ZIO.succeed`s. Each pull needs a new buffer, because the emitted chunk wraps it without copying.
- `fromIterator`: a plain channel loop (`ZChannel.write(chunk) *> loop`), with `try`/`catch` around `hasNext` and
  `next` that catches what `ZIO.attempt` would (`case t if nonFatal(t) => ZChannel.fail(t)`). No end-of-stream
  exception, no `mapError`.
- `Reader#ready()` returns `true` when the next read is guaranteed not to block: then read on the current fiber,
  without moving to the blocking pool. Readers that can't tell return `false` and still use the blocking pool. A
  `StringReader` is always ready (Kyri, #11726,
  [comment](https://github.com/zio/zio/pull/11726#discussion_r4929167162)). Done in 9e33555fc: +63% to +222% on
  `StreamFromReaderBenchmark`, together with the `try`/`catch` change.
- `ready()` only means "won't wait for input". An `InputStreamReader` over a file is ready until the end of the file
  (`available()` returns the bytes left), so its reads leave the blocking pool too, and a file that is not in the page
  cache means disk I/O on a compute thread. A warm-cache benchmark doesn't show it. Asked Kyri whether that's
  acceptable ([reply](https://github.com/zio/zio/pull/11726#discussion_r4956321723)).
- **`available()` may be one byte too many.** `InflaterInputStream` and `GZIPInputStream` return 1 until the end, and a
  `BufferedInputStream` adds its own bytes to that. Read on the worker only if `available() > chunkSize`, not `>=`
  (https://github.com/zio/zio/pull/12169).
- **`attemptBlockingInterrupt` is expensive for each read.** It starts a fiber on the blocking pool and waits for it.
  `attemptBlocking` moves to the blocking pool once, and the next reads stay there until the fiber yields. 256 KiB of
  GZIP, on workers, against reading on the worker: -81% with `attemptBlockingInterrupt` (-89% with 64 streams at the
  same time), -7% to -12% with `attemptBlocking`.
- After `attemptBlocking`, the next steps of the stream run on the blocking pool too, until the fiber yields: the
  function of `mapChunks` ran there for 250 of 250 chunks. Say it in the description:
  https://github.com/zio/zio/pull/12169
- Only `attemptBlockingInterrupt` can interrupt a blocked read. With `attemptBlocking` or `Blocking.signalBlocking()`, a
  `timeout` waits for the read.
- A `ByteArrayInputStream` never blocks, so it can be read on the fiber. Compare the exact class, because a subclass
  could block.
- Put `ready()` inside the suspended effect: `repeatZIOChunkOption` builds its effect once and reruns it.
- A reused `ByteBuffer` needs `clear()` after each chunk is copied out. `Chunk.fromByteBuffer` restores the position
  but not the limit, so `flip()` alone caps every later read at the size of the last short read. `fromPath` and
  `Connection#read` had this bug since ZIO 1 (#3697); regular files hide it, since they only read short at the end.
  Test it with `toPull`: read, append to the file, read again (#11732).
- An exception thrown inside `ZIO.suspendSucceed` already makes the fiber die: in a `try`/`catch` that fails on
  `IOException`, a `case t if nonFatal(t) => Exit.die(t)` changes nothing (#11732).
- `unfoldChunkZIO` allocates a `Some`, a tuple and often a boxed state per step. For a hot loop (`Connection#read`),
  write the channel loop directly, with one `CompletionHandler` per run and the callback as its attachment (#11732).

## Don't stop early: an empty chunk is not the end

`hexDecode` returned `ZChannel.unit` when it received an empty chunk with no pending digit. That **ends** the
channel, so every later chunk was silently dropped, and an empty chunk is easy to get after a `filter` (#11747).
In a channel loop, end only on upstream done; on an empty chunk, read on.

Similarly, an encoder that fills its output buffer must keep coding while the coder reports an overflow, and emit the
output with the chunk that produced it, instead of holding it back until the next chunk arrives (#11747).

## A failed upstream effect ends the upstream

In `ChannelExecutor`, a `ChannelState.Effect` that fails means its executor is finished with that failure: its own
state was not updated by the failed effect (a dying finalizer in `doneSucceed`, for example), so running it again
goes on as if nothing happened. `ZChannel.run` (`zio *> interpret(...)`) and the bridge drainer
(`bridgeInput.error`) stop there. `readUpstream`'s `read` and `execToPullingChannel`'s `readCh` did not on
`series/2.x`: they gave the failure to the reader and read the upstream again, so the next element replaced it
(`write(1).ensuring(ZIO.die(e)) *> write(2)` collected `Chunk(1, 2)`). `runCollect`, `mapOut`, `concatMap`,
`ZStream#flatMap` and `zip` all read through `read`; `ZPipeline.fromFunction` reads through `readCh`; `merge` already
failed. The same path turned `stream.ensuring(f).orDie` into a typed `Fail` (the `orDie` handler throws inside the
effect that runs the finalizer, `ZIO.succeed(doneHalt(cause))`).
Fixed in [#11842](https://github.com/zio/zio/pull/11842). A channel continued with `flatMap` and `ensuringWith`
(no `concatAll` around it) reaches this path, so such a change needs #11842 first. To test a channel driver, put a
dying finalizer in its upstream, followed by another element, and assert the defect appears once and the finalizer
ran once.

### What the first versions of the fix missed (2026-12-29)

https://github.com/zio/zio/pull/11842 needed three versions. Two separate reviews and a security check found the rest:

- **Record the failure in the channel that failed**, by changing its state (`currentChannel` or `done`). Stopping the
  readers isn't enough: with only that, `catchAllCause` around the channel no longer saw the defect.
- **The readers must stop too.** When an inner finalizer of a `flatMap` dies while the upstream runs an effect, the
  failure is in `onEffect` of the reader, and no channel records it.
- **Look at every place that runs a finalizer:** after an effect of the upstream (`onEffect`), before its next element
  (`onEmit`), and at its end (`onDone`). The fix covered the first and the last, and missed `onEmit`.
- **`a *> b` skips `b` when `a` dies.** To run two finalizers, use `a.exit.zipWith(b.exit)(_ *> _).unexit`.
- **`f(x).exit` doesn't catch an exception thrown by `f` itself.** Write `ZIO.suspendSucceed(f(x)).exit`. Otherwise one
  function given to `ensuringWith` that throws skips the finalizers that restore the environment.
- **A handler of a reader that throws must become a failure of that reader**, or `mapOutZIOPar` waits forever.

A generator of small random channel programs, run on the old and on the new code, found the cases that written tests
missed. It logs each finalizer that opens and runs, and checks that each one runs once.

## By-name parameters read in loops

`ZPipeline.splitOn` read its by-name `delimiter` inside the per-element loop, and `splitOn` builds the delimiter
chunk from a by-name `String`: one array copy per read, 33 evaluations for one short run. Read by-name parameters
once per run (#11735).

## Copying out of chunks

For an array chunk, copy with one `System.arraycopy` from `offset + position` rather than element by element through
`Chunk#apply` (`toInputStream` became 4.8× faster on 4 KiB chunks, #11735). Mind the
[offset bugs](../zio-core/chunk.md) of `Arr.toArray` on `series/2.x`.

## Tests to write for stream operators

- chunk boundaries at every position (characters split across chunks at every byte offset, for codecs);
- empty chunks in the middle of the stream;
- `null` elements;
- an operator applied twice to the same stream value (state must not leak between runs);
- the number of evaluations of by-name parameters and user functions.

## From past reviews

- Pass empty chunks to the user's function rather than skipping them (#9775). (Not the same as ending the stream on
  an empty chunk, above, which is always a bug.)
- A stream constructor must suspend by itself (`unfoldChunkZIO`, #10060; `repeatZIOChunkOption`, #10085).
- A per-chunk operator can shortcut `chunk.size == 1` (#9757).

## Testing and sentinel notes from the 2026-12-20 fix round

- `ZStream.fromChunks` and `fromChunk` drop empty chunks. To send an empty chunk through a pipeline, build the stream
  from a channel: `ZStream.fromChannel(ZChannel.write(Chunk.empty))` or `ZChannel.writeAll(...)`.
- The decoders that detect a BOM hold back their first 2 to 4 bytes, so an empty chunk in that window never reaches
  the charset decoder.
- A sentinel used as a fold's done value before `map` still flows through the channel executor. Turn it into the
  result inside the loop's done handler (`ZSink.last`, #11773).
- A `fromZIO(...)` inside a `for` over streams is a per-chunk concat layer, and so is the trailing `yield x`, which
  adds a `map` on every element.

## Share one continuation between the steps of a loop (2026-12-27, #11824, #11848)

`write(x) *> loop` and `write(x).flatMap(_ => loop)` allocate a function and a `Fold.K` for each element. When every
step continues the same way, build one `Fold.K` and reuse it.

- If the loop has state, such as an index, hold it in a small private class that is itself the `Unit => ZChannel`
  function. Create it in `ZChannel.suspend`: otherwise two runs of the same channel share the index. Test it by running
  the channel twice.
- Don't use a local `lazy val` for the recursion. In `writeChunk`, the version with one was up to 2.9% slower than a
  `flatMap` per element; the class was never measurably slower. Both allocated 8% to 10% less in chunks of 16 and
  4,096.
- Scala 2 doesn't infer `Nothing` type arguments: write them out on `Fold` and `Fold.K`. It compiles without on Scala 3,
  so check 2.12 and 2.13 too.
- Less allocation at the same speed is worth keeping (Jules, 2026-12-26). Don't drop a variant only because it isn't
  faster.

## Finalizers and `provideEnvironment` (2026-12-25, #11853, #11864)

`ChannelExecutor` pops the finalizers that sit next to each other on its done stack as one group. A `Provide` pushes a
finalizer of its own that restores the outer `providedEnv`, so it lands in the same group as the `ensuring` finalizers
added outside it. Reading `providedEnv` once for the group (#9830, 2.1.18) gave the outer finalizers the inner
environment, and killed the stream when the inner one lacked a service they need.

Save the environment when `ensuring` adds its finalizer, and don't provide any to the group that runs them. Both halves
are needed: with no `Provide` outside, the saved value is `null`, so an environment provided to the group would still
win. Reading `providedEnv` as each finalizer starts is also correct, but it wraps the internal finalizer of `Provide`
too: 13% to 15% slower and 19% more allocation inside a `provideEnvironment`. Saving it costs no measurable speed and
about 1% more allocation. khajavi suggested it in https://github.com/zio/zio/pull/11864#discussion_r5055168905.

Before removing an environment provided to a group, check every `addFinalizer`: `BracketOut` provides its own, and the
pipe finalizers close executors that hold theirs.

The executor catches every `Throwable` around a continuation (`currentChannel = ZChannel.failCause(Cause.die(t))`),
fatal ones included. Moving user code from a channel continuation into a ZIO (`ZStream.unwrap(ZIO.environmentWith(f))`
instead of `ZStream.environment.flatMap(f)`) turns a fatal error thrown by it from a defect into a fatal error of the
fiber: say so in the PR.

## `foldCauseChannel` instead of `.exit` and a match (2026-12-28)

`ZChannel#foldCauseChannel` is the channel version of `foldCauseZIO`. Prefer it to `fromZIO(effect.exit).flatMap { case
Exit.Success(_) => ...; case Exit.Failure(cause) => ... }` (Jules, on https://github.com/zio/zio/pull/11842).

## An `ensuringWith` finalizer can run after a success (2026-12-29, https://github.com/zio/zio/pull/11957)

A `ChannelExecutor` can keep finalizers and run them later with the exit of whoever closes it. A finalizer that reacts
to a failure or an interruption (`ZStream#onError`) can then see an interruption after the stream has succeeded.
Remember that the stream ended, and test the operator on a stream that succeeds inside a fiber that is interrupted.

## When the upstream runs, everything downstream is done with its last element (2026-12-29)

A `ConcatAll` only pulls its upstream once its last child is finished. So the finalizers of a finished substream can run
at once: nothing downstream uses it any more. `ChannelExecutor` used to hand them to the outer `ConcatAll`, which ran
them at its next element. An effect of the upstream could run before that, so nested `flatMap`s opened the next resource
before closing the previous one, and waited forever with a single permit
(https://github.com/zio/zio/issues/11976, fixed in https://github.com/zio/zio/pull/11977).

The merge of #11977 made a statement in the description of https://github.com/zio/zio/pull/11808 wrong, which khajavi
found (2026-12-31). After a merge that changes the closing order, run the examples of the open PRs again. Try each
example with and without a `map` before the `flatMap`: only the version with `map` closed its resource later.

**This is only true within one fiber.** The first version of that PR missed it, and its review found the bugs.

- The outer channel may still hold the finalizers of its own last child: run those first. If one dies, the outer channel
  fails, not its upstream, or a `catchAllCause` between the two recovers from the wrong failure.
- Two places run the upstream in another fiber: `Bridge` (`mapZIOPar`, `mergeAll` and `buffer` in a pipeline) and
  `DeferedUpstream` (`ZPipeline.fromFunction`, whose function can run it anywhere). There, the upstream must hand its
  finalizers over, and the fiber of the outer channel runs them.
- That hand-over needs a compare-and-set. A read and a write of a `@volatile` field lose a finalizer when two fibers do
  it at the same time: about a third of the runs of a stress program on `series/2.x`.
- "In another fiber" is only known when the executor reaches the `Bridge`, after other executors were created. So they
  look it up each time (`Downstream#isInAnotherFiber`). A function captured at creation is out of date, and
  `ZStream#>>>` puts one more executor in between.
- An upstream in another fiber can still hand over a finalizer while the outer channel ends. Whatever is there once the
  upstream is closed must run right then, on each of the three ways to end (done, failed child, dying finalizer).
  Otherwise the resource stays open during everything that comes after the `flatMap`.
- An effect inside a child also counts: before it runs, the substreams that finished downstream must be closed. Check
  all the channels downstream, not just the next one: on the right side of a `++`, the next `flatMap` is new and holds
  nothing, while the one after it still holds what it made from the left side.
- 10,000 random programs and all the tests passed without that check. When a broken version survives, look for a
  program that tells it apart before deciding that the code isn't needed.
- A buffering operator between two `flatMap`s (`zipWithNext`, `grouped`, `rechunk`) can emit an element whose resource
  is already closed, as it does after a single `flatMap`.
- A finalizer's failure that is kept for later must be taken once (`getAndSet(null)`), or it's reported twice.
- Test with three `flatMap`s as well as two, and with `mapZIOPar`, `ZPipeline.fromFunction` and `ZStream.unwrap` in
  between. Compare the fiber that opens a resource with the one that closes it: with `mapZIOPar` in the stream, that is
  not always the fiber that calls `runDrain`.
- To test `flatMap`, nest two of them and put a `mapZIO` before the first. `ZStream(1, 2)` alone runs no effect between
  its elements, and hides the bug.
- https://github.com/zio/zio/pull/10343 and https://github.com/zio/zio/pull/10760 changed this code and were reverted.
  Kyri asked for the hand-over to be redone "in a proper way" (https://github.com/zio/zio/pull/10855).

### `unwrap` doesn't close the resources opened downstream (2027-01-01)

`fromZIO(zio).flatMap(f)` and `unwrap(zio.map(f))` don't do the same. The layer of `flatMap` closes the finished
substreams downstream before `zio` runs, since https://github.com/zio/zio/pull/11977. `unwrap` has no such layer. In
`(query(1) ++ query(2)).map(f).flatMap(resource)`, the second query then runs while the first resource is open, and
hangs if both need the same permit.

- https://github.com/zio/zio/pull/11837 replaced the first form with the second in `whenZIO`, `whenCaseZIO`,
  `fromIteratorZIO`, `fromJavaIteratorZIO` and `fromJavaStreamZIO`, and brought the hang back.
  https://github.com/zio/zio/pull/12158 restores them. No test had failed.
- Before removing a `flatMap` layer around an effect of the user, test the order of the events: "query 1", "open 1",
  "close 1", "query 2", "open 2", "close 2". A stream alone doesn't show the difference: it needs the `++` before and
  the `flatMap` after.
- An effect that only allocates (`Ref.make`, a buffer) can't wait for a resource, so `unwrap` stays right there.

### Closing downstream earlier than that closes resources too early (2026-12-30)

https://github.com/zio/zio/pull/12044 (closed on 2026-12-31) tried to fix the order in the cases that are left: inside
one chunk, and at the end of the left side of a `++`. https://github.com/zio/zio/issues/12072 lists them. In that PR,
the channels downstream close their last substreams before the upstream goes on. Four versions, four separate
reviews, and each review found a new problem:

- **"The upstream goes on" doesn't mean that the last element was used.** A `rechunk`, a `mapZIOPar` or a sink can
  still hold it. `source.flatMap(resource).rechunk(2).mapZIO(use)` works on `series/2.x`, and closes the resource
  before `use` with the PR, when `source` is a `flatMap` followed by a `catchAllCause`.
- **No executor downstream doesn't mean no other fiber.** `Downstream` only knows the enclosing `flatMap`s. A
  `mapZIOPar` at the end of the stream isn't seen.
- **Going through all the channels downstream at each level** is quadratic for deeply nested channels: 40 s instead of
  0.6 s for "concatMap is stack safe". Try it with a `mapZIOPar` after the nested channels too.
- **Handing finalizers over to the other fiber** when a channel goes on can hang: the left side of a `++` keeps a
  permit that the right side needs.

`series/2.x` also closes a resource early when the upstream runs an effect while a `rechunk` holds the element. Nine
such streams give the same result on 2.1.28 and on `series/2.x`.

**Before changing when finalizers run, test one resource followed by a `rechunk`, and by a `mapZIOPar` that ends the
stream.** Check that each new test fails on the version it's meant to catch: two of the tests written here passed on
it.

A difference between random programs and a model is worth explaining one by one, even when the old code has it too: this
bug showed up as 3 programs out of 22,699.

## A scope around a channel: close it late, with the channel's own `Exit` (2026-12-31)

khajavi found both mistakes in https://github.com/zio/zio/pull/11843, one after the other. `unwrapScoped` without its
`concatMap` layer needs to get two things right:

- **When:** as late as `ensuringWith` runs. Closing the scope in `foldCauseChannel`, as soon as the channel ends, closes
  the resource while a `rechunk`, `buffer`, `mapZIOPar`, `flatMapPar` or `groupByKey` downstream still holds elements.
- **With which `Exit`:** the channel's own. `ensuringWith` receives the `Exit` of whoever closes the stream: a success,
  when the failure of the channel has been handled in the meantime.

So `foldCauseChannel` only stores the `Exit`, and the finalizer of `ensuringWith` closes the scope with it. A failed
acquisition closes the scope at once.

**Run the new tests on the old code too.** With this version, all of them passed on `series/2.x`. On the previous one,
two failed, and we wrote a release note instead of asking whether the change of behaviour was wanted.

## `mapZIOPar(n)` pulls one element ahead, on purpose (2026-12-31, https://github.com/zio/zio/pull/12084)

`mapZIOPar(n)` and `mapZIOParUnordered(n)` pull an element and then wait for a permit, so they pull `n + 1` elements
while `n` effects run (https://github.com/zio/zio/issues/9999). Waiting for the permit before the pull looks like the
fix, but programs that end today then hang, because nothing pulls the stream while `n` effects run:

- the failure of the stream isn't seen: `(ZStream(1) ++ ZStream.fail("Boom")).mapZIOParUnordered(1)(_ => ZIO.never)`;
- an effect can wait for something that the next pull does, such as completing a `Promise`.

So https://github.com/zio/zio/pull/12084 is closed, and https://github.com/zio/zio/pull/12086
documents the behaviour. An effect that must run for at most `n` elements at a time belongs inside the function.

## `mapOutZIOPar` can hang when it is interrupted while it starts (2026-12-31)

The shutdown of its queue was registered before the producer was forked, so it ran after the interruption of the
producer, whose last message could wait forever for space in the queue. The writer also shuts the queue down, but only
once it has started. So the hang needs an interruption of a direct `ZChannel#mapOutZIOPar` while it starts, and
`ZStream#mapZIOPar` isn't affected. Interrupting at each step of the fiber finds it: the old code hangs at 15 steps.
Fixed on `series/2.x` by https://github.com/zio/zio/pull/12128 (2027-01-02).

## Streams with their own fibers can hang in an uninterruptible region (2027-01-01)

https://github.com/zio/zio/issues/12160, in 2.1.28 and 2.2.0. A stream that ends before its source interrupts its
fibers and waits for their end. A forked fiber inherits the uninterruptible region, so it ignores the interruption, and
a fiber that waits for something never ends. About 20 operators are affected, `buffer` and `zip` included.

- **`mapZIOPar*`, `flatMapPar*`:** the fiber of the source waits in `SingleProducerAsyncInput.awaitRead`.
- **`flatMapPar*` has a second wait:** the loop of `mergeAllWith` waits on a latch for each inner stream to begin. One
  that is interrupted before it begins never answers.
- **`buffer*` and the `toQueue*` family:** the fiber offers to a full queue, and the queue is only shut down after the
  wait for the fiber. Fix: https://github.com/zio/zio/pull/12183, see below.

**When you make one side of a hand-over interruptible, look at who waits for its answer.** The first version of the fix
let the source stop in `awaitRead`. Its reader, in the same region, then waited forever for the next element: finite
streams that used to end hung in one run out of three, in a pipeline with `flattenStreamsPar`. All the tests passed. A
separate reviewer found it with a pipeline that reads its input, run many times.

https://github.com/zio/zio/pull/12161 makes only the waits of the first two interruptible. Making the whole fiber
interruptible is wrong: it also interrupts the effect of the source that is running, which the region protects.

**Making the reader's wait interruptible too was wrong.** It fixed the pipeline, but a reader can run on the fiber of
the caller: `mergeWith` pulls its remaining side there once the other one has ended with `await`. A stream pulled by the
finalizer of an interrupted fiber then lost 19 of its 20 elements. A second separate review found it. Now the finalizer
of the `Bridge` stops the source, then tells the fibers that still wait (`close`), and their wait stays protected.

**Ending a read with an interruption isn't the same as interrupting the fiber that reads.** The read fails, so
`catchAllCause` runs, and a handler that logs or compensates ran on a normal early end. A third check found it. So
`close` is only called in an uninterruptible region (`ZIO.checkInterruptible` when the source is forked): elsewhere, the
end of the stream interrupts the reader, as before. A fix for one kind of region shouldn't change the other one.

**A `merge` inside another `merge` waits in `awaitRead` too (2027-01-02).** The outer one gives its input to the inner
one through `embedInput`, which forks a fiber that reads it, and nobody else does. A single `merge` has no such fiber.

**`.interruptible` for each element costs up to 10% (2027-01-02, https://github.com/zio/zio/pull/12183).** Ask for the
region once, before the producer is forked (`ZIO.checkInterruptible`), and add it only in an uninterruptible one.

**Before you write `.interruptible`, ask which fiber runs this line.** It's safe on a fiber that the operator forked
itself. On the caller's fiber it breaks the caller's `uninterruptible`. Test it in a finalizer, with `toPull`: `run` and
`runCollect` fork a fiber for the channel, so they hide it.

**Interrupt the hand-over of the producer, and keep the order of the shutdown (2027-01-02,
https://github.com/zio/zio/pull/12183).** The first versions of the `buffer` fix shut the queue down before the
producer ended. They needed a scope of their own, because `runScoped` adds its finalizer after yours. In a normal
region they lost elements for a worker that reads the queue of `toQueue` while the scope closes. Two reviews of texts
and tests followed, and the real fix was much smaller: only the `offer` is `.interruptible`, and the queue is still
shut down last. Before you reorder finalizers, check if the wait itself can be made interruptible.

**After the producers have ended, end the waits of their readers too (https://github.com/zio/zio/pull/12186).** The
same technique in `zip` made `ZStream.empty.zipLatest(slow.zip(slow))` hang, which ends in 2.2.0. The pull of `zip`
runs in another fiber, and waits for a producer that was interrupted. A queue doesn't have this problem, because its
shutdown frees the fibers that wait. `Handoff` had no shutdown, so it got one, called once the producers have ended.
Test each such fix inside `zipLatest`, with a promise that says when the source has started: without it, the test ends
too early and passes on a broken version.

**An interrupted `offer` loses the element that the source has just produced.** In an uninterruptible region, the
running effect completes first. In a normal one, the effect itself is interrupted. It's the price of ending, so the
description says it.

**`groupByKey` waits in two places (2027-01-02, https://github.com/zio/zio/pull/12189, a draft).** Its producer waits
for room in the queue of a group, and the loop of `flatMapPar` that starts the groups waits for the next key. Making
only the first one interruptible changed nothing: the same tests still hung. The groups themselves need nothing,
because `mergeAllWith` already runs each inner channel in an `.interruptible` fiber.

**Put `.interruptible` outside a `catchSomeCause` that ignores interruptions, not inside.** Inside, the interruption
becomes `ZIO.unit`, and the producer goes on with the next element of its endless source.

**Don't shut the queues of the groups down when the scope of `groupByKey` closes.** It closes as soon as the last key
is out, while the groups still read their queues. Every normal program would lose elements, and a group cut short
would look complete, because `fromQueueWithShutdown` turns a shutdown into a normal end.

**Fix one operator, and the one before it can hang (2027-01-03).** An operator that hangs reads a finite source to its
end, and this ends the fibers of the operator before it. Once it stops early, these fibers wait forever, unless the
operator before it is fixed too. `ZStream.fromIterable(1 to 40).rechunk(1).buffer(2).flatMapPar(1)(ZStream.succeed(_))
.take(1)`, run in an uninterruptible region, ends in 2.2.0 and hangs with only the fix of `flatMapPar`. So such fixes
go into the same release. To find these streams, combine every two operators on finite sources with `take(1)`, and
compare with the last release.

**Something must be interruptible even when nothing is emitted (https://github.com/zio/zio/pull/12189).** With
`.interruptible` on each offer, a source whose elements are all dropped by a `filter` gives only empty chunks, so the
producer never offers and never stops. `.interruptible` around the whole loop over the chunk works.

**`channel.run.forkIn(scope)` can't be interrupted in an uninterruptible region (2027-01-03).** `run` evaluates the
channel on one more fiber, and waits for it in the region, so the interruption never reaches the channel and its
`.interruptible` parts. `channel.runIn(scope).forkIn(scope)` works, because the scope interrupts that fiber itself. But
it keeps the finalizers of the channel until `scope` closes: wrong for a channel per group, like the sink of
`aggregateAsync`.

**A pause is a wait too.** `groupedWithin(2, 1.hour)` waited the whole hour after each full group, also when the source
was finite, because the fiber of its schedule couldn't be interrupted in its sleep.

**A test on a full queue must keep it full.** `flatMapPar` empties the queue of each group into its own buffer, so
with two elements the producer never waited and the test passed on the old code. A group that is `ZStream.never` keeps
its queue full.

**What a stream stops, somebody may still wait for.** Interrupting the producer of `groupByKey` earlier makes two rare
streams hang in an uninterruptible region, as they already do in a normal one: a function that reads its group in an
uninterruptible region of its own, and a group read by a fiber outside the stream. Both wait for an end that the
producer no longer sends. The release note must say so.

**An endless source in a test needs a pause.** On a broken version, `ZStream.iterate(1)(_ + 1).groupByKey(identity)`
makes a new group for each element, fills the memory and keeps all the cores busy. With `tap(_ =>
ZIO.sleep(10.millis))`, the test still fails there, without harm.

**`ZStreamSpec` is at the size limit of a class.** With 15 more tests, Scala 3 says "Class too large" (Scala.js first,
then the JVM). Two PRs can each pass and fail once both are merged. Put the tests of a new subject in their own spec,
and run `++3.3.9; streamsTestsJS/testOnly ...` before pushing.

**An interruption reaches the children even in an uninterruptible region.** The fiber itself goes on, but the
interruption is sent to the children it has at that moment (`processNewInterruptSignal`). A child started later in the
region isn't interrupted (`addChild` checks `shouldInterrupt`). So `a.join.interruptible` raced in a child can end with
an interruption although `a` goes on: `merge` loses an element this way, when it's pulled by hand with `toPull`.
`runCollect` isn't affected (tested), so no PR was opened.

**How to find where a stuck fiber waits:** read its `_stack` by reflection, and name the lambdas in it through their
`writeReplace` method, which gives a `SerializedLambda`.

**When you test an operator with forked fibers**, also run it in `.uninterruptible` with a source that never ends and
`take(1)`. The same test without `.uninterruptible` passes for all of these operators, so it finds nothing.

## Moving user code from an effect into the channel loop (2026-12-29)

Found by the separate review of https://github.com/zio/zio/pull/11726. When user code moves out of `ZIO.attempt` and
runs in `ZChannel.suspend` or in a `*>` loop, three things change. Test them or describe them:

- **Interruption is slower.** The executor returns to the fiber only every 128 channel steps, about 32 chunks, when
  the rest of the stream runs no effect. Before, it did so for each chunk. A test that uses `tap` hides this.
  With chunks of 4,096 elements, 131,072 are read after an interruption.
  `ZChannel.fromZIO(ZIO.suspendSucceed(Exit.unit))` after a chunk returns to the fiber. With `Exit.unit` alone, one
  more chunk is read. `fromIterator` does it only for chunks of more than 32 elements, because it costs throughput on
  small ones (khajavi, https://github.com/zio/zio/pull/11726#discussion_r5099897537). To test it, count the elements
  read after `fiber.tellInterrupt` is called from inside the iterator.
- **A `VirtualMachineError` is no longer fatal.** `ChannelExecutor` catches every `Throwable`, so the stream dies with
  it. Code that runs in the fiber's own loop, such as the continuation of a `flatMap`, still ends the JVM.
  `ZChannel.unwrap(expression)` has this problem when `expression` itself calls user code. Write
  `ZChannel.unwrap(ZIO.suspendSucceed(expression))`, which also keeps the stack trace of a defect
  (https://github.com/zio/zio/pull/11733).
- **An `InterruptedException` thrown in the fiber's own loop** adds an `Interrupt` to the cause. `ZIO.attempt` catches
  it, so a hand-written `try` must catch it too.

Removing a `concatMap` layer can also uncover a bug that the layer hid: `mapAccum` without it loses the defect of a
finalizer until https://github.com/zio/zio/pull/11842 is merged, and so do `updateService`, `serviceWithStream` and
`environmentWithStream` (https://github.com/zio/zio/pull/11808). Compare old and new code with finalizers that die.

## Coders need a minimum buffer (2027-01-02, https://github.com/zio/zio/pull/12174)

A charset coder that has no room for a whole character asks for more room, and a loop with a fixed buffer then never
ends. 4 bytes are enough for UTF-8, but ISO-2022-KR needs 8 for one character. So a test with UTF-8 only doesn't protect
the minimum. `"…".getBytes(charset)` gives the expected result.

## `flatMapParSwitch` counts the running streams only (2027-01-02, https://github.com/zio/zio/pull/12175)

Before, ended streams counted too, and a running one was stopped without need. A consequence to put in release notes:
with `n` of 2 or more, short streams no longer stop a stream that never ends.

Its lost finalizer can be reproduced each time: the inner stream acquires slowly, and the whole stream ends during the
acquisition. The cause is that an interrupted `race` doesn't wait for its sides
(https://github.com/zio/zio/issues/12111).

A simpler way without `race`: keep the fibers in a `LinkedHashSet` and interrupt the oldest with `interruptAsFork`. It
also closes that resource. `ZStream.acquireReleaseWith` never lost it, only `ZChannel.acquireReleaseOutWith` does: to
test a finalizer, use both.

## Who sends the last message (2026-12-30, https://github.com/zio/zio/pull/11986)

In `mapOutZIOParUnordered`, a failing element signalled the error first and offered `Failure` to the queue second. The
signal closed the scope of the elements, which interrupted that offer, and the same signal interrupted the producer that
would have offered `Done`: the writer waited forever.

- One fiber that can't be interrupted has to send the last message in each case. Otherwise, offer the message before the
  signal, like `mergeAllWith`, or queue the fiber of each element, like `mapOutZIOPar`.
- **A test that hangs from time to time can be a bug.** This one was listed as a flake for five days. A dump of the
  operator's state at the hang found the cause: the queue, the promises, the permits, and how each fiber ended.
- For a deterministic test, run the stream on an `Executor` that keeps its tasks until the test runs them, first or last
  submitted first.

The separate review of the first version found a new, rare hang. A last message that can't be interrupted can also wait
for space in the queue when the scope closes, and the finalizer that shuts the queue down hadn't run yet.

- **Finalizers run in reverse order.** Register the shutdown of a queue *after* the `forkIn(scope)` of the fiber that
  offers to it, both in one `ZIO.uninterruptibleMask`, so that the shutdown runs first and ends the offer.
- **Test an interruption at each step:** a `Supervisor` with `onEffect` (and `OpSupervision` enabled) pauses the fiber
  before step n, another thread runs the other fibers and interrupts, for n from 1 to more than the number of steps.
  `CooperativeYielding` doesn't help: a fiber yields only every 10,240 operations.
- **`ZChannel#runDrain` runs the channel in another fiber** than its caller. Take the fiber to pause from inside the
  channel, with `ZChannel.fromZIO(ZIO.withFiberRuntime(…)) *> channel`.
- Such a test must fail on the old code, at the expected steps. Two versions of this one passed on it, because they
  never paused the right fiber.
- **A test that blocks its thread belongs in `ZIO.attemptBlocking`.** Each test of this spec waited, on a scheduler
  thread, for a fiber that another scheduler thread had to start. With 4 CPUs all threads waited, and CI hung for 60
  minutes. A Mac with more cores hides it: run such a spec once with `-XX:ActiveProcessorCount=4` in
  `Test / javaOptions`.

## A function that throws never builds the fold around its effect (2027-01-01)

In `latch.succeedUnit *> f(a).foldCauseZIO(...)`, `f(a)` is called to build the effect on which `foldCauseZIO` is then
called. If `f` throws, there is no fold: nobody sees the defect. `mapZIOParUnordered` dropped the element that way, and
the stream succeeded (2.1.28 and 2.2.0, https://github.com/zio/zio/pull/12156). Write
`(latch.succeedUnit *> f(a)).foldCauseZIO(...)`: the argument of `*>` is by name, so the exception becomes a defect
inside the fold. Test every operator that takes an effectful function with one that throws instead of failing.

## Work done in the loop of a channel delays an interruption (2026-12-31)

An effect per chunk gives the run loop a place to notice an interruption. When the work moves into the channel itself,
as in https://github.com/zio/zio/pull/11748, up to 12 more chunks were read after it. `map` already behaves like this,
with up to 10. The same goes for the elements of one chunk in `collectZIO` (https://github.com/zio/zio/pull/11815).
Write it in the description as a release note.

## Stopping the reader early can leave the writer waiting (2027-01-02, https://github.com/zio/zio/pull/12129)

A channel that ends before it has read all its input leaves the fiber that reads the input waiting for a reader. In an
uninterruptible region nothing ends that wait, so a fix that makes a merge stop earlier can turn a slow program into a
hang. Try each such change in an uninterruptible region. https://github.com/zio/zio/pull/12161 makes the wait
interruptible.

## An element whose fiber is really interrupted (2027-01-02, https://github.com/zio/zio/pull/12126)

`ZIO.interrupt` only fails with an interruption, so `catchAllCause` sees it. After a real interruption
(`tellInterrupt`), `catchAllCause` doesn't run. `mapZIOPar` then fails with an empty cause, and `mapZIOParUnordered`
drops the element and succeeds. Test both kinds.

The same case in `mapZIOParUnordered` has no fix yet: https://github.com/zio/zio/issues/12199. The handler of
`foldCauseZIO`, which tells the stream how the element ended, doesn't run in a fiber that is interrupted from outside.
So the element is lost and the stream succeeds.

## `timeout` while a stream acquires (2027-01-02, https://github.com/zio/zio/issues/12200)

`ZStream#timeout` doesn't wait for a pull that is still acquiring when the stream is interrupted. With
`ZIO.acquireRelease`, this is safe: the finalizer is added in the same uninterruptible step, and a closed scope runs it
at once. `ZChannel.acquireReleaseOutWith` registers its finalizer after the acquisition, so the resource stays open.

## Functions that throw where nobody waits for them (2027-01-02, https://github.com/zio/zio/issues/12201)

`groupByKey` and `mapZIOParByKey` never end when the key function throws, and neither does `ZChannel.mergeAllWith` when
the function that merges the done values throws. 2.1.28 has this too. `mergeAllWith` hangs only when the last call
throws: an exception of an earlier call is lost, with the done value of its channel, and the result is wrong. Look at
each call of a user function in a forked fiber, and in an error handler: who learns that it threw?

`fromIterableZIO` is still an `unwrap`, so it runs
its effect before the resources opened downstream are closed, like the constructors of
https://github.com/zio/zio/pull/12158 did.
