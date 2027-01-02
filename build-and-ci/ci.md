# CI and flaky tests

## Tell a flake from a real failure before acting

Read the failing job's log before re-running it. Known causes of red checks on zio/zio that are not the PR's fault:

| Symptom | Cause | What to do |
|---|---|---|
| `status code: 429` from `repo.maven.apache.org`, MiMa can't download the previous release | Maven Central rate limit | re-run the job |
| `MavenJunitSpec` fails on a missing surefire report | Maven, run by the spec, rate-limited by Maven Central; and Maven caches failed downloads for a day in `*.lastUpdated` files, so in-process retries fail at once | re-run; #11768 caches `~/.m2`, #11772 makes retries download again (`-U`) |
| `OneShotSpec`, `TestClockSpecJVM`, `ZIOSpecJVM` race test | timing assumptions in tests | fixed by #11723, #11724, #11725 |
| the same check fails on the base PR | the base branch | not yours: say so on the PR |
| `ConfigSpec / Secret / timing vulnerabilities / *` (any of the three) fails after "retried: 100" on Native (2026-12-22: [#11809](https://github.com/zio/zio/pull/11809), [#11823](https://github.com/zio/zio/pull/11823), [#11841](https://github.com/zio/zio/pull/11841)) | a wall-clock timing comparison, already `@@ flaky`; all 100 retries fail within a second, so the cause holds for the whole run (runner, or `Secret#equals` on Native), not noise | re-run the job; investigated 2026-12-25, see [below](#configspec-secret-timing-tests-on-native-2026-12-25) |
| `ZManagedSpec / timeout / Runs finalizers if returning None and reservation is successful` fails with `res = Some(())` (2027-01-02: https://github.com/zio/zio/actions/runs/53194962973) | The acquisition is `TestClock.adjust(1.minute)` and the timeout one minute, so both end together and either can win the race (read, not reproduced) | Re-run the job |
| `ZStreamSpec` / `mapZIOParUnordered` / "interrupts pending tasks when one of the tasks fails U" hits "Timeout of 2 m exceeded" | a real bug, [#11250](https://github.com/zio/zio/issues/11250), fixed by https://github.com/zio/zio/pull/11986 | not the PR's: run the spec again until the fix is merged |

A compile error is never a flake. A CI watcher that re-runs failed jobs must check for compile errors first.

## When a dependency update fails

Scala Steward's update PRs fail for real when a library drops support for a Scala version the build still uses:
magnolia 1.4.0 and scala-java-time 2.11.0 need Scala 3.9 while zio/zio builds with the 3.3 LTS line. Pin the
dependency in the Steward configuration and close the update PR (#11769).

Scala Steward also replaces version literals outside the dependencies. #11761 changed the `0.3` of the
`approximatelyEquals` example into `0.16`, the version of `jcstress-core`. Read the whole diff of such a PR, and add the
artifact to `updates.ignore` in `.scala-steward.conf`, or the bot does it again
(https://github.com/zio/zio/pull/11904).

## Stacked PRs inherit the base's failures

A PR stacked on another open PR fails whatever its base fails. Compare the failing job with the same job on the base
PR before investigating: #11770, on top of the Scala 3.9 PR, failed `StackTracesSpec` on Scala 3,
`test-magnolia-tests` on 2.12 and the Scala 3.9.0 compiler in `publishLocal`, exactly as its base did.

## The website

The `gh-pages` branch held the whole history of the built site, about 4 GB of a 4.2 GB clone after 1,870 deploys.
Deploying as a single commit (`single-commit: true`) keeps it to one snapshot (#11727).

## CI configuration questions already looked at

- `testJvms (21)` duplicates the `test (…, 21, JVM)` jobs. Turning on the optimizer in the `test` jobs would lose the
  runtime's internal assertions and checks (`-Xelide-below` removes them), so it is not a free win.
- Sharing a compilation cache per Scala version between jobs was considered and declined.

## Known flake: `TextCodecPipelineSpec` / `utfDecode` / "UTF-16LE with BOM"

The test prepends the UTF-16LE BOM (`FF FE`) to random bytes. When those bytes start with `00 00`, the input starts
with `FF FE 00 00`, the UTF-32LE BOM, and `utfDecode` rightly decodes it as UTF-32LE: 10 zero bytes come back as 4.
The failure depends only on the generated input, not on the change under test (seen on #11785, 2026-12-17, and on
[#11840](https://github.com/zio/zio/pull/11840), 2026-12-25).

Fixed on 2026-12-26 by [#11281](https://github.com/zio/zio/pull/11281), which drops every leading NUL from the
generated data. A branch without that commit can still fail: rerun the job, or merge `series/2.x`.

To review a fix for a rare random failure, run the spec with a generator that produces the bad input often, with the
fix and without it. A green run with the normal generator proves nothing.

## Watch the CI of draft PRs too (2026-12-23)

Five drafts (#11745, #11746, #11771, #11819 and others) stayed red for two or three days because only the ready PRs'
CI was checked. Every failure was a test that only fails on a platform or Scala version not run locally:

- **Pinned floating-point values.** `math.log` (`java.lang.Math.log`) may differ in the last bit between CPUs: values
  pinned on an ARM Mac differed by one ulp on CI's x86 Linux. `math.sqrt` is correctly rounded and safe. Compare such
  values with a tolerance; pin the rest exactly.
- **Scala Native's `Pattern.quote`** is `"\\Q" + s + "\\E"`: it doesn't escape an `\E` inside `s`, and the RE2 engine
  rejects the result. Any ZIO code that quotes a user string (`ConfigProvider`'s delimiters) fails on Native for a
  string containing `\E`, on `series/2.x` too.
- **Scala 2.12's `Range.iterator`** calls `length` (`IndexedSeqLike.iterator`), which throws for a range of more than
  `Int.MaxValue` elements. 2.13 and 3 iterate it lazily.
- **Scala.js's stack** can't take 3,000 nested `Schedule` `&&` or `andThen` (fine at 2,000), on `series/2.x` too: a
  step goes through every level. Stack-depth tests need a smaller depth on JS.

Before calling a new test's platform failure a regression, run it on the base for that platform (a probe spec copied
into a worktree at the merge-base settles it in minutes).

## `ConfigSpec` Secret timing tests on Native (2026-12-25)

Only "doesn't leak length" and "leak length inverted" fail, only on Native, and on `series/2.x` too. Over 82 Native1
jobs (2026-12-20 to 24), each test either passed at once or failed all 100 retries, except "doesn't leak length",
which also passed after 16 to 97 retries 7 times. It is not caused by Scala Native 0.5.14 (#11811): a run before it
already needed 47 retries. The rate looks higher after it (12 of 68 runs against 1 of 14), on small samples.

Cause of "doesn't leak length": `Secret#equals` is not constant time in the other secret's length. Past its end, the
loop reads the constant `'a'` instead of `that.raw(i)`, so 1,000 of 11,000 iterations skip a load. Locally on Native
(M3), the same-length comparison is a steady 2.4% slower (ratio 1.024, median of 20); the test's tolerance is 11%
(`factor` 0.9), and some CI machines evidently exceed it. The JDK's `MessageDigest.isEqual` index,
`((i - thatLength) >>> 31) * i`, always loads, with no branch on the lengths: locally the ratio drops to 0.995, and
`equals` gets 13% faster.

"leak length inverted" checks that the box test sees 10% more work (11,000 against 10,000 iterations); locally the
ratio is 1.05 to 1.09, so a noisy machine can hide it. The `equals` change does not help it; a larger length gap would.

## `streamsTestsJS` stops with "RunTerminatedException" (2026-12-27)

Look for `ENOENT … zio-streams-test-2.txt` above it: `ZStream.fromFile` on Scala.js opens the file when the stream is
built, so the error of a missing file can come before the stream listens for it, and Node.js exits. It's a bug, not a
problem of the PR under test. https://github.com/zio/zio/pull/11908 opens the file when the stream runs.

## MiMa needs a run on Scala 3 too (2026-12-27, https://github.com/zio/zio/pull/11939)

A new subclass of a sealed class that isn't a case class or a case object breaks compatibility on Scala 3 only: the
compiler stops generating the `Mirror.Sum` of the parent, and its companion loses `ordinal`. Make the subclass a case
class instead of adding a filter. Run `mimaChecks` with `++3.3.9` and `++2.13.18` before each push that adds a type.

## Compile the tests on Scala 2.12 too (2026-12-28)

`coreJVM/compile` on 2.12 doesn't cover a new test: run `coreTestsJVM/Test/compile`. The `assertTrue` macro of 2.12
rejects `assertTrue(list.forall(identity))` with a type mismatch. Compute the boolean outside the assertion.

## Excluding files from `actions/cache` (2026-12-29, https://github.com/zio/zio/pull/11772)

`!~/.m2/repository/**/*.lastUpdated` in `path` has no effect when `~/.m2/repository` is listed too: the action matches
only the directory, then `tar` archives all of it. Delete the files in a step after the tests: the cache is saved after
all the steps. khajavi found it by running the code of the action.

## `ci` fails although no job failed (2026-12-30)

A push can start the CI workflow twice. GitHub cancels the first run, and its `ci` job then fails. Look at the other
run of the same commit: `gh run list --commit <full sha> --workflow CI`.

## `license/cla` is missing on an old commit (2026-12-30)

The merge stays blocked although everything else is green. Open
`https://cla-assistant.io/check/zio/zio?pullRequest=<number>` to have the check run again; it takes about 15 seconds.

## Hold back the CI of drafts while a release waits (2026-12-31)

All the zio repositories share the same few machines. On the day of a release, six CI runs of drafts kept two approved
PRs waiting for hours. While one waits: push to drafts, cancel their runs with `gh run cancel <run>`, write the run
ids down, and restart them after the merge with `gh run rerun <run> --failed`. Ask before cancelling the run of someone
else.

## A skipped job also skips the jobs that depend on it (2026-12-31, https://github.com/zio/zio/pull/12085)

An `if` without a status function gets an implicit `success()`, which is false when any earlier job in the chain was
skipped, not only a direct one. The `publish` job of 2.2.0 didn't run because of that. Write
`if: ${{ !cancelled() && needs.ci.result == 'success' && … }}` for such a job, and check it before a release.

## Updating ZIO in another repository (2026-12-31)

- Format the changed `.sbt` files: "2.2.0" is shorter than "2.1.28", so scalafmt aligns the lines differently.
- Compare a failure with the default branch first. The UUIDv7 test of zio-uuid failed with ZIO 2.2.0, but also before
  it: a real bug of zio-uuid that is more frequent when generating an ID is faster.
- Set `user.email` in each new clone. A clone outside the workspace gets the global address of the machine.
- Run the formatter before each push, also for a change in a comment. A wrongly wrapped scaladoc failed the CI of
  https://github.com/zio/zio-http/pull/4629 (2027-01-01).
- A service started from a `latest` image can break a PR that didn't touch it: the AWS emulator of zio-aws did. Compare
  the versions in the logs of the last green run and of the failed one.
- If a forked test JVM dies before it connects, sbt waits forever without any message. Run the tests with
  `set <project> / Test / fork := false`.

## A queued run that GitHub doesn't list (2027-01-01)

Filtering the runs by commit can miss a queued run for a long time. Closing and reopening a PR to get a run then cancels
the hidden one. First list all the queued runs: `gh api "repos/zio/zio/actions/runs?status=queued"`. The CI of a branch
also runs one at a time: a new run stays `pending` until the old one ends, so cancel the outdated one.

## Some repositories release on each merge (2027-01-01, https://github.com/zio/zio-aws)

In zio-aws, each push to `master` makes a tag and a release. Two merges seconds apart computed the same tag twice. Wait
for the "Tag build" job of the first merge before the second one.
