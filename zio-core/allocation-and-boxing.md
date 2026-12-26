# Allocation and boxing

Most of ZIO's performance work is removing allocations on hot paths: per element, per chunk, per pull, per fiber
step. These are the allocations that hide in innocent-looking Scala.

## A `var` read by a closure, a local `def` or a by-name argument is boxed

Scala compiles a local `var` captured by a lambda, a local `def`, or a by-name argument into a heap cell
(`scala.runtime.ObjectRef`, `IntRef`, `LongRef`, `CharRef`, ...). That is one allocation every time the enclosing
method runs, and an indirection on every access.

The trap in ZIO code is `ZChannel#*>`, which takes its argument **by name**:

```scala
// Boxes `prev` into an ObjectRef on every chunk
var prev: In = ...
ZChannel.write(out) *> writer(prev)

// No box: copy the var into a val first
val last = prev
ZChannel.write(out) *> writer(last)
```

Same with a "named check" written as a local `def` that reads the var:

```scala
// Boxes `result`
def noMatchYet: Boolean = result.asInstanceOf[AnyRef] eq NoValue

// No box: pass the value
def isNoMatch(value: Any): Boolean = value.asInstanceOf[AnyRef] eq NoValue
```

And with string interpolation inside a by-name argument: `ZChannel.fail(EncodingException(s"... '$badCh'"))` boxed
`badCh` on every chunk, not only on errors, until it was copied into a `val` inside the error branch.

Found in: zio/zio#11733 (`changesWith`, `changesWithZIO`, `collectZIO`), #11773 (`zipWithNext`,
`zipWithPreviousAndNext`), #11775 (`mapEitherChunked`), #11748 (`hexDecode`). Several of these were introduced by our
own readability changes and caught only by a review that read the bytecode.

## Check the bytecode

```bash
javap -c -p -cp core/jvm/target/scala-2.13/classes 'zio.stream.ZPipeline$' | grep -E 'runtime/[A-Za-z]+Ref'
```

Compare the count with the base branch's: any new `*Ref` in a method you touched is a new allocation. Do it before
pushing any change to a hot path, including renames and readability changes.

## `lazy val` costs a `LazyRef`

A local `lazy val` allocates a `scala.runtime.LazyRef` and goes through an initialisation check on every read. It is
fine once per stream construction (mutually recursive `pull` and `loop` channels need it), not in a per-element path.

`@threadUnsafe` (Scala 3 only) doesn't help there: it applies to `lazy val` fields, not to local ones. To share
something between the steps of a loop, use a small class with plain fields instead: see "Share one continuation" in
[Channels and streams](../zio-streams/channels-and-streams.md).

## `Option` and tuples on hot paths

- `f.lift` allocates a function. Calling `f.lift(x)` per element allocates one per element; hoisting
  `val lifted = f.lift` out of the loop allocates one per call. `f.applyOrElse(x, noValueFn)` with a shared sentinel
  allocates nothing, which is what we keep in `Cause#find` (see [sentinels](sentinels.md)).
- `map.get(key).fold(default)(...)` allocates a `Some` per hit. `map.getOrElse(key, default)` doesn't on 2.13's
  immutable maps, but its default is by-name: a default that captures a local (`key.initial`) allocates a closure per
  call, while a constant (`NoValue`) doesn't. Hence `getOrElse(key, NoValue)` in `TestAnnotationMap.get`.
- A fold step returning `(state, output)` allocates a tuple per element; a pure loop with local `var`s doesn't.

## A constructor parameter read in a method is a field

A class parameter used only in the constructor body stays a constructor argument. Read it in a method and scalac
keeps it as a field. In `OneElementConcurrentQueue`, reading `addMetrics` in `dequeuedCount` would add a boolean
field and grow every instance from 24 to 32 bytes (12-byte header, an `int` and two references; one more byte
rounds up to the next 8). Test the field the flag already decides instead: `deqAdder ne null`, as `LinkedQueue`
does. Kyri suggested exactly this on #9762 ([comment](https://github.com/zio/zio/pull/9762#discussion_r2033114939)),
then asked for the opposite on #11731; we kept `ne null` and explained why.

## Pure code doesn't need an effect

`ZIO.succeed(f(x))` per element where the caller can loop directly costs a `flatMap` node, a closure and an `Exit`
per element. Several stream operators (`mapAccum`, `scan`, `zipWithIndex`, `changesWith`) were made faster by turning
per-element effects into plain loops over the chunk (#11728, #11733).

When an effectful API has to return something, `Exit.succeed(...)` or `Exit.unit` is cheaper than `ZIO.succeed(...)`,
but read [`Exit` and eager evaluation](exit-and-eager-evaluation.md) first: an `Exit` changes when code runs.

## More hidden costs, from past reviews

- A tuple or a `Function3` boxes primitives. `Function1` and `Function2` are specialised for some primitive types
  (`Double => Unit` is), so return a small final class instead of a tuple (#9416), and keep runtime callbacks to two
  parameters (#10042, #10044).
- An `=` binding in a `for` comprehension adds a `map` and a tuple: compute pure values as local `val`s before it
  (#9383).
- Don't build a tuple only to match on it; nest the matches (#8746, #8748).
- `@inline` is ignored by Scala 3 (#9393, #10058). `private[this]` avoids an accessor method in Scala 2 (#9762).
- Use named classes rather than anonymous ones on runtime paths: stack traces and profiles become readable
  (#8779, #9763).

See [past reviews](../reviews/past-reviews.md#performance-and-allocation) for the details.

## Fewer allocations can still be slower: watch the method size

On #11740, checking leaf children on the spot in `Cause.firstLeaf` removed every allocation of the first-leaf
searches but made `failureOrCauseFail` 52% slower (796M → 379M ops/s), although a root `Fail` returns on the loop's
first case and never reaches the new code. `-XX:+PrintInlining` confirmed it: the loop grew from 224 to 358 bytes
of bytecode, past `FreqInlineSize` (325 bytes for hot methods), and HotSpot logged "hot method too big" instead of
inlining it into its callers. To check a method, run one JMH fork with
`-jvmArgsAppend -XX:+UnlockDiagnosticVMOptions -jvmArgsAppend -XX:+PrintInlining` and grep the log for its name.
The same shortcut in the local loop of `isInterruptedOnly` was +129% to +183% with no allocation. So:

- benchmark the common case (a single leaf) as well as the case the change targets;
- before growing a small hot method, consider keeping the hot path small and moving the rest into another method;
- report the rejected variant and its numbers in the PR description.

## Reading metrics: hashing can cost more than reading (2026-12-26)

A snapshot of the metrics is a `Set[MetricPair]`, so each pair was hashed with the whole state of its metric: every
bucket and every quantile, boxed. Hashing only `count` and `sum`, and sorting the samples of a summary in an
`Array[Double]`, made it about 2.4 times as fast with a third of the allocation
(https://github.com/zio/zio/pull/11903).

- Before optimising what builds a `Set` or a `Map` key, look at what its `hashCode` reads.
- A custom hash must agree with `==`: `java.lang.Double.hashCode` differs for `0.0` and `-0.0`, which are equal. `##`
  handles both, and doesn't box a primitive `Double`. Pin it with a test.
