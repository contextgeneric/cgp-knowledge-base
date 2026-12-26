# Undeclared requirements

The error of a definition that lacks an abstract type's import, or of a provider that lacks a
requirement of its component, is reworded over the `#[use_type]` or `#[uses]` it needs.

**An unimported abstract type (`[CGP-E035]`)** is `Self::Error` without `#[use_type]`, an `E0220`
emitted while the compiler lowers the definition's types. So the readers use only HIR and trait
definitions, never the item being lowered, and the stage takes the type from the diagnostic's
arguments. The trait to import is the one abstract-type component declaring that name. A second such
trait makes the import ambiguous, so rustc's error stays. The help writes that trait by
[the module's own name for it](undeclared-traits.md), or else by that of its declaration
(`tests/ui/lowering/undeclared-dependency/self_type_reexported_trait.rs`). The error stays too
for a use outside a method and for a context that the provider names itself
(`tests/ui/lowering/undeclared-dependency/self_error_outside_methods.rs`,
`tests/ui/lowering/undeclared-dependency/self_error_explicit_context.rs`).

**An undeclared requirement (`[CGP-E036]`)** comes from a component's `#[extend]`, `#[use_type]`,
supertrait, or `where` clause, which each put a bound on the provider trait. A provider that does
not declare it fails with an `E0277` on `__Context__`. The decision finds the provider impl holding
the caret outside its method bodies, since a body's errors are not about what the impl declares. It
evaluates each clause in the impl's own `param_env`. The first report per impl is reworded, with the
caret moved to the macro's call site, and the later ones dropped, whatever bound they are about
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_other_bound.rs`). Each
report lists every unmet clause, which the tool evaluates itself, so the message is the same
whichever report arrives first. The provider trait and each required trait have the module's own
name for them
(`tests/ui/lowering/undeclared-dependency/undeclared_requirements_under_imported_names.rs`). A
requirement that the module does not import is written as the compiler prints it, so a trait of
another crate has its public name there, which the program can import
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_reexported_names.rs`). An abstract
type that an `E0220` reports as unimported is collected from the analysis's queue before any of it
is transformed. The requirement that its import satisfies is therefore left out even when the
requirement's `E0277` comes first. The collected type counts for its own provider alone, so another
provider that lacks the same requirement still gets its report
(`tests/ui/lowering/undeclared-dependency/abstract_type_used_by_one_provider.rs`).

**The report lists the requirements in the order of the provider trait.** The bounds of the
component's `where` clause come first there, then its supertraits, the bounds of `#[extend]`, and
those of `#[use_type]`. Two flaws in the list are known. A trait that the component requires in two
places is listed twice
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_order.rs`). A requirement over
every lifetime is listed beside the others without its `for<'b>`, so the help names a lifetime that
the provider does not declare
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_every_lifetime.rs`).

**The two abstract-type paths meet.** A bare `Error` in a provider of a component that imports it is
an `E0425` from name resolution, before anything can say which trait declares it. The emitter
therefore buffers it untouched. When the `[CGP-E036]` arrives naming an abstract-type component, the
emitter converts the buffered `E0425` into the `[CGP-E035]` report. It leaves that requirement out,
since the import satisfies it too. It converts only an `E0425` that names the required type, so
another undeclared type in the provider keeps its error
(`tests/ui/lowering/undeclared-dependency/error_alias_beside_undeclared_type.rs`).

**Two bare uses keep rustc's suggestion to import `std::error::Error`,** a known gap. In one, no
requirement names the type (`tests/ui/lowering/undeclared-dependency/error_alias_in_cgp_fn.rs`,
`tests/ui/lowering/undeclared-dependency/error_alias_in_provider_body.rs`). In the other, the
provider writes `Self::Error` as well. Its `E0220` already explains the requirement, so the emitter
does not search the buffer
(`tests/ui/lowering/undeclared-dependency/error_alias_beside_self_error.rs`).

**A place is its bytes in the source.** Two calls of one macro therefore share each place that the
macro writes. The errors on two providers written that way count as one mistake: the first to arrive
is reported, for the first provider, and the other is dropped as a repeat. Under threads,
[either can arrive first](../emitter/order.md)
(`tests/ui/lowering/undeclared-dependency/self_error_by_two_macro_calls.rs`,
`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`).

## Misspelled imports

`#[use_type(HasScalarType.Scalr)]` rewrites each bare `Scalr` to `<Self as HasScalarType>::Scalr`,
keeping the alias's span, so name resolution reports an `E0576` there. The header and note are
right, but the help respells the alias, which leaves the import wrong (the
[unresolved imported abstract type](../../../cgp/errors/lowering/unresolved-imported-type.md) class).

The fix runs from the `after_expansion` hook, with the same collect, plan, and rewrite steps as
[the wiring-name pass](wiring-names.md). It takes the `E0576` only when the caret sits in a method
of an item a CGP macro generated and the source writes the name bare. A path that the program
qualified itself is respelled where it stands, so rustc's help is right for it. A macro of the
program can write such a path around a name from its call. So a `#[use_type]` before the caret also
has to name the type
(`tests/ui/lowering/unresolved-imported-type/qualified_path_unknown_assoc_by_macro.rs`). The type
meant is the trait's only associated type, or one that the name misspells. When two traits share the
name, the compiler's "defined here" note says which. The trait is found by the name of its
declaration, so one that the program knows by another name, from an import or a re-export, keeps the
compiler's help
(`tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_reexported_trait.rs`). The
header stays the compiler's, without a code.

**Only the types that a trait names count.** The compiler gives a trait [a type without a
name](../panic-hazards.md#asking-an-item-without-a-name) for each method that returns an
`impl Trait`, which the reader of a trait's types leaves out
(`tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_beside_returned_impl.rs`).

The decisions [ask the compiler through facts](../architecture.md#the-compilers-context). An
`E0220` arrives while the compiler works out the definition, so the facts that its decision asks are
answered from the program's source and from other definitions.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-undeclared-requirements/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-undeclared-requirements/tests):
  each mistake's wording, the help on a misspelled import, and the rustc phrasing that names it. The
  decisions run over a program given as lists, and the stages over a diagnostic and a buffer of the
  test's own.
- [`cargo-cgp-rustc-undeclared-requirements/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-undeclared-requirements/tests):
  what the compiler answers about a definition, a component's requirements, and a trait's types.
- `tests/ui/lowering/undeclared-dependency/` and `tests/ui/lowering/unresolved-imported-type/`: the
  classes, end to end.

## Source

- [`cargo-cgp-undeclared-requirements`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-undeclared-requirements):
  the classes, their wording, their codes, the decisions, the two stages with the memory that they
  share, and the reader of an unknown associated type's message.
- [`cargo-cgp-rustc-undeclared-requirements`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-undeclared-requirements):
  the readers that answer the decisions' facts, in `definition.rs`, and the pass after name
  resolution, in `use_type_misspelling.rs`.
- [`cargo-cgp-rustc-method-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-traits):
  the search for the traits that declare an item of a name.
