# Announcing Context-Generic Programming (Early Preview)

CGP's launch post: the paradigm's first public introduction and a plan for 2025, nearly all of it
since done, several items by mechanisms the post did not foresee.

- **URL**: <https://contextgeneric.dev/blog/early-preview-announcement>
- **Source**: [blog/2024-12-19-early-preview-announcement.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/blog/2024-12-19-early-preview-announcement.md)
- **Published**: 19 December 2024, tagged `release`
- **Release**: describes [v0.2.0](../../releases/v0-2-0.md), the version current at launch
- **Status**: Historical

## What it covers

A project announcement with almost no code, in three parts:

- **What CGP is:** context-generic programs that work with any `Self` type, provider traits that
  lift the coherence restrictions, and an expressiveness comparison to OOP patterns such as
  inheritance and mixins, conceding that CGP programs "may look very different from regular Rust
  programs, and appear intimidating to even experienced Rust programmers."
- **The origin story, written down nowhere else:** CGP began around July 2022 while the author
  worked on the [Hermes IBC relayer](https://github.com/informalsystems/hermes) at Informal Systems,
  whose code turned on one monolithic `ChainHandle` trait with dozens of methods. The techniques
  started as blanket implementations used as dependency injection, so generic code required only the
  dependencies it needed, and were extracted into the [Hermes
  SDK](https://github.com/informalsystems/hermes-sdk), which the post offers as evidence the
  approach scales: the two codebases implement the same functionality and look almost nothing alike.
- **A plan for 2025 in eight parts:** finish the book, improve error diagnostics, document the `cgp`
  crate, speak at conferences, improve the macros, build developer tooling, implement extensible
  records and variants, and write more documentation.

It closes with links to its launch discussions on Reddit, Lobsters, and Hacker News.

## How it relates to the knowledge base

- **The origin story** gives the monolithic-trait problem in
  [claims.md](../../communication-strategy/claims.md#monolithic-traits), whose technique is
  [impl-side dependencies](../../cgp/concepts/impl-side-dependencies.md). The Hermes SDK is a
  [legacy resource](https://github.com/contextgeneric/contextgeneric.dev/blob/main/AGENTS.md#legacy-resources)
  that new writing leaves out.
- **The launch discussions** are part of the reception that
  [evidence.md](../../communication-strategy/evidence.md#cgps-reception) summarizes.

## Where it diverges from CGP v0.8.0

The post has no code. Its plan has moved on:

- **Its advice on error diagnostics is wrong today.** It offers a patch to `rustc`
  ([rust#134346](https://github.com/rust-lang/rust/issues/134346),
  [rust#134348](https://github.com/rust-lang/rust/pull/134348)) and a forked compiler for serious CGP
  use. CGP needs no fork: [`cargo-cgp`](../../cargo-cgp/README.md) rewrites the errors outside the
  compiler, with the [`IsProviderFor`](../../cgp/reference/traits/is_provider_for.md) technique from
  v0.4.0.
- **Delivered since:** the introspection and editor checks it wanted, through `cargo-cgp`; the
  [RustLab 2025 talk](rustlab-2025-coherence.md); and extensible records and variants, in the
  [four-part series](extensible-datatypes.md#part-1-builders).
- **Associated `const` items work** since v0.4.0. Const *generic parameters* on a component trait
  remain rejected, for the reason in
  [`#[cgp_component]`](../../cgp/reference/macros/cgp_component.md).
- **The book was not finished.** [patterns-book.md](../patterns-book.md) records its state.

## Maintaining it

Leave the post alone: it records what the project believed in December 2024. The compiler-fork
advice is the one claim that a reader could act on to their cost. Whether to add a dated note that
points to [`cargo-cgp`](../../cargo-cgp/reference/installation.md) is the author's decision.
