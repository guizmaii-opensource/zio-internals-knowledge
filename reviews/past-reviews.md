# Lessons from past reviews

Lessons from maintainer reviews of our zio/zio pull requests, 2023 to 2026, each accepted by the author at the time.
Disputed points: [maintainer preferences](maintainer-preferences.md); #11715 and above: [review log](review-log.md).

Each lesson cites the PR and the reviewer. "Closed" means the PR was not merged, but the author agreed with the
comment.

## Runtime and fibers

### Add a run-loop fast path only for a case that happens

Every branch in `FiberRuntime#runLoop` is paid by every effect, and a bigger method is harder for C2 to optimise.
Before adding a shortcut, count how often it fires: run the test suite with a temporary `println` in the new branch.

In #9393 the shortcut for a `FlatMap` whose `first` is `ZIO.unit` stayed. The branches for an `Exit` as `first` went:
they never fired, because `Exit` overrides `flatMap`. The `FoldZIO` shortcut went too: 50 hits in 2,500 tests.

Source: zio/zio#9393 (kyri-petrou).

### Pin a structural optimisation with a test

When an optimisation depends on how an effect is encoded, add a test that checks the encoding, so that a later
refactoring cannot undo it without anyone noticing:

```scala
test("ZIO.suspendSucceed is implemented with a ZIO.unit as first") {
  ZIO.suspendSucceed(ZIO.succeed(42)) match {
    case ZIO.FlatMap(_, first, _) => assertTrue(first eq ZIO.unit)
    case _                        => assertNever("ZIO.suspendSucceed is not implemented as a FlatMap")
  }
}
```

Source: zio/zio#9388 (kyri-petrou).

### `Exit` is eager: use it only inside another effect

`Exit.succeed("x").map(println(_))` prints right away; `ZIO.succeed("x").map(println(_))` prints nothing until it
runs. So replacing `ZIO.succeed(Chunk.empty)` with `Exit.emptyChunk` in a method users call changes when their code
runs. Use `Exit` where the result is already inside a suspended effect, or in internal code whose callers you know.
See [`Exit` and eager evaluation](../zio-core/exit-and-eager-evaluation.md).

Source: zio/zio#9360 (kyri-petrou).

### Keep `ZIO.succeed` for side effects, even behind a by-name parameter

`onInterrupt(Exit.succeed(unsafeRemove(promise)))` only works because `onInterrupt` takes its argument by name. Don't
rely on that: `ZIO.succeed(unsafeRemove(promise))` suspends wherever it is passed. #10126 put `ZIO.succeed` back in
`Hub`'s `onInterrupt` calls.

Source: zio/zio#10094 (hearnadam), fixed in #10126.

### `ZIO.failCause` enriches the failure; `Exit.failCause` doesn't

`ZIO.failCause` runs on the fiber and adds the stack trace, log spans and log annotations to the `Cause`.
`Exit.failCause` returns the bare `Cause`. Replacing one with the other in `ZIO.attempt` saves a step but loses the
stack trace users rely on. Keep `ZIO.fail*` where a failure reaches users.

Source: zio/zio#10061 (hearnadam), closed.

### Waiting must suspend, not poll

`Dequeue#takeBetween` takes what is there with `takeUpTo`, then calls `take` for the rest. `take` waits on a promise;
`takeUpTo` returns `Chunk.empty` at once when the queue is empty. Replacing that `take` with another `takeUpTo` loop
turned the wait into a busy loop that burns CPU, possibly forever.

When simplifying code that waits, find the call that suspends the fiber and keep it. Test that a taker on an empty
queue suspends.

Source: zio/zio#9768 (kyri-petrou; hearnadam asked for the test).

### Interrupting "as" a fiber is not the same as interrupting

`promise.interruptAs(fiberId)` and `promise.interrupt` put different fiber ids in the `Cause`, and callers can see the
difference. Changing one into the other in `Hub`'s shutdown was a behaviour change; it was taken out of the PR.

Source: zio/zio#10092 (hearnadam).

### Know what already suspends before adding or removing a suspension

