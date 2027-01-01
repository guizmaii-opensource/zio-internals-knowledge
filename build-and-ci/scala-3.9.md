# Scala 3.9

From the work on the Scala 3.9 update (https://github.com/zio/zio/pull/11340) in December 2026.

## Compiler bugs with the optimizer on

`CI_RELEASE_MODE=1` turns on `-opt`, so a normal `compile` or `test` doesn't show any of these.

- **3.9.0 crashes** on `ZSTMLockSupport.scala`: "an unexpected type representation reached the compiler backend …
  NoType". It happens with any `-opt-inline` pattern and depends on the order of the files. Fixed in 3.9.1-RC1 by
  https://github.com/scala/scala3/pull/27031.
- **3.9.0 can generate wrong code** (https://github.com/scala/scala3/issues/27434), fixed in 3.9.1-RC1 as well.
- **3.9.1-RC1, 3.10.1 and 3.10.2-RC3 break the deserialization of inlined lambdas.** A lambda that the optimizer
  inlines from another class isn't registered in the `$deserializeLambda$` of the class that receives it. 3.8.4 and
  3.9.0 are fine. The lambda's implementation must be public to trigger it, as for a value class nested in an object.
  `SerializableSpec` "ZIO is serializable" fails when inlining from `zio.**`. With `scala.**` no test fails, although
  24 classes have such lambdas: a green build proves nothing here, scan the bytecode.

All three need `-opt-inline`. Jules reported the last one on 2026-12-29: https://github.com/scala/scala3/issues/27950.

## Scala 3 is released with `-opt` alone (decided on 2027-01-01)

ZIO moves to the final 3.9.0, and doesn't wait for 3.9.1. No `-opt-inline`, for two reasons:

- The compiler bugs above.
- **Code inlined from `scala.**` can refer to internal classes of the standard library**, such as
  `scala.collection.BuildFromLowPriority2$$anon$11`. They differ in Scala 3.10, so a library built with 3.9 fails with
  `NoSuchMethodError` for a user on 3.10. Caliban 3.3.0 had that bug: https://github.com/ghostdogpr/caliban/pull/3289.

ZIO 2.2.0 uses no optimizer on Scala 3, so nothing is lost.

**The same risk exists on Scala 2.13**, which inlines from `scala.**`. The jars of 2.1.28 and 2.2.0 refer to five such
classes in `zio` (`Iterator$$anon$20`, `Iterator$$anon$25`, `Ordering$$anon$1`, `Ordering$$anon$5`,
`ScalaRunTime$$anon$1`) and to two in `zio-streams`. Their constructors are the same in 2.13.16, 2.13.17 and 2.13.18.
Check them again when 2.13.19 is out.

To check a jar: look in the constant pool of its classes for names that start with `scala/` and contain `$$anon$`.

## No `-Ybackend-parallelism` on Scala 3 (2027-01-01)

It's experimental in 3.9, and off by default. With `-Ybackend-parallelism:4`, 3.9.0 crashed once in the CI of
https://github.com/zio/zio/pull/11909: "error while loading MethodHandle", while the same module compiled in another job.
Other crashes are known, and won't be fixed in 3.9: https://github.com/scala/scala3/issues/27215.

## What inlining would bring (study of 2027-01-01, speed not measured yet)

| Option | Safe to publish | Code size, core / streams |
|---|---|---|
| `-opt` | yes | -3.4% / -3.6% (3.9.0) |
| `-opt-inline:<sources>`: the files of the module only | streams yes; core crashes the 3.9.0 compiler | +12.9% / +47.0% (3.9.1-RC1) |
| `-opt-inline:zio.**` | no: copies internal code of core into streams | +13.9% / +53.7% (3.9.1-RC1) |
| `<sources>` and `scala.**` | no: see above | +27.6% / +52.1% (3.9.1-RC1) |

- `!x` doesn't take anything out of `<sources>`. Use `zio.stream.**,!zio.stream.X`, or `@noinline`.
- `@inline` does nothing on Scala 3 without `-opt-inline`.
- Publish from a clean build: an incremental one gave different bytecode with plain `-opt`.

## Moving to 3.9.1

- 3.9.1-RC1 needs Scala Native 0.5.13 or later. It has the same TASTy version as 3.9.0.
- An RC is fine for development, not for a ZIO release.
- Its Scaladoc no longer loads pages in place, and writes the side menu to `scripts/dynamicSideMenu.js` instead of
  `dynamicSideMenu.json`. That broke `generateApiDocs` and the website scripts (https://github.com/zio/zio/pull/11905).
- To check such a change without Docusaurus: run `sbt apiDocs`, copy `website/static/api` to `website/build/api`, run
  `node scripts/theme-api.mjs`, and serve `build` with a server that maps `/x` to `x.html`.

## Better `for`s (Scala 3.8 and later)

A `for` that ends with `x <- effect` and `yield x` has no final `map` any more. It's one step less, and a stack trace
can lose the line of that `map`. A test that needs the line must keep a real step, such as `.unit`
(https://github.com/zio/zio/pull/11906).

## The `scala-3.9` branch is old

It's more than 300 commits behind `series/2.x`, so tests that were fixed there still fail on it now and then, such as
`TestClockSpecJVM` (https://github.com/zio/zio/pull/11724). Check that before looking for a cause in a stacked PR.

## `Array.ofDim` with an explicit `ClassTag` (2026-12-31)

Scala 3.9 rejects `Array.ofDim[B](len)(tag)` with "No ClassTag available". Write `tag.newArray(len)`: it compiles on all
versions and needs no helper method.

## CI must compile the tests of every platform on Scala 3 (2026-12-31, https://github.com/zio/zio/pull/11909)

The Scala.js and Native test jobs run on 2.13 only. The `root3/Test/compile` of the `publishLocal` job is the only step
that compiles those tests on Scala 3, so don't shorten it to `root3/compile`.
