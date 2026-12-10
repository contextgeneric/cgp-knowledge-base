# Sibling projects

The Context-Generic Programming ecosystem is split across several repositories that are developed
together, and this file records where each one lives and which revision of it to read. An agent
working here routinely needs one of them (to verify a claim against another project's source, to
revise a document a change here affects, or to keep a fixture and the prose that describes it in
step), so treat this table as the authoritative list of what exists alongside this repository.

The knowledge base documents these projects rather than duplicating them: `cgp/` and `cargo-cgp/`
each document one member's own subject, so every claim in them is verified against that member's
source; the skills built from this base live in `cgp-skills`; the public website is documented from
this side in `website/`, because a published page may not link back here; and the libraries built
*with* CGP are documented in depth in `projects/`.

| Project | Repository | Branch/tag to read | What it is |
|---|---|---|---|
| `cgp` | <https://github.com/contextgeneric/cgp> | `main` | The CGP library: the proc-macro suite and the runtime crates its expansions target. |
| `cargo-cgp` | <https://github.com/contextgeneric/cargo-cgp> | `main` | CGP's first-class toolchain: the cargo subcommand that makes CGP compile errors readable and expands CGP macros. |
| `cgp-skills` | <https://github.com/contextgeneric/cgp-skills> | `main` | The agent skills for CGP, deployed on their own, the `/cgp` skill among them. |
| `cgp-website` | <https://github.com/contextgeneric/contextgeneric.dev> | `main`, which documents `cgp` v0.8.0 and `cargo-cgp` v0.1.0 | The public website at <https://contextgeneric.dev>: a Docusaurus site holding the docs, tutorials, and blog. Documented in [website/](website/README.md). |
| `hypershell` | <https://github.com/contextgeneric/hypershell> | `main` | A modular type-level DSL for shell-script-like programs, built with CGP. Documented in [projects/hypershell/](projects/hypershell/README.md). |
| `cgp-serde` | <https://github.com/contextgeneric/cgp-serde> | `main` | Serde's `Serialize` and `Deserialize` rebuilt as CGP components. Documented in [projects/cgp-serde/](projects/cgp-serde/README.md). |
| `cgp-examples` | <https://github.com/contextgeneric/cgp-examples> | `main` | Runnable example crates (`builder`, `expression`, `greet`, `transfer`, `web-app`), each documented as a subproject in [projects/cgp-examples/](projects/cgp-examples/README.md), and several the origin of the scenarios in [examples/](examples/README.md). |
| `cgp-crates` | <https://github.com/contextgeneric/cgp-crates> | `main` | The repository for CGP's standalone crates, kept apart from the `cgp` repository: one Cargo workspace with a directory per family of crates, holding the logging backends `cgp-log-tracing`, `cgp-log-log`, and `cgp-log-slog`. Found locally at `../cgp-crates`. Documented in [projects/log/](projects/log/README.md). |
| `cgp-error-*` | <https://github.com/contextgeneric/cgp>, under `crates/standalone/error/` | `main` | The error backends `cgp-error-anyhow`, `cgp-error-eyre`, and `cgp-error-std`: opt-in crates in the `cgp` repository that are not part of the `cgp` crate. Found locally at `../cgp/crates/standalone/error`. Documented in [projects/error/](projects/error/README.md). |
| `cgp-example-profile-picture` | <https://github.com/contextgeneric/cgp-example-profile-picture> | `main` | A single worked tutorial evolving one real application from a monolithic function to a modular CGP design; the origin of [examples/profile-picture.md](examples/profile-picture.md). |
| `cgp-patterns` | <https://github.com/contextgeneric/cgp-patterns> | `main` | *Context-Generic Programming Patterns*, the mdBook published at <https://patterns.contextgeneric.dev>, pinned to `cgp` v0.4.0, with 19 of its 47 planned chapters written. Documented in [website/patterns-book.md](website/patterns-book.md). |
| `cgp-anatomy` | <https://github.com/contextgeneric/cgp-anatomy> | `main` | *The Anatomy of Context-Generic Programming*, a book-length report on CGP and fission-driven development, together with the preserved record of how it was co-authored by the project's author and an LLM: the human draft, the instructions, each AI revision, and the methodology. |

The two example repositories are documented differently. `cgp-examples` has a section under
[projects/cgp-examples/](projects/cgp-examples/README.md), one subproject per crate, because blog
posts cite its crates and agents work on them directly. `cgp-example-profile-picture` has no
directory of its own, and its scenario is documented only as a worked example under
[examples/](examples/README.md). Recording the relationship here keeps each example's provenance
findable. A worked example may build on and link to any project in this table, per
[examples/writing-guide.md](examples/writing-guide.md#building-on-a-sibling-cgp-project). Both
repositories track the same `cgp` version as the library, but a crate in them may still use an older
idiom, so read the project section's note on idioms before copying from one.

Two entries need a note on their names. The website's project name is `cgp-website`, but its
repository is named `contextgeneric.dev`, and a local checkout may carry either name
(`../contextgeneric.dev` or `../cgp-website`). Look for both when locating the checkout, and use the
repository name when writing a link. And
[Hermes SDK](https://github.com/informalsystems/hermes-sdk/), the first real-world adopter of CGP,
is developed outside the contextgeneric organization and is not a sibling: read it as an external
reference, never expect a local checkout of it, and do not edit it.

## Finding a sibling

Look for a sibling in the parent directory first, at `../<project>`. Every project in this list,
including this one, is expected to sit side by side under one parent directory in a local
environment, so `../cgp` is the fastest and most current reference: it reflects uncommitted work
that GitHub does not. When the checkout is absent, fetch the file you need from the repository above
instead, at the revision the table records.

## Reading a sibling versus linking to one

Reading and linking follow different rules, and conflating them is the mistake to avoid. When you
**read** a document or a source file from a sibling, use the branch or tag this table names, so
every project sees the same revision of the others. When you **link** to one from a committed file
here, always write a GitHub URL on the `main` branch
(`https://github.com/contextgeneric/<project>/blob/main/<path>`) rather than a relative
`../<project>/...` path, so the link resolves for a reader who has only this repository checked out.
A bare mention of a checkout's location, like the path `../cgp`, is a filesystem reference rather
than a link and stays relative.

One exception applies to the projects documented under [projects/](projects/README.md). When the
table records a branch other than `main` for one of them, because its current development lives on a
release branch, its documents link to that branch, per
[projects/writing-guide.md](projects/writing-guide.md#a-project-section-documents-its-project-in-depth),
because `main` holds different code from the code they describe.

## Updating a revision

The branch or tag recorded above changes **only on explicit instruction**, such as when a project
cuts an official release the ecosystem should pin, or when a project's current development lives on
a release branch. An entry does *not* otherwise track a
feature branch in progress: work in flight is read from the local sibling checkout, not from a
revision recorded here. The same rule governs the `main` in a cross-project link: update it only
when told to, as part of a release.
