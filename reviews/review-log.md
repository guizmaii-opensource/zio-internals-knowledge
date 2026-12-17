# Review log

One entry per review comment we agreed with: where it came from, what was wrong, and the lesson. The lessons are
also folded into the topic pages; this log keeps the trail. Newest first.

## December 2026: internal review of the performance PRs (#11722–#11775)

A correctness-first review of the batch of performance PRs, before asking maintainers to look at them.

- **#11722, `TReentrantLock`:** with writer priority, the scoped `writeLock` and `lock` used `acquireRelease`, whose
  acquisition is uninterruptible: a waiting writer could not be interrupted and kept new readers out forever.
  Lesson: [`acquireRelease` and waiting](../zio-core/stm-and-locks.md).
- **#11771, `Schedule`:** returning `Exit.succeed` from combinators made user functions run while a step was built,
  for user schedules whose `step` returns an `Exit`. Lesson:
  [`Exit` and eager evaluation](../zio-core/exit-and-eager-evaluation.md).
- **#11770, MiMa:** the filter `zio.Chunk#*Array` hid breaks of a public method. Lesson:
  [MiMa filters](../build-and-ci/build-and-mima.md).
- **#11733, #11773, #11775, #11748:** `var`s boxed by local `def`s and by-name arguments, several introduced by
  readability changes. Lesson: [boxing](../zio-core/allocation-and-boxing.md).
- **#11748, #11734:** code that matched on array chunks inherited `Chunk`'s offset bugs. Lesson:
  [`Chunk`](../zio-core/chunk.md).
- **#11730:** `bufferSliding`'s benchmark dropped a varying number of elements, so its +14–24% meant nothing. Lesson:
  [benchmarks](../conventions/benchmarks.md).
- **#11734:** a +5% labelled as a gain was within noise. Lesson: [benchmarks](../conventions/benchmarks.md).

## December 2026: corrections asked for while reviewing our own PRs

See [code style](../conventions/code-style.md) and [pull requests](../conventions/pull-requests.md):

- name non-obvious checks (`isFirstElement`), no double negation (`!foundMatch`), better names than
  `hasLast`/`hasPrev` (#11733);
- type sentinel state with the element type, not `Any`; type aliases for long channel types (#11733, #11773–#11775);
- don't wrap an array allocation in `ZIO.succeed` (#11726);
- `ZIO.attempt { ... throw StreamEnd }.mapError` per element is slow: `try`/`catch` in a plain loop (#11726);
- one concern per PR: `Cause` and `Schedule` were split (#11740, #11771);
- stack on the PR you were asked to stack on (#11770).

## Pending: Kyri's review of #11726, #11728, #11729, #11731 (2026-12-15)

Not answered yet. Each lesson moves into the topic pages once we agree on it.

- #11726 `fromReader`: use `Reader#ready()` to skip the blocking pool when a read won't block; `try`/`catch`
  instead of `foldZIO`.
- #11728 `scanReduce`: "Won't `null` work?"
- #11729: `import executionEvent.{test, annotations, duration, fullyQualifiedName}` instead of a pattern match with
  wildcards; `isBlank` instead of `trim.isEmpty`; why `TestAnnotationMap.get` needs a sentinel at all
  (we keep it: public method, users' paths).
- #11731: sentinels should be used in a single place only (we disagree: one shared `NoValue`, see
  [sentinels](../zio-core/sentinels.md#decision-one-shared-novalue-not-one-marker-per-use)), and `Cause#find` should
  hoist `f.lift` instead (we disagree: public methods are on users' hot paths); use
  `addMetrics` instead of `deqAdder ne null`; use the array chunk's offset in `asString` and `IsText` instead of
  matching offset 0, with a test; `.map` may be faster than `flatMap { ...; Exit.unit }` in `foreachPar`.
