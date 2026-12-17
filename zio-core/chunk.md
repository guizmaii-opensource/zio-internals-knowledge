# `Chunk`

## Array chunks and their offset

`Chunk.fromArray` wraps an array without copying. The wrappers are nine case classes, one per primitive type plus
`AnyRefArray`, all extending `Chunk.Arr`:

```scala
final case class ByteArray(array: Array[Byte], offset: Int, override val length: Int)
```

The chunk is `array[offset until offset + length]`. ZIO itself always builds them with `offset = 0`, and slicing goes
through `Chunk.Slice`, so the `offset` field is non-zero only when someone builds the case class directly.

On `series/2.x`, several `Arr` operations ignore `offset`: `toArray(srcPos, ...)`, `foreach` and `iterator` read from
index 0. Code that pattern-matches on these classes and trusts the other operations inherits the bug: in our PRs,
`hexDecode` (#11748) rejected valid input, and the folds and `foreachWhile` (#11734) read the wrong elements from an
updated chunk, for chunks built with a non-zero offset.

Decisions so far:

- A fix that makes every array chunk operation respect `offset` exists (commit 907806f8e, branch
  `fix/chunk-array-offset`), but #11741 was closed instead: nobody builds these classes directly, and they should not
  be public.
- #11770 makes the nine classes `private[zio]`, on top of the PR that moves ZIO to Scala 3.9.

When you match on an array chunk, use its `offset` (`new String(array, offset, length, charset)`, and
`offset + from` for a `Slice` of one) rather than matching only `offset = 0`, and add a test with a non-zero offset.
A fast path that handles the general case is simpler to review than one for a special value (Kyri, #11731,
[comment](https://github.com/zio/zio/pull/11731#discussion_r4930062654)). Doing so in bf333719c also fixed
`asString` and `IsText` for chunks with a non-zero offset: they used to fall back to `toArray`, which ignores the
offset, and returned the wrong text.

## Restricting visibility: check the ecosystem first

Making a public class `private[zio]` is source-incompatible for anyone who uses it. Before doing it, search the main
ZIO ecosystem libraries (zio-http, zio-json, the sttp ZIO backend, ...) for direct uses: some of them pattern-match on
`Chunk.ByteArray`.

Binary compatibility is a separate question, see [MiMa](../build-and-ci/build-and-mima.md): `private[zio]` is
public in bytecode, so already compiled code keeps working.

## From past reviews

- `Chunk#hashCode` must equal the hash code of any `Seq` with the same elements; test it against a `List` (#10067).
- A specialised override such as `BitChunk*#foreach` needs its own tests, and proof that it is faster (#10257).
