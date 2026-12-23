# Undeclared requirements

A definition that uses an abstract type without importing it, or a provider that lacks a requirement
of its component, is reworded over the `#[use_type]` or `#[uses]` it needs.

**An unimported abstract type (`[CGP-E035]`)** is `Self::Error` without `#[use_type]`, an `E0220`
emitted while the compiler lowers the definition's types. So the detector reads only HIR and trait
definitions, never the item being lowered, and takes the type from the diagnostic's arguments. The
trait to import is the one abstract-type component declaring that name, and a second such trait
makes the import ambiguous, so rustc's error stays.

**An undeclared requirement (`[CGP-E036]`)** comes from a component's `#[extend]` or `#[use_type]`,
which puts a `where` clause on the provider trait, so a provider that does not declare it fails with
an `E0277` on `__Context__`. The detector finds the provider impl holding the caret outside its
method bodies, since a body's errors are not about what the impl declares, and evaluates each clause
in the impl's own `param_env`. The first report per impl is reworded, with the caret moved to the
macro's call site, and the later ones dropped. Each report lists every unmet clause, which the
detector evaluates itself, so the message is the same whichever report arrives first. An abstract
type an `E0220` reports as unimported is collected from the analysis's queue before any of it is
transformed, so the requirement its import satisfies is left out even when the requirement's
`E0277` comes first.

**The two abstract-type paths meet.** A bare `Error` in a provider of a component that imports it is
an `E0425` from name resolution, before anything can say which trait declares it, so the emitter
buffers it untouched. When the `[CGP-E036]` arrives naming an abstract-type component, it converts
the buffered `E0425` into the `[CGP-E035]` report, and leaves that requirement out, since the import
satisfies it too. A bare `Error` without such a requirement keeps rustc's suggestion to import
`std::error::Error`, a known gap
([`error_alias_in_cgp_fn`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_in_cgp_fn.rs),
[`error_alias_in_provider_body`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/error_alias_in_provider_body.rs)).

## Replacing the help on a misspelled `#[use_type]` import

`#[use_type(HasScalarType.Scalr)]` rewrites each bare `Scalr` to `<Self as HasScalarType>::Scalr`,
keeping the alias's span, so name resolution reports an `E0576` there. The header and note are
right, but the help respells the alias, which leaves the import wrong (the
[unresolved imported abstract type](../../../cgp/errors/lowering/unresolved-imported-type.md) class).

The fix runs from the `after_expansion` hook, with the same collect, plan, and rewrite steps as the
wiring-name pass. It takes the `E0576` only when the caret sits in an item a CGP macro generated and
the source writes the name bare, since a path the program qualified itself is respelled where it
stands, so rustc's help is right for it. The type meant is the trait's only associated type, or one
the name is a slip of. When two traits share the name, the compiler's "defined here" note says
which. The header stays the compiler's, without a code
([`lowering/unresolved-imported-type/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering/unresolved-imported-type)).

## Tests

- [`tests/ui/lowering/undeclared-dependency/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering/undeclared-dependency) and
  [`tests/ui/lowering/unresolved-imported-type/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/lowering/unresolved-imported-type):
  the classes, end to end.

## Source

- [`detect/requirement.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/requirement.rs),
  [`detect/unimported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/unimported.rs),
  and [`detect/use_type_misspelling.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/use_type_misspelling.rs):
  the detectors.
- [`emitter/use_type_misspelling.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/use_type_misspelling.rs):
  the pass after name resolution.