- `ZIO.fiberIdWith` already suspends: don't wrap its body in `ZIO.suspendSucceed` (zio/zio#9383, kyri-petrou).
- An effect built inside a `flatMap` continuation is built lazily: no `ZIO.suspendSucceed` needed there (#9797,
  hearnadam).
- A stream constructor should suspend by itself, so callers don't have to: `ZStream.unfoldChunkZIO` built its first
  `loop(s)` when the stream was created, which Kyri called a bug (#10060), and `repeatZIOChunkOption` should suspend
  its argument (#10085, kyri-petrou).

Removing a suspension that looked useless in #10060 broke tests. Run them before concluding.

### Conventions for `unsafe` constructors

Follow `Promise.unsafe.make` and `Queue.unsafe.*`:

- an `unsafe.make` takes `(implicit unsafe: Unsafe)`;
- the safe `make` delegates to it: `ZIO.fiberIdWith(unsafe.make(_)(Unsafe))`;
- pass `Unsafe`, not `Unsafe.unsafe`.

Source: zio/zio#9383 (kyri-petrou), #10094 (hearnadam).

### Don't put `null` in a `Ref`

A `Ref` created with `null` can hand that `null` to an effect. For internal state that starts empty, use an
`AtomicReference` directly.

Source: zio/zio#9383 (kyri-petrou).

### Fewer run-loop steps per effect

Each `map`, `flatMap` and `mapError` is a step of the run loop. Prefer the combinator that does the work in one:

- `foldZIO` instead of `mapError(...).flatMap(...)` (#9359);
- `whenDiscard` and `whenZIODiscard` when the result is discarded: no `Some`, no extra step to reach `Unit` (#9359,
  #9571);
- `a *> b` instead of a `for` whose steps are all `_ <-` (#9383);
- `Promise#succeedUnit`, which completes with the shared `Exit.unit`, instead of `succeed(())` (#9556, #9571);
- `FiberRef#modify` to read and set in one step (#9483).

Source: zio/zio#9359, #9383, #9483, #9571 (kyri-petrou), #9556 (hearnadam).

### `=` in a `for` comprehension is not free

```scala
for {
  a <- ZIO.succeed("a")
  b = "b"
  d <- ZIO.succeed("d")
} yield (a, b, d)
```

The `b = ...` binding makes the compiler add a `map` that builds a tuple of `a` and `b`, then a `flatMap` that takes
it apart. It is so in Scala 3, and "very similar or even worse" in Scala 2. Compute pure values as local `val`s before
the `for`, or inside a `flatMap` body.

Source: zio/zio#9383 (kyri-petrou), applied in #9387.

## Performance and allocation

### Tuples and generic functions box primitives

- A tuple `(String, String, Int)` boxes its `Int`. For an internal result, return a small final class with typed
  fields (zio/zio#9416, kyri-petrou and hearnadam).
- `Function3` is not specialised, so an `Int` passed through it is boxed; the `$adapted` frames in a stack trace show
  it. `Function1` and `Function2` are specialised for some primitive types: `withFiberRuntime` kept a `Function2`
  (#10042, kyri-petrou; #10044).
- `Double => Unit` is specialised; `((Double, Instant)) => Unit` is not (#10709, kyri-petrou and hearnadam).
- In `@specialized` code, cast the value so that the type parameter is not inferred as `Any`, or the call boxes
  (`getOrElse(fiberRef, null).asInstanceOf[FiberRefStack[A]]`, #8779, kyri-petrou).

### Don't build a tuple only to match on it

```scala
// Allocates a Tuple2
(self, that) match { case (None, None) => ... }

// No allocation
self match { case None => that match { case None => ... } }
```

"Scala is super dumb about pattern matching": nest the matches instead.

Source: zio/zio#8746, #8748 (jdegoes).

### Match objects by type

- Match an `object` with a type pattern, `case _: Empty.type`, rather than `case Empty`, which calls `equals`. The type
  pattern compiles to a reference comparison (`getstatic Empty$.MODULE$`, `if_acmpne`) on Scala 2.13 and 3, the same
  bytecode as `case c if c eq Empty`, so prefer it to that guard too (checked with `javap`, #11740, 2026-12-17).
- `@switch` does nothing for type patterns: they compile to `instanceof` checks, never to a jump table.

Source: zio/zio#10079 (kyri-petrou), closed.

### Create functions once, outside hot paths

A lambda that captures local values is allocated every time the code that creates it runs. Create it once, in a `val`
next to what it captures, and share it: the `onSuccess` function of `toPullIn` was allocated on every `Read` until it
moved into a `val` (zio/zio#9401, regiskuckaertz). For the same reason one `val observe` replaced a `def` eta-expanded
twice in the metric hooks (#10709).

### `@inline` does nothing in Scala 3

Scala 3 ignores `@inline`. Don't rely on it in code that must be fast on both versions: a local
`@inline def continue = ...` became a `val` (#10058). A local `def` that reads a `var` also boxes the `var`; see
[boxing](../zio-core/allocation-and-boxing.md).

Source: zio/zio#9393, #10058 (kyri-petrou).

### `private[this]` matters in Scala 2

In Scala 2, a `private val` gets a private accessor method and every use goes through it; `private[this]` doesn't,
and compiles like Scala 3's `private`. Keep `private[this]` on fields read in hot code, even though Scala 3 drops the
distinction.

Source: zio/zio#9762 (kyri-petrou).

### Every field costs memory in every instance

- A constant needs no field: `override def length = 1`, not `override val length = 1` (zio/zio#10066, plokhotnyuk).
- Don't add a field to remember a flag that an existing field already tells: `if (enqueuedCounter ne null)` instead
  of storing `addMetrics` (#9762, kyri-petrou). See the open question on #11731 in
  [maintainer preferences](maintainer-preferences.md).
- A `lazy val` field adds the field plus an initialisation flag, and in Scala 2 a volatile read on every access and a
  lock on the first. For a cheap value computed once per instance, a plain `val` (or no cache at all) is better:
  `Chunk`'s `classTag` stayed a `val` (#10079, hearnadam); `FiberId#isNone` is computed on each call, because "lazy
  vals have permanent > 64 bit cost per lazy val" (#8746, jdegoes).

### Don't build a collection to answer a question

`FiberId#isNone` built the `Set` of all fiber ids to check them. Recursing directly allocates nothing. When the
recursion can be deep, catch `StackOverflowError` and fall back to the allocating version.

Source: zio/zio#8746 (jdegoes).

### Loops over chunks and partial functions

- When `size` is already in a local, loop with `i < size` and `chunk(i)`; don't call `hasNextAt(i)` on each step
  (zio/zio#9816, kyri-petrou).
- For arrays, index directly. For other indexed collections, an iterator can be faster than `apply(i)` (#9407,
  hearnadam).
- `PartialFunction#applyOrElse` runs a pattern-matching partial function's match once; `isDefinedAt` then `apply`
  runs it twice (#10068, HollandDM).
- A per-chunk operator can shortcut `chunk.size == 1`: streams rechunked to single elements are common (#9757,
  kyri-petrou).

### Strings

- Build text with one `java.lang.StringBuilder`, final formatting included, instead of interpolating and
  concatenating (zio/zio#9900, plokhotnyuk). See also [zio-test](../zio-test/zio-test.md).
- Size the builder when there is a known minimum: an empty `ZLogger` line is at least 142 characters, so its builder
  starts at 256 (#9416, kyri-petrou). The default capacity is 16.
- Search for a `Char`, not a one-character `String`: `lastIndexOf('.')` (#9416, kyri-petrou).

### Collections

- `MurmurHash3.arrayHash(array, MurmurHash3.seqSeed)` hashes an array without the copy that `array.toSeq.hashCode`
  makes, and exists on Scala 2.12, unlike `indexedSeqHash` (#10067, kyri-petrou). See also
  [`hashCode` must agree](#hashcode-must-agree-with-other-seqs).
- Prefer a `var` that a branch updates over duplicating the cast or conversion in both branches: the decompiled code
  is no worse, and there is less code (#10108, plokhotnyuk).

Source: zio/zio#10067 (kyri-petrou), #10108 (plokhotnyuk).

### Optimise what is used

- `FiberRef`'s default `locally`, `get` and `locallyWith` are overridden by the only real implementation, so making
  the defaults faster changes nothing (zio/zio#9480, kyri-petrou; #10303, #10304, hearnadam).
- `ZIO.interrupt` is rare. Making it faster at the cost of a slower and more complex `ZIO.fail*` path is a bad trade:
  "What use-case do you have in mind where `ZIO#interrupt` is used in the hotpath?" (#10092, kyri-petrou).
- `FiberId#isNone` had no caller outside its file, so a faster but less safe version was not worth it (#8746,
  ghostdogpr).
- "Used" means used by applications too, not only by ZIO itself. A public method that ZIO rarely calls can still be
  on a user's hot path (error handling, retries, middleware), so "not hot in ZIO" is not enough to skip an
  optimisation there. We hold this against the "not really a hot method" argument on `Cause#find` (#11731).

### Benchmarks come with the PR

- Back every performance change with JMH numbers, base branch against PR. Reviewers ask for them (zio/zio#9758,
  hearnadam; #9401, He-Pin), and PRs without them were closed until they had some (#9482, #9587, #9589, hearnadam).
- When no benchmark exists, write one: "it should be relatively easy to write one that just updates the value in a
  FiberRef multiple times" (#9482, kyri-petrou).
- Share the JMH JSON results; hearnadam reads them with jmh.morethan.io (#9407).
- Keep overhead out of the benchmark's own code: `Exit.failNone` rather than `ZIO.fail(None)` (#10085, kyri-petrou
  and hearnadam).

See [benchmarks](../conventions/benchmarks.md).

### Named classes instead of anonymous ones

Anonymous classes make stack traces and profiles hard to read. Use a named `final class`, and make it `private` when
nothing outside needs it: `Queue`'s `QueueImpl`, `FiberRefPatch`.

Source: zio/zio#8779, #9763 (kyri-petrou).

## Streams and channels

### Pass empty chunks to the user's function

`ZPipeline.mapChunksEither` skipped empty chunks. If an empty chunk can arrive, the user's function decides what it
means: "If so we should definitely pass it to `f(_)`".

Source: zio/zio#9775 (kyri-petrou).

### Read by-name parameters once

`ZStream.fromIteratorSucceed` evaluated the `Function0` behind its by-name `maxChunkSize` on every use. Read it once,
into a `val`, inside the suspension. See [channels and streams](../zio-streams/channels-and-streams.md).

Source: zio/zio#10083 (kyri-petrou).

### Queue results, not effects

`ZChannel.mergeAllWith` put `ZIO` values in its queue and `flatten`ed them on the other side. A queue of `Exit`s,
matched by the consumer, or of a small dedicated type (`Value`, `Error`, `Done`, `Fatal`) saves a run-loop step per
element, and the type needs no factory methods: use the case classes' `apply` (kyri-petrou).

Source: zio/zio#9383 (regiskuckaertz, kyri-petrou), done in #9445.

## `Chunk`

### `hashCode` must agree with other `Seq`s

`Chunk(1, 2, 3) == List(1, 2, 3)`, so their hash codes must be equal too. When touching `equals` or `hashCode`, test
both:

```scala
test("seq consistency") {
  val c1 = Chunk(1, 2, 3)
  val c2 = List(1, 2, 3)
  assert(c1 == c2 && c1.hashCode == c2.hashCode)(Assertion.isTrue)
}
```

Source: zio/zio#10067 (kyri-petrou).

### A specialised override must be faster and tested

The `BitChunk*` classes override `foreach` with a three-phase loop. Kyri questioned the gain (two of the phases call
`apply` anyway), noted that nothing guaranteed the index arithmetic, and asked for tests of `foreach` itself, for
example by building a collection with it. Before overriding a method for speed, show that it is faster, and test the
override, not only `apply`.

Source: zio/zio#10257 (kyri-petrou).

### `null` is not a free "no result" marker

User functions can return `null`, so `null` cannot mean "no match" in `collectZIO` (zio/zio#10068, hearnadam). See
[sentinels](../zio-core/sentinels.md).

## Testing

### Write the test that fixes the behaviour first

- "Definitely need a test to codify behavior" (zio/zio#8765, jdegoes). When a change to obscure code passes every test,
  the tests don't cover it: write one for the current behaviour before changing it (#8748).
- Test the property the change is about: a taker on an empty queue suspends (#9768), a `Chunk` hashes like a `List`
  (#10067), a specialised `foreach` visits the right elements (#10257), an optimised encoding stays (#9388).

### Fatal errors never reach the error channel

`ZIO.attempt` and the stream constructors rethrow fatal errors instead of failing with them: "`IsFatal` ensures that
the error channel never contains these errors". There is no failing-effect test to write for them; test with a
non-fatal exception.

Source: zio/zio#10062 (hearnadam).

### Keep fixtures plain

- `Chunk.range(1, 11)` rather than `Chunk.fromIterable(1.to(10))` (zio/zio#9775, hearnadam).
- A fixture that only throws needs no body after the `throw`: `def failingIterator: Iterator[Int] = throw exception`
  (#10062, hearnadam).
- Use `Gen` only to cover distinct code paths, such as `maxChunkSize == 1` and `> 1` in `fromIterator` (#10062).

### A cast of `self` inside a callback hides bugs

`Spec#foldScoped` passes each case to a function. `case _: ExecCase[?] => ZIO.succeed(self.asInstanceOf[...])`
returned the outer spec, not the case being folded; the cast hid it, and no test caught it. Rebuild the value from
the case instead: `case exec: ExecCase[?] => ZIO.succeed(Spec(exec))`.

Source: zio/zio#10230 (kyri-petrou, hearnadam).

## API design and naming

### Keep the API surface small

- A new helper stays private until someone asks for it: `failCauseWithFiberId` was made private (zio/zio#10092,
  hearnadam: "I would like to avoid expanding the public API"; kyri-petrou: "In the case someone requests this we can
  make it public").
- Use the narrowest scope that compiles: `private` before `private[stream]` (#10287, hearnadam), `private[stream]`
  before `private[zio]` for stream internals (#9791, #9792, kyri-petrou), a `private` class before a public class
  with a private constructor (#9763, kyri-petrou).
- A member that no other zio-* repository uses can become `private`: search them first (#8779, kyri-petrou).

### Don't rename parameters

Renaming a public method's parameter (`defExec` to `defaultExec`) breaks callers that pass it by name, and adds noise
to the review.

Source: zio/zio#10230 (hearnadam).

### Follow the names already there

A new shared function next to `unitFn` is `unitFn2`, not `any2Unit`.

Source: zio/zio#10287 (hearnadam).

### Don't rely on an invariant that a public constructor can break

`FiberId.Composite` is a public case class, so users can build `Composite(None, None)`, even though ZIO's own
`combine` never does. `isNone` cannot answer `false` for every `Composite`. Making the constructors private would
break compatibility, so they stay until a ZIO 3.

Source: zio/zio#8746 (ghostdogpr, jdegoes).

### Reuse existing combinators

`ZLayer#memoize` instead of a new `memoizeWithinScope`, and one chain of calls instead of a `val` used once.

Source: zio/zio#10234 (kyri-petrou).

### Small points

- No `else` after a `return` (zio/zio#9393, kyri-petrou).
- No type test where a constructor pattern does: `case _: Left[Any, Chunk[A]]` was not needed (#9400, kyri-petrou).
- No comment that repeats the code (#9900, hearnadam).

## Binary compatibility and MiMa

### `private[zio]` is API for the zio-* libraries

The other ZIO libraries live in `zio.*` packages and call `private[zio]` members. Changing the signature of
`ZIO.withFiberRuntime` "will break a lot of the zio-* libraries". Treat `private[zio]` like public API for
compatibility, and give new internals a narrower scope.

Source: zio/zio#10042 (kyri-petrou).

### Deprecate, don't remove

- A `private[zio]` method may be called by another library, or inlined into its bytecode when that library enables
  the Scala 2 optimiser's inlining from `zio.**`. Mark it `@deprecated` and add the new method beside it. A
  `private[this]` member can be removed (zio/zio#9792, kyri-petrou).
- `Tracer#unapply` stays even though ZIO no longer calls it: code generated by macros may (#9416, kyri-petrou).

### A by-name parameter is a binary and source change

Making `Gen.fromIterable` take its argument by name "is not binary compatible or even source compatible". Offer a
suspending alternative instead: `Gen.suspend`, `Gen.fromZIO`. And change a family of constructors together or not at
all: "We generally haven't made `Gen` constructors lazy so would prefer not to make one off changes like this."

Source: zio/zio#8313 (adamgfraser).

## Build, Scala versions and JDK

### Compile for the oldest supported JDK

After CI's `setup-java` was bumped, classes compiled by JDK 17 (class file 61) broke users on JDK 11. The build must
target the oldest supported JDK; today `BuildHelper.JdkReleaseVersion` sets `-release`.

Source: zio/zio#8760 (ghostdogpr), fixed in #8780.

### Drop a JDK only for a reason

Dropping JDK 11 forces users to upgrade the JDK or stay on old ZIO versions, bug fixes included. Kyri accepts it when
something requires it (Scala 3.9 needs JDK 17); hearnadam then wants the compiler target raised and the change stated
in the release notes.

Source: zio/zio#10485 (kyri-petrou, hearnadam).

### Use only APIs that exist on every Scala version

`Product#productElementNames` and `MurmurHash3.indexedSeqHash` don't exist on Scala 2.12 (zio/zio#9900, #10067). Code
shared by 2.13 and 3 goes once in a `scala-2.13+` source directory, not in two copies (#9900, hearnadam).

### Don't tune for one Scala version at the other's cost

`@threadUnsafe lazy val` is cheap on Scala 3, but on Scala 2 a `lazy val` means volatile reads and locking, and many
users are on Scala 2. The `Chunk` `classTag`s went back to plain `val`s.

Source: zio/zio#10079 (hearnadam), closed.

## PR process

### Keep the diff to what the PR is about

- No cosmetic renames in a behaviour or performance change (`s` to `s0` in `unfold`): they make `git blame` harder
  to use for whoever debugs `ZStream` next (zio/zio#10082, kyri-petrou).
- Optimise a method in place rather than restructuring it, so that blame stays on the lines that matter (#10083,
  kyri-petrou).
- Leave out changes the PR doesn't need: `Hub` changes in an `interrupt` PR changed semantics and were removed
  (#10092, hearnadam).
- An out-of-scope suggestion can become a follow-up PR; say so, and open it (#9359 then #9360, #9556 then #9571).

### Make the title match the change

A PR titled `locallyScopedWith` that changes `locallyWith` gets questioned before it gets read.

Source: zio/zio#10304 (hearnadam).

### Explain why, and check every claim

- When a change is not obviously needed, say why in the description: "Can you explain why we need to make this
  change?" (zio/zio#9763, hearnadam; the answer was better stack traces), "Could you provide an explanation on why / how
  this works?" (#10234, kyri-petrou). The motivation of `Secret#getBytes` did not hold up, and the PR was closed
  (#11224, kyri-petrou).
- Check every factual claim in a description. The description of #10257 named the wrong upstream change and version:
  the behaviour came from scala/scala#11029, in Scala 2.13.17, not 2.13.18 (kyri-petrou).

### One PR per problem

With several open PRs optimising `Semaphore` for the same issue, Kyri asked to compare them and merge one.

Source: zio/zio#10378 (kyri-petrou).

### Keep PRs moving

Maintainers close idle PRs "to clean up the queue", with "feel free to reopen" once the requested changes or benchmarks
are there (zio/zio#9482, #9587, #9791, #9792, #9796, #9815, #10060; jdegoes on #8771 and #8779). A PR left for months
can become impossible to rebase: #9602 was replaced by #10080. Answer review comments promptly, or say when you will.
