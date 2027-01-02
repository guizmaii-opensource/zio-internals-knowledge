# STM and locks

## `TReentrantLock`: writer starvation and writer priority

`TReentrantLock` let new readers in while a writer waited, so a steady stream of readers starved writers: with 16
readers, a writer got no write in 3 seconds on ZIO 2.1.27 (issue zio/zio#11721).

The fix (#11722) adds an opt-in writer priority, `TReentrantLock.makeWithWriterPriority`: while a writer waits, new
readers wait too (a reader that already holds the lock can still re-enter). The default lock keeps its old behaviour,
because changing it would change the fairness of existing programs.

Writer priority needs a "waiting writers" counter that every waiting writer increments and must decrement however it
stops waiting: by acquiring the lock, or by being interrupted. A writer that is interrupted without decrementing
blocks new readers forever.

## `acquireRelease`'s acquisition is uninterruptible

`ZIO.acquireRelease(acquire)(release)` runs `acquire` uninterruptibly. That is right for an acquisition that cannot
block, and wrong for one that waits, such as an STM transaction that `retry`s until a lock is free: the fiber waiting
in `acquire` cannot be interrupted. Calling `restore` inside it doesn't help, because the region is uninterruptible
from the outside.

This is how the first version of #11722 went wrong: the scoped `writeLock` (and `lock`) used `acquireRelease`, so with
writer priority a waiting writer could not be interrupted and kept every new reader out. `withWriteLock` did not
have the problem. The fix waits the same way `withWriteLock` does:

```scala
def writeLock(implicit trace: Trace): ZIO[Scope, Nothing, Int] =
  if (writerPriority)
    ZIO.uninterruptibleMask(restore => acquireWriteWaiting(restore).tap(_ => ZIO.addFinalizer(releaseWrite.commit)))
  else ZIO.acquireRelease(acquireWrite.commit)(_ => releaseWrite.commit)
```

**Rule:** for an acquisition that can wait, use `uninterruptibleMask`, run the waiting part inside `restore`, clean
up any bookkeeping if it is interrupted, and register the release with `addFinalizer` once acquired. Test it: start
a waiter, interrupt it, and check that the lock behaves as if it never came (here: new readers get in). Cover every
entry point (`withWriteLock`, `writeLock`, `lock`), not only the one you changed.

## A commit inside `restore` can succeed and still look interrupted

In

```scala
restore(acquireWriteRegistered.commit).onInterrupt(deregisterWriter.commit)
```

the transaction can commit (the fiber now holds the write lock and is no longer counted as waiting), and the fiber
can still see an interruption: the finalizer that releases the lock is never added, and `deregisterWriter`
decrements the waiting-writers counter a second time. The review of #11722 found this (2026-12-20).

Where the result gets lost matters for testing it:
- When the commit completes synchronously, the run loop is still inside `restore`, so interruption is enabled. If an
  interrupt signal is waiting in the inbox, `drainQueueWhileRunning` replaces the next step with the interruption,
  and the commit's result is dropped.
- When the transaction suspended and a commit beats the interruption, `unsafeAtomically`'s state compare-and-set
  keeps the commit's result.
- Leaving `restore` inside `uninterruptibleMask` does not check for interruption: `ignoreFlagsUpdate` (#9973) skips
  the re-enable followed by a disable, so `patchRuntimeFlagsCause` does not run there.

**Rule:** the interruption handler of a transaction run inside `restore` must not assume the transaction did not
commit. Write it as one transaction that looks at the state: if this fiber holds what the transaction acquires,
release it; otherwise undo the bookkeeping. A race test that signals a release and then interrupts usually delivers
the interrupt first, so check that the test fails on the unfixed code before saying it pins the bug (the first one
written for #11722 passed 400 runs on the unfixed code).

The same leak was in the default lock's `withReadLock` and `withWriteLock` on `series/2.x`, which ran
`restore(acquire.commit) *> restore(zio).ensuring(release.commit)` (#11809):
- An interrupt that is already waiting before the acquire never reproduces it: it is drained while the fiber is
  uninterruptible, and `restore` then stops on `isInterrupted()` before the transaction runs. The signal has to
  arrive between the synchronous commit and the next run-loop step.
- For a reentrant lock, "release if this fiber holds the lock" is the wrong handler: the fiber may hold it from an
  outer call. Use `ZSTM.acquireReleaseWith(acquire)(release)(use)`, as `TSemaphore.withPermits` does: it records the
  commit in the step that commits, and releases exactly what this call acquired.
- `readLock`, `writeLock` and `lock` acquire inside `ZIO.acquireRelease`, which is uninterruptible, so they don't
  leak (their waiting can't be interrupted, which is a separate issue).

**A deterministic test** for "committed, then interrupted": run the code under a test `Supervisor` with
`OpSupervision`, and in `onEffect` call `tellInterrupt` on the step that follows the commit's `Stateful` (find it by a
marker `Trace`). The signal is then in the inbox just before the drain. It failed 3 out of 3 on the unfixed code,
where race tests had passed 0 out of 400.

The review of #11809 (2026-12-22) found two gaps in such tests:
- A test for a leak fix must also pin what the fix keeps. `ZIO.acquireReleaseWith(acquire.commit)(release)(use)`
  stops the leak too, but makes waiting for a held lock uninterruptible, and the leak tests passed with it. Add a test
  that interrupts a fiber waiting for a lock another fiber holds and checks that `interrupt` returns (under
  `timeout`): it fails on the uninterruptible version.
- A supervisor test must assert its precondition when it acts: record the lock state at the moment it sends the
  signal (read it with `ZSTM.internal.tryCommitSync`, without running a fiber), and assert the lock was held then.
  Otherwise, if the signal ever arrives before the acquisition, the lock stays free and the test passes without
  testing anything.

## Don't do work while a transaction is being built

`ZSTM.collectFirst`, `exists`, `forall` and `foreachDiscard` called `as.iterator` through the strict
`succeedNow` while building the transaction. Every run of the same `ZSTM` value then shared one iterator, so a
transaction that retried or was committed twice found it already consumed:

```scala
val tx = STM.foreachDiscard(List(1, 2, 3))(i => ref.update(_ + i))
tx.commit *> tx.commit // added 6 instead of 12
```

Mutable state such as an iterator must be created inside the transaction (`ZSTM.suspend`), once per run (#11736).
The same goes for `ZIO`: an effect value can run many times.

## `TMap` size with duplicate keys

`TMap.unsafe.make` set the size to `data.size` before de-duplicating with `toMap`, so `TMap.make("b" -> 2, "b" -> 3)`
reported size 2, and stayed non-empty after its only key was deleted (#11737). Compute sizes from the de-duplicated
data.

## A single-effect read skips `ZSTM.run`'s journal check (2026-12-25)

`ZSTM.run` checks the journal every `YieldOpCount` = 2,048 steps and retries at once if it is invalid. A read done as
one `ZSTM.Effect` (`TArray.fold`, and `toList`/`toChunk` since #11795) is one step, so on a large array with writers
that never pause it always finishes before noticing it must retry. khajavi measured 114–157 ms against 47–82 ms with
10,000 elements and 3 writers; no slowdown at 100 or 1,000. Say so in the description of such a change.

`Ref.Atomic.unsafe.modify` retries its compare-and-set and overwrites the lost attempt's `(b, a)` pair, so an object
created in `f` (a `Promise` in `ReentrantLock.lock`, #11804) is never published by a lost attempt.

## `orElse` could commit nothing (2026-12-27, https://github.com/zio/zio/pull/11924)

`(a.set(1) *> b.set(1) *> (STM.retry orElse STM.unit)).commit` left both `TRef`s unchanged on every ZIO 2 version
tried, from 2.0.22 to 2.1.28. `Entry#reset` marked an entry as unchanged even when it went back to an earlier write of
the same transaction, and a journal without any changed entry is read-only.

- With one `TRef`, or with a later write, everything was committed, so the usual tests didn't show it. Test an STM
  operator with writes before it, inside it and after it, on one and on several `TRef`s.
- `getOrElse(key, null) match { case null => … }` takes a stored `null` for a missing key: `orElse` also lost a `null`
  written before it. Use `getOrElse(key, default)`, or a sentinel.
- What belongs to a branch must be discarded with the branch's writes, `onCommit` workflows included: keep it in the
  journal (https://github.com/zio/zio/pull/11926).

## More `STM` bugs found the same day (2026-12-27, all reproduced on 2.1.28)

- **Right side of `orElse` run twice** (https://github.com/zio/zio/pull/11930): a retry handler nested in a failure
  handler, both running the same fallback, runs it again when it fails, and doubles at each level of nesting. A
  fallback for several kinds of failures needs one handler that is off the stack when the fallback starts.
- **Wrong environment** (https://github.com/zio/zio/pull/11931): `ZSTM#ensuring` doesn't run its finalizer on a retry,
  so it can't be the only way to restore interpreter state. And `provideEnvironment` takes its argument by name: never
  pass it a `var` of the run loop.
- **Second commit after a wait** (https://github.com/zio/zio/pull/11932): the callbacks left in the `TRef`s that the
  last run didn't read are still there after the end, so each way to end must update the state, read-only ones included.

## Two callbacks can run the same transaction at once (2026-12-28)

A transaction that waited has one callback in each `TRef` it read. Two of them can run it at the same time, and only the
one that wins the compare-and-set on `State` commits. The other one must report the result stored in `State.Done`, not
its own: its writes were dropped (https://github.com/zio/zio/pull/11932).

## A waiter must be masked from its registration to its wait (2027-01-02, https://github.com/zio/zio/pull/12180)

`ReentrantLock#lock` adds the fiber to the waiters, then waits with `onInterrupt(cleanup)`. An interruption between the
two ends the fiber and leaves it in the queue, and `unlock` later gives the lock to a fiber that has ended. Put both
steps in one `uninterruptibleMask`, and only the wait in `restore`. A `Supervisor` whose `onEffect` interrupts the fiber
before its effect number n finds such a gap: run the test for each n. The same shape is in every structure with a queue
of waiters.
