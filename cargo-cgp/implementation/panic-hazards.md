# Panic hazards

Compiler code that runs inside the emitter can panic, because rustc calls the emitter only to render
a finished diagnostic. It does not expect the emitter to drive the trait solver, force queries, or
relate types. The resolver does all three there, so it must keep by hand the invariants that rustc
does not check at that point.

The emitter [contains a panic](emitter/containment.md), so the user keeps their errors but loses the
reshaping. A panic inside a query also poisons that query, and a later use of it raises a fatal
error that ends the compilation early. A contained panic is therefore still a defect. Check each new
use of the compiler against every hazard below.

Each compiler path here points into the read-only checkout at
[`../external/rust`](../../../external/rust). When that checkout is at another version than the
driver's pinned nightly, read the same path in the nightly's `rustc-dev` component. This document
names **functions** instead of lines, because these internals move between nightlies.

## Re-entering the diagnostic context (`lock was already held`)

**Code in the emitter must not emit a diagnostic, directly or through a query.** rustc guards the
`DiagCtxt` with a non-reentrant lock and holds it for the whole emitter call.
`DiagCtxt::emit_diagnostic` in
[`rustc_errors/src/lib.rs`](../../../external/rust/compiler/rustc_errors/src/lib.rs) takes that lock
through `self.inner.borrow_mut()`, so a nested emission stops the compiler in one of two ways
(`rustc_data_structures/src/sync/lock.rs`):

- **On one thread:** it panics with `lock was already held`.
- **Under the parallel front end:** the lock is a `parking_lot` mutex, which blocks, so the
  compilation hangs.

Replacing the emitter first does not help. `make_silent` and `set_emitter` would install another
emitter, but both take the same lock. The failure is also in the lock and not in the emitter behind
it.

**The hazard applies to the diagnostics that are transformed as they arrive.** These are the ones
from before rustc's analysis, such as name resolution's, and from after it. A diagnostic of the
analysis is transformed once the analysis ends, with no lock held. When its transform forces a query
that emits, the query's diagnostic is queued instead
([the end of the analysis](emitter/deferral.md)). The resolver still keeps every rule below for all
diagnostics. Lifting a rule for the deferred ones, such as the ban on forcing `tcx.typeck`, is
separate work.

### Queries that emit

The resolver emits nothing itself, but a query that it forces may emit the first time it is
computed. These queries are known to:

- **`clauses_of`** on an impl whose `where` clause has a type that fails to lower.
  `gather_explicit_clauses_of` lowers the clause, and `resolve_type_relative_path` reports an
  `E0599` such as `no variant named …`.
- **`tcx.typeck`** on a body not yet checked, which runs the whole check and emits every error in
  that body.

A query that already ran returns its cached value and emits nothing. (rustc replays a query's stored
diagnostics only when incremental compilation reuses it from an earlier session.) So the resolver
can solve obligations against providers that type checking has visited. The danger is a query
computed for the *first* time during an emission, which happens when the diagnostic being emitted
comes from inside that query. That is the collection phase, which lowers types, and not the later
trait-solving phase.

The resolver keeps itself safe by the kind of diagnostic it accepts, in the gate of `try_resolve`
([the overview](typed-resolution/overview.md)):

- **Declined:** a resolution-class `E0599` (`no variant named …`, `no associated item …`), which is
  emitted in the middle of `clauses_of`.
- **Accepted, from the check of a body:** the `E0599`s of the method probe, and an `E0308` on a
  call's argument. The `E0599`s are the method-bounds shape and the "no method named" shape, which
  the data-call and the dispatch-call anchors take. `report_no_match_method_error` in
  [`rustc_hir_typeck/src/method/suggest.rs`](../../../external/rust/compiler/rustc_hir_typeck/src/method/suggest.rs)
  builds both, after collection.
- **Accepted, from trait solving:** `E0271` and `E0277`, which are reported after collection, so the
  queries that their resolution forces are cached.

