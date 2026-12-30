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

Until the last one is fixed, don't release with `-opt-inline` on Scala 3. Jules reported it on 2026-12-29:
https://github.com/scala/scala3/issues/27950.

## Moving to 3.9.1

- 3.9.1-RC1 needs Scala Native 0.5.13 or later. It has the same TASTy version as 3.9.0.
- An RC is fine for development. A ZIO release waits for the final version.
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
