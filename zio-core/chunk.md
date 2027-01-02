# `Chunk`

## Array chunks and their offset

`Chunk.fromArray` wraps an array without copying. The wrappers are nine case classes, one per primitive type plus
`AnyRefArray`, all extending `Chunk.Arr`:

```scala
final case class ByteArray(array: Array[Byte], offset: Int, override val length: Int)
```

The chunk is `array[offset until offset + length]`. `Chunk.fromArray` builds them with `offset = 0`, and slicing goes
through `Chunk.Slice`. ZIO builds one with another window in one place: `sliceIterator`, which the `chunkIterator` of a
`Slice`, an append or a prepend returns (`Chunk.fromArray(a).drop(2).chunkIterator` is an `IntArray(a, 2, ...)`). It is
typed as a `ChunkIterator` and read only through `hasNextAt` and `nextAt`, which use the window. Otherwise the window
differs from the array only when someone builds the case class directly.

**Fixed on `series/2.x` since 2026-12-30** (https://github.com/zio/zio/pull/11785, in 2.2.0): all the operations read
only the window. The rest of this section is the history, and still holds for 2.1.28 and older.

Up to 2.1.28, several `Arr` operations ignore `offset`. It is a bug, which the scaladoc of each class describes since
#11520 (Milad Khajavi, `khajavi`, a zio/zio admin, 2026-11-27; part 5 of a 13-PR scaladoc series, merged without
review). That scaladoc describes what the code did when the docs were written; it is not a decision to keep it (Jules,
2026-12-17: "It's a documented bug"). Call fixing it a bug fix, and cite #11520 as where it is described. The
operations: `toArray(srcPos, ...)`, `foreach` and `iterator` read from index 0 (`filter`, `foldLeft`, `collect` and
`collectZIO` read through `apply` and were already right; `map` read from index 0, and for `AnyRefArray` mapped the
whole array). `foreach` and `iterator` ignore `length`
too: they walk the whole array. So even `CharArray(buf, 0, n)` with `n < buf.length` is unsafe there, as it would emit
the stale elements past `n`. The fix in 907806f8e (#11785, below) covers both.

Code that pattern-matches on these classes and trusts the other operations inherits the bug: in our PRs, `hexDecode`
(#11748) rejected valid input, and the folds and `foreachWhile` (#11734) read the wrong elements from an updated chunk,
for chunks built with a non-zero offset.

Decisions so far:

- A fix that makes every array chunk operation respect `offset` exists (commit 907806f8e, branch
  `fix/chunk-array-offset`), but #11741 was closed instead: nobody builds these classes directly, and they should not
  be public.
- #11770 made the nine classes `private[zio]`, on top of the PR that moves ZIO to Scala 3.9. Closed on 2026-12-31: once
  the operations respect the offset, a smaller public API alone isn't worth the source break (sttp uses one of them).
- 2026-12-17: the fix was reopened on its own as #11785 (branch `fix/array-chunk-offset` on the fork), alongside
  #11770: `private[zio]` still lets the zio-* libraries build these classes, and the fix lets short reads be
  wrapped as `CharArray(buf, 0, n)`. Its 16 offset tests fail on `series/2.x`.

When you match on an array chunk, use its `offset` (`new String(array, offset, length, charset)`, and
`offset + from` for a `Slice` of one) rather than matching only `offset = 0`, and add a test with a non-zero offset.
A fast path that handles the general case is simpler to review than one for a special value (Kyri, #11731,
[comment](https://github.com/zio/zio/pull/11731#discussion_r4930062654)). Doing so in bf333719c also fixed
`asString` and `IsText` for chunks with a non-zero offset: they used to fall back to `toArray`, which ignores the
offset, and returned the wrong text.

## Later: wrap short reads without a `Slice`

`fromReader` (and `ZInputStream`, `PinchableArray`, `ChunkBuilder`) turn a partly filled buffer into a chunk with
`Chunk.fromArray(buf).take(n)`: no copy, but a `Slice` over an array chunk, which keeps the whole buffer alive (8 KB
for a 1-char read at the default chunk size) and loses the array chunk's fast paths downstream. Copying
(`java.util.Arrays.copyOf(buf, n)`) avoids both at the cost of a copy. Once the `offset`/`length` fix above is in,
`Chunk.CharArray(buf, 0, n)` gets both without a copy.

Decision (2026-12-17, #11726): keep `fromArray(buf).take(n)` for now, and revisit after the `Arr` fix lands, with a
benchmark whose reader returns short reads and whose downstream reads every element.

Not for bytes yet: zio-http reads a matched `Chunk.ByteArray` as `b.array` (`NettyBodyWriter`, `NettyBody.asArray`),
the whole backing array whatever the window. If `ZInputStream` or `PinchableArray` wrapped a short read as
`ByteArray(buf, 0, n)`, an HTTP body would carry the stale bytes after `n`: wrong data, and possibly data left over
from an earlier read. Get zio-http to use `offset` and `length` first, or keep `take(n)` for byte buffers. Chars
(`fromReader`) are not affected: zio-http matches no `CharArray`.

## Restricting visibility: check the ecosystem first

Making a public class `private[zio]` is source-incompatible for anyone who uses it. Before doing it, search the main
ZIO ecosystem libraries (zio-http, zio-json, the sttp ZIO backend, ...) for direct uses: some of them pattern-match on
`Chunk.ByteArray`.

Binary compatibility is a separate question, see [MiMa](../build-and-ci/build-and-mima.md): `private[zio]` is
public in bytecode, so already compiled code keeps working.

## From past reviews

- `Chunk#hashCode` must equal the hash code of any `Seq` with the same elements; test it against a `List` (#10067).
- A specialised override such as `BitChunk*#foreach` needs its own tests, and proof that it is faster (#10257).
- A window check in front of a fast path costs bytecode: on #11785, `Arr#foreach`, `iterator` and `mapChunk` grew
  from 17-34 bytes to 59-81, over the 35-byte limit for cold call sites, still far below the 325 bytes of hot ones.
  JMH cannot show the cold-site cost; say so, and run the alternating A/B on both Scala versions for the hot one.

## Who builds or matches array chunks outside ZIO (checked 2026-12-17, for #11785)

- zio-http builds `Chunk.ByteArray(arr, 0, arr.length)` (`AsyncBodyReader`) and reads `b.array` straight from a
  matched `ByteArray` (`NettyBody.asArray`, `NettyBodyWriter`), which would be wrong for a chunk with a window. See
  "Not for bytes yet" above.
- sttp's ZIO backend builds `ByteArray(a, 0, a.length)`.
- zio-json matches `Chunk.ByteArray(array, offset, length)` and reads in place from `offset`; its tests build one with
  an offset.
- zio-blocks has its own `Chunk`.

None of them depends on the operations that ignored the window, so #11785 changes nothing for them.

## Walking an array chunk up to 2.1.28 (2026-12-20)

Fixed since https://github.com/zio/zio/pull/11785.

- On `Arr`, `iterator`, `foreach` and `toArray` ignore the offset and length of a chunk that views part of an array
  until #11785 lands; `chunkIterator` (which `foldLeft` uses) reads them right. #11748's rewrite of the string
  encoders and `hexDecode` regressed by switching from `foldLeft` to `iterator`/`toArray`.
- `Update.chunkIterator` copies the chunk through `toArray`, so it carries the same bug.
- `Chunk.fromIterable(list)` builds an array-backed chunk; `Chunk.fromIterable(list.toVector)` doesn't. Use the
  latter when a test needs a chunk that is not array-backed.

- **`Chunk.fromIterable` looks at a view twice:** `isEmpty` first, then the copy. To go through an `Iterable` only once,
  use `Chunk.fromIterator(it.iterator)`. A view over living fibers gave another result the second time
  (https://github.com/zio/zio/pull/12173).

## Arrays sized from one element's class

- `Chunk#flatMap` sized its result with the class tag of the first non-empty inner chunk, and threw
  `ClassCastException` or `ArrayStoreException` when the elements were of different classes, as `++` did before
  #9060. The fix (#11822) copies again into an `Array[AnyRef]` when the copy throws.
- On Scala.js a bad array store is an `UndefinedBehaviorError`, which can't be caught: such tests are `jvmOnly`.

## `ChunkIterator.Iterator` ignores the index (2026-12-23)

The `chunkIterator` of a `VectorChunk` (`ChunkIterator.fromVector`, also reached through `sliceIterator` when a slice of
a `VectorChunk` is iterated) wraps a stateful `scala.Iterator`: `nextAt` consumes the next element whatever the index,
and `hasNextAt` is `iterator.hasNext`. So after reading element `i` of an `n`-element chunk, `hasNextAt(i)` answers for
`i + 1`, not `i`. Code that stops on an element and then asks `hasNextAt(index)` to know whether it reached the end gets
the wrong answer: the first `Chunk#filter` keep-all prototype returned `Chunk(2)` for
`Chunk.fromIterable(Vector(2)).filter(_ => false)`. Compare the index with `length` instead, and re-read a prefix
through a fresh `chunkIterator`. Test any new generic `Chunk` loop on a `Chunk.fromIterable(vector)`, not only on array
chunks.

## Keep `foreach` in hot loops over a chunk (2026-12-27, https://github.com/zio/zio/pull/11806)

`Chunk#foreach` on an array chunk is `array.foreach`. In `Chunk#dedupe`, replacing it with
`chunkIterator.nextAt(index)` cost 23%, and so did one more check per element inside it. A case that only concerns the
first element (here, a leading `null`) belongs before the loop.

## A `ChunkBuilder` can lose a `null` (2026-12-28)

A `ChunkBuilder` picks its array from the first element. If that is a boxed `Int`, it builds an `Array[Int]`, and a
later `null` is stored as `0`. For elements that can be `null`, collect in an `Array[AnyRef]`. khajavi found it in
`changesWith` (https://github.com/zio/zio/pull/11733). To test it, build the input with
`Chunk.fromArray(Array[Integer](1, 1, null, 2))`.

This is a known and documented limit, not a new bug: on the JVM, `:+`, `+:`, `updated`, `map`, `filter`, `take` and
`Chunk.from` all give `0` in this case, because copying a `null` into an `Array[Int]` unboxes it to `0` without any
exception. So a `catch` of `ClassCastException` around such a copy doesn't see it: compare the class tags before the
copy (https://github.com/zio/zio/pull/11822#discussion_r5082551230).

Going straight to an array of references when the class tags differ is slow: flattening arrays of primitives together
with boxed chunks took 2.8 times as long and twice the memory (https://github.com/zio/zio/pull/11989, 2026-12-31).
Keeping the array of primitives unless a boxed chunk holds a `null` costs one scan of each boxed chunk instead: 27% to
37% longer, and the same memory. On Scala.js a wrong element doesn't throw, so there the class tag must be widened.

A copy into an array of the wrong class throws `ClassCastException` for a primitive array, and `ArrayStoreException` for
an array of references such as `Array[String]`. A fallback has to catch both.

`takeN` that waits for its elements was changed to start its result with `Chunk.single`, and `1` then `null` became
`List(1, 0)`. `Chunk.single(1)` has the class tag `Int`, and `:+` keeps it. A result that starts from `Chunk.empty` has
the tag of references, and keeps the `null` (https://github.com/zio/zio/pull/11865, closed on 2026-12-31).

`filter` returns the chunk itself when every element passes (https://github.com/zio/zio/pull/11847), so the class tag
stays primitive: `(null +: Chunk[Any](1, 2)).filter(_ => true).toList` gives `List(0, 1, 2)`. We decided not to change
the cause, and to describe the limit in the scaladoc instead (https://github.com/zio/zio/pull/11970, 2027-01-01).

On Scala.js, every chunk is built with the class tag of references. A test that checks the type of an array needs
`TestAspect.exceptJS`.

## `Chunk` stays `Serializable` (2026-12-31)

Libraries such as Spark serialize values with Java serialization, and a `Chunk` can be a field of such a value.
The chunk made by `toPackedByte` wasn't serializable: https://github.com/zio/zio/pull/12073 fixes it.

## The `chunkIterator` of a `Vector` chunk can be read only once (2026-12-28)

`nextAt(index)` ignores the index on a chunk backed by a `Vector`, so an iterator that was used for a scan can't read
the start of the chunk again. Ask for a new `chunkIterator`. `changesWith` lost elements because of this
(https://github.com/zio/zio/pull/11733). Test each loop over a chunk with `Chunk.fromIterable(Vector(...))`.

## A sink that can stop inside a chunk needs a cheap iterator (2027-01-01)

Under `transduce`, such a sink runs again on what is left of the chunk, and asks for a new `chunkIterator` each time.
Some iterators are expensive to create: the one of an `updated` chunk copies the chunk, and the one of a chunk made with
`++`, `:+` or `+:` rebuilds its pieces. With small groups, the time then grows much faster than the chunk.

- https://github.com/zio/zio/pull/11734 brought this to `collectAllUntilZIO`, `foldZIO` and `foreachWhile` in 2.2.0.
  40,000 elements in groups of 10, in a chunk made with `++`: 9 ms with 2.1.28, 87 ms with 2.2.0.
- https://github.com/zio/zio/pull/12162 adds `Chunk#cheapChunkIterator` for this. Benchmark such a sink with
  `transduce`, small groups and a `++` chunk. A plain `run` on array chunks doesn't show the cost.
- **Reading every chunk by index was the wrong first version.** On array chunks of 4,096 `Int`s, with a function that
  returns an `Exit`, `runForeachWhile` lost 30% on Scala 3 and 17% on 2.13. `chunk(i)` allocated 16 bytes more per
  element, which is the size of a boxed `Int`. The benchmark found it after the review, so measure the common case too.
- **A part of an array chunk is as common as an array chunk.** `drop`, `take` and `rechunk` give a `Slice`, which isn't
  its own iterator, but its `chunkIterator` is an array iterator made without a copy. The second version forgot it, and
  a separate reviewer found it. So: the iterator for an array and for a `Slice` of an array, the index for the rest.
- By index isn't always faster: for a chunk with many `updated`, `apply` searches up to 256 changes for each element,
  and one pass is slower than with the iterator. Say it in the description.
- `collectAllWhile`, `dropWhile`, `dropUntil`, their `ZIO` variants and `splitWhere` still use the iterator, as in
  2.1.28.

**The iterator of a part of a packed chunk is too short** (`toPackedByte`, `toPackedInt`, `toPackedLong`):
`sliceIterator` passes a length where an end index is expected. Operators that use the iterator lose elements without an
error. The bug is old, but each operator moved to `chunkIterator` gets it too. Fix by shawjef3:
https://github.com/zio/zio/pull/12114.

## Bit positions overflow close to 2^31 bits (2027-01-02, https://github.com/zio/zio/pull/12195)

A chunk of bits has at most `Int.MaxValue` elements, but the packed element that holds its last bits ends at bit 2^31.

- Don't compute the end of an element (`(n + 1) * bits`, `until * bits`). Use its start and the number of bits that are
  left: `bits min (unpacked.length - start)`. Both always fit in an `Int`.
- `BitChunk#take` computes `index + bits - 1`, which overflows for more than `Int.MaxValue - bits + 1` bits. Not fixed.
  So `drop(a).take(b)` isn't a safe replacement of `slice(a, a + b)` there.
- `drop` and `take` copy a chunk that is 128 levels deep, each time. `slice` doesn't.
- Such a test needs little memory when the chunk is built by doubling (`acc ++ acc`). Compute the values before
  `assertTrue`: a failure that renders 2^26 elements runs out of memory.

## `Iterator#slice` is slow on an array (2026-12-31, https://github.com/zio/zio/pull/12079)

In the Scala 2.13 library (Scala 3 uses it too), `slice(from, until)` on the iterator of an array calls `next()` for
each skipped element, and boxes primitives. `drop(from).take(n)` moves the index in one step. On 2.13, building a chunk
of 4,096 integers from slices of 10 with `builder ++= slice` took 251 µs with `slice` and 17 µs with `drop` and `take`.

- The iterator of a `Vector` overrides `slice`, `drop` and `take`: all of them are fast.
- The iterator of `a ++ b` has no fast `drop`: the iterator of `(a ++ b).slice(from, until)` still reads what is before.
  `drop` and `take` on `a ++ b` go into its two sides instead, so they aren't concerned.
- A slice of a slice must point to the original chunk. Otherwise `drop` runs on the iterator of a slice, which steps.
- Only the generic `ChunkBuilder.make` adds a chunk through its iterator. `ChunkBuilder.Long` copies the array.
- A benchmark that iterates over one class of array hides most of this cost. Mix several classes of chunks, and go
  through a `ChunkBuilder`, to see it.

## Copying a part of a chunk, and long ranges (2026-12-31)

- `chunk.toArray(srcPos, dest, destPos, length)` copies any part of any kind of chunk right since
  https://github.com/zio/zio/pull/11785. Use it instead of a match on the array classes
  (https://github.com/zio/zio/pull/11805).
- To read characters or bytes one by one, `chunk.char(i)` and `chunk.byte(i)` don't box on an array chunk. Copying the
  chunk with `toArray` first tripled the allocation of `hexDecode` (https://github.com/zio/zio/pull/11748).
- A `NumericRange` with more than `Int.MaxValue` elements can't be iterated at all, since its iterator reads `length`.
  An ordinary `Range` such as `0 to Int.MaxValue` can, but its `length` throws: no `sizeHint` for it
  (https://github.com/zio/zio/pull/11819).

## `Chunk#last` is slow on Scala 2.12 (2027-01-02, https://github.com/zio/zio/pull/12133)

`Chunk` doesn't override `last`. On Scala 2.13 and 3 it reads one element, on 2.12 it goes through the whole chunk:
71 µs for 50,000 elements against 0.4 µs. Called for each element of `splitOn`, a test with 12 million characters went
from 8 seconds to more than 2 minutes, on 2.12 only. Use `chunk(chunk.length - 1)`; `lastOption` and `takeRight` are
fine. While `series/2.x` builds for 2.12, time a changed loop there too: our measurement on 2.13 alone missed it.
