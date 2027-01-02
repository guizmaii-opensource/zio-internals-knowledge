# zio-test internals

## Why a test suite can be slow

The framework's own overhead is small: about 40 to 90 µs per test on 2.1.27, with a flat profile. A slow suite is
usually the default parallelism, `ParallelN(4)`: at most four tests run at once, so tests that mostly wait (sleeps,
I/O, timeouts) queue behind each other. `TestAspect.parallel` on the spec lifts the cap.

## Per-test and per-event work

zio-test does bookkeeping for every test and every execution event, so allocations there scale with the size of
the suite (#11729):

- small Scala maps (`Map1`–`Map4`) compare keys linearly with `equals`, so an allocating `equals`
  (`TestAnnotation.equals` built two tuples) runs once per stored key on every lookup that misses;
- events that change nothing (`TestStarted`, `SectionStart`, `SectionEnd`, `TopLevelFlush`) should not rebuild the
  summary;
- `Summary.add` copied all accumulated failure details on every event: an O(n²) report;
- every `ExecutionEvent` already holds its `labels` in order; don't reverse `labelsReversed` again in each renderer.

## Assertions

- `TestArrow`'s run loop calls all seven `TestTrace.with*` methods for every `Meta` node. A `with*` given `None`
  must return the trace itself, not deep-copy it: `withCompleteCode(None)` is not a no-op when a nested node has a
  complete code (it wipes it), so it may only short-circuit when no node has one (#11743).
- Failure messages are only read when a failure is rendered, so build them lazily: `ErrorMessage.pretty` and the
  classic `equalTo`'s `diffProduct` ran for every passing assertion. #11744 adds a private `ErrorMessage.Suspended`.
  - It is a `case class`, like the other cases, so that Scala 3 still derives `Mirror.Sum` for `ErrorMessage`, and
    MiMa stays clean on Scala 3.
  - Two suspended messages are equal only if they share the same thunk. Nothing in zio-test compares messages.
  - Behaviour change: an assertion on a value whose `toString` throws used to die even when it passed.
  - Build a suspended message when the assertion fails, not when the report renders it: a mutable value would
    otherwise show its state at render time. The first point where zio-test knows an assertion failed is
    `TestResult#failures`; building the messages there keeps the timing of `series/2.x` and costs passing
    assertions nothing (#11744).
  - Some report paths render the raw `result.result`, not the pruned trace that `failures` returns: a
    `RuntimeFailure`, and the JUnit runners. Anything built "for the report" must walk the raw trace.
  - Building must reach nested suspended parts: the classic `equalTo` puts `ErrorMessage.pretty` inside its own
    suspended message.
- Two PRs that add code at the same spot of a file conflict even when the code is unrelated. Before pushing a PR
  that shares files with a sibling PR, run `git merge-tree` against the sibling's head.

## Rendering

- Build output with one `StringBuilder` instead of `foldLeft("")(_ + _)`, `" " * n + s` and `mkString` (#11749).
- Render each assertion result once and reuse it for the streaming output and the summary.
- `IntelliJRenderer.escape` ran six `replaceAll`s, each compiling a regex: escape in one pass, and return a string
  with nothing to escape as it is.
- `Line.optimized` merged adjacent fragments with the same style, but `Bold`, `Underlined` and `Ansi` render from the
  fragment they wrap, so merging two bold `"c"` rendered one `"c"`. Wrapping styles must never be merged.
- A `lazy val` cannot implement an abstract `val` in Scala 3: making `ExecutionEvent.labels` lazy needs the trait's
  member to become a `def`, a source change (no longer a stable identifier). That needs a maintainer decision.

## The JUnit engine

`ZIOTestClassRunner` called `findByUniqueId`, which walks the whole descriptor tree, for every suite, test and event:
quadratic in the number of tests. Index the descriptors by unique id once per run, after JUnit has pruned the tree.

## Test services

- `TestRandom`: check whether a buffer of fed values is empty before taking the slow path; most tests never feed
  values (#11745).
- `TestClock.warningStart`: read the state first, and take the semaphore only while it is still `Start`.
- `Live.Test#provide` rebuilt the merged environment on every call (behind every `Console.print*` in a test):
  cache the last pair, keyed by the identity of the input.

## Leftovers

Search for debugging output before pushing: a stray `println("CR: ...")` reached `series/2.x` in zio-test's
reporting code and had to be removed in its own PR.

## `-t` in a mutation check: confirm what ran (2026-12-25)

`testOnly X -- -t "term"` keeps the tests whose label, or the label of a suite above them, contains the term. A term
taken from the suite you think the tests are in can match a test of the same name elsewhere instead: `-t "ensuring"`
ran the 6 tests of `ensuringWith` and the test `ensuring`, none of the 3 new tests (in suite `finalizer`), and the
"mutation check" passed. Use a phrase from the new tests' own names, and check that the count of tests run, and
failed, is the one expected. "0 failed" from a mutation run is a red flag, not a result.

## "exit=0" with no test (2026-12-29)

`testOnly` with a wrong class name runs nothing and succeeds. `MetricSpec` is in `zio/metrics/`, but its package is
`zio`: `testOnly zio.metrics.MetricSpec` runs 0 tests. Always look for the "N tests passed" line, and compare N with the
number of tests expected.

## A mutation that breaks `timeout` hangs the suite (2026-12-26)

zio-test uses `timeout` itself, so a mutant whose timeouts never interrupt hangs the run instead of failing a test. Run
such mutants under an outer limit (`timeout 600 sbt ...`), and count a hang as "not proven" unless you know its cause.

## Test a fiber that waits (2026-12-30)

`++` interrupts one side when the other one dies, so "the build dies with the exception" also passes when the waiting
fiber is never woken. Let both sides recover (`catchAllCause`), so that only the wait can end the test. Three broken
versions of https://github.com/zio/zio/pull/11944 passed all of its tests: test two waiting fibers, a failure while a
fiber waits, and the interruption of a waiting fiber.

## `checkAll` with `Gen.elements` checks one value (2027-01-02)

`Gen.elements(a, b, c)` gives one random value, so `checkAll` runs the test once, with one of them. Use
`Gen.fromIterable(List(a, b, c))` to run it with all. The first version of https://github.com/zio/zio/pull/12196 passed
on ZIO 2.2.0, where it had to fail, for this reason: run a new test on the old version before you trust it.

## Tests that need the garbage collector (2026-12-29)

- To test that something can be collected, hold it in a `WeakReference` and call `System.gc()` until it's cleared, with
  a real 100 ms sleep between the calls (`Live.live(ZIO.sleep(100.millis))`) and a `timeout`.
- Without the sleep, a failing test calls the collector non-stop. It slowed the tests that ran at the same time so much
  that two of them timed out too, which hid the real failure.
- Keep it out of a suite marked `nonFlaky`, and mark it `jvmOnly`.

## A race test must hit its window (2026-12-29)

A test repeated 200,000 times still missed a race in `Semaphore`, because the fiber it aimed at was first in line. With
20 fibers ahead of it, 100 repetitions were enough. Check a race test several times against the broken version, and
widen the window rather than add repetitions.

`fiber.interruptFork` only starts a fiber that interrupts, so the next line of the test can run first. Use
`fiber.interruptAsFork(FiberId.None)`: the fiber has the message when it returns. A test of an interruption during a
finalizer passed on broken code because of this (https://github.com/zio/zio/pull/11977).

khajavi ran a race test of https://github.com/zio/zio/pull/11943 four times on the old code: it passed twice. Run it at
least 8 times there, and raise the repetitions until it fails each time.

A random delay before the interruption isn't enough either. The first test of https://github.com/zio/zio/pull/12128
failed in only 2 of 10 runs on the old code. Interrupting before each step in turn, with `interruptAtStep` of
`MapZIOParUnorderedHangSpec`, finds the same steps in every run (71 to 75 there).

## Tests that block a scheduler thread must run one after the other (2027-01-01)

In the backport of https://github.com/zio/zio/pull/12157 to `series/2.2.x`, two of the seven tests for a hang passed on
the old code while the tests of `RuntimeSpecJVM` ran in parallel. With `@@ TestAspect.sequential` on the spec, all
seven failed there. The likely reason (not verified): the other tests keep the scheduler busy, and one of its threads
takes the task that should have been stuck.

## A method call on `null` can't be a test on Scala.js (2026-12-31, https://github.com/zio/zio/pull/10844)

On Scala.js in development mode, `string.length` on `null` throws an `UndefinedBehaviorError`, which is fatal: no
assertion catches it, and the whole test process stops with `RunTerminatedException` and no failed test. We had
suggested such a test in a review after running it on the JVM only. In `shared`, use a normal exception, such as
`"a".toInt`, and run a suggested test on Scala.js before posting it.

A suggested test must also fail on the old code. `assertTrue(option.isEmpty) || assertTrue(option.get == 1)` didn't,
probably because `assertTrue` handles `option.get` itself (not verified).

## Macros: flags, by-name conversions and singletons on Scala 3 (2027-01-02)

- `(symbol.flags & Flags.X) != Flags.EmptyFlags` is always `true` for a method. Use
  `quotes.reflect.FlagsMethods.is(symbol.flags)(Flags.X)`; a plain `.is` finds the `is` of zio-test.
  https://github.com/zio/zio/pull/12179
- To show the value and not its implicit conversion, only skip the conversions that the compiler inserted. By-name
  parameters and singleton types need their own tests: https://github.com/zio/zio/pull/12166
- Types that depend on a value too: a conversion to `Ops[a.type]`, and a value of an inner class (`outer.inner`). The
  macro puts another value in, and the type isn't the same any more. Compare the types before splitting the call.
- On both Scala versions, `assertTrue` with `is` doesn't work inside a `match`, in a guard or in a case body:
  https://github.com/zio/zio/pull/12149

## The JUnit runners (2027-01-02)

- JUnit 4 evaluates the suites twice: for the description, and for the run. What fails only in the run (a finalizer, a
  timeout of `aspects`) is best taken from the events of `TestExecutor`: https://github.com/zio/zio/pull/12171
- JUnit 5 drops a class or a suite without tests. Reading the suites with `foreach(...).ignore` stops at the first one
  that fails, so a failing suite in first place hides all the others: https://github.com/zio/zio/pull/12170
- A failing `TestAspect.beforeAll` has no label at the top of a spec. JUnit refuses an empty segment in a unique id, and
  the real error is lost. Test a class with a failing aspect, and one where a filter leaves the failing suite out:
  https://github.com/zio/zio/pull/12170
- JUnit 5 refuses the discovery of **all** classes when two descriptors have the same unique id, for example a test
  and a suite with the same label. Look for the id before adding a descriptor.
- "No descriptor found" doesn't mean "filtered out": an aspect around an only child changes the ids. Report what isn't
  found, and drop only what a filter is known to have removed.
- Wrapping a spec for a label: `Spec.multiple(Chunk.single(spec))` keeps the outer label in the report:
  https://github.com/zio/zio/pull/12122

## A match on `TestClock.Test` needs a second case (2027-01-02)

`testClock.flatMap { case clock: TestClock.Test => ... }` is a fatal "match may not be exhaustive" on Scala 2.13. Add
`case _`. A test written with scala-cli alone doesn't show it, so compile a proposed test in ZIO's own build.
