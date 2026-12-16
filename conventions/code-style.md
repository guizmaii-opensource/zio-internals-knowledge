# Code style and readability

Every line gets read in review. A condition that has to be decoded costs a review round, so write code that reads
naturally the first time. These rules come from corrections asked for during review; each says where it came from.

The basics of the ZIO repositories still apply: `final` case classes, braces rather than Scala 3 indentation syntax,
a `match` on the line after `=`, 120 columns, `scalafmt` before every push.

## Name every non-obvious check

Put a compound or cryptic condition in a local `val` named after what it means, and use the name.

```scala
// Before
if ((prev.asInstanceOf[AnyRef] eq NoValue) || !f(prev, in)) builder += in

// After
val isFirstElement = prev.asInstanceOf[AnyRef] eq NoValue
if (isFirstElement || !f(prev, in)) builder += in
```

Good names seen in review: `isFirstElement`, `isEmptyStream`, `isEmptyArray`, `hasPrevious`, `acquired`
(`n > 0`), `isNewReader`, `writerIsWaiting`, `readerEnded` (`chars eq null`), `hasSpare`, `isNullElement`.

When the value changes inside a loop, the check cannot be a `val`. Use a local `def` **that takes the value as a
parameter**, never one that reads the `var` (see [boxing](../zio-core/allocation-and-boxing.md)):

```scala
def isNoMatch(value: Any): Boolean = value.asInstanceOf[AnyRef] eq NoValue
while (isNoMatch(result) && iterator.hasNext) { ... }
```

Prefer names that describe the state over names that describe the bookkeeping: `hasLast` and `hasPrev` were asked to
be renamed (#11733) because they said how the code tracked the state, not what the state meant.

Source: zio/zio#11733, #11773, #11774, #11775 (2026-12-15).

## No double negation

Never put `!` in front of a check that is itself negative, or negate a positive name to get the meaning you
actually want.

```scala
// Rejected in review: "Why this double negation?"
def foundMatch: Boolean = result.asInstanceOf[AnyRef] ne NoValue
while (!foundMatch && ...) ...

// Accepted
def isNoMatch(value: Any): Boolean = value.asInstanceOf[AnyRef] eq NoValue
while (isNoMatch(result) && ...) ...
```

Same for branches: write `if (f(out)) keep else stop`, not `if (!f(out)) stop else keep`, especially when the caller
already negates (`collectUntil = collectWhile(out => !f(out))`).

This was flagged with "I shouldn't have to tell you that": check every diff for it before pushing, including code
written by someone else for you.

Source: zio/zio#11733 (2026-12-15), #11771.

## Type sentinel-holding state with the element type

When a sentinel stands for "no value yet", type the state with the real element type and cast the sentinel once,
rather than widening everything to `Any`:

```scala
def writer(previous: In): ZChannel[...] = ...
writer(NoValue.asInstanceOf[In])
```

The cast to a type parameter is erased, so it costs nothing and never throws. **Exception:** a cast to a concrete
class (for example `ZIO`) is checked at run time and throws `ClassCastException`; keep `Any` there.

Source: zio/zio#11733, #11773–#11775 (2026-12-15).

## Type aliases for long types

A long type repeated inside a method gets a local alias:

```scala
type Channel = ZChannel[Env, Err, Chunk[In], Any, Err, Chunk[In], Unit]
```

Source: zio/zio#11733 (2026-12-15).

## Don't wrap pure code in effects it doesn't need

`bufArray <- ZIO.succeed(Array.ofDim[Char](chunkSize0))` inside a `for` that is already running in an effect only adds
a `flatMap` and an allocation per pull. Allocate the array inside the effect that uses it.

Source: zio/zio#11726, correction during review (2026-12-13).

## Don't use exceptions plus effect combinators for control flow

```scala
// Slow: an exception per end of stream, plus ZIO.attempt and mapError layers per element
ZIO.attempt {
  if (it.hasNext) it.next()
  else throw StreamEnd
}.mapError {
  case StreamEnd => None
  case e         => Some(e)
}
```

Check `hasNext` directly in a plain loop, and catch real exceptions with a local `try`/`catch` around the call that
can throw, then turn the result into an `Exit` once.

Source: zio/zio#11726, `fromIterator` (2026-12-13).

## Match every case explicitly

When matching on a sealed hierarchy (for example `ExecutionEvent` in zio-test's `buildSummary`), list every case
instead of ending with `case _ =>`, so that adding a case makes the compiler point at the match.

In hot code, Kyri suggests the opposite: end with `case _ =>`, because without a wildcard the compiler still emits a
`MatchError` branch, which makes the method bigger for the JIT (#10082, not settled). Ask which one a maintainer
wants when the match is on a hot path.

Source: zio/zio#11729.

## Comments

- A comment says why, not what. Explain the non-obvious constraint: "`*>` takes its argument by name: passing the
  `var` itself would box it."
- Keep scaladoc and test names in plain present tense, without "should".
- Proofread comments, test names and PR descriptions before pushing; a dedicated proofreading pass on a batch of PRs
  found wording problems in 14 of them.

## Named classes

Use named classes, not anonymous ones, for readable stack traces and profiles (#8779, #9763).
