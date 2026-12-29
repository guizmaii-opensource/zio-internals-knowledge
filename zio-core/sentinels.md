# Sentinels: "no value yet" without `Option`

Many stream operators need to remember "the previous element, or none yet" (`changes`, `zipWithNext`, `scanReduce`,
`ZSink.last`). `Option` allocates a `Some` per element; a sentinel doesn't.

## `null` is not a sentinel: streams may contain `null`

ZIO Streams allow `null` elements. `ZPipelineSpec` has a "handles null elements" test for `changes`, and #11733 added
one for `changesWithZIO`. So `prev != null` cannot mean "no previous element": the first element may be `null`, and
then the second one would be treated as the first.

The same holds for `scanReduce`: with `null` as the initial state, a stream whose first element is `null` would emit
its second element unchanged instead of `f(null, second)`.

## A private object as sentinel

```scala
package zio.internal

private[zio] object NoValue
```

- Compare with `x.asInstanceOf[AnyRef] eq NoValue`, and put the comparison in a named `val`
  (see [code style](../conventions/code-style.md)).
- Type the state with the element type and cast the sentinel once: `writer(NoValue.asInstanceOf[In])`.
- An `object` is enough: `val NoValue: AnyRef = new AnyRef` is not better, and `@noinline` does not apply to objects
  (it applies to methods and call sites).
- A sentinel must never be visible to user code: it must not be emitted, returned or passed to a user function.
- Never compare a value with `!=` or `==` while the state can be `NoValue`: that passes it to the `equals` of a user
  type. Check `eq NoValue` first.

### Exception: a tight comparison loop (`Chunk#dedupe`, #11806, 2026-12-29)

That first check has a cost when the loop does almost nothing else. `dedupe` on 10,000 elements, in ops/s:

| Version | Numbers, Scala 3 | Numbers, 2.13 | Strings, Scala 3 | Strings, 2.13 |
|---|---:|---:|---:|---:|
| `series/2.x`: from `null`, drops the leading `null`s | 47,932 | 47,784 | 25,497 | 25,498 |
| From `null`, a leading `null` added before the loop | 48,272 | 48,305 | 24,964 | 25,338 |
| `NoValue`, checked first | 35,947 | 36,026 | 23,413 | 24,239 |
| Loop over `chunkIterator` from the second element | 37,952 | 36,860 | 26,955 | 27,300 |
| `head`, then `drop(1).foreach` | 36,177 | 34,162 | 23,101 | 21,154 |

Jules chose the second one: it handles the one special case before the loop and costs nothing. [The chunk
page](chunk.md) had recorded this cost two days before the switch to `NoValue`: read it before touching such a loop, and
measure. `Chunk#updated` keeps `NoValue`, because its lookup compares it
once per call, not per element.

## Decision: one shared `NoValue`, not one marker per use

Reviewing #11731 ([comment][kyri-find]), Kyri objected to sharing one `NoValue` across many operators: "These
kinds of markers are meant to be used in a single place only. We're bound to end up passing it somewhere that also
has the same handling if we go down this path."

We disagree, and keep a single `private[zio] object NoValue`. Don't create one marker per operator.

- What makes a sentinel safe is that it never leaves the code that holds it: never emitted, returned, stored where
  another operator reads it, or passed to a function (see the rule above). Under that rule, `NoValue` only ever
  reaches a check through the operator's own local state, so a second operator using the same object can't mistake
  it for one of its values.
- If that rule is broken, it's a bug whether the marker is shared or not: a private per-operator marker that leaks
  shows up downstream as a foreign object of the wrong type instead of being misread as "no value". One marker per
  use changes how the bug shows, not whether there is one.
- The Scala standard library does the same: `scala.runtime.Statics.pfMarker`, documented as "Used as a marker object
  to return from PartialFunctions", is one object shared by `Iterator#collect`, `StrictOptimizedIterableOps`,
  `LazyList`, `Try` and `CollisionProofHashMap` (17 uses in 2.13.18). `PartialFunction`'s own `fallback_fn` is shared
  by `lift`, `orElse`, `andThen` and `runWith`, which compose with each other: exactly the "passing it somewhere that
  also has the same handling" case, and it works because the marker never escapes `applyOrElse`'s caller.
- One marker per operator means many near-identical objects, and a reader has to check each one is private and
  unique.

We also keep the sentinel where Kyri called the method "not really a hot method": `Cause#find`
([comment][kyri-find]) and `TestAnnotationMap.get` ([comment][kyri-annotation-get]). Not hot inside ZIO doesn't mean
not hot: these are public methods, and their cost is paid on the users' paths, which we can't see. `Cause#find`
backs `isInterrupted`, `failureOption`, `dieOption`, `failureTraceOption` and `interruptOption`, which applications
call in error handling, retries, logging and HTTP middleware, once per failure. Hoisting `f.lift` out of the loop
still allocates one lifted function per call, where the sentinel allocates nothing.

Later measurement weakened that argument, and the sentinel stays anyway. In #11740, `isInterrupted`,
`failureOption` and the other accessors stopped going through `find` (only `dieOption` and direct `find` calls
remain), and `findFailThenDie` measured 40 -> 40 B/op: the JIT already removed `lift`'s allocations on the base.
Jules kept the `NoValue` version of `find` in #11740 regardless (2026-12-20): "Keep it. The NoValue will become a
common pattern." So don't drop a `NoValue` use only because it measures no gain; keep it consistent with the other
uses, and say in the description what the benchmark shows.

`null` still doesn't work for `scanReduce` ([comment][kyri-null]): see above.

## Earlier positions

- No `null` in a `Ref` either: Kyri asked for an `AtomicReference` instead of a `Ref` holding `null` in
  `mergeAllWith` (#9383).
- On #10068, hearnadam pointed out that a user function can return `null`, and preferred a dedicated marker object
  to spreading `Exit.null`.

[kyri-find]: https://github.com/zio/zio/pull/11731#discussion_r4929943239
[kyri-annotation-get]: https://github.com/zio/zio/pull/11729#discussion_r4929607820
[kyri-null]: https://github.com/zio/zio/pull/11728#discussion_r4929354570
