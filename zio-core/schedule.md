# `Schedule`

A `Schedule` is a `step(now, in, state): ZIO[Env, Nothing, (State, Out, Decision)]` plus combinators. Built-in
schedules and most combinators are pure, so allocating less per step is mostly about not wrapping pure results in
effects.

## Returning `Exit.succeed` from steps

#11771 made the built-in steps and combinators return `Exit.succeed(...)` instead of `ZIO.succeed(...)`, and `map`
steps with `Exit#map`. Correct for the built-in schedules, but a user-defined schedule can return an `Exit` from its
own `step`. Then:

- `step.map(f)` runs `f` while the step is built (fixed with `Schedule.mapStep`, which keeps `ZIO.succeed(f(...))`
  for such a step);
- `&&`, `andThenEither`, `checkZIO`, `delays`, `ensuring`, `foldZIO`, `forever`, `modifyDelayZIO` combine two
  `Exit`s into an `Exit`, so the effectful combinators on top of them (`mapZIO`, `checkZIO`, `foldZIO`) ran their
  functions at build time, and `Schedule#run` threw instead of dying. Fixed with `Schedule.suspendIfExit` before
  every such `flatMap`.

See [`Exit` and eager evaluation](exit-and-eager-evaluation.md) for the general rule, and `ScheduleSpec`'s
"combinators of pure functions" suite for the tests: a leaf schedule whose `step` returns `Exit.succeed`, counted
calls, and throwing functions that must make the run die.

## Deep chains

Chains of thousands of `map`, `whileOutput` or `andThen` must stay stack safe; the reviewer's checks repeated each
3,000 times passed on both the base branch and the PR. Re-run them when changing how steps compose.

## Calendar schedules skip a window that starts now (2026-12-28, https://github.com/zio/zio/pull/11937)

`minuteOfHour`, `hourOfDay` and the others only accept the window that contains `now` on their first step. After that
they take the next one, even when `now` is exactly the start of a window. `&&` looks for an overlap by stepping the
side that is behind from the end of its window, so it can skip the only overlap, every day, and never end:

- `(hourOfDay(9) || minuteOfHour(0)) && hourOfDay(10)` never recurs on `series/2.x`; with the two sides of `||`
  swapped, it recurs at 10:00, only because `union` returned a window that ended too early;
- fixing `union` alone makes both orders search forever. A fix that is right can expose another bug: run the cases
  the author lists, before and after;
- run such a test with `Live.live(effect.disconnect.timeout(3.seconds))`, or it hangs.

## Optimise the combinators of pure functions only (2026-12-31, https://github.com/zio/zio/pull/11771)

`map`, `check`, `modifyDelay` and `collectWhile` carry nearly all the gain. Changing the effectful ones too
(`foldZIO`, `checkZIO`, `&&`) wasn't measurable, and needed a second helper and more tests. `Schedule.Interval` has no
`equals`: compare its `start` and `end` in tests.

## Windows, clock changes and empty intervals (2027-01-02)

- `&&` steps a calendar schedule at the end of a window. The offset of that moment is the one from before a clock
  change, so the next window can be one hour wrong. Take the offset from the zone rules, at the computed time:
  https://github.com/zio/zio/pull/12172
- `Interval(at, at)` has no length, so it counts as empty, but it means "run at this moment". `Interval.empty` should
  never be in an `Intervals`. Changing `nonEmpty` to accept the first one made `intersectWith` loop forever:
  https://github.com/zio/zio/pull/12146
- A zone can change its clock in the middle of an hour (`Pacific/Chatham`, at 02:45). The end of a window then keeps the
  old offset up to an hour after the change. Compare with the offset one hour before, not one nanosecond before, and
  test with Chatham and Lord Howe (a change of 30 minutes) next to Berlin: https://github.com/zio/zio/pull/12172
- `fixed`: a run that ends on a beat starts again at once. A run that started between two beats and takes exactly the
  interval doesn't: it waits for the next beat. So `>` and not `>=` for "running behind":
  https://github.com/zio/zio/pull/12144
