# `Cause`

Lessons from #11740 (allocate less in `Cause`'s searches, folds and `failureOrCause`), most of them found in Jules's
review of the PR, not by its author. Read this page before changing `Cause`.

## Re-check earlier commits when a later one changes their premise

#11740 first added a root `Fail` fast path to `failureOrCause` and `failureTraceOrCause` (fee4a1fdb), when the
general path went through `find` with a closure and an `Option`: +159% on `failureOrCauseFail`. A later commit
(b98a6ac9d) replaced that path with `Cause.firstLeaf`, whose first case returns a root `Fail` at once. The fast path
was then dead weight, and it stayed in the PR until review: removing it measured 808.7M against 809.5M ops/s
(9d5638cc2). After each commit that changes how something works, re-read the special cases the earlier commits added
for the old way.

## Match `Empty` with a type pattern

`case _: Empty.type` compiles to a reference comparison (`getstatic Cause$Empty$.MODULE$`, `if_acmpne`) on Scala 2.13
and 3, the same bytecode as `case c if c eq Empty` or `if (self eq Empty)`, and reads like the other cases of the
match. Never write `case Empty`: it calls `Cause#equals`, which considers every cause without leaves, such as
`Then(Empty, Empty)`, equal to `Empty`. #11740 replaced the guard in `keepDefects` (664d38a4f) and the `if` in
`foldContext` (af1623e8d).

## Destructuring a leaf costs nothing

`case fail @ Fail(e, trace) =>` does not call `unapply` and allocates nothing: it compiles to `instanceof`,
`checkcast` and the accessor calls (`value()`/`trace()` on Scala 2.13, `_1()`/`_2()` on Scala 3), the same as
`case fail: Fail[E] => ... fail.value ... fail.trace`. Choose between them for readability and for consistency with
the surrounding code (the `loop` inside `foldContext` destructures, so its root match does too).

## Why `firstLeaf` lives in the companion object

As a private method of `Cause[+E]`, `firstLeaf(kind, stack: List[Cause[E]])` does not compile on 2.13 or 3: "covariant
type E occurs in contravariant position". `private[this]` does not help (2.13 cannot call it on a child, Scala 3 still
checks variance). It would need `[E1 >: E]`, which compiles and keeps `@tailrec`. The companion function takes the
cause to search as a parameter, needs no variance workaround, and sits next to `LeafKind`, `stacklessOrNull` and
`Cause.equals`. Same speed: the JIT inlines both forms.

## `kind == LeafKind.Fail` is a plain `int` compare

`LeafKind` holds `final val` constants, inlined as literals: `iload`, `iconst_0`, `if_icmpne`, no boxing. `eq` is not
defined on `Int`. The `Integer` cache (-128 to 127, `Integer.valueOf`) only matters once an `Int` is boxed.

## Searching with a stack: push less, but keep the hot method small

The searches walk the cause with a `List` as a stack. `List` is the right type here: a root leaf never pushes (`Nil`
is a singleton), a push is one 24-byte cell, a pop is `head`/`tail`, and real causes are shallow. An array-backed
stack would allocate about 100 bytes before the first push.

The cost is in how often the loop pushes:

- `isInterruptedOnly` asks whether any `Fail` or `Die` exists, so the order of the checks does not matter: a child
  without sub-causes is checked on the spot, and the stack only grows when both children of a node have sub-causes.
  +183% and +129% on the composite benchmarks, and no allocation (25b788649).
- `firstLeaf` must return the first leaf in `find` order. A left child without sub-causes is checked on the spot
  (it is the answer, or the search goes on with `right` without pushing it), and `right` only goes on the stack when
  it can hold the leaf. Written inline, these checks grew the loop from 224 to 358 bytes: HotSpot logged "hot method
  too big" and `failureOrCauseFail` fell from 827M to 380M ops/s. Moved into `stackFor` (29 bytes) and an `if`-chain
  `isLeafOf` (25 bytes), the loop is 284 bytes and all three are inlined: +68% to +131% on two-leaf causes, +38% and
  +86% on the mixed benchmarks, the single `Fail` unchanged (2e721789c). A `match`-based `isLeafOf` (71 bytes) was
  not inlined at cold call sites and gave +12% instead of +86% on `isDieMixed`.
- In `isInterruptedOnly`, `hasSubCauses` is tested before `isFailOrDie`. The order of the match, `isFailOrDie`
  first, reads better but measured 11% to 32% slower when no `Fail` or `Die` is found, the case where the whole
  cause is walked. Checking only the left child is faster on an early `Fail` but 42% to 60% slower on left-nested
  and mixed causes; pushing every right child is slowest of all. A comment on the `Then` branch says why.

## Benchmark mixed inputs, not only one shape

A benchmark that repeats one cause lets the JIT specialise every type test for it. #11740's `*Mixed` benchmarks run
through 16 causes in turn, mostly single leaves, as an application sees them. They changed the verdicts: the
`leftonly` `firstLeaf` led on every single-shape benchmark but was 15% slower than the base on `isDieMixed`, and
only the mixed benchmarks showed what the small `isLeafOf` was worth. Also add a case for each early exit
(`isInterruptedOnlyEarlyExit`): a benchmark where the loop must walk everything favours different code from one
where it stops early.
