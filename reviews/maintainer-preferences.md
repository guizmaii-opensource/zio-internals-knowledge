# Maintainer preferences

What each reviewer of our zio/zio pull requests (2023 to 2026) consistently asks for or objects to, with one or two
source PRs per point. Use it to anticipate review comments before opening a PR. It records review preferences only.

The rules we agreed with are in [past reviews](past-reviews.md) and the [review log](review-log.md). This page also
lists positions that were disputed, and the questions still open.

## kyri-petrou

The most frequent reviewer of our PRs. He reviews `ZStream` and `ZChannel` changes line by line (#9383), and changes
to the `map*Par` operators take him the longest, because bugs have come from there before (#10080).

Asks for:

- **Evidence that an optimisation matters.** How often a fast path fires (#9393), whether the optimised method is
  used at all (#9480), and which real program needs it (#10092). He accepts a little allocation for simpler code in
  methods that are not hot (#11731). We disagree when the method is public: users may call it on their hot path.
- **A test that pins an optimisation** or a property the change relies on (#9388, #10067), and tests for specialised
  overrides (#10257).
- **Binary compatibility, `private[zio]` included.** Deprecate instead of removing (#9792); when an internal case class
  changes shape, keep an auxiliary constructor with the old fields and a deprecated accessor (#9791); keep members that
  macros may call (#9416), don't change `private[zio]` signatures that other zio-* libraries use (#10042).
- **The narrowest visibility:** `private[stream]` rather than `private[zio]` (#9791, #9792), private classes (#9763).
- **JIT-friendly code:** type patterns for objects (#10079), no reliance on `@inline`, which Scala 3 ignores (#9393,
  #10058), `private[this]` in Scala 2 (#9762). He also recommends ending a hot match with `case _ =>` rather than
  naming the last case (`case Some(e) => ...; case _ => ...`, not `case None`): without a wildcard the compiler still
  emits a `MatchError` branch, a bigger method for C2 (#10082, closed without an answer). That pulls against
  [match every case explicitly](../conventions/code-style.md), which is about exhaustiveness in code that is not hot.
- **Fewer run-loop steps:** `foldZIO`, `whenDiscard`, `*>`, no `=` in `for` comprehensions (#9359, #9383, #9571).
- **Named classes** instead of anonymous ones, for readable stack traces and profiles (#8779, #9763).
- **Minimal diffs** that keep `git blame` useful: no cosmetic renames, optimise in place (#10082, #10083).
- **`putIfAbsent`'s return value** rather than a second `get` (#10709, closed).
- **One PR per problem** when several compete (#10378).
- **No `null` inside effects or `Ref`s** (#9383), and markers used in a single place only (#11731).
- **Keeping JDK 11** until something requires dropping it (#10485).

He sometimes reviews drafts early (#8779) and often suggests the follow-up himself, outside the PR's scope (#9359,
#9571).

### Recent, not yet answered (2026-12-15)

Comments on #11726, #11728, #11729 and #11731. Each moves to [past reviews](past-reviews.md) or the topic pages once
answered and agreed.

- **#11726 `fromReader`:** `Reader#ready()` tells whether the next read may block; when it returns `true`, a plain
  `ZIO.succeed` could do the read instead of the blocking pool. And a `try`/`catch` instead of `foldZIO` "if you want
  to squeeze as much perf out of it".
- **#11728 `scanReduce`:** "Won't `null` work? I think it should work, right?" (it does not, because a stream can
  contain `null`; see [sentinels](../zio-core/sentinels.md)).
- **#11729 zio-test:** drop the pattern match in `ResultSerializer.render` and use
  `import executionEvent.{test, annotations, duration, fullyQualifiedName}`; `isBlank` instead of `trim.isEmpty`; and
  in `TestAnnotationMap.get`: "how would `NoValue` end up here? Also, why do we need this code change".
- **#11731:**
  - `Cause#find`: against reusing `NoValue` across operators ("These kinds of markers are meant to be used in a
    single place only"); hoist `val lift0 = f.lift` out of the loop instead, since `find` is not hot.
  - `OneElementConcurrentQueue`: "Can't you use `addMetrics` instead?" of a `hasMetrics` check on `deqAdder ne null`.
  - `Chunk#asString` and `IsText`: use the array chunk's offset (`case Chunk.ByteArray(array, i, length)`) instead of
    matching only offset 0, with a test.
  - `ZIO.foreachPar`: "I wonder if `.map` will be faster in this case" than `flatMap { b => ...; Exit.unit }`.

### Positions to reconcile

Each was answered in the replies of 2026-12-17 (see the [review log](review-log.md)).

- **`null` as a marker.** On #9383 he was "really reluctant on passing `null` to anything that can end up in a ZIO
  effect". On #11728 he asks whether `null` would work for `scanReduce`. Answered: no, streams may contain `null`.
- **Reading a flag.** On #9762 he suggested testing `enqueuedCounter ne null` to avoid keeping `addMetrics` as a
  field. On #11731 he asks to use `addMetrics` rather than a `deqAdder ne null` check. We kept `ne null`, citing
  #9762 and the 8 bytes the field would cost.
- **Markers.** On #11731 a marker must serve a single place. hearnadam, on #10068, preferred a unique marker to
  spreading `Exit.null`. We keep one shared `NoValue` and explain why in the reply; see
  [sentinels](../zio-core/sentinels.md#decision-one-shared-novalue-not-one-marker-per-use).

## khajavi

The main reviewer since December 2026. He runs the code: old against new on thousands of random inputs, deliberately
broken copies to see what the tests miss, call counts, and allocation of each part on its own. What his reviews of
28 December found in our PRs (#11729, #11730, #11731) is the checklist
[Before asking khajavi for a review](../conventions/pull-requests.md#before-asking-khajavi-for-a-review-2026-12-28).

## hearnadam

Reviews many of our PRs, and keeps the PR queue short.

Asks for:

- **Benchmarks.** "Any benchmark numbers?" (#9758); "Can you reopen with some benchmarks?" (#9589); "Feel free to
  reopen when you add benchmarks" (#9482). He reads JMH JSON results with jmh.morethan.io (#9407).
- **A short queue.** He closes idle PRs "to clean up the queue", inviting a reopen with the requested changes (#9791,
  #9792, #10060).
- **A small public API** (#10092), and `private` before `private[stream]` (#10287).
- **Source compatibility:** no parameter renames (#10230).
- **Unchanged semantics:** the interrupting fiber id (#10092), stack trace enrichment of failures (#10061),
  suspension of side effects with `ZIO.succeed` rather than relying on a by-name parameter (#10094). He also asked
  whether `ZIO#flipWith` should suspend its user function (#9585, not settled).
- **Code that does not favour Scala 3** at Scala 2 users' cost, and no `lazy val`s for cheap fields (#10079).
- **Tests for the behaviour that changed** (#9768) and plain fixtures (`Chunk.range`, #9775; #10062).
- **PR titles that match the change** (#10304), and an explanation of why a change is needed (#9763).
- **Explicit JDK changes:** raise the compiler target and say so in the release notes (#10485). Open question on
  #11231: target JDK 15 until Scala 2.12 is dropped?

Preferences that were disputed and not adopted:

- `ZIO.unit.flatMap(...)` rather than `ZIO.FlatMap(...)` in `suspendSucceed`, for readability (#9388). The merged code
  builds the `FlatMap` directly.
- Leaving off `override` on implemented abstract members, so that a later default implementation causes a compiler
  error (#9763). 987Nabil preferred `override`; the PR kept it.
- `(reference ne null)` rather than `(null ne reference)`: "I strongly dislike the `null` first ordering" (#9407,
  closed).
- No `val` for values used once, such as a finalizer (#9556); the author kept it to match existing code.
- No comments that restate the code (#9900, adopted).
- The immutable `Map` builder "is generally very inefficient" (#10709); kyri-petrou expected the opposite. Not
  settled.

## plokhotnyuk

Low-level JVM performance. He suggests checking such claims by decompiling the class files, or by disassembling the
JIT-compiled code (#10108).

- `java.lang.StringBuilder` instead of building many strings, final formatting included (#9900).
- `Set.newBuilder` over a mutable set converted at the end; `sizeHint` only works on mutable builders (#10108, closed;
  `series/2.x` still builds a `mutable.Set`).
- Concurrency costs: `ConcurrentHashMap#computeIfAbsent` computes under a lock, a source of latency spikes; compare
  the result of `putIfAbsent` with the value offered instead of calling `get` again (#10108, closed; not applied on
  `series/2.x` yet).
- Less code over tiny gains: a `var` updated in one branch rather than a cast duplicated in two (#10108).
- No fields for primitive constants (#10066).

## jdegoes

Reviewed our earlier runtime PRs (2024).

- Pattern matching is costly when written carelessly: nested matches instead of matching on a tuple (#8746, #8748).
- No `Option` allocation where a `getOrNull` will do (#8748).
- Don't build a `Set` to answer a question; recurse, with a `StackOverflowError` fallback (#8746).
- `lazy val`s have a permanent per-instance cost (#8746).
- "Definitely need a test to codify behavior" before changing obscure code (#8765).
- Closes stalled PRs with an invitation to reopen once the build passes (#8771, #8779).

## ghostdogpr

- Backward compatibility of public case classes: keep them public until a ZIO 3 (#8746).
- Correctness over speed for methods that are not hot (#8746).
- Compile for the oldest supported JDK (#8760; he opened the fix, #8780).
- No duplicated CI jobs: "Isn't 17 already tested above?" (#8760).
- Keep the documentation's list of community projects current (#9564).

## adamgfraser

- Consistency within an API family: no one-off change to a single constructor (#8313).
- Binary and source compatibility: a by-name parameter changes the signature (#8313).
- Effects are effects: loading test data from disk belongs in `Gen.fromZIO` or `Gen.suspend`, not in a lazy
  constructor (#8313).

## regiskuckaertz

- Allocation in channel internals: hoist functions into `val`s (#9401); queue `Exit`s or a small result type rather
  than `ZIO` values (#9383).
- Suggested chunk-aware pulls for `mergeAllWith` and `mapOutZIOPar`, deferred to another PR (#9383).

## HollandDM

- `PartialFunction#applyOrElse` rather than `isDefinedAt` plus `apply`, and a benchmark to settle such questions
  (#10068).
- Asked why `ConcurrentWeakHashSet` is not used for fiber children; kyri-petrou's answer: it is better for concurrent
  access, and a fiber's children are used by a single thread (#9407).

## eyalfa

- Remove intermediate lambdas and thunks in stream constructors: evaluate the chunk size and create the builder in a
  single step under the top-level suspension (#10083).

## Others

- He-Pin: "Any JMH numbers to share" (#9401).
- 987Nabil: prefers explicit `override` (#9763).

## guizmaii

- **Being able to build something isn't a reason to build it** (2026-12-29). ZIO doesn't need an unfair `Semaphore`,
  whatever its benchmarks say (https://github.com/zio/zio/issues/9093). Name the need first.
