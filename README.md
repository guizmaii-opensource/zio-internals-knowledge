# zio-internals-knowledge

What we learned working on the internals of [ZIO](https://github.com/zio/zio) and its ecosystem: how the
runtime really behaves, the mistakes we made and how they were caught, the corrections asked for in review, and the
conventions the maintainers expect.

Read the relevant pages before changing ZIO code, and add to them whenever a review, a test or a benchmark teaches us
something new. Each lesson says what to do, why, and where it came from (PR, review comment or incident), so it can
be checked and, if it turns out wrong, corrected.

## Contents

### Conventions

- [Code style and readability](conventions/code-style.md): naming checks, no double negation, typed sentinels, type
  aliases.
- [Pull requests and git](conventions/pull-requests.md): one concern per PR, drafts first, additive commits, PR
  descriptions.
- [Release notes and announcements](conventions/release-notes.md): steps, style and a template to fill in.
- [Benchmarks](conventions/benchmarks.md): JMH methodology, forks, noise, and benchmarks that measure the wrong
  thing.

### ZIO core

- [Allocation and boxing](zio-core/allocation-and-boxing.md): captured `var`s, by-name arguments, `lazy val`s,
  `Option`, how to check the bytecode.
- [`Exit` and eager evaluation](zio-core/exit-and-eager-evaluation.md): `Exit#flatMap` runs right away, and what that
  breaks.
- [Sentinels](zio-core/sentinels.md): `null` elements, `NoValue`, and where a marker may be used.
- [`Chunk`](zio-core/chunk.md): array chunks, offsets, `private[zio]` classes.
- [STM and locks](zio-core/stm-and-locks.md): `TReentrantLock`, interruption, `acquireRelease`.
- [Scopes and resources](zio-core/scopes.md): `Cached`, `ScopedRef`, which `Scope` an effect gets, closing order.
- [Queues, hubs and concurrency](zio-core/concurrency.md): races found in `Hub`, flaky timing tests.
- [`Schedule`](zio-core/schedule.md).
- [Layer macros](zio-core/layer-macros.md): shared sub-graphs, compile time, when to use `++`.
- [`Cause`](zio-core/cause.md): first-leaf searches, matching `Empty`, stacks, and what #11740's review found.
- [Inlining and bytecode size](zio-core/inlining-and-bytecode-size.md): the 325-byte budget, what makes Scala 3
  matches bigger, and how to measure it.

### ZIO Streams

- [Channels and streams](zio-streams/channels-and-streams.md): `ZChannel` pitfalls, pure loops, `fromReader`,
  error handling without effects.

### ZIO Test

- [zio-test internals](zio-test/zio-test.md): per-test allocations, rendering, lazy messages.

### Build and CI

- [sbt, cross-building and MiMa](build-and-ci/build-and-mima.md).
- [CI and flaky tests](build-and-ci/ci.md).
- [Scala 3.9](build-and-ci/scala-3.9.md): why releases use `-opt` without inlining, moving to 3.9.1, better `for`s.

### Reviews

- [Review log](reviews/review-log.md): review comments we agreed with, one entry each, with the lesson.
- [Past reviews](reviews/past-reviews.md): lessons from maintainer reviews of our PRs, 2023 to 2026, by topic.
- [Maintainer preferences](reviews/maintainer-preferences.md): what each maintainer tends to ask for.
