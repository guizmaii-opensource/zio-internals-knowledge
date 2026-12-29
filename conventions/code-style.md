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

The same question applies to every effect a change keeps or introduces: does it need to be an effect at all? In
#11732 the user had to point out, one by one, effects that a mechanical rewrite had kept: `ZIO.attempt(file.toPath)`
before a by-name `fromPath`, `ZIO.attempt(new PipedOutputStream())`, the `Promise`/`Queue` effects of `drainFork` and
`tapSink`, four effects per read in `fromPath`. Before pushing, check each rewritten site for this, and bring the same
change to every other site with the same shape (2026-12-22).

## `Exit.succeed` only where ZIO consumes the effect, never as a public method's result

A public method that returns a `ZIO` promises a lazy description: nothing is evaluated until the effect runs, and
each run evaluates it again. `Exit.succeed(expr)` evaluates `expr` when the method is called, so returning it from a
public method changes when the user's code (or anything in `expr`) runs. Use `Exit.succeed`, `Exit.unit`,
`Exit.emptyChunk` or `ZIO.successFn` only for effects that ZIO's own internals consume: continuations, `flatMap` /
`foldZIO` callbacks, `modify(...).flatten` state updates, `push` functions, channel loops. A public result stays
`ZIO.succeed(...)`, even for a constant (the user, on #11832, 2026-12-22: `Chunk#collectZIO` and `Fiber#children`
had to go back to `ZIO.succeed(Chunk.empty)`).

## Multi-line `unwrap` arguments use braces

`ZStream.unwrap { ... }` / `ZChannel.unwrap { ... }` when the argument spans several lines, not `unwrap(...)`
(the user, #11732, 2026-12-22).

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

The same goes for folding the result of an effect you wrote: `ZIO.attemptBlockingIO { ... }.foldZIO(...)` adds a
fold node per call. Return the `Exit` from inside the effect with a `try`/`catch` instead (Kyri, #11726,
[comment](https://github.com/zio/zio/pull/11726#discussion_r4929181205)). Keep the error semantics the same:
`attemptBlockingIO` only turns `IOException` into a failure.

## Read a case class's fields with an import, not a match with wildcards

```scala
// Instead of: executionEvent match { case ExecutionEvent.Test(_, test, annotations, _, duration, _, fqn) => ... }
import executionEvent.{test, annotations, duration, fullyQualifiedName}
```

Shorter, and it doesn't break when the case class gains a field (Kyri, #11729,
[comment](https://github.com/zio/zio/pull/11729#discussion_r4929444853)).

## Use the JDK API that says what you mean

`s.isBlank`, not `s.trim.isEmpty` (no copy, and clearer). We target JDK 11, and Scala.js (1.22) and Scala Native
(0.5.13) both have `String#isBlank` (Kyri, #11729,
[comment](https://github.com/zio/zio/pull/11729#discussion_r4929472942)). Before using a JDK method in shared code,
check that both have it: grep the `scalajs-javalib` and `javalib_native` jars.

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
- Never mention code the change removed or the way the code used to work ("the same result as
  `foldContext(())(Folder.IsInterruptedOnly)`", "every later event used to copy ..."). A reader of the file has never
  seen the old version: describe what the code does now, and keep the history in the commit message and the PR
  description (Jules, #11740 and #11729, 2026-12-17). Contrasting with what a different design would do is fine when
  it explains a constraint that still holds ("`unwrap` evaluates its effect on every run, so `pull` is a val").
- Keep scaladoc and test names in plain present tense, without "should".
- Proofread comments, test names and PR descriptions before pushing; a dedicated proofreading pass on a batch of PRs
  found wording problems in 14 of them.

## Named classes

Use named classes, not anonymous ones, for readable stack traces and profiles (#8779, #9763).

## An invalid argument is a defect, not a failure (2026-12-27)

A size below 1 or a negative number of permits is a mistake in the calling code: die with an `IllegalArgumentException`
that names the operator, the parameter and the value. Don't fail: the operator may have no error type
(`ZStream.fromIterable` is a `ZStream[Any, Nothing, O]`), and every caller would have to handle an error that only a
wrong call can cause. Don't correct the value silently either.

- `Semaphore#withPermits`, `CountdownLatch.make` and `Schedule.hourOfDay` already do it.
- Check inside the effect, so that building the effect, stream or pipeline never throws. `ZPipeline` keeps its channel
  in a strict field: a check in its arguments needs `ZPipeline.suspend`.
- Tell sizes from counts: `take(0)` and `collectAllN(0)` are valid, `rechunk(0)` isn't.
- Run every operator with 0 and -1 instead of reading the code. That's how `deflate(0)`, which loses all the data
  without an error, was found (https://github.com/zio/zio/issues/11881).
- Run `scalafmt` only on the files of the change. During a merge of `series/2.x`, list them with
  `git diff --name-only <series/2.x>`, not with `git diff HEAD`: that one also lists the merged files, and
  `scala-2.12/zio/ChunkLike.scala` isn't formatted on `series/2.x`, so its comments get rewrapped.
