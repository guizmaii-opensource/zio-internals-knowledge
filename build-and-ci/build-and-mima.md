# sbt, cross-building and MiMa

## sbt

- Use the thin client: `sbt --client <command>`. It talks to one running server per checkout; run one build at a
  time per checkout, and never compile while a benchmark runs (see [benchmarks](../conventions/benchmarks.md)).
- zio/zio on `series/2.x` builds Scala 2.12.21, 2.13.18 and 3.3.x (the LTS line; 3.3.9 at the time of writing).
  Check `project/BuildHelper.scala` for the current versions. Before pushing, compile main and test code on all
  three: `sbt --client "++2.12.21; coreTestsJVM/Test/compile; ++3.3.9; coreTestsJVM/Test/compile; ++2.13.18"`.
- Scala 2.12 is the strictest about warnings in this build (`-Xfatal-warnings`): an unused parameter in a test helper
  (`def fail[A](a: A) = throw error`) fails the 2.12 build only.
- Compiling after `++2.12.21` can rewrite the scaladoc wrapping of the `scala-2.12` sources (`ChunkLike`,
  `ChunkBuilder`, ...). Those changes are noise: check `git status` after a cross-version compile and restore any
  file the change didn't touch before committing.
- Shared code compiles for JVM, Scala.js and Native. A JDK method that exists on the JVM (for example
  `String#isBlank`, JDK 11) must also exist in the Scala.js and Scala Native Java libraries; compile `testJS` and
  `testNative` targets when using one.
- `sbt --client "testOnly zio.SomeSpec -- -t \"part of a test name\""` runs matching tests only.

## MiMa

MiMa checks binary compatibility against the last release (`mimaPreviousArtifacts`). It needs that release on Maven
Central: right after a release, or when a release failed to publish, every PR's MiMa job fails until the artifacts
are there.

### Libraries need at least the Scala.js and Scala Native versions that ZIO was built with

ZIO 2.2.0 is built with Scala.js 1.23.0 and Scala Native 0.5.14. With older sbt plugins, a library that uses it doesn't
link: `IRVersionNotSupportedException` on Scala.js, "Link-time property … not defined in the config" on Native. JVM
tests don't show it, so write the two versions in the notes of each release.

