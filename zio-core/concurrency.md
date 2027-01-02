# Queues, hubs and concurrency

## Never use a concurrent collection's size as a fast path

`Hub`'s `unsafeCompleteSubscribers` returned early when `subscribers.isEmpty`. The subscribers are a
`ConcurrentHashMap`-based set, whose size is maintained by counters that can lag behind the entries, so `isEmpty` could
say "empty" while a subscriber had just been added. That subscriber never got woken: the hub benchmark on #11746
hung, three times, on the unbounded hub. Removing the early return fixed it.

**Rule:** a concurrent collection's `size` and `isEmpty` are estimates. Don't use them to skip work that a
concurrent writer depends on; iterate (an empty iteration is cheap) or use a structure built for the check.

**Two counters can be read right (2027-01-02, https://github.com/zio/zio/pull/12168).** `RingBuffer` has `head` and
`tail`, which only grow. Read `head` first for `isEmpty`: equal values mean that it was empty when `tail` was read. For
an exact `size`, read `head` again after `tail` and retry if it moved. `Queue#size` still adds three separate reads, so
it stays an estimate.

## Flaky tests: fix the timing in the test, not the code

Three CI flakes, three times the same root cause: a test that assumed the scheduler would do something within a
few milliseconds of real time.

- `OneShotSpec` (#11723): `tryGet(20L)` expected the value set by a fiber that sleeps 10 ms. On a loaded runner
  20 ms is not enough. Waiting up to 10 seconds costs nothing (`tryGet` returns as soon as the value is set) and only
  a stalled scheduler can fail it now.
- `ZIOSpecJVM` race test (#11725): "interrupt, sleep 2 ms, then release". `interruptFork` only queues the signal; the
  test now waits for an `onInterrupt` finalizer of the race, which can only run after the children were signalled.
- `TestClockSpecJVM` (#11724): `TestClock.adjust` moves past a sleep once every fiber of the test is suspended, and
  only waits about 2 ms for a woken sleeper to register its next sleep. Tasks run by `asScheduledExecutorService`
  run on executor threads the clock cannot see. The tests now advance one registered sleep at a time.

**Rule:** in a test, replace "sleep N ms and hope" with waiting for a signal that proves the state you need
(a promise, a finalizer, a registered sleep). Use generous timeouts for things that complete as soon as they can.
Check a fix with `nonFlaky(1000)` or more, locally, and don't keep that in the committed test.

`TestAspect.repeats(n)` alone doesn't repeat a test: it only sets the count that `nonFlaky` without a number uses. Look
for `repeated: 3000` in the log. To check that a test always notices broken code, use `failing @@ nonFlaky(3000)`.

**A test that interrupts a fiber and counts it: signal "started" inside the effect that has the finalizer**
(2027-01-02, https://github.com/zio/zio/pull/12129). In `started.succeed(()) *> ZIO.never.onInterrupt(count)`, the
other fiber can interrupt between the two, before the finalizer exists. That test failed after 320 to 1,304 repeats.
`(started.succeed(()) *> ZIO.never).onInterrupt(count)` passed 2,000 repeats with Scala 2.12, 2.13 and 3.

Before approving a new test that interrupts or races, repeat it with `nonFlaky(2000)`. One green CI run and two reviews
didn't show this one.

A stream runs in its own fiber, so interrupting it from another one arrives late in some runs. To interrupt it at an
exact point, let it interrupt itself (`interruptSelf` in `ZStreamSpec`): https://github.com/zio/zio/pull/12049.

## Before blaming the code, reproduce

`OneShot` itself was fine. Read the failing assertion, find which party was late, and reproduce under load (for
example `nonFlaky(3000)`) before changing anything in `core`.

## Waiting must suspend, not poll

A waiting operation must suspend on a promise (`take`), never loop on `takeUpTo` or `poll`: #9768 turned
`takeBetween` into a busy loop.

## A consumer that is handed an item must not lose it on interruption

- `Queue#take` (#10116) can put an item back when its taker is interrupted; a `Hub` subscription can't, because a
  subscription only moves forward. So in `Hub`, a publisher claims the waiting subscriber (a CAS on a small `Poller`
  state: waiting, claimed, gave up) before it polls the subscription for it, and a subscriber that gives up after
  being claimed waits for the publisher and returns the item (#11823). Copying #10116's `uninterruptibleMask` alone
  still lost items in its own race test, at repetition 6 and 35.
- A race test at `nonFlaky(100000)` is not enough on its own: pair it with a deterministic test on a manual executor.
- The fast path needs the mask too: an item polled with interruption enabled is lost if an interrupt signal arrives
  before the caller's continuation runs. Removing it from `Hub#take` fails the race test at repetition 1493.
- The mask is not free: about 88 bytes per call (its function, the `UpdateRuntimeFlagsWithin`, the frame that
  restores the flags). In `Hub#take` it made the sequential benchmarks 16 to 22% slower. Pay for it with what the fast
  path does not need: look up the fiber id (`ZIO.fiberIdWith`) only on the path that waits (#11813 for `Queue#take`,
  5214347b7 on #11823). That brought allocation back to the base and the slowdown to 4 to 6%.

## Timeouts, child fibers and hand-overs (2026-12-26)

From the work on `ZIO#timeoutTo` (https://github.com/zio/zio/pull/11869):

- **A canceler must not wait for a child fiber.** The caller's finalizers then run only after the child's, which
  deadlocks when a finalizer of the child waits for one of the caller's. https://github.com/zio/zio/pull/11445 and
  https://github.com/zio/zio/pull/11449 hang that way. Interrupting a fiber already interrupts its children, so a
  canceler is often not needed at all. Test with an effect whose finalizer waits for a finalizer of the caller.
- **Don't start a child on the caller's stack** (`FiberRuntime#start`): the caller can't be interrupted while the
  child runs without suspending, and nested calls overflow the stack. `Executor#submitAndYield` starts it on the
  thread the caller is about to leave, which gives a good part of the speed without either problem.
- **`submitAndYield` is only safe on a thread that goes back to the scheduler.** It wakes no other worker, and no other
  worker can take the task. A fiber started with `unsafe.runOrFork` first runs on the caller's thread, which may block
  right after: the task then waits forever. `getRunningExecutor()` is empty exactly during that time, so use
  `startConcurrently` there (https://github.com/zio/zio/pull/11869). `ZIO.yieldNow` has the same problem, fixed in
  https://github.com/zio/zio/pull/12052. Two cases still hang (2026-12-31): moving to a second `ZScheduler`, and
  yielding after an executor that runs its tasks on the calling thread.
- **`Fiber#interruptAs` also runs another fiber on the current thread.** The interrupted fiber has its own executor, and
  doesn't know that it runs on a borrowed thread. When its finalizer uses `timeout` or yields, the task stays in
  `nextRunnable` of a thread that the code around `runOrFork` may block: a regression of 2.2.0, found on 2027-01-01 by a
  review after the merge (https://github.com/zio/zio/pull/12157). When you add a fast way that depends on the thread,
  look for every place that runs a fiber on a thread that isn't its own.
- **Release the thread instead of moving the fiber.** The first fix submitted the interrupted fiber to its executor. The
  review showed new hangs: a submitted task needs a free thread, and a worker of another `ZScheduler` that submits puts
  the task in its own queue. Instead, the worker gives its `nextRunnable` to the other workers when `runOrFork` returns.
- **A plain `fiber.interrupt` had the hang too**, for the fiber that `timeout` starts: its end resumes the caller of
  `timeout` in the `nextRunnable` of the interrupting thread. So `interruptAs` also gives it away. The first description
  said that only `runOrFork` was concerned, without a test of the other case.
- **Don't count on the calling fiber to suspend.** `interruptAs` first gave the task away only when the interrupted
  fiber had ended: otherwise the caller waits, and its thread is free. But a caller that is interrupted itself doesn't
  wait, and runs its finalizers on this thread. The same goes for an executor that runs its tasks on the calling
  thread. Now it gives the task away each time it ran the other fiber.
- **A test that blocks a scheduler thread** needs another free one. Run the tests of such a spec one after the other.
- **`race` doesn't wait for its two effects when it is interrupted** (https://github.com/zio/zio/issues/12111), and
  `timeout` doesn't either. Code around it that closes a scope can then run while an effect still opens a resource.
  `flatMapParSwitch` uses `race`, and loses the finalizer of an inner stream about once in 10,000 to 30,000 runs, in
  2.1.28 and 2.2.0. With a slow acquisition it's lost each time, and there `race` is the cause (ran, 2027-01-02). That
  the rare loss has the same cause is likely, not proven.
- **Only `Clock.ClockLive` may use its scheduler directly.** `TestClock` or a user's clock must go through `sleep`.
- A fiber forked in the global scope outlives an interrupted caller: check what is left in the scheduler's queue.
- A supervisor set with `supervised` also sees the end of the caller: track fiber ids, not counts.

## A worker of another `ZScheduler` isn't a worker of this one (2027-01-02)

`submit` used the local queue of the current thread whenever that thread was a `ZScheduler` worker, so a task for a
second scheduler ran on the first one, and `Runtime.enableAutoBlockingExecutor` did nothing in an app
(https://github.com/zio/zio/pull/12167). A test of a switch between schedulers must check where the task ran, for
`submit`, `submitAndYield` and `isCurrentThreadInExecutor` separately: the first test passed with each of them broken.

## A zero or negative timeout has no defined result today (2026-12-26)

On `series/2.x`, `effect.timeout(Duration.Zero)` races the effect against a fiber that sleeps for zero time. Over 10,000
runs, `ZIO.succeed(1)` won more than 99% of the time, 100 `flatMap`s 81% to 83%, and fork and join about 10%. The
scaladoc promises `None` "if the timeout elapses before the effect has produced a value", and here it already has.

- Jules: ZIO should be exact and deterministic. "Less often than today" is not an acceptable way to describe a change:
  ask why there are odds at all, instead of preserving them.
- The rule proposed for 2.3.0: behave as if the effect were interrupted before its first step. It breaks code that
  relies on the effect starting, so it doesn't go on `series/2.x`.
- Ignoring the timeout is not an option: a computed `deadline - now` that reaches zero would then run without a limit.
- In an uninterruptible region, "interrupted before its first step" is not the same as running the effect in place:
  `ZIO.never.interruptible` would then hang. Send the interruption to a new child fiber, then start it: a fiber handles
  its messages in order.
- A test that uses `timeout(Duration.Zero)` to interrupt something stops testing it once this rule is in place. Wait
  until the effect runs, then interrupt its fiber.

## Semaphores: the waiting state decides fairness (2026-12-26)

- "Does anybody wait?" and "take the permits" must be one atomic step, or a new fiber gets ahead of the waiting ones.
  One `AtomicLong` that is negative while fibers wait does both.
- Releasing with `getAndAdd` is about twice as fast as a CAS loop when permits are free and several fibers compete.
- Interrupting the first waiter must wake up the ones behind it that now fit. Test with a first waiter that asks for
  more permits than are free.

## A new state in a CAS'd reference: check every writer (2026-12-27, https://github.com/zio/zio/pull/11872)

Closing the scope of a fiber that waits in `Semaphore#withPermitScoped` has to interrupt it. The first fix added an
"interrupted" state to the waiter, and only changed the code that sets it and the code that waits. The release path
still did `getAndSet(Granted)` and called whatever was there: a release that had already picked this waiter threw a
`ClassCastException`, and the fibers after it were never woken.

- When you add a state, list every read and write of the reference, and say for each pair of states who wins. A final
  state must not be overwritten: use a CAS loop there, not `getAndSet`.
- Tests that do one thing at a time didn't show it. Race the new transition with every other one, with several fibers
  involved, before pushing. The test that found it: 3 waiters, a release that wakes them all, and the scope of the
  first one closed at the same moment, 2,000 times.

## A fiber can be resumed before it suspends (2026-12-31, https://github.com/zio/zio/pull/12050)

A waiter is in the queue before its fiber has suspended, so a permit can be granted, and the scope closed, in between.
In the first version of that PR, the grant stored `Exit.unit` in the waiter, and closing the scope then gave the permit
back but could no longer replace the stored effect. The fiber went on without a permit.

- When the resumed effect is stored for later, the code that takes the permit back must also be able to change it.
- To test it, run code at the moment when the fiber is about to suspend: a `Supervisor` whose `onEffect` waits for the
  `ZIO.Async` effect, with `RuntimeFlag.OpSupervision` enabled.
- Code that reads `RuntimeFlags.interruption` needs a test in an uninterruptible region: replacing it with `true` broke
  no test of `Semaphore` or `Ref.Synchronized`.

## Missed wake-up in a sliding `Hub` (2026-12-27)

In `unsafeCompletePollers`, a publisher that takes a poller out of the queue and then puts it back must also register
the subscription in `subscribers` again: another publisher can have seen the queue empty and removed it. When an item
leaves a shared queue for a moment, check who can act on the queue looking empty. A full hub needs an idle subscriber
in the test, or it never slides.

- Still open: `publishAll` on a bounded hub without subscribers waits for a slot that nobody frees, while `publish`
  returns at once. It can spin forever after a shutdown (https://github.com/zio/zio/pull/11227).

## Register first, then check the shutdown flag again (2026-12-28, https://github.com/zio/zio/pull/11946)

- `shutdown` sets its flag, then interrupts the registered waiters. A waiter that checks the flag only before it
  registers can miss both and wait forever. `Queue#take` had this bug; `Hub` and `offer` on a full queue check again.
- Interrupting the promise after the second check is safe: if it already holds an item, `take` still returns it.
- 100 repetitions of the existing race test didn't show it. 10,000 short `take`/`shutdown` pairs hung on the old code
  (one run), and take less than 0.5 s with the fix.

- **Putting a waiter back is a registration too.** An operation that takes a waiter out of the list, finds that it
  can't complete it and puts it back can do so after `shutdown` has emptied the list. Check the flag after each
  `addFirst`. `Queue#take`, `offer` and `offerAll` all hung this way after the first version of the fix. On Scala
  Native, `addFirst` empties and refills the whole list, so interrupt every waiter in it, not only the one put back.
- To test one exact order of the steps, wrap the inner `MutableConcurrentQueue` in a class that runs an action before
  or after `poll` and `offer`: no luck needed, and each check gets its own test.

## Putting a `Hub` poller back (2026-12-28, https://github.com/zio/zio/pull/11943)

Whatever takes a poller out of `pollers` must put it back through one helper, which also registers the subscription in
`subscribers` again and completes the poller if the subscription was shut down in the meantime. A subscription must
unsubscribe first, then remove itself, then interrupt its pollers: the other order leaves a gap.

## Read the index before `unsubscribed` (2026-12-28, https://github.com/zio/zio/pull/11954)

`unsubscribe` sets `unsubscribed`, then adds `Int.MaxValue` to the subscriber's index. Code that checks the flag and
then reads the index can get the shifted index, and act on a slot that isn't its own. It lost a value for another
subscriber in `BoundedHubSingle#poll`, and corrupted a slot in `BoundedHubPow2#pollUpTo`
(https://github.com/zio/zio/pull/11949). Read the index first, or check the flag again after reading it.

- Still open, minor: `Subscription#size` can return about -2147483647 during an `unsubscribe`, for the same reason.
- A test with real threads needs many tries inside each round. One `poll` per round hit the bug once in 300,000
  rounds; 50 polls per round, 10 to 15 times. Run the test several times on the old code before trusting it.

## Slots of a bounded `Hub` (2026-12-28, https://github.com/zio/zio/pull/11949)

- A slot holds the item of index `p` when its sequence is `p + 1`, and is free for the next round at `p + capacity`.
  The last subscriber to read an item frees the slot.
- A publisher adds `subscribers` to the slot before it sets the sequence. To check a slot from outside, read the
  sequence first, then `subscribers`; the other order can see a half-published slot.
- A subscriber that leaves while an item is being published can leave a slot that nobody frees. In a sliding hub,
  publishers then spin forever. Every path that gives up a subscription or an item must free such a slot.
- The race is rare: 400,000 rounds left a slot occupied 36 times (capacity a power of two) and 22 times (other
  capacities). A test with fewer than 100,000 rounds can miss it.
- Hub indices are `Long`. A `.toInt` on one of them works until 2^31 items (https://github.com/zio/zio/pull/11950).
  Test it by setting the counters with reflection; the compiler renames private fields, so look them up by suffix.
  Set every counter, `seq` and `sliding` included, or `publish` spins on that hub. Then leave with unread messages:
  without them, the changed loop never runs.

## One fold for a waiting fiber (2026-12-28, https://github.com/zio/zio/pull/11872)

A fiber that waits for a permit needs one `foldCauseZIO` around "wait, then run the effect", not one for the wait and
another for the effect. The cleanup must then handle both cases: still queued, or already granted. Measured: 10 to 21%
less memory per waiting fiber, and up to 23% faster.

## Testing that a fiber waits (2026-12-28, https://github.com/zio/zio/pull/11730)

- `fork` marks the child as running before it returns, so a fiber that hasn't started yet isn't `Suspended`.
- A fiber that yields looks `Suspended` for a moment, with `blockingOn == FiberId.None`. A broken version that spins
  yields again and again, so `fiber.status.repeatUntil(_.isSuspended)` doesn't catch it.
- To prove that a fiber waits on a `Promise`, also require `blockingOn != FiberId.None`. This only works for code that
  sets it: `Semaphore` in https://github.com/zio/zio/pull/11872 reports `None` while it waits.
- Check such a test against a broken version that spins, not only against one that returns too early.

## A scoped waiter must leave when its wait ends, not when its scope closes (2026-12-28)

In `Semaphore#withPermitScoped`, a fiber that is interrupted or times out while it waits can keep its scope open for
long. If only the scope's finalizer takes it out of the queue, it gets the next permit and holds up the fibers behind
it. shawjef3 found it first (https://github.com/zio/zio/pull/11263), khajavi found it again in
https://github.com/zio/zio/pull/11872. Leave the queue when the wait fails *and* when the scope closes, and only once.

The finalizer also keeps the waiter in memory until the scope closes. If the waiter still holds the fiber's callback,
it keeps the whole fiber. So clear the callback when the wait fails, with a final state that `grant` and the finalizer
both ignore (found by a separate review on 2026-12-29).

## `Reader#ready()` doesn't mean that a read can't block (2026-12-28)

It can return `true` for a reader that then blocks on a file or on the network. Skip the blocking pool only for exact
classes that read from memory, such as `StringReader` (https://github.com/zio/zio/pull/11726).

## Store and fork in one uninterruptible region (2026-12-29, https://github.com/zio/zio/pull/11968)

`ZIO.memoize` put a promise in its map, then forked the fiber that completes it, and only the fork was uninterruptible.
An interruption in between left a promise that nobody completes: every later caller waited forever. Once a promise is
visible to others, no interruption may come before the code that completes it.

- An `uninterruptibleMask` around a cheap path is expensive: calls with a known result became 37% to 42% slower,
  although they ran only one more effect. Read first without the mask, and enter it only to change the state. Counting
  effects doesn't replace the benchmark.
- To test one exact moment, let user code that runs there cause the event: the key's `equals` interrupts the caller.
- `restore(effect)` takes its argument by name: an effect whose construction throws becomes a failure of the fork.
- `restore` and `ZIO.interruptible` differ only for an uninterruptible caller. Test that caller too.

## Interruption at the end of an uninterruptible region (2026-12-29)

When a region ends while an interruption is waiting, the fiber's result becomes the interruption, even if the region
succeeded. Whatever the region produced has to be stored inside it.

## Release: add the permits first, then look for waiters (2026-12-29, https://github.com/zio/zio/pull/11872)

If `release` checks for waiters before it adds its permits, a fiber that starts to wait in between is never woken.
khajavi found that no test showed it. The one that does: 3 fibers that each take and release one permit 3,000 times.

## `race` can't run one side on the current fiber (2026-12-29)

`race` starts two fibers, and the caller only waits. Running one side on the caller's fiber would save one, but changes
what users can observe:

- An interrupted caller runs its own finalizers at once, without waiting for the two sides. On one stack, the side's
  finalizers must end first. When they wait for a finalizer of the caller, that hangs, as with `timeout` above.
- Interruption belongs to a whole fiber. "Interrupt this side, then go on" needs a new mechanism in the run loop.
- The side would have the caller's `fiberId`, which logs, `ZIO.fiberId` and fiber-keyed locks can see.

cats-effect, Kyo and Ox also start one fiber or fork per side. Kotlin's `withTimeout` runs in place, because its
cancellation belongs to a scope. The option was raised in https://github.com/zio/zio/issues/7628, and never built.

Starting the left side on the thread that the caller leaves (`resumeAndYield`, as `timeout` does) was measured on
2026-12-30 and dropped: `never` against a ready effect got 8% to 10% slower on Scala 2.13, both sides ready was within
noise, and allocation didn't change. A likely reason, not verified: `race` has two sides to start, so another thread
has to wake up anyway. The code is in the local branch `perf/race-hand-over`.

## A defect that throws again (2026-12-30, https://github.com/zio/zio/pull/11277)

Building the failure for a defect can throw too, for example when the class loader that loaded ZIO is closed. The run
loop then started again with a new failure, forever. Now, if it throws again before any stack frame was popped,
`endAbruptly` ends the fiber: the finalizers left are skipped, and every observer is notified, even if one throws.

To reproduce the real case, load ZIO and a `Runtime.unsafe.fromLayer` in a `URLClassLoader`, close it, then call
`System.exit(0)`. Try it on 2.13 and 3: other classes are missing on each. Run the last release too, to see it hang.

## A `FoldZIO` continuation may return `null`, a `FlatMap` one may not (2026-12-30)

While the run loop unwinds its stack, a continuation that returns `null` makes it go on to the next frame with the
value or the cause that it already has. That saves an `Exit` and a turn of the loop
(https://github.com/zio/zio/pull/12050). A `FlatMap` whose first effect is a `Sync` calls its continuation directly,
and would run the `null` as the next effect. So use it only in a `FoldZIO`, with a comment and tests that fail if the
run loop changes.

## `raceAll`: what an interrupted caller waits for (2026-12-31, https://github.com/zio/zio/pull/11912)

Before there is a winner, the canceler of `raceAll` waits for the finalizers of every raced effect. Only sending the
signal would avoid a hang when one of them waits for a finalizer of the caller, but then a race that loses another race
returns before its own losers are finalized. The wait stays. Once there is a winner, the caller stops waiting.

Test a race that loses another race: it's the case that catches a canceler that doesn't wait.

## `zipPar` keeps the `FiberRef` value of the fiber that ends last (2026-12-31)

`zipPar` and `zipWithPar` join their fibers in the order in which they end. When both sides set the same `FiberRef`, the
value of the side that ends last stays, not the one of the right side. A test that expects the right side is flaky:
accept both values, or make one side wait for the other (https://github.com/zio/zio/pull/11928).


## Joined fibers merge the set of tags (2026-12-31, https://github.com/zio/zio/pull/11928)

`FiberRef.currentTags` is a set, so joining a fiber adds its labels to those of the parent. A rule such as "one value
per key" must also hold in the patch of the `FiberRef`, not only in `ZIO.tagged`. Test it with a joined fiber and with
two parallel ones.

## A `Semaphore` request that can never succeed (2026-12-31, https://github.com/zio/zio/issues/11187)

Only fibers that hold permits release them, so a semaphore never has more permits than it was made with. A request for
more waits forever, and so do all the fibers behind it. In 2.3.0 it dies, like a negative number. Tests that made a
semaphore with 0 permits to keep a fiber waiting have to hold its only permit instead.

## A value that is ready when an interruption arrives (2027-01-02, https://github.com/zio/zio/pull/12181)

`uninterruptibleMask(restore => restore(queue.takeAll).flatMap(store))` can lose the items: the value is ready, and the
fiber sees the interruption at the end of the `restore` region. https://github.com/zio/zio/pull/12181 (not merged yet)
keeps the value when it is the last step of the region. The run loop checks for an interruption in three places: the
start of `evaluateEffect`, the message queue while running, and after an async effect. A fix for one needs all three,
each with its own test.

The other side of it: `promise.await.onInterrupt(cleanup)` then runs `cleanup` less often, because a completed `await`
counts as a success. Code that cleans up after its own wait, such as `ReentrantLock#lock` and
`Semaphore#withPermitsScoped`, needs one more step after the wait: `promise.await.unit.onInterrupt(cleanup)`.

## Comparing interruptors isn't comparing causes (2027-01-02, https://github.com/zio/zio/pull/12119)

The interrupted cause of a fiber can also hold a defect, when the canceler of an `asyncInterrupt` dies. Code that drops
a repeated interruption must look at the defects too, or it loses one. `Cause#contains` is correct but slow: about one
second for 4,000 nested interruptions.

## Read a collection with one iterator only (2027-01-02, https://github.com/zio/zio/pull/12132)

`sizeCompare`, `isEmpty` or `head`, and then `iterator`, read the collection twice. A view can change between the two,
and a cursor has only one iterator: `ZIO.foreach` lost its first element since 2.1.25, with no error. Ask one iterator
for everything: `hasNext`, `next`, `hasNext`. Test with an `Iterable` that always returns the same iterator, with one
and with three elements.

We first kept `sizeCompare` because we thought it allocates about 40 bytes less. JMH says the opposite, per call against
`series/2.x`: one iterator allocates 16 bytes less from two elements on, and the same for one. `foreach` on an empty
collection gets about 4 ns and 24 bytes more expensive, but only because it now reads the collection when the effect
runs: the version with `sizeCompare` costs the same. Measure both variants before naming the cause of a slowdown.
