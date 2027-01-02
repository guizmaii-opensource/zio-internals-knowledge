# Scopes and resources

## `Cached` and `ScopedRef` (2026-12-27)

- `acquire.provideEnvironment(env)` with an `env` read inside a `Scope` captures that outer `Scope`, which wins over the
  one given later for a single value. `Cached` kept each refreshed connection open that way
  (https://github.com/zio/zio/issues/11568). Provide it with `env.add[Scope](valueScope)` instead.
- For a holder whose value changes, fork one scope at creation and a child of it for each value. A child forked directly
  from the enclosing scope at a refresh closes before the resources created after the holder, which may still use it.
- Release-then-acquire suits exclusive resources (`ScopedRef`), acquire-then-release suits a cache that promises to keep
  its previous value (`Cached`). After a failed `set`, `ScopedRef#get` dies in 2.3.0: it is a `UIO`, and the methods
  generated for reloadable services may have no error type (https://github.com/zio/zio/issues/11559).

### On `series/2.x` (2026-12-29, https://github.com/zio/zio/pull/11955)

- After a failed `set`, `get` keeps returning the old value. A value without resources, such as a reloaded
  configuration, is still usable then, so dying there is a change for 2.3.0, not for a patch release. When merging
  `series/2.x` into the 2.2 branches, keep the 2.2 version of `ScopedRef`.
- Store the new value inside the uninterruptible region. `Ref.Synchronized#modifyZIO` stored it after the region, so an
  interrupted `set` lost the new value and nothing released it.
- When a finalizer of a replaced value dies, an automatic refresh must log the defect and go on.
- Acquire each value in a standalone `Scope.make`, and attach it to the holder's scope once the acquisition is complete
  (`ScopedRef.attach`). When the value's scope is a child of the holder's from the start, and the holder closes during
  the acquisition, each new finalizer runs at once: a pool closes before the connection that uses it is opened. The
  separate review of https://github.com/zio/zio/pull/11958 found this. Test it with two resources and a wait between.

- A fix that starts to release something can release what a caller still uses. Before
  https://github.com/zio/zio/pull/11955, a value obtained with `Cached#get` stayed open by accident after a refresh. Say
  it in the Scaladoc, in `docs/` and in the release note.

## What a layer costs on each run (2026-12-27, https://github.com/zio/zio/pull/11939)

- On 2.1.28 each `++` starts 5 fibers: 2 to build, and 3 to close child scopes in parallel, even with nothing to
  release. `<*>` and `provideSomeLayer` are sequential; the `provideSome` macro adds a `++`.
- **Open lead, not measured in isolation:** tags are decoded on each `ZEnvironment#prune`. `taggedGetServices` caches
  the result of `LightTypeTag#decompose`, whose elements are `UnparsedLightTypeTag`s. A tag made by the macro is a new
  `ParsedLightTypeTag230Plus` each time. `equals` compares the serialized strings only when both sides are parsed, and
  otherwise forces the lazy `ref`, so each fresh tag is deserialized when it is compared with an equal cached one. A
  production profile showed 0.74 % of the allocations there. Ideas: keep parsed tags in the cached set, or a fast path
  in izumi-reflect. Measure with `ProvideLayerBenchmark -prof gc` first.
- With the forks gone, a `++` still allocated 6.8 KB against 0.7 KB for `ZEnvironment#union`. The `MemoMap` made a
  promise, a scope and a finalizer per layer. For the bytes of a single run, `getThreadAllocatedBytes` around
  `unsafe.run` in a loop is exact in a few seconds, and needs no quiet machine.
- **Sequential instead of parallel is a behaviour change, even for a layer that only holds a value.** The right side
  isn't built when the left one fails or never ends, a value that throws no longer interrupts the other side, the cause
  holds one failure instead of both, and custom `FiberRef` `fork` and `join` functions no longer run.
- **Don't share a value between fibers with a `lazy val`.** The second fiber blocks its thread while the first one
  computes, and the two deadlock when that code needs a thread of the same small pool. Use an `AtomicReference` that
  creates a `Promise` only when a second fiber comes (https://github.com/zio/zio/pull/11944). A `lazy val` also computes
  the value again after a failure.
- **`build` calls `scope` on the outermost layer, not `getOrElseMemoize`.** A combination there has no inner scope, so
  what one side acquired stays open after the other side fails, until the outer scope closes. Test
  `ZIO.scoped(layer.build.exit *> check)`, not only `provideLayer`, whose own scope hides it.
- `>+>` combines `self` with `self >>> that` (`ZLayer.ZipWith`, or `++` in one overload), so a change to how `++` and
  `<*>` are built changes it too. List it with them in the description.

## `MemoMap` keeps a layer that is already released (2027-01-02, https://github.com/zio/zio/issues/12191)

When the last user of a shared layer releases it, its entry stays in the `MemoMap`. A fallback that needs the same layer
then gets a closed resource: `(shared >>> failing).orElse(shared >>> other)`. This is so on 2.1.28 and 2.2.0. A
prototype that removes the entry on the last release is in the review of https://github.com/zio/zio/pull/12082. Two
questions are open: another fiber can build the layer again while the old resource still closes, and "built once" gets
an exception.

## A close in several steps: neither `*>` nor `ensuring` (2027-01-02, https://github.com/zio/zio/pull/12142)

- `getAndShutdown *> awaitShutdown` skips the second step when a finalizer dies in the first one. `ZPool` then doesn't
  wait for the items in use, and its background fiber goes on.
- `getAndShutdown.ensuring(awaitShutdown)` runs the second step, but in an uninterruptible region. A wait in it can't be
  interrupted any more: `scope.close(exit).timeout(1.second)` never ends while an item is in use. This page advised
  `ensuring` here at first, and a PR of someone else got the bug through our review.
- `getAndShutdown.exit.flatMap(exit => awaitShutdown *> exit)` runs both, but loses the defect of the first step when
  the wait is interrupted. This page advised it too.
- This one runs both, keeps both interruptible, and keeps both causes (`*>` between two `Exit`s combines them):

```scala
def runBoth(first: UIO[Unit], second: UIO[Unit]): UIO[Unit] =
  ZIO.uninterruptibleMask { restore =>
    restore(first).exit.flatMap(exit1 => restore(second).exit.flatMap(exit2 => exit1 *> exit2))
  }
```

`ensuring` stays right for a step that runs no user code and doesn't wait. A recursive close needs the same care at each
level: with `finalizer.ensuring(closeTheNextOne)`, only the finalizer of the first item can be interrupted, and a
`timeout` inside the other ones has no effect.

Test a close with one finalizer that dies, one where the wait is interrupted, both together, and an interruption during
the finalizer of the second item.
