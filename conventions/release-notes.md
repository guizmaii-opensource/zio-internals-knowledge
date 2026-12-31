# Release notes and announcements

How we write the notes of a ZIO release, from the ones of [2.2.0](https://github.com/zio/zio/releases/tag/v2.2.0),
which are the model for the next minor releases. A patch release needs only the opening, the list of changes and the
new contributors.

## Style

- **Open with one plain sentence** that says what the release brings, as the earlier releases do: "This release brings
  … to X, Y and Z, and many bug fixes, notably in …". No slogan or catchphrase: it looks unprofessional.
- **Say what changes, not how bad it was.** "With many bug fixes", not "more reliable": earlier maintainers can read
  the second one as criticism.
- **The fixes of other contributors come first,** with their name and a link. Ours come after, in "Also fixed".
- **Credit everyone who worked on a change,** also the person who started a fix that somebody else finished. The author
  of the PR isn't enough: read the authors of its commits and the PRs that it continues.
- **A link for every claim.** Full URLs: GitHub shortens them.
- **No empty lines between bullet points,** in any section. GitHub shows a single newline inside a paragraph of a
  release page as a line break, so write each paragraph and each bullet point on one line.
- **Only measured numbers.** Every "how much faster" comes from a benchmark table in the PR.

## Steps

1. List the merged PRs since the last tag, and read their descriptions, not only their titles. "Release note" and
   "User-visible changes" give the "Behaviour changes" section.
2. Fill in the template below. Leave out the sections that have nothing to say.
3. Performance table: go through **all** the performance PRs. Take what got at least twice as fast in at least one
   case, compute the ratios from the tables of one Scala version, and give a range when the gain depends on the data
   ("1.1× to 6.5×"). Smaller gains go in the "Performance" list only.
4. Count the PRs by type, the contributors (without the bots) and the new contributors. Count again after each name
   that is added: the numbers also appear in the announcements.
5. Read the notes of the last releases once more and compare the tone.
6. Name the minimum versions of Scala.js and Scala Native: at least the ones that ZIO was built with.
7. Before publishing, check that the `publish` job can run: it needs the release event, and a needed job that is
   skipped must not skip it too (https://github.com/zio/zio/pull/12085).
8. Publish, wait for the release CI, then check that the version is on Maven Central. A release on GitHub isn't enough:
   until the version is there, nobody can use it, and MiMa fails in the CI of the other PRs.
9. Announce it only after that.

To edit published notes, start from the live text, because somebody may have changed it on GitHub:

```bash
gh release view vX.Y.Z -R zio/zio --json body --jq .body | tr -d '\r' > notes.md
gh release edit vX.Y.Z -R zio/zio --notes-file notes.md
```

## Template

````markdown
This release brings <main improvements> to <areas>, and many bug fixes, notably in <areas>.

<N> pull requests fix bugs, <N> make ZIO faster, and <N> people contributed.

Thank you all! ❤️

```scala
libraryDependencies += "dev.zio" %% "zio" % "X.Y.Z"
```

> [!IMPORTANT]
> ZIO X.Y.Z is binary compatible with <previous series>, but some behaviour changes. Please read the section "Behaviour changes" below before you upgrade.

## ✨ Highlights

### 🚀 Much faster

| What | How much faster | |
|---|---|---|
| **`Operator`**, in which case | 2.1× to 6.4× | <link> |

These are benchmark results, measured on Scala <version> and <machine>. The gain in your application depends on how much it uses these operators.

A range means that the gain depends on the data. For streams, it depends on the size of the chunks, from 1 to 4,096 elements.

### 🐛 Bug fixes

#### From our contributors

Thank you for finding and fixing these! ❤️

- **`Area`** <what it does now>, by @name in <link>
- **`Area`** <what it does now>, by @name and @name in <link>

#### Also fixed

- **`Area`** <what it does now>: <link>

All the fixes are listed by area in "What's changed", further down.

## 📌 <A change of supported versions or of policy, one section each>

## ⚠️ Behaviour changes

### <Area>

- **`method`** <what it does now>. <link>

## 🩹 Found a bug in X.Y.0?

- **To report it,** open an issue with a small example that shows the bug: <link>
- **To fix it,** open a pull request to the branch `series/X.Y.x`. <what this branch is>
- **Everything else,** such as new features and optimisations, still goes to `series/2.x`.

## 📋 What's changed

### 🎁 New

* <What it does> by @name in <link>

### 🐛 Fixes

Click on an area to see its fixes.

<details>
<summary><b>Area</b></summary>

* <What it does> by @name in <link>

</details>

### ⚡ Performance

* <What it does>: <gain> by @name in <link>

### 🧰 Documentation, tests and CI

<details>
<summary><b>Area</b></summary>

* <What it does> by @name in <link>

</details>

## 🎉 <N> new contributors

Welcome, and thank you!

* @name made their first contribution in <link>

**Full Changelog**: https://github.com/zio/zio/compare/vPREVIOUS...vX.Y.Z
````

## Announcements

Post them once the version is on Maven Central, with the same numbers as the release notes.

- **Tweet:** at most 280 characters, where a link counts for 23 and an emoji for 2. The two or three best numbers, the
  number of bug fixes, a thank you with the number of contributors, and the link.
- **LinkedIn:** one sentence that says what ZIO is, five or six numbers, the bug fixes, what changes for users
  (versions, compatibility), a thank you and the link.
- **Reddit:** a table with the 15 or so most useful rows, a sentence that says these are microbenchmarks, what to know
  before upgrading, and the links (notes, next release, reporting a bug).
