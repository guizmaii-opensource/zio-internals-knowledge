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
