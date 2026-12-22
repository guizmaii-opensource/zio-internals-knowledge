# CI and flaky tests

## Tell a flake from a real failure before acting

Read the failing job's log before re-running it. Known causes of red checks on zio/zio that are not the PR's fault:

| Symptom | Cause | What to do |
|---|---|---|
| `status code: 429` from `repo.maven.apache.org`, MiMa can't download the previous release | Maven Central rate limit | re-run the job |
| `MavenJunitSpec` fails on a missing surefire report | Maven, run by the spec, rate-limited by Maven Central; and Maven caches failed downloads for a day in `*.lastUpdated` files, so in-process retries fail at once | re-run; #11768 caches `~/.m2`, #11772 makes retries download again (`-U`) |
| `OneShotSpec`, `TestClockSpecJVM`, `ZIOSpecJVM` race test | timing assumptions in tests | fixed by #11723, #11724, #11725 |
| the same check fails on the base PR | the base branch | not yours: say so on the PR |
| `ConfigSpec / Secret / timing vulnerabilities / *` (any of the three) fails after "retried: 100" on Native (2026-12-22: [#11809](https://github.com/zio/zio/pull/11809), [#11823](https://github.com/zio/zio/pull/11823), [#11841](https://github.com/zio/zio/pull/11841)) | a wall-clock timing comparison, already `@@ flaky`; all 100 retries fail within a second, so the cause holds for the whole run (runner, or `Secret#equals` on Native), not noise | re-run the job; open question whether to skip it on Native or investigate |

A compile error is never a flake. A CI watcher that re-runs failed jobs must check for compile errors first.

## When a dependency update fails

Scala Steward's update PRs fail for real when a library drops support for a Scala version the build still uses:
magnolia 1.4.0 and scala-java-time 2.11.0 need Scala 3.9 while zio/zio builds with the 3.3 LTS line. Pin the
dependency in the Steward configuration and close the update PR (#11769).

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
The failure depends only on the generated input, not on the change under test (seen on #11785, 2026-12-17). Rerun
the job; a fix belongs in the test's `fixIfGeneratedBytesBeginWithBom`, which only handles an empty `bom`.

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
