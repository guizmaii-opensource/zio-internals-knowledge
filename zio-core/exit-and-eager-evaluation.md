# `Exit` and eager evaluation

`Exit[E, A]` is a `ZIO[Any, E, A]`, and it overrides `flatMap` and `map` to run **immediately**:

```scala
// series/2.x, ZIO.scala, in Exit
override final def flatMap[R1, E1 >: E, B](k: A => ZIO[R1, E1, B])(implicit trace: Trace): ZIO[R1, E1, B] =
  self match {
    case s: Success[A] => k(s.value)
    case e             => e.asInstanceOf[Exit[E, Nothing]]
  }
```

That makes `Exit` a cheap way to return an already-known result, and a source of three kinds of bugs.

## 1. User code runs when the effect is built, not when it runs

If a combinator does `step.flatMap(f)` and `step` is an `Exit`, `f` runs right there. If `f` throws, the exception
escapes from the method that builds the effect, instead of becoming a defect when the effect runs; and if the effect
is run twice, `f` ran once.

In `Schedule`, replacing `ZIO.succeed((s, out, decision))` with `Exit.succeed(...)` in the built-in combinators was
correct for the built-in schedules, but a **user-defined** schedule whose `step` returns an `Exit` then made the
combined step an `Exit` too, and `mapZIO`, `checkZIO`, `foldZIO` and `modifyDelayZIO` on top of it ran their functions
while the step was being built; a throw escaped from `run(...)`. Fix (#11771): suspend a step that is an `Exit` before
`flatMap`ping it:

```scala
private def suspendIfExit[Env, A](step: ZIO[Env, Nothing, A])(implicit trace: Trace): ZIO[Env, Nothing, A] =
  if (step.isInstanceOf[Exit[_, _]]) ZIO.suspendSucceed(step)
  else step
```

and, for `map`, keep `ZIO.succeed(f(...))` for such a step (`Schedule.mapStep`).

**Rule:** when you replace `ZIO.succeed` with `Exit.succeed` in a combinator that also calls a user function, ask
what happens when the input effect is itself an `Exit`. Test it with a hand-written instance whose method returns an
`Exit`: count the calls to the user function before and after running the effect, and check that a throwing
function makes the effect die rather than the builder throw.

## 2. Recursion through `Exit#flatMap` is not stack safe

The fiber runtime trampolines `flatMap` chains, but `Exit#flatMap` is a plain method call. A fold that does
`f(z, a).flatMap(z2 => loop(...))` per element recurses on the JVM stack when `f` returns an `Exit`:
`ZSink.foldZIO` and `foldLeftZIO` threw `StackOverflowError` on a single chunk of 100,000 elements (#11734).

Fix: consume results that are already an `Exit` in a loop, and fall back to `flatMap` only for a result that is
not; that one goes through the runtime, which unwinds the stack.

```scala
var result = f(z, a)
while (result.isInstanceOf[Exit[_, _]] && hasMore) { ... result = f(nextZ, next) }
// not an Exit: let the runtime run it
result.flatMap(z2 => continue(z2))
```

If none of the results is an `Exit`, every step goes through `flatMap` and the runtime, which is stack safe as it
always was.

The same holds for `foldCauseZIO`, `foldZIO` and every other combinator `Exit` overrides. Removing a
`ZIO.suspendSucceed` "because the continuation is called by the run loop" is only safe when the effect is not an
`Exit`: `ChannelExecutor.readUpstream` overflowed on 100,000 `Exit.succeed` effects in a row once its continuation
read directly (#11825). The upstream executor turns a `FromZIO` of an `Exit` into `ChannelState.Effect(Exit.unit)`,
so completed effects do reach that code. Tests with `ZIO.succeed` don't catch it: test with `Exit.succeed`, and with
many of them in a row, without the step that would otherwise unwind the stack (here, a write) between them.

## 3. A thrown exception is a defect only inside an effect

`ZIO.succeed(f(x))` turns a throw from `f` into a defect when the effect runs. `Exit.succeed(f(x))` evaluates `f(x)`
in the caller. Only use `Exit.succeed` around values that are already computed, or around code that cannot throw.

## Never return `Exit` from public API that users compose

The three rules above apply to every caller, including user code. A public method or implicit conversion that
returns an `Exit` hands users an effect whose `flatMap` and `map` run at once. #11743 changed zio-test's implicit
`liftTestResultToZIO` from `ZIO.succeed(result)` to `Exit.succeed(result)`: a user's `assertTrue(...).flatMap(f)` then
runs `f` while the test is built, a recursive test overflows the stack, and an exception in `f` is thrown instead of
becoming a defect (review of 2026-12-20; reverted).

**Rule:** use `Exit` only where ZIO's own code consumes the value. Anything a user can `flatMap` must stay a
suspended `ZIO`.

## `map` rather than `flatMap(... Exit.unit)`

`ZIO#map` builds a dedicated `ZIO.Mapped` node: the runtime applies the function and goes on. `flatMap` returning
`Exit.unit` has the runtime evaluate the returned `Exit` as one more step. To run a side effect on a result, prefer
`f(a).map(b => array(i) = b)` to `f(a).flatMap { b => array(i) = b; Exit.unit }` (Kyri, #11731,
[comment](https://github.com/zio/zio/pull/11731#discussion_r4930099726)); confirm with a benchmark.

## Related rules from past reviews

- Kyri first raised this on #9360: `Exit.succeed("x").map(println(_))` prints at once, so `Exit.emptyChunk` may
  replace `ZIO.succeed(Chunk.empty)` only inside an effect that is already suspended.
- `ZIO.failCause` adds the stack trace, log spans and log annotations to the `Cause`; `Exit.failCause` doesn't. Keep
  `ZIO.fail*` where users see the failure (#10061).
- Keep `ZIO.succeed` for side effects even when the parameter is by-name, as in `onInterrupt` (#10094, fixed in
  #10126).

## `ZIO.unit` costs what `Exit.unit` costs (2026-12-25)

`ZIO.unit` is `succeed(())(Trace.empty)`, built once. In the run loop, it and `Exit.unit` each take one iteration,
and neither allocates. Replacing one with the other gains nothing measurable (khajavi on #11804). The gain in #11804
came from `lock` going from 9 iterations to 3.
