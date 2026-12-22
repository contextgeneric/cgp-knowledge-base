# Release notes

The Release notes category lists what each official release of `cgp`, `cargo-cgp`, `cgp-serde`, and
Hypershell changed, in one dated page per release; a new page is drafted before its release and
publishes with it.

- **URL:** <https://contextgeneric.dev/docs/release-notes/>
- **Source:** [docs/release-notes/](https://github.com/contextgeneric/contextgeneric.dev/tree/main/docs/release-notes)
- **Written from:** the source document of each release, below
- **Status:** Historical: each page is correct about its own release and does not track the library
- **How they were made:** written by an agent, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), to [the release-notes
  guide](../writing-guides/release-notes.md)

## The pages

Each page restates one source document, which holds the facts the page gives and the finer detail it
leaves out:

| Page | Source document |
|---|---|
| `cgp/` v0.8.0 | [releases/v0-8-0.md](../../releases/v0-8-0.md) |
| `cgp/` v0.7.0 | [releases/v0-7-0.md](../../releases/v0-7-0.md) |
| `cgp/` v0.6.1 | [releases/v0-6-1.md](../../releases/v0-6-1.md) |
| `cgp/` v0.6.0 | [releases/v0-6-0.md](../../releases/v0-6-0.md) |
| `cgp/` v0.5.0 | [releases/v0-5-0.md](../../releases/v0-5-0.md) |
| `cgp/` v0.4.2 | [releases/v0-4-2.md](../../releases/v0-4-2.md) |
| `cgp/` v0.4.1 | [releases/v0-4-1.md](../../releases/v0-4-1.md) |
| `cgp/` v0.4.0 | [releases/v0-4-0.md](../../releases/v0-4-0.md) |
| `cgp/` v0.3.1 | [releases/v0-3-1.md](../../releases/v0-3-1.md) |
| `cgp/` v0.3.0 | [releases/v0-3-0.md](../../releases/v0-3-0.md) |
| `cgp/` v0.2.0 | [releases/v0-2-0.md](../../releases/v0-2-0.md) |
| `cgp/` v0.1.0 | [releases/v0-1-0.md](../../releases/v0-1-0.md) |
| `cargo-cgp/` v0.1.0 | the [cargo-cgp/](../../cargo-cgp/README.md) section, since it is the tool's first release |
| `cgp-serde/` v0.3.0 | [projects/cgp-serde/releases.md](../../projects/cgp-serde/releases.md#v030) |
| `cgp-serde/` v0.2.0 | [projects/cgp-serde/releases.md](../../projects/cgp-serde/releases.md#v020) |
| `cgp-serde/` v0.1.0 | [projects/cgp-serde/releases.md](../../projects/cgp-serde/releases.md#v010) |
| `hypershell/` v0.2.0 | [projects/hypershell/releases.md](../../projects/hypershell/releases.md#v020) |
| `hypershell/` v0.1.0 | [projects/hypershell/releases.md](../../projects/hypershell/releases.md#v010) |

## What to keep

- **Correct a page only where it misstates its own release.** A later change goes on the later
  release's page.
- **The dates are crates.io's publish dates.** They differ from the tag's by a day for `cgp` v0.1.0
  and v0.4.1.
- **Some links are missing on purpose.** The v0.1.0 page links its tag, since no earlier tag exists.
  The `cgp` v0.2.0 and v0.3.1 and `cgp-serde` v0.2.0 pages link no post, since none exists, and the
  v0.4.2 page links the first post of its series.
- **The index's versioning statement rests on checked diffs:** the patch releases v0.3.1, v0.4.1,
  v0.4.2, and v0.6.1, and every minor release from v0.2.0. Its paragraph on `cgp-serde` and
  Hypershell rests on each release's `cgp` requirement, and on a probe in which `cgp-serde` 0.2.0
  fails to compile when wired through `cgp` 0.6.

## Checks

- **Add a page and a row above for each new release,** as [Adding a release
  document](../../releases/README.md#adding-a-release-document) describes, and name the newest
  release on the index.

## What is owed

- **The `cgp` v0.9.0 page,** from [releases/v0-9-0.md](../../releases/v0-9-0.md).
