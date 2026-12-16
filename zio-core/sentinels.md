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

## Under discussion: one shared sentinel, or one per use

Reviewing #11731, Kyri objected to sharing one `NoValue` across many operators: "These kinds of markers are meant to
be used in a single place only. We're bound to end up passing it somewhere that also has the same handling if we go
down this path." For `Cause#find` he preferred hoisting `val lifted = f.lift` out of the loop, trading one function
allocation for simpler code, since `find` is not a hot method. On #11728 he asked whether `null` would work for
`scanReduce` (it doesn't, see above), and on #11729 whether `TestAnnotationMap.get` needed a sentinel at all.

Not settled yet: update this page with the decision.

## Earlier positions

- No `null` in a `Ref` either: Kyri asked for an `AtomicReference` instead of a `Ref` holding `null` in
  `mergeAllWith` (#9383).
- On #10068, hearnadam pointed out that a user function can return `null`, and preferred a dedicated marker object
  to spreading `Exit.null`.
