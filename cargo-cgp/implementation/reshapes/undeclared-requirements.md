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
for a context that the provider names itself
(`tests/ui/lowering/undeclared-dependency/self_error_explicit_context.rs`).

**The definition around a use is found by the place of the name.** An impl holds it in each of its
items, in the trait that its header names, and in its bounds, which an attribute such as `#[uses]`
can write (`tests/ui/lowering/undeclared-dependency/self_error_in_other_places.rs`). The name's own
place counts, since a macro that rewrites `Self` gives the word before it another one. A trait holds
the name in its items alone. The compiler can report a bound of the trait itself while it still
works that bound out, and the reader that tells a component's trait reads bounds too. The macros
copy each such bound into an impl of the component, where the name is found without asking the
trait. An item that stands in the body of another one hides the outer one. A provider inside a
method of another provider needs an import of its own, so each gets its own report
(`tests/ui/lowering/undeclared-dependency/self_error_in_nested_definitions.rs`).

**The import fixes the bare uses in the definition too.** Beside `Self::Error`, a definition can
write the type as `Error`, which nothing declares. Name resolution has already reported an `E0425`
there, with a suggestion to import `std::error::Error`. The `[CGP-E035]` drops each such error of
the definition, whether or not the component requires the type
(`tests/ui/lowering/undeclared-dependency/error_alias_beside_self_error_in_other_definitions.rs`).
The bare uses are read from the HIR of the item and of each impl that the same macro call wrote.
`#[use_type]` rewrites a bare name alone, so a name with arguments, one behind a path, and one in a
nested item keep their errors
(`tests/ui/lowering/undeclared-dependency/error_names_that_the_import_leaves.rs`). A bare use in a
struct of a `#[cgp_module]` keeps its error too, since the struct is no impl, a known gap
(`tests/ui/lowering/undeclared-dependency/error_alias_beside_self_error_in_module.rs`).

**An undeclared requirement (`[CGP-E036]`)** comes from a component's `#[extend]`, `#[use_type]`,
supertrait, or `where` clause, which each put a bound on the provider trait. A provider that does
not declare it fails with an `E0277` on `__Context__`. The decision finds the provider impl holding
the caret and evaluates each clause in the impl's own `param_env`. The first report per impl is
reworded, with the caret moved to the macro's call site, and the later ones dropped. Each report
lists every unmet clause, which the tool evaluates itself, so the message is the same whichever
report arrives first. The provider trait and each required trait have the module's own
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

**Only an error that the declaration satisfies counts.** The decision writes each unmet clause, and
each supertrait of it, as the compiler's errors do, with the same paths and the same shortening. A
bound over an associated type is written with the type behind it too, since the compiler resolves a
provider's header before it reports on it
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_over_associated_type.rs`). The
error counts when its message names one of them, or when a note says that one of them needs the
bound that fails, as for a getter, which fails at its field. Any other error of the provider stays
beside the report. It can be on the same trait with another argument, on another trait of the same
name, or on a trait behind the required one, which `#[uses]` does not bring along
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_bounds.rs`).

**A requirement over every lifetime stands for each of them.** The compiler writes such a bound with
its binder first, as `for<'b> __Context__: CanBorrow<'b>`, which the stage passes over to find the
type. One declaration of it satisfies `CanBorrow<'static>` and `for<'c> CanBorrow<'c>` too. The two
texts are therefore compared with each lifetime of the binder standing for one lifetime
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_over_other_lifetimes.rs`). A
reference without a lifetime counts as one for an anonymous lifetime
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_over_elided_lifetimes.rs`). An
error that needs more stays, as one on `CanPair<'c, 'd>` beside `for<'b> CanPair<'b, 'b>`
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_lifetimes.rs`). So
does one over a lifetime that a function type binds itself, which no declaration outside of it can
give (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_inner_lifetimes.rs`).
A lifetime of the provider can have the name of one that the error binds. `CanBorrow<'c>` for the
provider's `'c` does not explain an error on `for<'c> CanBorrow<'c>`, which stays
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_own_binder.rs`).

**A type that only the declaration makes well-formed is no second mistake.** A provider can write
the type of a requirement by its whole path, as `<Self as HasErrorType>::Error`. Without the import,
rustc reports each such type as not well-formed, and its method as stricter than the trait. A stage
of its own drops these errors
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_ill_formed_types.rs`):

- **What counts:** the reader writes the associated types of each required trait, and of its
  supertraits, as the compiler does. The type in the error has to hold one of them. What is left of
  it must not name the context, so a type with a second fault keeps its error, as
  `(Named<Self>, <Self as HasPart>::Part)` does
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_near_ill_formed_types.rs`).
- **When:** another error has to stand for the cause. It is one on the provider's requirements, or
  on the use of the type itself, reported already or collected from the analysis's queue. So a
  requirement for `Iterator`, whose error the tool does not take, keeps these errors too.
- **Over every lifetime:** the reader writes no type for a bound such as `for<'b> HasView<'b>`, so
  the error on `<Self as HasView<'static>>::View` stays, a known gap
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_types_over_lifetimes.rs`).
- **What stays:** the `E0271` on the future of an `async` method, or on an associated type, that
  rustc gives for the same cause
  (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_beside_mismatches.rs`). It does
  not say which type is not well-formed.

