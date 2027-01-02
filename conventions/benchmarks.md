# Benchmarks

ZIO's benchmarks live in `benchmarks/` and run with sbt-jmh:

```bash
sbt --client "benchmarks/Jmh/run -f 3 -wi 3 -w 2s -i 4 -r 2s -rf json -rff out.json zio.SomeBenchmark.method"
```

## Use at least 3 forks for any number you publish

One fork is one JVM, and one JVM can land on a lucky or unlucky JIT decision. Twice a single-fork result reversed when
re-measured:

| PR | One fork | Three forks |
|---|---|---|
| #11748 `utf16Decode` | 48% slower | 15% faster |
| #11732 `tapSink` | 13% slower | no difference |

Both single-fork flukes passed the "error bars don't overlap" test, so that test alone does not protect you. Measure
headline numbers, and every slowdown, with 3 forks before a PR is marked ready.

## Make sure every run does the same work

`StreamHandoffBenchmark.bufferSliding` first used `bufferSliding(16)`. A sliding buffer drops elements when the
consumer falls behind, so how many elements each run processed depended on timing. The PR showed +14% to +24%; with
a buffer large enough to hold every element, the difference disappeared. The description had to be corrected.

Check, for each benchmark:

- that it processes a fixed amount of work (no dropping, no sampling, no early exit that depends on timing);
- that the code under test runs at all: a review of ZIO's benchmarks found a `copyToArray` benchmark that copied
  nothing, `ConcurrentWeakHashSet` lookups that always missed, and a `TReentrantLock` benchmark that created a new
  lock per invocation (#11715, #11717, #11718, #11719);
- that the parameter means what its name says (`chunkSize` in a benchmark that `rechunk(1)`s measures the same thing
  at every size);
- that the result is consumed (return it, or use a `Blackhole`).

## Make sure the benchmark exercises the changed path

A fold benchmark whose function returns `ZIO.succeed(...)` spends its time in that per-element `flatMap`, so a change
that speeds up the `Exit` path does not show. Benchmark both shapes when the change targets one of them (#11734).

A benchmark that polls to know when fibers wait measures the polling too. `SemaphoreInterruptBenchmark` polled
`Semaphore#awaiting`, which walks the queue on `series/2.x`: with 5,000 waiters most of the time went there, and the
"50 times faster" it reported wasn't about interruption. Wait on the fibers instead
(`fiber.status.repeatUntil(_.isSuspended)`), and be suspicious of a huge gain (2026-12-28,
https://github.com/zio/zio/pull/11872).

## Compare like with like

- Run the base branch and the PR back to back, on the same machine, with the same JMH settings. To benchmark the base
  branch with a benchmark the PR adds, copy the benchmark file into a base checkout.
- Alternate the variants in one script (A, B, A, B), with the same settings, and compare runs from the same script.
  Two runs taken at different times can differ by more than the change: on #11740 a single comparison showed a 10%
  loss that an alternating rerun turned into 808.7M against 809.5M ops/s, and a large result in either direction
  deserves the same rerun before it decides anything.
- Run one JMH at a time, and don't compile or run tests while it runs: a concurrent sbt build or an IDE's auto-build
  skews the numbers.
- Some benchmarks need a bigger thread stack (`-Xss16m`) for their stack-unsafe variants; otherwise they crash
  rather than measure.

## Benchmark on Scala 3 as well as 2.13

`sbt --client "++3.3.9 benchmarks/Jmh/run ..."` runs the benchmarks on Scala 3. Results can differ a lot between the
two: on #11740 the same `isInterruptedOnly` was inlined on 2.13 and not on Scala 3, which compiled it 15 bytes bigger,
and ran 3.4x slower there. A change measured only on 2.13 can win there and lose on Scala 3, or the reverse. Run the
alternating A/B on both versions whenever the change touches a hot method (see
[inlining and bytecode size](../zio-core/inlining-and-bytecode-size.md)).

## Restart the sbt server during long runs

An sbt server that runs JMH and compiles for hours runs out of heap ("java.lang.OutOfMemoryError: Java heap space",
"sbt server disconnected"): it happened twice in the A/B runs of #11740, each time losing a run. In a script that runs
many benchmarks, call `sbt --client shutdown` between blocks (for example before switching Scala version), and check
each run's exit status instead of trusting the summary.

Before a long A/B, compile each version the way the script will (`++3.3.9 benchmarks/Jmh/compile` with the base
sources in place), and have the script log each run's exit status and result count. On #11733 every base run of a
two-hour comparison failed to compile, and only the PR side produced results: in zsh, `$MB:streams/...` reads `:s`
as a history modifier and mangles the path, so the base sources were never in place. Write `${MB}` when a
variable is followed by `:`.

## Look at the forks before explaining a small difference

A difference of a few percent can come from two or three slow forks rather than from the change. On #11785,
`mapStringChunk` measured 9% slower on Scala 3 in a two-round A/B with 3 forks each: two of the PR's forks ran at
8,078 and 8,561 ns/op, while the base's ranged from 6,607 to 7,249. A rerun with 20 forks per side, in four
alternating rounds of 5, gave medians of 6,851 and 7,023 ns/op (+2.5%, not significant: a permutation test gives
p = 0.12) and means 0.5% apart, and this time the base had the slow forks (8,046, 7,528, 7,434). `PrintInlining`
showed the same inlining decisions on both sides.

Before explaining a difference under about 10%, read the per-fork means (`primaryMetric.rawData` in the JMH JSON). If
a few forks carry it, rerun with 15 to 20 forks per side and compare the medians.

Look inside the forks too. For https://github.com/zio/zio/pull/12186, `interleave` seemed 20% slower. In one round its
iterations ran from 5.3 to 11.8 ops/s within a fork, and in the other from 11.8 to 12.2, like the base: something else
used the machine during the first round. Repeat the whole job, and don't just drop the bad round.

## Keep the machine quiet for the whole run

Other work on the machine during a round makes that round slower and widens its error bars. On #11734, the last
Scala 2.13 round of the PR ran while several git worktrees were being checked out: `runFoldWhileZIO` at chunk
size 16 measured 237 ops/s against 315 in the first round, and its row became "within noise". Hold the machine for
the whole A/B (builds, checkouts and other benchmarks wait), and when a round was disturbed anyway, say so next to the
numbers or rerun it.

## Report honestly

- Mark a change "within noise" when the error bars overlap, and say so in the table.
- Report slowdowns, with what was tried to explain them, instead of leaving them out.
- A benchmark that hangs is a finding, not an annoyance: the `Hub` benchmark that hung on #11746 exposed a lost-wakeup
  race (see [concurrency](../zio-core/concurrency.md)).

## Attach the numbers

Attach the JMH JSON results to the PR; hearnadam reads them with jmh.morethan.io (#9407). Performance PRs without
numbers get closed until they have some (#9482, #9589).

## Small rules from the 2026-12-20 fix round

- Before claiming an allocation gain, check the base's B/op: the JIT can already remove the allocation. `Cause#find`
  measured 40 -> 40 B/op because `lift`'s `Option` never reached the heap on `series/2.x`.
- When a fix changes what a `@Param` value builds, rename the value (`LinkedQueue` -> `LinkedQueueNoMetric`, #11718),
  so old and new results can't be compared by mistake.
- Record the full JMH command line, JDK and machine with every measurement you might publish, even a quick one. The
  settings of a table in #11717 could only be recovered from old session notes.
- A class's `@Fork`/`@Warmup` annotations and the settings a description states must agree; when they differ, pass
  the stated settings on the command line and say so.

## Isolate each change of a PR that a benchmark slows down

A pattern that repeats in two separate measurements is not noise, even when some of its rows are within the error
bars. #11730's `bufferSliding` was faster at chunk size 1 and slower at 16 and 4,096 twice in a row. To find the cause,
benchmark the PR against the PR with one change reverted (a local commit, never pushed), on the slow benchmark only,
with 3 rounds. There it showed that one change caused both effects: allocating the `bufferSignal` producer's promise on
demand made `bufferSliding` 9% faster at chunk size 1 and 9% to 13% slower at 16 and 4,096. That is surprising,
because `bufferSliding` rechunks to single elements, so the producer runs the same number of times at every chunk size.
The cause was not found; the change was reverted (21cb2d2f4), since larger chunks are the common case.

Removing an effect step from a per-element loop is not always faster: it can change how two fibers interleave, and
the result can depend on what runs upstream. Measure each such change on its own before keeping it.

## Read the unit and the class before reading a change

- Write the unit in the header of every result column of a table, for example `This PR (ops/s)`. A sentence next to the
  table isn't enough.
- A summary script must read `scoreUnit`: for `ns/op` (average time), lower is better, so a higher score is a slowdown
  only for `ops/s`. A script that treated every score as throughput reported `ChunkCreationBenchmarks.chunkCreate02`
  as 21% slower when it was 21% faster (#11821).
- Key results by class and method, not by method alone: `ChunkFlatMapBenchmarks.flatMap` and
  `MixedChunkBenchmarks.flatMap` were averaged together and read as a 14% slowdown (#11822).
- When one benchmark moves a lot and another that does the same work does not, compare the two before claiming a gain:
  `ChunkFlatMapBenchmarks.flatMap` went from 10.7 to 5.8 µs, the time `MixedChunkBenchmarks.flatMapMaterialized`
  already had on the base. That was a JIT outlier of one benchmark on the base, not a faster `flatMap`.

## Benchmark timeouts with and without another deadline (2026-12-26)

`ScheduledThreadPoolExecutor` wakes its thread when a new task becomes the first of its queue. A benchmark whose
deadline is the only one pays for that each time; an application usually has an earlier one pending. It changes which
version wins, so measure both.

## `-jvmArgsAppend` replaces the one of the annotation (2026-12-30)

JMH doesn't add the flag to `@Fork(jvmArgsAppend = ...)`, it replaces it: a benchmark that needs `-Xss16m` then
overflows its stack. Use `-jvmArgsPrepend` on the command line (khajavi,
https://github.com/zio/zio/pull/11715#pullrequestreview-6546067651).

## A disturbed run (2026-12-29)

Look at the raw iterations before reading the table. On https://github.com/zio/zio/pull/11806, one run had iterations
that fell from 19,000 to 3,897 ops/s, and the table showed -8.6% "(within noise)". Measure again: don't drop the run,
and don't conclude from it either.

## Comparing with a competing implementation (2026-12-30, https://github.com/zio/zio/pull/12031)

- Run all the benchmarks of the PR that made the current version, not only the ones of the new PR (Jules). For
  `Semaphore`, that includes many fibers that compete for few permits: the author hadn't measured it.
- Also measure the case where nobody waits. With 4 fibers and 8 permits, the new `Semaphore` was 20% slower on 2.13,
  while most other cases were faster. Padding the counter changed nothing, so it isn't false sharing.
- That slow case reuses one empty effect. With one effect per call, or with work inside the permit, no slowdown was
  clear. On an M2 Pro, the author measured the same case 22% faster: on Apple silicon most CAS attempts fail there, so
  small timing changes move the result both ways. Don't decide on such a case alone: add one effect per call, and work
  inside the permit.
- Measure with as many permits as fibers too, not only with few permits (Jules). With 64 fibers and 64 or 1,000 permits,
  the new `Semaphore` was 3% to 6% slower. Most rows were within noise, but they all went the same way.

For anything that hands out permits, measure these cases before drawing a conclusion (Jules, 2026-12-30): few permits
for many fibers, thousands of waiting fibers, and as many permits as fibers with many of both. Then report every
measured case, also the ones that show nothing.

## Before and after queueing a benchmark (2026-12-31)

- List what the regex matches (`-l`) before queueing: a regex that matches nothing, or one class too many, costs a whole
  night.
- Look at the single iterations, not only at the average. Compare runs that are warmed up: a first iteration that is far
  from the others means that the warm-up is too short.
- Don't start the benchmark of a change before its separate review is done. Three benchmarks of
  https://github.com/zio/zio/pull/12044 had to be stopped, since each review found a bug in the version they measured.

## Check that the benchmark's data is the case you name (2026-12-31, #11989)

`flattenMixedChunks` was meant to start with a chunk of primitives, but its first element had the other class tag. So
the base took the same path as the PR, and the published numbers were about something else. For a benchmark on "A then
B", check the first element, and check in a test or a log that the base and the PR give the different results you
expect.

## A gain must show in what a user runs (2026-12-31)

https://github.com/zio/zio/pull/11745 made `TestRandom.nextInt` 50% faster, but `Gen.listOfN(1000)(Gen.int)` didn't
change. Jules agreed to close it: 4 to 5 ns per value weren't worth the same edit in 15 methods. Measure a case that a
user sees next to the small one, before writing the rest of the PR.

## A base that changes from one JVM to the next (2026-12-31, https://github.com/zio/zio/pull/11748)

`utf16Encode` on `series/2.x` ran at about 1,250 to 1,890 runs/s, depending on the JVM process. Look at each fork: a
wide ± can be two speeds, not noise. Running both sides with `-XX:CompileCommand=dontinline,<class>::<method>` on the
JDK loop turned a loss of about 10% into a gain of 8%. This suggests that the difference is in the inlining, and
doesn't prove it.

Never let a short measurement run next to a build.

## `unsafeRun` runs on the thread of JMH (2027-01-02, https://github.com/zio/zio/pull/12169)

`BenchmarkUtil.unsafeRun` starts the effect on the calling thread, which isn't a `ZScheduler` worker. The effect stays
there until it suspends, moves to another executor or yields after 10,240 operations. So a change that only acts on a
worker, such as `Blocking.signalBlocking()`, does nothing in the benchmark and looks free. For code that depends on the
thread, start with `ZIO.yieldNow *>`, and add a benchmark with many fibers.

A result that is exactly as fast as the base can mean that the changed code didn't run.