The same reasoning forbids forcing `tcx.typeck` from the emitter at all. For that reason, a receiver
that only `typeck` could type is out of the resolver's reach
([its boundaries](typed-resolution/overview.md#boundaries)).

### Other ways to take the lock

A call can also take the lock without reporting an error:

- **Trimming paths.** `trimmed_def_paths`, the query for the map by which rustc shortens paths, sets
  a flag through the diagnostic context (`Session::record_trimmed_def_paths` in
  [`rustc_session/src/session.rs`](../../../external/rust/compiler/rustc_session/src/session.rs)).
  Forcing it panics when nothing computed it before. Printing a type with trimmed paths forces it. A
  transform that prints a type for an early error, such as the structural `E0207` reshapes,
  therefore prints it under `with_forced_trimmed_paths!`, which needs no map and writes each type by
  its name alone. Printing untrimmed paths would avoid the map too, but the
  [path strip](path-strips.md) would take each qualified name as one that rustc kept on purpose. The
  strip itself reads the resolver's `glob_map` and prints the items of each glob untrimmed.
- **Building an error value.** `Ty::new_error_with_message` and its `Const` counterpart register a
  delayed bug (`span_delayed_bug`) before they return the `{type error}`. Code in the emitter must
  not construct one, even as a value it discards. The lowering of a call's written types puts
  `tcx.consts.unit` in place of a const argument that it cannot read, then discards the result. It
  reads a literal through the `lit_to_const` query, which builds the constant from the literal alone
  and reports nothing.
- **Raising a compiler bug.** `bug!` reports through `emit_bug_diagnostic` in
  [`rustc_interface/src/callbacks.rs`](../../../external/rust/compiler/rustc_interface/src/callbacks.rs),
  which emits a diagnostic whenever a `TyCtxt` is in scope. The panic then names the lock and not
  the bug. An assertion in a compiler accessor is enough: `GenericArgs::type_at` raises `bug!` when
  the argument at its index is a region. A provider trait takes its component's lifetime parameters
  ahead of the context, so the resolver and the readers for the classes take the context as the
  first type argument after `Self`, never by raw position
  ([the labels' rule](causes/README.md#labels);
  `tests/ui/checks/check-trait-failure/providers/non_provider_wired_lifetime_component.rs`,
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_lifetime_component.rs`).
  `AdtDef::non_enum_variant` asserts that the type is a struct or a union, so a reader has to check
  the kind before the call, as the reader of a tuple field's position does
  (`tests/ui/checks/check-trait-failure/fields/enum_context_field.rs`). `fn_sig` raises `bug!` for a
  definition without a signature, such as a constant, so the reader of a function's error checks the
  kind too
  (`tests/ui/uncataloged/handle-error-bodies/question_mark_in_constant_and_method.rs`).
- **Reading the HIR too early.** Name resolution emits diagnostics, such as an unused import, before
  the crate is lowered to HIR. A HIR read at that point, such as `hir_node_by_def_id`, forces the
  lowering, which emits. A transform that reads the HIR must run only for a diagnostic from type
  checking or later. The path strip therefore reads a glob `use`'s target module only for a
  rewritten message, which comes from that phase. The one exception, the `E0428` of
  [a repeated check trait](reshapes/check-tables.md), comes from name resolution. Its stage reads
  only the spans' expansion data, and the strip reads nothing before the crate store is frozen.

## Feeding escaping bound variables to inference (`has_escaping_bound_vars`)

**A term that the resolver relates must have its binders instantiated first.**
`InferCtxt::generalize` in
[`rustc_infer/src/infer/relate/generalize.rs`](../../../external/rust/compiler/rustc_infer/src/infer/relate/generalize.rs)
asserts `!source_term.has_escaping_bound_vars()`, so `ocx.eq`, or any other inference relation,
panics on a term with an escaping bound variable.

The usual mistake takes the `ty::TraitRef` out of a `ty::PolyTraitClause` with `skip_binder()` and
relates it. For a higher-ranked obligation such as `Self: for<'a> CanSerializeValue<&'a Value>`,
which a recursive provider like `SerializeIterator` carries, that leaves the `'a` escaping.

Enter the binder with `InferCtxt::enter_forall_and_leak_universe` instead. It puts rigid placeholder
regions in place of the bound ones. Inference regions would not do, because a projection through the
bound lifetime, such as `<&'a Value as IntoIterator>::Item`, normalizes against a rigid region and
stalls against an inference one. The placeholders therefore also let a *nested* higher-ranked hop
resolve.

A trait reference that keeps such a lifetime cannot become an obligation again either:
`Binder::dummy` asserts that it has none.

**A type that leaves its binder for good has the binder's lifetimes erased,** by the compiler's
`instantiate_bound_regions_with_erased`. For the trait of a bound, `trait_ref_outside_binder` in
`cargo-cgp-rustc-handle` does so. These readers need it:

- **The walk,** for the context and for the trait of each requirement. [A context that is required
  over every lifetime](typed-resolution/walk.md#re-rooting-at-another-context) would otherwise
  differ from the same type below it. The cut of an unknown path tail builds an obligation from the
  requirement's types, which panics on such a lifetime
  (`tests/ui/hidden/unsatisfied-dependency/every_lifetime_context_open_entry_unknown.rs`).
- **The search for a mismatch,** for [an associated type that is required over every
  lifetime](typed-resolution/walk.md#an-associated-type-of-another-type)
  (`tests/ui/checks/check-trait-failure/types/assoc_type_mismatch_every_lifetime.rs`).
- **The reader of [an impl whose header names the consumer
  trait](typed-resolution/walk.md#a-provider-whose-header-names-the-consumer-trait),** for a
  provider that is required for a context over every lifetime, as in
  `Inner: for<'a> Greeter<View<'a>>`. The impl's clauses take the context from that requirement
  (`tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_every_lifetime.rs`).
- **The descent of [the wrapper-chain anchor](typed-resolution/anchors.md#the-impl-anchors),** which
  goes from a bound such as `for<'a> <C as CanView<'a>>::Out: Send` to the trait of the associated
  type (`tests/ui/hidden/unsatisfied-dependency/wrapper_impl_bound_every_lifetime.rs`).

## Contaminating one inference context with another's variables

**A predicate that moves between inference contexts must carry no variable of the one it leaves.**
The resolver builds a fresh `InferCtxt` and `ObligationCtxt` for each impl that it tests, and a
variable made in one panics another. These rules keep the contexts apart in the
[walk](typed-resolution/walk.md):

- **Each predicate crosses clean.** A matched impl's predicates are instantiated and normalized, and
  their regions are erased, before a fresh context checks them. The erasure is required and not only
  tidying.
- **So does a type that is normalized apart.** `resolve_fixed_projections` asks for an associated
  type in a context of its own while the match is still open. It erases the lifetimes first, since
  the bound of an unknown provider can hold a variable of the match, as the lifetime of a
  component's key
  (`tests/ui/checks/check-trait-failure/missing-wiring/component_key_with_lifetime.rs`).
- **A leftover inference variable becomes a rigid placeholder.** A parameter that the match left
  open would otherwise cross as a variable. The walk then drops a leaf that depends on such a
  placeholder.
- **No `SelectionContext`.** Its search for candidates and its evaluation of them belong to the old
  solver, and debug-assert that the next-generation solver, which the pinned nightly uses, is off.
  The walk finds an impl by unifying with `fresh_args_for_item` instead.

## Freezing the crate store during name resolution (`data should not be frozen`)

**A query that lists the loaded crates must wait until name resolution is over.** The `crates` and
`used_crates` providers in
[`rustc_metadata/src/rmeta/decoder/cstore_impl.rs`](../../../external/rust/compiler/rustc_metadata/src/rmeta/decoder/cstore_impl.rs)
call `freeze_cstore` before they answer. Name resolution loads a crate the first time a path names
it, and a load after the freeze panics with
`data should not be frozen if we're still attempting to mutate it`. Name resolution also emits
diagnostics as it goes, so the emitter can run in between.

The emitter's check for CGP, `crate_uses_cgp`, therefore answers only once `cstore.is_frozen()`
holds. Until then the emitter treats the crate as one without CGP. The store freezes in time for
every error about a CGP trait. The trait solver lists the crates when it first looks up the impls of
a trait from another crate (`trait_impls_of` in
[`rustc_middle/src/ty/trait_def.rs`](../../../external/rust/compiler/rustc_middle/src/ty/trait_def.rs)),
and every CGP trait is from another crate.

## Asking an item without a name

**An associated item can lack a name, and `AssocItem::name` panics on it.** The compiler gives a
trait one associated type for each method that returns an `impl Trait` or is an `async fn`.
`opt_name` answers `None` for such a type
([`rustc_middle/src/ty/assoc.rs`](../../../external/rust/compiler/rustc_middle/src/ty/assoc.rs)). A
reader that lists the types of any trait must ask by `opt_name`, or only ask of traits without such
a method. The reader behind the help on
[a misspelled import](reshapes/undeclared-requirements.md#misspelled-imports) asks by `opt_name`.

## The safe interaction

**The resolver may run the trait solver on a fresh `InferCtxt`,** even while a diagnostic is being
emitted. Every other use of the compiler falls under one of the hazards above until it is shown to
be safe.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- `tests/ui/hidden/unsatisfied-dependency/enum_hasfields_lock.rs`: a resolution-class `E0599`, which
  the resolver must decline.
- `tests/ui/checks/check-trait-failure/providers/non_provider_wired_lifetime_component.rs` and
  `tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_lifetime_component.rs`: a
  component with a lifetime parameter, where a read of the context by raw position would raise a
  `bug!` under the lock.
- `tests/ui/checks/check-trait-failure/resolution/higher_ranked_descent.rs`: a higher-ranked
  obligation, which panics the generalizer unless its binder is instantiated.
- `tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_beside_returned_impl.rs`: a
  trait with a type that has no name, which the pass over misspelled imports leaves out.
- `tests/ui/lowering/undeclared-dependency/undeclared_consumer_on_other_parameter.rs`: a parameter
  of an impl, which has no name, so the call-site anchor leaves the call alone.

## Source

- [`cargo-cgp-rustc-resolver/src/resolve.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/emitter/cargo-cgp-rustc-resolver/src/resolve.rs):
  `try_resolve`, the gate that declines a resolution-class `E0599`.
- [`cargo-cgp-rustc-handle`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-handle):
  `crate_uses_cgp`, in `cgp_crates.rs`.
- [`cargo-cgp-rustc-solver`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-solver):
  the binder instantiated before a match relates it, in `impl_match.rs`, and the placeholders for
  leftover variables, in `unknowns.rs`.
