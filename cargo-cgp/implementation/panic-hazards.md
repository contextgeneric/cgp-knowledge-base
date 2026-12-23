# Panic hazards

rustc calls the emitter to render a finished diagnostic, and does not expect it to drive the trait
solver, force queries, or relate types. So the resolver lives where rustc's invariants do not cover
it, and must respect a few by hand. A contained panic still costs the reshaping, so a fallback is a
defect. Check a new compiler interaction against every hazard below before trusting it.

The second subject is the more dangerous. The driver re-runs the trait solver from inside its
emitter, a place rustc never expected such work, and the panics there are real. The
emitter [contains them](emitter/containment.md), so the user keeps their errors
but loses the reshaping, and a panic inside a query also poisons it, so a later use raises a fatal
error that ends the compilation early.

Every compiler path here points into the read-only checkout at
[`../external/rust`](../../../external/rust), kept at the nightly the driver embeds. This document names
**functions**, not lines, since these internals move between nightlies.

## Re-entering the diagnostic context (`lock was already held`)

**The hazard applies to the diagnostics transformed as they arrive, outside rustc's analysis.** A
diagnostic the analysis emits is transformed once the analysis ends, with no lock held. When its
transform forces a query that emits, the query's diagnostic is queued instead
([the end of the analysis](emitter/deferral.md)). Name resolution's errors and
anything after the analysis still stream through the emitter under the lock, and the resolver keeps
every rule below for all diagnostics; lifting a rule for the deferred ones, such as the ban on
forcing `tcx.typeck`, is separate work.

**The `DiagCtxt` is guarded by a non-reentrant lock, and the streaming emitter runs with that lock
held, so any compiler operation the resolver triggers that *emits a diagnostic* re-enters the lock
and stops the compiler.** `DiagCtxt::emit_diagnostic` in
[`rustc_errors/src/lib.rs`](../../../external/rust/compiler/rustc_errors/src/lib.rs) is
`self.inner.borrow_mut()`: a single-entry `Lock`. On one thread it panics with
`lock was already held` on re-entry; once the compiler runs thread-safe, under the parallel front
end, it is a `parking_lot` mutex that blocks instead, so the same re-entry hangs
(`rustc_data_structures/src/sync/lock.rs`). rustc holds that borrow across the whole emitter call,
so a nested emission from within the resolver is fatal either way. There is no escape valve:
`make_silent` and `set_emitter` would swap in a no-op emitter, but they *also* take
`inner.borrow_mut()`, so they cannot even be called while the lock is held. Swapping the emitter
would not matter anyway, because the failure is the borrow, not the emitter behind it.

The trap is indirect, because the resolver does not emit diagnostics itself. It forces a **query**,
and the query emits. Two query paths are known to do this. Forcing `clauses_of` on an impl whose
`where`-clause has a type that fails to lower makes `gather_explicit_clauses_of` → `lower_ty` →
`resolve_type_relative_path` report a resolution error (an `E0599` such as `no variant named …`) the
first time it is computed; if the resolver forces that query while a diagnostic is being emitted,
the query's own emission re-enters the lock. Forcing `tcx.typeck` has the same effect at a larger
scale: on a body not yet checked it runs the whole check there, emitting every error in that body
inside the emitter. (rustc replays a query's stored diagnostics only when incremental compilation
reuses it from an earlier session.)

A query can also take the lock without emitting anything. `trimmed_def_paths`, the map rustc trims
paths with, records that trimming happened by setting a flag through the diagnostic context
(`Session::record_trimmed_def_paths` in
[`rustc_session/src/session.rs`](../../../external/rust/compiler/rustc_session/src/session.rs)), so
forcing it from the emitter panics whenever the diagnostic being emitted did not already compute it.
The emitter's path strip therefore reads only the resolver's `glob_map`, which is computed long
before, to decide which qualified names are ambiguous. Printing a type with trimmed paths forces the
same map, so a transform that prints types for an early error (the structural `E0207` reshapes)
prints each type by its own name under rustc's `with_forced_trimmed_paths!`, which needs no map.
Printing untrimmed would avoid the map as well, but the path strip then reads the qualified name as
one rustc kept on purpose and leaves it qualified.

