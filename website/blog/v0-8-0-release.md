# CGP v0.8.0 - cargo-cgp, new documentation, and namespaces

The release announcement opens with cargo-cgp diagnostics and the expanded documentation
and optional agent support, then develops namespace wiring and migration from v0.7.0.

- **URL**: <https://contextgeneric.dev/blog/v0.8.0-release>
- **Source**:
  [blog/2026-11-18-v0.8.0-release.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/blog/2026-11-18-v0.8.0-release.md)
- **Dated**: 18 November 2026, the release day, in the filename
- **Tags**: `release`, `deepdive`
- **Status**: Historical. It was published on 18 November 2026, after the author read it; by the
  author's choice, it has no discussion-links section
- **Revised after publication**: on 18 November 2026, at the author's request, for plainer points,
  explanations restored from the original draft, and links where the prose first names a construct
- **How it was made**: revision of a human-written draft by an agent; the footnote links the
  disclosure's blog-post section
- **Documents**: [releases/v0-8-0.md](../../releases/v0-8-0.md)

## What it covers

The post opens with cargo-cgp and the new documentation, in short sections for a reader who will
skip the walkthrough. Its main part is on namespaces: a social-media application grows from coarse
manager traits to nine flat wiring entries, whose repetition namespaces then remove. Defaults,
smaller improvements, and the migration from v0.7.0 follow.

- **Current source:** the [social-media example](../../examples/social-media-app.md), the [`web-app`
  record](../../projects/cgp-examples/web-app/README.md), and
  [namespaces](../../cgp/concepts/namespaces.md).
- **Its context shapes:** the diagnostic example wires a value context, `Rectangle`, and the
  walkthrough wires application contexts, and says so.
- **Its old listings are labelled.** The preset, attribute-separator, and `derive_delegate:`
  listings are v0.7.0 input, and the `???` keys and the nested helper macro are pseudocode.

## Where it diverges from current CGP

- **Its implicit arguments still compile.** The owned ones it shows are `f64`, which is `Copy`, as
  [v0.9.0](../../releases/v0-9-0.md) requires of a bare owned argument.

## Maintaining it

The post is published, so it changes only at the author's request, under the [rule on published
posts](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#blog-posts). A
requested revision keeps these:

- **The order the author asked for:** cargo-cgp and the documentation stay ahead of the namespace
  walkthrough.
- **The namespace argument:** from useful provider separation, to its wiring cost, to namespaces.
  The author's account of the diagnostic, documentation, and wiring problems stays where it
  motivates each part.
- **The heading IDs** that the web-app project pages link: `an-example-social-media-web-app`,
  `fine-grained-traits`, `introducing-cgp-namespaces-and-paths`, and `default-implementations`.
- **The slug.**

**The code is compiled** in the website's
[`v0_8_0_release.rs`](https://github.com/contextgeneric/contextgeneric.dev/blob/main/example-code-v0-8/tests/blog/v0_8_0_release.rs),
which supplies the types and bodies that the page leaves out. The missing-height program is a
fixture under `tests/compile_fail/blog/`, and both quoted diagnostics come from it.
