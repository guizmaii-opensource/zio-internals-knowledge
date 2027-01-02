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
- ask, for every effect kept or introduced, whether it needs to be an effect; bring the fix to every site of the same
  shape without waiting to be asked; braces for multi-line `unwrap` (#11732, 2026-12-22).
- never return an `Exit` from a public method: it makes a lazy result eager (#11832, 2026-12-22).

## Kyri's review of #11726, #11728, #11729, #11731 (2026-12-15, answered 2026-12-17)

Every comment got a reply in its own thread, posted after the matching commit was pushed.

| Comment | Outcome |
|---|---|
| [#11726 `Reader#ready()`](https://github.com/zio/zio/pull/11726#discussion_r4929167162) | Done in 9e33555fc; asked about file readers ([reply](https://github.com/zio/zio/pull/11726#discussion_r4956321723)) |
| [#11726 `try`/`catch`](https://github.com/zio/zio/pull/11726#discussion_r4929181205) | Done in a1266c197 ([reply](https://github.com/zio/zio/pull/11726#discussion_r4956321973)) |
| [#11728 "Won't `null` work?"](https://github.com/zio/zio/pull/11728#discussion_r4929354570) | No: streams may contain `null` ([reply](https://github.com/zio/zio/pull/11728#discussion_r4956134479)) |
| [#11729 `import executionEvent.Ellipsis`](https://github.com/zio/zio/pull/11729#discussion_r4929444853) | Done in 02d840645 ([reply](https://github.com/zio/zio/pull/11729#discussion_r4956172970)) |
| [#11729 `isBlank`](https://github.com/zio/zio/pull/11729#discussion_r4929472942) | Done in 02d840645 ([reply](https://github.com/zio/zio/pull/11729#discussion_r4956173233)) |
| [#11729 why a sentinel in `TestAnnotationMap.get`](https://github.com/zio/zio/pull/11729#discussion_r4929607820) | Kept: public, per test ([reply](https://github.com/zio/zio/pull/11729#discussion_r4956134779)) |
| [#11731 one marker per use; hoist `f.lift`](https://github.com/zio/zio/pull/11731#discussion_r4929943239) | Kept the shared `NoValue` ([reply](https://github.com/zio/zio/pull/11731#discussion_r4956135083)) |
| [#11731 use `addMetrics`](https://github.com/zio/zio/pull/11731#discussion_r4930024403) | Kept `ne null`: a field costs 8 bytes ([reply](https://github.com/zio/zio/pull/11731#discussion_r4956135384)) |
| [#11731 chunk offset](https://github.com/zio/zio/pull/11731#discussion_r4930062654) (and 3 more) | Done in bf333719c, fixes a bug ([reply](https://github.com/zio/zio/pull/11731#discussion_r4956317079)) |
| [#11731 `.map` in `foreachPar`](https://github.com/zio/zio/pull/11731#discussion_r4930099726) | Done in 00fad90ce, within noise ([reply](https://github.com/zio/zio/pull/11731#discussion_r4956318403)) |

Lessons, now in the topic pages:

- a sentinel can be shared; what matters is that it never escapes ([sentinels](../zio-core/sentinels.md));
- "not hot in ZIO" is not "not hot" for a public method ([past reviews](past-reviews.md#optimise-what-is-used));
- before agreeing to a suggestion, work out what it costs: `addMetrics` read in a method becomes a field
  ([allocation](../zio-core/allocation-and-boxing.md#a-constructor-parameter-read-in-a-method-is-a-field));
- before agreeing, look for the reviewer's earlier position on the same question (#9762);
- answering a review: [pull requests](../conventions/pull-requests.md#answering-a-review).

## khajavi's reviews of #11795, #11796, #11804, #11814, #11817 (2026-12-23, merged 2026-12-25)

All five approved, each with randomised old-versus-new checks and mutations. His suggestions were all optional, and
`series/2.x` dismisses an approval on any push, so the five were merged as approved and the suggestions went into
follow-ups.

| Comment | Outcome |
|---|---|
| [#11817 throwing `update` test](https://github.com/zio/zio/pull/11817#discussion_r5028720336) | Done in #11862 |
| [#11817 `Proxy` test](https://github.com/zio/zio/pull/11817#discussion_r5028720350) | Done in #11862; his snippet did not compile (`delegate` ambiguous inside the `Proxy`) |
| [#11814 benchmark params](https://github.com/zio/zio/pull/11814#discussion_r5031587479) | To do, with the `Chunk.single` follow-up |
| [#11814 `Chunk.single` first](https://github.com/zio/zio/pull/11814#discussion_r5031587492) | To measure: he got 720 B → 352 B; my second commit had reverted it as saving nothing |
| #11804 description nit (review body) | Description corrected |
| [#11804 comment on the promise](https://github.com/zio/zio/pull/11804#discussion_r5032770593) | Done in #11862 |
| [#11795 journal-check trade-off](https://github.com/zio/zio/pull/11795#discussion_r5035910341) | Added to the description |
| [#11795 `toList` journal test](https://github.com/zio/zio/pull/11795#discussion_r5035910357) | Done in #11862, plus the same for `toChunk` |

Lessons:

- a push dismisses approvals on `series/2.x` (`dismiss_stale_reviews`): take optional suggestions in a follow-up and
  edit only the description before merging ([pull requests](../conventions/pull-requests.md));
- `ZIO.unit` is `succeed(())`, allocated once: it costs the same run-loop iteration as `Exit.unit`. Count iterations
  before claiming a gain from `Exit.unit` ([Exit](../zio-core/exit-and-eager-evaluation.md));
- a single-effect STM read gives up the journal check that `ZSTM.run` makes every 2,048 steps
  ([STM](../zio-core/stm-and-locks.md));
- a test snippet from a review still has to compile: run it before pushing.

## Reviews of other people's PRs (2026-12-28)

| PR | Outcome |
|---|---|
| https://github.com/zio/zio/pull/11306 (`mapZIOPar` parallelism) | Approved and merged; reads up to `n + bufferSize` ahead: release note |
| https://github.com/zio/zio/pull/11616 (`ZPool` interruptions) | Approved and merged; tests for the second bug it fixed in https://github.com/zio/zio/pull/11951 |
| https://github.com/zio/zio/pull/11937 (`Intervals#union`) | Skipped window fixed too, then merged into `series/2.x`. The extra test went to https://github.com/zio/zio/pull/12048, because a push would have dismissed the approval |
| https://github.com/zio/zio/pull/11189 (layer macros) | Conflicts solved for the author, then merged on 2026-12-30. Behaviour of `.fresh` changes: release note |
| https://github.com/zio/zio/pull/11277 (defect without context) | Approved and merged on 2026-12-30 |
| https://github.com/zio/zio/pull/12043 (stack trace of `mapBoth`) | Continues https://github.com/zio/zio/pull/11108; approved and merged on 2026-12-30 |

Lesson: a fix that changes when existing code runs needs a release note, but still goes to `series/2.x` when it breaks
no signature ([pull requests](../conventions/pull-requests.md)).

## Separate reviews before the maintainers' (2026-12-28)

| PR | What the reviewer found |
|---|---|
| https://github.com/zio/zio/pull/11943 (`Hub`) | A subscription shut down during the interruption of another `take` stayed registered |
| https://github.com/zio/zio/pull/11946 (`Queue`) | A waiter put back after `shutdown` was never interrupted |
| https://github.com/zio/zio/pull/11932 (STM) | A run that lost the commit still gave its own result to `commit` |
| https://github.com/zio/zio/pull/11785 (array chunks) | The new upper bound of `collectWhile` had no test; false examples in the description |
| https://github.com/zio/zio/pull/11872 (`Semaphore`) | A fiber that stopped waiting stayed in memory until its scope closed; two test gaps |

Lesson: a list of "results that change" has to be run on the old code, item by item: `toList` was already right.

### 2026-12-29

| PR | What the reviewer found |
|---|---|
| https://github.com/zio/zio/pull/11955 (`Cached`) | A dying finalizer stopped the automatic refreshes; `get` died for values that were still usable |
| https://github.com/zio/zio/pull/11956 (`Cause#squash`) | Tests hard to read; a method that also changes was missing from the description |
| https://github.com/zio/zio/pull/11957 (`ZStream#onError`) | The cleanup ran after a success |
| https://github.com/zio/zio/pull/11968 (`ZIO.memoize`) | No test for the caller's interruptibility, nor for a function that interrupts itself |
| https://github.com/zio/zio/pull/11977 (nested `flatMap`s) | A resource handed over late stayed open; an effect inside a child still hung; 8 broken versions passed the tests |
| https://github.com/zio/zio/pull/11733 (stream operators) | A fatal error became a defect; slower interruption not described; a loop with a test one element too short |
| https://github.com/zio/zio/pull/11840 (fiber observers) | Nothing in the code; a sentence of the description about exceptions was misleading. khajavi: a test passed when the observer was called twice |
| https://github.com/zio/zio/pull/11939 (`++` of values) | Five behaviour changes missing from the description; two parts and the order without a test |
| https://github.com/zio/zio/pull/11944 (values in the `MemoMap`) | Two regressions: a blocked thread, and a failed `build` that kept its resources |
| https://github.com/zio/zio/pull/11903 (metrics snapshot) | The hash of histograms half tested |
| https://github.com/zio/zio/pull/11808 (stream environment) | Loses the defect of a finalizer without https://github.com/zio/zio/pull/11842 |
| https://github.com/zio/zio/pull/11944, second review | Waiting fibers barely tested; `>+>` missing from the description |
| https://github.com/zio/zio/pull/11955, khajavi | `get` can return a value released later; the exit given to finalizers untested |
| https://github.com/zio/zio/pull/11717, khajavi | A `Chunk` built inside the measured method; entries held weakly, so the GC empties the map |
| https://github.com/zio/zio/pull/11842, khajavi | Asked how much memory each pending close holds, which wasn't measured |
| https://github.com/zio/zio/pull/11986, second review | Last offer still hangs when the scope closes; no test interrupts at each step |
| https://github.com/zio/zio/pull/11869, khajavi | Hand-over of the thread hangs after `runOrFork`; the order flag, then interrupt had no comment |
| https://github.com/zio/zio/pull/11718, khajavi | The rewritten STM benchmarks allocate more: `ZSTM.foreachDiscard` uses `*>`, which is `zip` plus `map` |
| https://github.com/zio/zio/pull/11785, khajavi | `takeWhile` past the end of a chunk isn't caught by its result, only by recording the elements that the predicate sees |
| https://github.com/zio/zio/pull/11977, khajavi | The gap listed for `++` also happens inside one chunk; a test passed without the line it was written for |
| https://github.com/zio/zio/pull/11864, khajavi | All new tests let the stream finish: none for an early stop or an interruption |
| https://github.com/zio/zio/pull/12044, four separate reviews | Each version closed a resource that was still in use, hung, or was slow when deeply nested: see [streams](../zio-streams/channels-and-streams.md) |
| https://github.com/zio/zio/pull/12052, separate review | No problem in the fix; three other ways to the same hang, now listed in the description |
| https://github.com/zio/zio/pull/11989, separate review | The benchmark didn't measure the case it was named after, and hid a big slowdown |
| https://github.com/zio/zio/pull/11726, khajavi | Interruption waited for 32 chunks of 4,096 elements; a test fixed a known bug in place |
| https://github.com/zio/zio/pull/11734, khajavi | No test for `foldLeftZIO` when exits and effects alternate |
| https://github.com/zio/zio/pull/12050, our review | A waiter resumed before it suspended could go on without a permit; no test in an uninterruptible region |
| https://github.com/zio/zio/pull/11907, separate review | A zero timeout that forks, or ends the forked fibers early, passed all the tests |
| https://github.com/zio/zio/pull/11909, separate review | CI no longer compiled the JS and Native tests on Scala 3; a change of `DeriveGen` missing from the description |
| https://github.com/zio/zio/pull/11910, separate review | The rule wasn't documented on the `timeout` operators that inherit it |
| https://github.com/zio/zio/pull/11912, separate review | A nested race, and who interrupts the losers, had no test; one sentence of the description was wrong |
| https://github.com/zio/zio/pull/11927, separate review | The default discriminator of a `switch` counted as data |
| https://github.com/zio/zio/pull/11928, separate review | Joining a fiber brought two values for one key back |

khajavi's review of https://github.com/zio/zio/pull/11872: one race without a test, one behaviour missing from the
scaladoc, and three pages of the docs that still described the old implementation. Lesson: after a rewrite, search the
docs for sentences about how the class is built.

khajavi's reviews of 2026-12-31, all on drafts:

- https://github.com/zio/zio/pull/11843: the scope closed too early. See "A scope around a channel" in the streams page.
- https://github.com/zio/zio/pull/11848: a channel that shares an object between its elements needs a test that runs it
  inside itself: `channel.concatMap(_ => channel)`.
- https://github.com/zio/zio/pull/11847: with a shortcut for "every element passes", test "every element but the last".
- https://github.com/zio/zio/pull/11837: a comment named the wrong fiber. The id given to `Queue.unsafe.make` isn't the
  interruptor of a pending `offer`: `Queue.shutdown` uses the id of the fiber that calls it.
- https://github.com/zio/zio/pull/12050: an effect that is `null` and has to wait must give its permit back.

Our reviews of contributors' PRs on 2027-01-02, what each one had missed:

| PR | Missed |
|---|---|
| https://github.com/zio/zio/pull/12110 | `takeN` and `takeBetween` can lose items even when they don't wait |
| https://github.com/zio/zio/pull/12117 | The fix also corrects a rate that was too high: not described, not tested |
| https://github.com/zio/zio/pull/12119 | A defect next to the repeated interruption was dropped |
| https://github.com/zio/zio/pull/12126 | An element whose fiber is really interrupted |
| https://github.com/zio/zio/pull/12129 | A new hang in an uninterruptible region; later: the new test is flaky, seen only when all tests ran |
| https://github.com/zio/zio/pull/12141 | The reference page still described the old behaviour |
| https://github.com/zio/zio/pull/12142 | The close didn't wait for the items in use after a defect |
| https://github.com/zio/zio/pull/12159 | No test caught a simpler version that was wrong |
| https://github.com/zio/zio/pull/12169 | GZIP streams, whose `available` is always 1 (only found in a second look): 5 times slower. Approved before the benchmark, so the approval had to be taken back |
| https://github.com/zio/zio/pull/12181 | A third place with the same check, and two callers that relied on the old behaviour |
| https://github.com/zio/zio/pull/12116 | `foldWhileZIO` can return an `Exit`, so code runs too early; `Chunk.unfoldZIO` has the same stack overflow |
| https://github.com/zio/zio/pull/12120 | Compiled code fails: static methods of a public trait are gone |
| https://github.com/zio/zio/pull/12121 | `final` on a method that was abstract breaks every subclass |
| https://github.com/zio/zio/pull/12122 | The report loses the outer label |
| https://github.com/zio/zio/pull/12123 | Texts of 2,000 to 10,000 lines lose their diff |
| https://github.com/zio/zio/pull/12127 | A `lazy val` read from another thread can hang on Scala 2 |
| https://github.com/zio/zio/pull/12132 | `head` fails on a view that becomes empty after `sizeCompare` |
| https://github.com/zio/zio/pull/12137 | `nonFlaky` doesn't count the repeat that fails |
| https://github.com/zio/zio/pull/12139 | The test passes with a broken version |
| https://github.com/zio/zio/pull/12144 | A late run that ends exactly on a beat |
| https://github.com/zio/zio/pull/12146 | A new endless loop in `intersectWith` |
| https://github.com/zio/zio/pull/12148 | The warning isn't cancelled when `adjust` is interrupted, and a test was possible |
| https://github.com/zio/zio/pull/12164 | A new version of the plugin makes the script unnecessary |
| https://github.com/zio/zio/pull/12166 | By-name and singleton conversions get worse on Scala 3 |
| https://github.com/zio/zio/pull/12170 | A failing suite in first place hides the others |
| https://github.com/zio/zio/pull/12172 | `&&` is one hour wrong at a clock change |
| https://github.com/zio/zio/pull/12179 | A flag check that is always true |

### Second look at 32 updated PRs of omarkhan2217 (2027-01-02, evening)

Every point of the first reviews was done. What the second look still found ("ours": in code that we had proposed):

| PR | What the second look found |
|---|---|
| https://github.com/zio/zio/pull/12120, https://github.com/zio/zio/pull/12122, https://github.com/zio/zio/pull/12139, https://github.com/zio/zio/pull/12146, https://github.com/zio/zio/pull/12164 | One page or Scaladoc still describes the old behaviour |
| https://github.com/zio/zio/pull/12132 | A collection with only one iterator loses an element without an error (ours) |
| https://github.com/zio/zio/pull/12133 | `chunk.last` for each element is very slow on Scala 2.12; found by CI, after our approval (ours) |
| https://github.com/zio/zio/pull/12142 | The wait for the items in use can't be interrupted any more (ours) |
| https://github.com/zio/zio/pull/12144 | A late run that takes exactly the interval leaves the beat (ours) |
| https://github.com/zio/zio/pull/12148 | An interruption between scheduling the warning and storing its `cancel` |
| https://github.com/zio/zio/pull/12166 | Conversions whose type depends on the value no longer compile (ours) |
| https://github.com/zio/zio/pull/12169 | The next steps of the stream run on the blocking pool, and the description didn't say it |
| https://github.com/zio/zio/pull/12170 | A failing `beforeAll`, and a filter that leaves the failing suite out (ours) |
| https://github.com/zio/zio/pull/12172 | A clock change in the middle of an hour (ours) |
| https://github.com/zio/zio/pull/12180 | An interruption between joining the queue and waiting |

A third look at the seven PRs with new code still found two regressions, both hidden by green tests:

| PR | What the third look found |
|---|---|
| https://github.com/zio/zio/pull/12142 | The finalizers after the first one can't be interrupted, and a defect is lost (ours) |
| https://github.com/zio/zio/pull/12170 | A failing suite is reported as successful (ours), and two equal labels stop the whole run |

The question that found them: what worked before this PR, or before the last change, and no longer does?
