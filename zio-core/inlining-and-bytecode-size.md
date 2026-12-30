# Inlining and bytecode size

HotSpot inlines a hot method into its caller only while its bytecode is at most `FreqInlineSize` (325 bytes), and a
method called from a cold call site only under `MaxInlineSize` (35 bytes). A hot loop such as `Cause#isInterruptedOnly`
or `Cause.firstLeaf` that goes over 325 bytes costs a call per use instead of being compiled into its caller: on
#11740, `isInterruptedOnly` on a single `Interrupt` ran at 593M ops/s on Scala 3 and 2,040M on 2.13, for the same
source, only because Scala 3 compiled the loop to 335 bytes and 2.13 to 320.

## Measure the size on Scala 2.13 and on Scala 3

The same source compiles to different sizes, in either direction: on #11740 one loop was 320 bytes on 2.13 and 335 on
Scala 3, another about 970 on 2.13 and 690 on Scala 3. Check every hot method that changes on both versions, and
keep a margin under 325: a later edit of a few lines can push it over and lose the inlining without any test failing.

- Size of a method: the offset of its last instruction plus that instruction's length (`javap -c -p`; a `@tailrec`
  loop ends with a 3-byte `goto`, so "last offset + 1" is 2 bytes short).
- Inlining decision: run one JMH fork with
  `-jvmArgsAppend -XX:+UnlockDiagnosticVMOptions -jvmArgsAppend -XX:+PrintInlining` and grep the log for the method:
  "inline (hot)" or "hot method too big". It also prints the exact size.
- To print only the trees that matter, scope it per method:
  `-jvmArgsAppend "-XX:+UnlockDiagnosticVMOptions -XX:CompileCommand=PrintInlining,zio.Chunk$AnyRefArray::mapChunk"`,
  plus the JMH stub (`*Benchmark_method_jmhTest::method_avgt_jmhStub`) for the call site. The JVM echoes a
  `CompileCommand:` line when it accepts the option. A branch that never runs is pruned before the size check: on
  #11785 the `slice` branch of `Arr.mapChunk` (81 bytes on Scala 3) never appeared in the inlined tree.
- To compare many shapes quickly, copy the classes involved into a standalone file and compile it with scala-cli for
  each version (`scala-cli compile --server=false -S 3.3.7 Model.scala -d out`). On #11740 a 30-line model of the
  `Cause` tree reproduced the real sizes to the byte, without touching the worktree while a benchmark ran.

## What makes a Scala 3 match bigger

- **Constructor patterns call `unapply`.** For `case Then(left, right) =>` Scala 3 emits
  `getstatic Then$.MODULE$`, `invokevirtual Then$.unapply` (which returns its argument), then `_1()` and `_2()` on the
  result, plus two extra local copies per bound variable. 2.13 calls `left()` and `right()` on the cast value. The JIT
  removes the call once the method is inlined, so it allocates nothing and costs no time by itself, but it adds about
  8 to 15 bytes per pattern. Every Scala 3 version does it. 3.7.4, 3.8.1,
  3.10.1, 3.10.2-RC4 and the nightly of 2026-12-29 emit 5 more bytes than 3.3.9, 3.8.4 and 3.9.0. In a hot method
  near the budget, write a type pattern and read the fields: `case node: Then[_] => val left = node.left`. On #11740
  that took the `isInterruptedOnly` loop from 335 to 286 bytes on Scala 3 (316 on 2.13), and made it 1.1x to 3.4x
  faster on Scala 3 with no loss on 2.13. Jules reported it on 2026-12-29:
  https://github.com/scala/scala3/issues/27949.
  https://github.com/scala/scala3/pull/27965 (open on 2026-12-31) removes the call when the scrutinee was cast by a type
  test: a loop over seven cases like those of `Cause` goes from 438 to 378 bytes. In the version of 2026-12-30, the
  call stays when the scrutinee is a parameter or a `val` that already has the case class type. ZIO has to be compiled
  with a version that has the fix to profit from it, so keep the type patterns in hot methods until then.
- **Alternatives of nested patterns are expanded one by one.** `case Then(_: Fail[_] | _: Die, _) | Then(_, ...) | ...`
  repeats the `Then` test, the field read and the leaf tests for each alternative, and the later cases repeat them
  again: the loop grew to about 510 bytes on Scala 3 and 690 on 2.13.
- **Boolean extractors and nested matches add calls and flags.** Named extractors (`case Then(left @ HasSubCauses(),
  right)`) read well but cost a module load and a call per use; 2.13 also keeps a flag per extractor and re-reads the
  fields in every case. Spread over five cases per node, they took the loop to about 610 bytes on 2.13.

## What does not shrink the method

- **A `while` loop instead of `@tailrec`.** `@tailrec` already compiles to a jump back to the start of the method; a
  `while` loop with `var`s and `return`s for the early exits was 22 to 24 bytes bigger.
- **A mutable stack.** An `ArrayDeque` created up front saves 14 to 20 bytes but allocates its array on every call; one
  created on the first push needs `null` checks that cost the bytes back. A `List` allocates only when it pushes.
- **Popping with `case head :: tail`.** Bigger than `isEmpty`/`head`/`tail` on both versions.

## Merging cases moves the cost, it does not remove it

Matching `Then` and `Both` in one case (`case _: Then[_] | _: Both[_]`) and reading the children through helpers that
test the type again (`leftOf`/`rightOf`) shrank the loop well under the budget (242 bytes on Scala 3) and was inlined
everywhere. But the second type test stays when both node types reach the same code, which the JIT cannot fold on mixed
inputs: 15% to 25% slower on the mixed and left-nested benchmarks, on both versions. Prefer separate cases that know
their exact type.

## Once the method fits, the style is free

With the same structure under the budget, nested pattern matches and `if` chains measured the same (within noise on
every benchmark). Choose for readability, then check the size.

## Helpers of one method belong inside it

A helper used by a single method (`isLeafOf` and `stackFor` of `Cause.firstLeaf`) is better as a local `def`: the
compiler lifts it into a private method of the enclosing class, with the values it captures (`kind`) as extra
parameters, so nothing is allocated as long as it is only called, never passed as a function. Measured in #11740
(8ab67e619): each helper kept its size, the `@tailrec` loop shrank on 2.13 (278 to 264 bytes) and kept 266 on Scala 3,
and the outer method that starts the loop costs 10 to 13 bytes and is inlined. `-XX:+PrintInlining` showed everything
inlined into the callers, and the A/B against the previous commit, on both versions, stayed within -6% to +3%, the
variation between rounds. The budget is per method: HotSpot applies `FreqInlineSize` to each callee on its own.
