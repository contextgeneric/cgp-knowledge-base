# Reviewing a CGP macro

This document holds the procedure and the rules for the macro review workflow that
[cgp/AGENTS.md](https://github.com/contextgeneric/cgp/blob/main/AGENTS.md#macro-review-workflow)
points to. Review one macro at a time, and continue until no further issue is found.

[Keep the macros simple](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple)
in `cgp` limits what a review may add. A macro checks only what its desugaring needs, in 10 to 20
lines at most, and takes no special cases and no `#[cfg]`. Document any other case instead.

## Orient first

Invoke the `/cgp` skill. Read the macro's [reference document](../reference/README.md), its
implementation documents (the entrypoint, the AST stack, and the functions it drives), and the
`AGENTS.md` files that keep those views in sync. Then read the implementation in
`crates/macros/`, starting from the `cgp-macro-lib` entry and following it into the
`cgp-macro-core` types and helpers. Finally read the tests: the behavioral tests and expansion snapshots in
`cgp-tests`, and the parser corner cases and rejection cases in `cgp-macro-tests`.

## Harden the implementation and its tests

- Fix bugs, and corner cases that the general rule of the macro can cover. Record any other corner
  case as an issue or a limitation, as the base's
  [rules on them](../../AGENTS.md#issues-and-limitations) say, without a test or a fixture.
- Add tests for uncovered corner cases that the macro supports, in the concept target that owns the
  behavior, with a snapshot only in the macro's owning target.
- Verify each test exercises the behavior it claims, and make an assertion where one is possible.
- Merge or remove tests that check the same behavior, and factor common boilerplate into a helper.
- Update the reference and implementation documents and the inline docs when they are inconsistent or
  unclear.

## Scrutinize the macro codegen

Check every area below on every macro, not only the ones that already have a fixture.

- **Attributes:** enumerate them, and see what an unknown one, a duplicate, and a mutually exclusive
  pair do. Reject one with a spanned error where the desugaring would go wrong without the check,
  and document it otherwise.
- **Parsing:** build `syn` nodes with `parse_internal!`, thread `syn::Result`, and report input that
  the desugaring cannot take at the macro's own parse stage.
- **Expansion:** walk the input space for shapes that emit invalid Rust: conflicting impls, an
  unbound or doubly declared generic, an empty expansion, or a generated-name clash. Fix the general
  rule where it is wrong, and document a shape that would need a special case.
- **Generics:** keep the kinds (lifetime, type, const) and the roles (impl generic versus type
  generic) distinct, and bind every parameter that appears in a generated header.
- **Hygiene:** emit every CGP item through an `exports` marker, give generated identifiers the
  double-underscore form, and keep the expansion idempotent.
- **Spans:** re-span a generated item onto its originating token for the compiler's carets, and never
  drag a resolvable reference or a derived name onto a user token's range for the IDE.

Document an accepted input whose expansion fails to compile with the macro, without a `cargo-cgp`
fixture. It is an issue when the desugaring goes wrong on input that the macro has to handle, and a
limitation otherwise. Only a [semantic error](../../cargo-cgp/README.md#what-the-tool-is-for), where
each definition compiles by itself, becomes a fixture, with its class in the
[error catalog](../errors/README.md).

## Keep every view in sync and verify

- Update the reference document's Expansion, the implementation document's Pipeline and Generated
  items, the affected snapshots, and the `/cgp` skill in the same change.
- Run the format, clippy, and test checks for the affected crates, and review every snapshot diff.
- Confirm a green suite before considering the review done.

## Ask when in doubt

Surface a question when the intended behavior, a corner case's correct outcome, or a design choice is
unclear. A wrong assumption baked into the source, tests, and four documentation views is expensive to
unwind.