Building an error value takes the lock too. `Ty::new_error_with_message` and its `Const`
counterpart register a delayed bug (`span_delayed_bug`) before returning the `{type error}`, so code
in the emitter must never construct one, even as a stand-in it will discard. The call-site
lowering, which declines a const argument it cannot read, fills the slot with `tcx.consts.unit`
before discarding the result. The literal it can read goes through the `lit_to_const` query, which
builds the constant from the literal alone and reports nothing.

A compiler bug raised from the emitter takes the lock as well, and the panic then names the lock
rather than the bug. `bug!` reports through `emit_bug_diagnostic` in
[`rustc_interface/src/callbacks.rs`](../../../external/rust/compiler/rustc_interface/src/callbacks.rs),
which calls `tcx.dcx().emit_diagnostic` whenever a `TyCtxt` is in scope, before it panics. An
assertion in a compiler accessor is enough to reach it: `GenericArgs::type_at` raises `bug!` when
the argument at its index is a region. A provider trait takes its component's lifetime parameters
ahead of the context, so the resolver and the detectors read the context as the first type
argument after `Self`, never by raw position, as
[the labels' rule](causes/README.md#labels) says
([`non_provider_wired_lifetime_component`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/non_provider_wired_lifetime_component.rs),
[`supertrait_missing_uses_lifetime_component`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_lifetime_component.rs)).

Reading the HIR has the same hazard at an earlier phase. Name resolution emits diagnostics (an
unused import, an unresolved name) before the crate is lowered to HIR, so a HIR read from the
emitter at that point (`hir_node_by_def_id`, say) forces lowering under the lock, and lowering
emits. A transform that reads the HIR runs only for a diagnostic from type checking or later,
which every diagnostic the tool rewrites is; the path strip reads a glob `use`'s target module only
for such a message.

The rule that keeps the resolver safe follows from *when* these queries are still uncached. A query
that already ran during analysis is cached, and forcing it from the emitter just returns the cached
value without re-emitting, which is why the resolver can freely solve obligations against providers
that type-checking already visited. The danger is only a query computed for the *first time* during
emission, which happens when the diagnostic being emitted was itself produced *during* that query:
that is, during the collection / type-lowering phase, not the later trait-solving phase. So the
resolver **declines diagnostics from the collection phase**: a resolution-class `E0599`
(`no variant named …`, `no associated item …`) is emitted mid-`clauses_of`, so `try_resolve` filters
it out before running the solver. It keeps the `E0599`s the method probe reports while a body is
type-checked, after collection: the method-bounds shape, and the "no method named" shape the
data-call anchor takes, both built by `report_no_match_method_error` in
[`rustc_hir_typeck/src/method/suggest.rs`](../../../external/rust/compiler/rustc_hir_typeck/src/method/suggest.rs).
An `E0308` on a call's argument comes from the same body type-checking. The same reasoning bans
forcing `tcx.typeck` from the emitter outright. `E0271`/`E0277` are trait-solving failures reported
after collection, so the queries their resolution forces are already cached and they are safe to
trace. The gate that encodes this is in
[Typed root-cause resolution](typed-resolution/overview.md); the `tcx.typeck` ban is why a call's
receiver that only typeck could type is out of reach, as the
[resolver's boundaries](typed-resolution/overview.md#boundaries) record.

## Feeding escaping bound variables to inference (`has_escaping_bound_vars`)

**Relating a term that carries an escaping bound variable trips an assertion in rustc's generalizer,
so any term the resolver hands to `ocx.eq` (or any inference relation) must have its binders
instantiated first.** `InferCtxt::generalize` in
[`rustc_infer/src/infer/relate/generalize.rs`](../../../external/rust/compiler/rustc_infer/src/infer/relate/generalize.rs)
asserts `!source_term.has_escaping_bound_vars()`. The natural mistake is to reach a `ty::TraitRef`
out of a `ty::PolyTraitClause` with `skip_binder()` and relate it: for a higher-ranked obligation
such as `Self: for<'a> CanSerializeValue<&'a Value>` (the shape a recursive provider like
`SerializeIterator` carries), `skip_binder()` leaves the `'a` bound variable escaping, and the
relation panics mid-emit. The fix is to instantiate the binder before relating, with placeholders
via `InferCtxt::enter_forall_and_leak_universe` (rigid placeholder regions, which also let a
*nested* higher-ranked hop's projection normalize) rather than `skip_binder()`. Whenever a new
resolver stage relates a type reached through a `Binder`, it must instantiate first.

## Contaminating one inference context with another's variables

**A stray inference or region variable from one `InferCtxt` panics another, so every predicate the
resolver moves between contexts must be instantiated, normalized, and region-erased at the
boundary.** The resolver builds a fresh `InferCtxt`/`ObligationCtxt` per impl it tests, and a
variable minted in one must never appear in another. This is not a distinct compiler bug so much as
a discipline the resolver keeps: it region-erases predicates before they cross into a fresh context,
and drops a predicate still carrying non-region inference variables rather than re-checking it. The
mechanics (the `fresh_args_for_item`-plus-unification impl match, the normalize-and-erase step) are
in [the walk](#contaminating-one-inference-context-with-anothers-variables); the note here is only that the
erase is load-bearing, not cosmetic.

A stray variable from one `InferCtxt` panics another, so the walk must keep these rules:

- **No `SelectionContext`.** It asserts against the next-generation solver, so the walk unifies with
  `fresh_args_for_item` instead.
- **Predicates cross clean.** Each matched impl's predicates are instantiated, normalized, and
  region-erased before they enter the fresh context that checks them.
- **Never a bare `skip_binder()` on the obligation.** A higher-ranked obligation such as
  `Self: for<'a> CanSerializeValue<<&'a Value as IntoIterator>::Item>` would relate an escaping
  bound variable and hit the
  [generalizer panic](#feeding-escaping-bound-variables-to-inference-has_escaping_bound_vars).
  The binder is entered with placeholders rather than inference variables, because a projection
  through the bound lifetime normalizes against a rigid region but stalls against an inference one.

## Freezing the crate store during name resolution (`data should not be frozen`)

**The queries that list the loaded crates freeze the crate store, so calling one while the resolver
can still load a crate panics the compiler the next time it does.** The `crates` and `used_crates`
providers in
[`rustc_metadata/src/rmeta/decoder/cstore_impl.rs`](../../../external/rust/compiler/rustc_metadata/src/rmeta/decoder/cstore_impl.rs)
call `freeze_cstore` before they answer, and a later write to the store fails `FreezeLock`'s
`data should not be frozen if we're still attempting to mutate it`. Name resolution loads a crate
the first time a path names it, and it emits diagnostics as it goes, so a crate-list query from the
emitter during name resolution freezes the store under it. The emitter's CGP-use check
(`crate_uses_cgp`) therefore answers only once `cstore.is_frozen()` holds, and treats the crate as
not using CGP before then. The store freezes in time for every CGP error: the trait solver lists the
crates the first time it looks up the impls of a trait from another crate (`trait_impls_of` in
[`rustc_middle/src/ty/trait_def.rs`](../../../external/rust/compiler/rustc_middle/src/ty/trait_def.rs)),
and every CGP trait is from another crate.

**The resolver's one safe compiler interaction is the trait solver on a fresh `InferCtxt`,** which
is re-entrant-safe against a diagnostic being emitted mid-solve. Everything else, forcing a query
that can emit, relating an un-instantiated binder, leaking a variable across contexts, or listing
the crates before the store is frozen, must be avoided or neutralized.

## Tests

- [`hidden/unsatisfied-dependency/enum_hasfields_lock`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/enum_hasfields_lock.rs):
  a resolution-class `E0599` the resolver must decline rather than re-enter the lock.
- [`checks/check-trait-failure/providers/non_provider_wired_lifetime_component`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/non_provider_wired_lifetime_component.rs)
  and
  [`lowering/undeclared-dependency/supertrait_missing_uses_lifetime_component`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/undeclared-dependency/supertrait_missing_uses_lifetime_component.rs):
  a component with a lifetime parameter, whose provider trait's context a raw index would miss,
  raising a `bug!` under the lock.
- [`checks/check-trait-failure/resolution/higher_ranked_descent`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/higher_ranked_descent.rs):
  a higher-ranked obligation, which panics the generalizer without instantiating its binder.

## Source

- [`emitter/stage/resolver.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/stage/resolver.rs):
  the gate that declines a collection-phase `E0599`.
- [`resolve/query/cgp_item/cgp_crates.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/query/cgp_item/cgp_crates.rs):
  `crate_uses_cgp`, answering only once the store is frozen.
- [`resolve/query/impl_match.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/query/impl_match.rs):
  the binder instantiated before an impl match relates it.