**A trait with a message of its own is not recognized.** For `Send`, `Iterator`, or `Display`, rustc
does not write the bound in its message, so the error stays
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_standard_traits.rs`).

**An error in the body of a method counts for the innermost definition.** A body can hold another
provider or function, whose generated context has the same name
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_in_nested_definitions.rs`).

**The report lists the requirements in the order of the provider trait.** The bounds of the
component's `where` clause come first there, then its supertraits, the bounds of `#[extend]`, and
those of `#[use_type]`. A trait that the component requires in two places is listed once
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_order.rs`).

**Each requirement is written as its declaration has to be.** The compiler's trimmed printing leaves
out the lifetime of a reference and of a trait object, and it writes a bound without its `for<'b>`.
`#[uses(TagFor<&K>)]` and `#[uses(CanBorrow<'b>)]` do not compile, so the reader adds each lifetime
that has a name
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_with_reference_lifetimes.rs`,
`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_every_lifetime_shapes.rs`).

**A requirement that no attribute can hold takes the help away,** also for the requirements beside
it. A lifetime that the provider leaves anonymous, as in `Keeper<'_, K>`, has no name to write
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_under_anonymous_lifetime.rs`). A
`for<'b>` cannot repeat a lifetime name of the provider
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_under_shared_lifetime_name.rs`). A
requirement for a callable context has the compiler's form, `Fn<(&u8,)>`, which `#[uses]` does not
take (`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_callable.rs`). When one
name stands for two items among the requirements, nothing in the text tells them apart
(`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_of_two_same_names.rs`). The reader
answers the first three for each requirement. The names are compared over all that the report lists.

**The two abstract-type paths meet.** A bare `Error` in a provider of a component that imports it is
an `E0425` from name resolution, before anything can say which trait declares it. The emitter
therefore buffers it untouched. When the `[CGP-E036]` arrives naming an abstract-type component, the
emitter converts the buffered `E0425` into the `[CGP-E035]` report. It leaves that requirement out,
since the import satisfies it too. It converts only an `E0425` at a bare use of the required type,
which it finds as for `Self::Error`. So another undeclared type in the provider keeps its error
(`tests/ui/lowering/undeclared-dependency/error_alias_beside_undeclared_type.rs`), and so does a
name that the import leaves, such as `Error<u8>`
(`tests/ui/lowering/undeclared-dependency/error_alias_near_names_in_required_type.rs`).

**A bare use alone keeps rustc's suggestion to import `std::error::Error`** when no requirement
names the type, a known gap (`tests/ui/lowering/undeclared-dependency/error_alias_in_cgp_fn.rs`,
`tests/ui/lowering/undeclared-dependency/error_alias_in_provider_body.rs`).

**A place is its bytes in the source.** Two calls of one macro therefore share each place that the
macro writes. The errors on two providers written that way count as one mistake: the first call's
is reported, by [the canonical order](../emitter/order.md), for the first provider, and the other is
dropped as a repeat
(`tests/ui/lowering/undeclared-dependency/self_error_by_two_macro_calls.rs`,
`tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_by_two_macro_calls.rs`).

## Misspelled imports

`#[use_type(HasScalarType.Scalr)]` rewrites each bare `Scalr` to `<Self as HasScalarType>::Scalr`,
keeping the alias's span, so name resolution reports an `E0576` there. The header and note are
right, but the help respells the alias, which leaves the import wrong (the
[unresolved imported abstract type](../../../cgp/errors/lowering/unresolved-imported-type.md) class).

The fix runs from the `after_expansion` hook, with the same collect, plan, and rewrite steps as
[the wiring-name pass](wiring-names.md). It takes the `E0576` only when the caret sits in an item
that a CGP macro generated and the source writes the name bare. A path that the program
qualified itself is respelled where it stands, so rustc's help is right for it. A macro of the
program can write such a path around a name from its call. So a `#[use_type]` before the caret also
has to name the type
(`tests/ui/lowering/unresolved-imported-type/qualified_path_unknown_assoc_by_macro.rs`). The type
meant is the trait's only associated type, or one that the name misspells. The trait is the one that
the generated path goes through. Name resolution records what each name of a path stands for, also
when it does not find the last one. So the name by which the program knows the trait does not
matter, nor does another trait of the same name
(`tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_under_other_names.rs`,
`tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_shared_trait_name.rs`). The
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
  test's own. They show which messages name a requirement.
- [`cargo-cgp-rustc-undeclared-requirements/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-undeclared-requirements/tests):
  what the compiler answers about the items around a place, the bare types of an item, a
  component's requirements, a trait's types, and the trait of a path.
- [`cargo-cgp-bound-text/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-bound-text/tests):
  the comparison of a bound with one over every lifetime.
- `tests/ui/lowering/undeclared-dependency/` and `tests/ui/lowering/unresolved-imported-type/`: the
  classes, end to end.

## Source

- [`cargo-cgp-undeclared-requirements`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-undeclared-requirements):
  the classes, their wording, their codes, the decisions, the stages with the memory that they
  share, and the reader of an unknown associated type's message.
- [`cargo-cgp-bound-text`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-bound-text):
  the comparison of a bound with one over every lifetime.
- [`cargo-cgp-rustc-undeclared-requirements`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-undeclared-requirements):
  the readers that answer the decisions' facts, in `definition.rs`, and the pass after name
  resolution, in `use_type_misspelling.rs`.
- [`cargo-cgp-rustc-method-traits`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-method-traits):
  the search for the traits that declare an item of a name.