Scala Native 0.5.14 also changed the layout of strings and arrays. Libraries that read them directly can give wrong
results without any error: jsoniter-scala 2.45.0 does (https://github.com/plokhotnyuk/jsoniter-scala/issues/1530).

With Scala Native 0.5.14 and Scala 2.12, a `var` holding an immutable `Map` that is updated in a `while` loop doesn't
link: "Unknown method java.lang.Object.$plus(scala.Tuple2)". Use `Map.newBuilder`
(https://github.com/zio/zio-schema/pull/1320, 2027-01-01).

### `private[zio]` is public in bytecode

Making a public class `private[zio]` keeps already compiled code working, but MiMa reports each such class as
`ClassNoLongerCheckedProblem` (19 problems for the nine array chunk classes), and from then on stops checking them.

- An `exclude[Problem]("...")` filter silences the problem **and** stops checking. Filters are patterns, and they
  can match more than intended: `exclude[Problem]("zio.Chunk#*Array")` also matched the public method
  `zio.Chunk#ChunkIterator.fromArray`, so a deliberate break of it passed MiMa.
- MiMa 1.2.x can instead keep checking such classes:

  ```scala
  mimaBinaryApi ++= {
    if (name.value == "zio")
      Seq(
        BinaryApi.keep[ClassNoLongerCheckedProblem]("zio.Chunk$Arr"),
        BinaryApi.keep[ClassNoLongerCheckedProblem]("zio.Chunk$*Array"),
        BinaryApi.keep[ClassNoLongerCheckedProblem]("zio.Chunk$*Array$")
      )
    else Nil
  },
  ```

**Rule:** after adding a filter, prove it is not too broad: break a nearby public API on purpose and check that MiMa
still fails (#11770).

### Case classes and Scala 3

On Scala 3, turning a `case class` in a sealed hierarchy into a plain class changes the derived `Mirror.Sum` and
breaks binary compatibility. Keep new private subtypes of such hierarchies `case class`es (`ErrorMessage.Suspended`,
#11744).

### `private[zio]` is API too

Other zio-* libraries use `private[zio]` members, and may inline them. Deprecate such members rather than removing
them, and don't change their signatures (#9792, #10042). Making a parameter by-name breaks binary and source
compatibility (#8313).

### The oldest JDK

Compile for the oldest supported JDK with `-release` (`BuildHelper.JdkReleaseVersion`; #8760, #8780), and use only
APIs that exist on every Scala version the build targets (#9900).

## Release pitfalls

- A project aggregated into `root` gets published by `+publishSigned`, and cross-built with the root's Scala versions:
  the v2.1.28 release failed because `zio-examples/scala-js` was aggregated and pinned another Scala 3 version.
  Example projects are now built by their own CI job and not aggregated (#11716, #11720).
- When a release job fails after the tag is pushed, check what was actually uploaded to Maven Central before deciding
  to re-tag.

## Releasing several uploads together on the Central Portal (2027-01-02, https://github.com/zio/zio-aws/pull/2083)

An upload with `publishingType=USER_MANAGED` is only checked. It becomes public with
`POST /api/v1/publisher/deployment/<id>`. So a release in several parts can upload them all, wait until each one is
`VALIDATED`, and only then publish: when an upload fails, nothing is public. Only tried against a local copy of the API.

- sbt's HTTP client ignores its request timeout: an upload that hangs stops after about twice
  `sonaUploadRequestTimeout`, without a second try.
- Java's `HttpRequest` has no timeout by default: set one.

## The Central Portal limits uploads, and `dev.zio` is one organization (2027-01-02)

- One upload may have at most 1 GB (https://central.sonatype.org/publish/publish-portal-upload/). Larger ones fail with
  status 413, 408 or a closed connection. One release of zio-aws is 2.29 GB: uploads of that size worked until
  2026-12-01. https://github.com/zio/zio-aws/pull/2083 splits it.
- There are also monthly limits per organization on size, files and releases
  (https://central.sonatype.org/publish/maven-central-publishing-limits/): 78 MB, 1,167 files and 7 releases at the
  90th percentile. ZIO 2.2.0 is 334 MB and 2,592 files, and was accepted on 2026-12-31. All ZIO libraries count
  together. Look at the Usage Center before a release; whether `dev.zio` has an exemption isn't known yet.
- To see the size of a release, add up the files of its folders on `repo1.maven.org`.

## Pitfalls found while fixing the open PRs (2026-12-20)

- `testOnly` with a class name that matches nothing exits 0 and prints "No tests to run". `MetricSpec` is
  `zio.MetricSpec` although it lives in `zio/metrics/`. Check the number of tests that ran, not the exit code.
- `fmt` run under `++2.12` reformats the `scala-2.12` sources and adds noise files to the PR (#11771). Run `fmt` on
  the default Scala version only.
- Scala 2.12's unused warnings are fatal: a local implicit that only an `assertTrue` expansion uses fails the build
  there. Use library instances in tests.
- `testJVM` is a command alias (it runs every JVM test suite), not a project: `testJVM/scalafmtCheckAll` fails to
  parse. The zio-test module is `testsJVM`, and its specs are in `testTestsJVM`. The project ids are the `lazy val`
  names in `build.sbt` plus the platform suffix.
- A source line number taken from `series/2.x` may already be gone on a PR's head. Before acting on a line number,
  check it on the branch you are changing (the `succeed(x).flatMap` sites #11726 had already removed).
- Test code that compiles on 2.13 and 3 can fail on 2.12 (2026-12-22, the observer-order test of the `.reverse`
  audit): `javaCollection.toArray` is Java's `toArray(): Array[Object]` there, so comparing its `toList` with a
  `List[Int]` does not type-check; use `Chunk.fromJavaIterable`. `f(x): Unit` to drop a result is a fatal
  "discarded non-Unit value" there; write `{ f(x); () }`. Compile the tests on 2.12 before pushing a new test.

## No compatibility break on `series/2.x`; breaks go on top of the Scala 3.9 update

Jules (2026-12-20): "We can't break compatibility on top of series/2.x branch but we can on top of Scala 3.9
update." A change that breaks source or binary compatibility is stacked on #11340 (base branch `scala-3.9` in
zio/zio), as #11770 and #11801 are, never targeted at `series/2.x`. Widening a member from `private` to
`private[zio]` is not a break: users still can't name it, and MiMa stays clean (#11805's `Chunk.Slice`).

## Prove that MiMa compared something (2026-12-26)

`mimaReportBinaryIssues` prints nothing when all is fine, and nothing either when it has no previous artifact to
compare with. `sbt --client "show coreJVM/mimaPreviousArtifacts; show coreJVM/mimaFindBinaryIssues"` shows both: the
second must print a map with the previous version as its key, and two empty lists.

## Moving to sbt 2 (2026-12-26, https://github.com/zio/zio/issues/11900)

Found by loading the build with sbt 2.1.4, not finished:

- All our plugins exist for sbt 2 except `sbt-explicit-dependencies` and `sbt-jcstress`. CI doesn't run their tasks.
- Build files are Scala 3: `project/*.scala` needs `{given, *}` in the plugin imports, and `%%%` becomes `%%`.
- `Test / test` returns a `TestResult`, so `Test / test := (Test / compile).value` no longer compiles.
- `test` is incremental and cached; `testFull` runs everything. Tasks are cached by default: `Def.uncached` opts out.

## Android lacks some JDK methods (2026-12-28, https://github.com/zio/zio/pull/11948)

ZIO's JVM artifact also runs on Android. `Runtime.version()` doesn't exist there and crashed every app at startup
with 2.1.28; `java.specification.version` is `0.9`; `Thread.onSpinWait` only exists since API 33. Before using a JDK
method that ZIO doesn't call yet, check it in the Android reference. CI has no Android job.

## A body for a method that was abstract (2027-01-02, https://github.com/zio/zio/pull/12121)

Every subclass that works today defines the method. If the new one is `final`, a compiled subclass fails with
`IncompatibleClassChangeError`, and its source doesn't compile. Without `final`, compiled subclasses work, and only a
subclass that wrote `def` without `override` has to change. We keep such a source break for ZIO 3.0.0.

Moving the methods of a public trait to a parent trait removes the static `name$` methods, so compiled code fails with
`NoSuchMethodError`: https://github.com/zio/zio/pull/12120. `mimaChecks` doesn't check `zio-test-refined`.

## Run a test on old or broken versions of a file in one build (2027-01-02)

Starting sbt for each version is slow. Instead, copy the file from inside sbt, and put the good copy back at the end:

`eval java.nio.file.Files.copy(<bad copy>, <file>, <replace option>)`, where both paths are
`java.nio.file.Paths.get("…")` and the option is `java.nio.file.StandardCopyOption.REPLACE_EXISTING`.

Then check that the test fails, and that the file is the good one again.

## Programs that can hang, with scala-cli (2027-01-02)

Write the output to a file, not to a pipe: `timeout` stops scala-cli, but the Java process it started goes on and keeps
the pipe open. `pkill -f <main class>` then stops it, but it also stops every other shell whose command contains this
name. Don't name the class in another command at the same time.
