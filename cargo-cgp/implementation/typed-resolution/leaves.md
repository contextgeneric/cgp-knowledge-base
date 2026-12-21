# Typed resolution: leaves and labels

This document covers what ends a branch of the [walk](walk.md): which terminal
bound counts as which cause, when it is dropped, and how a cause reads in the tree
[the emitter emits](output.md). Two rules run throughout. A program's names are
never trusted: CGP's traits are recognized by their shape, or by `DefId` when anchored to the crate
that defines them, so a lookalike is never misread. And a `help` naming a specific adapter or
component is confirmed against the program, never guessed, so an obligation holding an unknown gets
none.

## The leaf shapes

`classify_leaf` turns a terminal obligation into the rustc-free `Leaf` the emitter words, or drops
it. Most shapes are the plain cause they look like: an unmet `HasField` is the field leaf, and an
ordinary bound on a foreign type is itself the cause. An unmet `DelegateComponent` needs real
judgment, since it depends on who owns the lookup:

| Owner | Leaf |
| --- | --- |
| The context | Missing wiring (`[CGP-E113]`), by marker or whole path |
| A table a provider holds as a parameter, or an aggregate provider | Missing dispatch entry (`[CGP-E114]`) |
| A type with no impl of the provider trait | Not a provider (`[CGP-E115]`) |
| A provider with its own impl, one argument explaining the mismatch | Provider for other arguments (`[CGP-E127]`) |
| A provider with its own impl, otherwise | Dropped as a routing dead-end |

The choice among these rows runs without the compiler. The driver answers the yes-or-no facts the
table turns on, such as whether the owner is the context or the key is a path, through the
`DelegateLeafFacts` trait, and `delegate_leaf_shape` in `cargo-cgp-error-processing` picks the
shape, which the driver then names from the compiler's types. Unit tests check the precedence over
every combination of the facts. The facts are methods, not fields, because the finder of the other
arguments runs the trait solver, and the decision asks for it only on a blanket dead-end.

The corner cases behind that table are the ones a change is likely to break:

- **The context's lookup is terminal even when an impl unifies.** A wired key would hold and never
  become a node, and the blanket a namespace join writes unifies with every key. The exception is a
  forwarding entry (`Key -> Bundle`), which the context does carry, so the walk descends into that
  table's lookup
  ([`direct_delegation_missing_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/direct_delegation_missing_key.rs)).
- **A table is recognized in two ways.** The structural test, that the owner is a proper part of the
  parent's `Self`, is the only one that reaches an *empty* table
  ([`empty_dispatch_table`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/empty_dispatch_table.rs)).
  The other, that the owner wires some key and has no impl of the trait, covers an aggregate
  provider. Having wired keys is not enough on its own, as a `#[cgp_computer]` provider wires its
  promotions
  ([`cgp_computer_no_error_type_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/cgp_computer_no_error_type_call.rs)).
- **A redirect path off the context is never "not a provider".** The lookup ran in a provider's own
  `open` table, so it is a missing dispatch entry. On a provider with its own impl it reads so only
  when one argument explains the mismatch, and is dropped otherwise.
- **A path recovered from a call with an inferred input ends in a placeholder.** On the context, the
  leaf drops that tail and names the path the programmer can wire. That claims no entry exists for
  *any* value of the unknown, so it is kept only when the solver finds the lookup can hold for none
  ([`placeholder_error_route_leaf`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/placeholder_error_route_leaf.rs)).
- **A dead-end stays dropped because its real cause runs down another branch,** so reporting it
  would blame the wrong type
  ([`cascade_after_use_site`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs)).

A missing-wiring leaf also carries, for its `help`, the statement its context's wiring lacks when no
lookup reaches the entries the context wires for the component. The driver reads the context's path
entries, the namespace it joins, and the path the component registers in `DefaultNamespace`. The
rustc-free `routing_hint` then chooses the join, the inheritance, or the `open` statement. A join is
a blanket entry bounded by a namespace over the context alone. Any other blanket entry, such as a
bare-key `for` loop over `DefaultImpls1<Component>`, leaves out every routing hint, since a join
beside it would overlap it
([`log_paths_without_default_namespace`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_without_default_namespace.rs),
[`log_paths_beside_default_impls_loop`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_beside_default_impls_loop.rs)).

A namespace-lookup bound follows the same split by its table. It is recognized by a lone `Delegate`
associated type plus CGP evidence (CGP's own trait, an impl keyed by a marker or path, or a parent
showing the same), so a user's namespace is caught and a lookalike is not.

An extensible-data bound is read off the partial value's presence markers, and names the field or
variant at fault: `[CGP-E118]` to `[CGP-E122]`, `[CGP-E124]`, and `[CGP-E125]`, with `[CGP-E123]`
for a missing derive and `[CGP-E126]` for a builder or extractor given where its struct or enum
belongs. A builder step's call reaches the same leaves under the `[CGP-E051]` headline, and its
consumer calls on the builder reach the target's wiring through the
[re-rooting at a partial value's target](walk.md#re-rooting-at-another-context).

A `HasField` on a builder reads its marker for the field before the field leaf. A builder that does
not hold the field gives `[CGP-E119]` on the target struct. The partial record carries a field of
that name, so the struct inspection would otherwise claim it present without the derive
([`builder_step_before_its_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_before_its_field.rs)).
A builder that holds it with another type gives the `[CGP-E112]` mismatch on the target, with the
struct's own field type rather than the partial record's `Map` of it
([`builder_step_reads_present_field_of_other_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_reads_present_field_of_other_type.rs)).

`[CGP-E118]` and `[CGP-E119]` carry the builder steps that set each field, for their `help`s. The
list holds each local trait with a builder-step marker that sets the field:

- **A field step:** its marker's tag names the field, and its blanket impl's `BuildField` value is
  the field's type
  ([`builder_step_hint_other_field_type`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_hint_other_field_type.rs)).
- **A record step:** its record holds a field of that name and type
  ([`record_step_field_set_twice`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/record_step_field_set_twice.rs),
  [`builder_steps_set_an_unset_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_steps_set_an_unset_field.rs)).
- **Left out:** an initializer, whose method lacks a receiver because it starts a build; a
  composite, whose marker lacks a field's tag or a record; and a program's own trait over
  `BuildField`, which lacks a marker
  ([`hand_written_build_field_trait_field_set`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/hand_written_build_field_trait_field_set.rs)).

A step is also listed when its value or record field holds a type parameter, a type that cannot be
compared. When the walk's seed is itself a builder step, `compute_leaves` leaves that step out of
each unset field's list. The step's own call fails, so the step cannot set the field first
([`builder_module_step_reads_own_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_module_step_reads_own_field.rs)).
The fixtures are in
[`data/extensible-data/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/data/extensible-data).

A bare owned `#[implicit]` argument reads its field through `CopyField<UseContext>`, whose
`ValueGetter` impl requires the field's type to be `Copy`. When that `Copy` clause is the impl's
only failing clause, the `ValueGetter` node states the cause itself, `[CGP-E131]`, rather than the
`Copy` bound below it. That bound can sit below another `Copy` impl, as `String: Copy` below
`Option<String>: Copy`
([`implicit_copy_field_option_string`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_option_string.rs)).
These cases keep the walk going:

- **A missing field:** the `FieldGetter` clause fails too, and the walk reaches `[CGP-E110]`
  ([`implicit_copy_field_missing_call`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/implicit_copy_field_missing_call.rs)).
- **A `CopyField` over another getter:** the argument's name may not be the field's, so the
  `Copy` bound stays the leaf
  ([`implicit_copy_field_through_use_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_through_use_field.rs)).
- **A `CloneField` read:** its node states no cause. A field that is not `Clone` keeps the
  `Clone` bound as the leaf
  ([`implicit_clone_field_not_clone`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_clone_field_not_clone.rs)).

A field of another type fails instead on the `Value` projection of that `ValueGetter`, or of
`CloneField<UseContext>`'s for `#[implicit(CloneField)]`. The leaf reads it as a `HasField`
projection's: the field type mismatch, `[CGP-E112]` under `[CGP-E004]`
([`field_type_mismatch_1`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/field_type_mismatch_1.rs),
[`implicit_clone_field_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/implicit_clone_field_type_mismatch.rs)).
A getter over another getter keeps the `[CGP-E116]` associated-type leaf, since the argument's name
need not be the field's
([`implicit_copy_field_through_use_field_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/implicit_copy_field_through_use_field_type_mismatch.rs)).

On a builder, the leaf names the struct that the builder builds
([`builder_step_source_owned_implicit`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_source_owned_implicit.rs)).
Its `help` borrows the field in the form of the field's type. It offers `CloneField` only when the
solver confirms `Clone`
([`implicit_copy_field_not_clone`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_not_clone.rs)).

An ordinary bound gets one more step before it becomes `[CGP-E117]`. The driver reads facts about
the bound and the hop above it by `DefId`, and `bound_leaf_shape` in `cargo-cgp-error-processing`
chooses the leaf from them. Its first fact is a `#[cgp_auto_dispatch]` walk's step directly above
the bound, which holds under these conditions:

- **The step:** the parent is a dispatch walk's step, and the bound's trait is a
  `#[cgp_auto_dispatch]` trait.
- **The payload:** the bound's `Self` is the step's payload, which has no impl of the trait beside
  the macro's blanket impl.

The leaf is then `[CGP-E130]`, which names the variant and its payload, or the fieldless variant
whose payload is `Nil`
([`auto_dispatch_missing_variant_impl`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_missing_variant_impl.rs),
[`auto_dispatch_fieldless_variant`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_fieldless_variant.rs)).
A `#[derive_dispatch]` walk puts a provider hop below its step, so its payload's missing wiring
keeps its own leaf
([`dispatch_receiver_payload_impl_missing`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_payload_impl_missing.rs)).
A payload with an impl of its own that fails deeper keeps `[CGP-E117]`, since implementing the trait
is then not the fix
([`auto_dispatch_payload_impl_fails_deeper`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_payload_impl_fails_deeper.rs)).
The leaf carries the enum when the walk's context is the enum that declares the variant, and the
local payloads' `help` names it. That `help` needs the payload to be a type of the checked crate,
behind any `#[fundamental]` wrapper, so that an impl of the trait for it cannot conflict with the
blanket impl
([`auto_dispatch_recursive_box_variant`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_recursive_box_variant.rs),
[`auto_dispatch_foreign_payload_missing_impl`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/auto_dispatch_foreign_payload_missing_impl.rs)).

The second fact is an `ErrorImplKind` bound directly below an `ErrorRaiser` obligation: a source
error that an error raiser dispatches on its kind, which the type lacks. The leaf is then
`[CGP-E132]`, which names the source. Its fix facts say whether the program owns the type and which
of `Display` and `Debug` the solver confirms for it. They also say how the context's own
`ErrorRaiserComponent` entry routes the raiser: a redirect, from `open` or a `=> @path` entry, with
the path it reads, or the bare key wired to that raiser. The rustc-free `error_kind_fix` decides the
format and the route from those facts. A namespace's blanket join, or an entry that names another
provider, gives no route
([`user_error_routed_to_raise_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/user_error_routed_to_raise_provider.rs),
[`user_error_routed_through_open_entry`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/user_error_routed_through_open_entry.rs),
[`user_error_routed_through_redirect_path`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/user_error_routed_through_redirect_path.rs),
[`user_error_raised_under_default_namespace`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/user_error_raised_under_default_namespace.rs)).
A program's own `ErrorImplKind` bound below another provider keeps `[CGP-E117]`
([`error_kind_bound_outside_raiser`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/error_kind_bound_outside_raiser.rs)).

The help facts of three other leaves come from the hop above them, in `resolve/classify/fix/`:

- **A `UseDyn` component's bound:** an ordinary bound under `UseDyn<Tag>`'s impl, whose trait has an
  impl for `AsDyn`, is the field's value lacking the trait `#[derive_dyn]` generates. Its `help`
  names the field and that trait. The impl's other bounds, such as the value's `Deref`, get none
  ([`use_dyn_field_of_consumer_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/use_dyn_field_of_consumer_trait.rs),
  [`use_dyn_field_without_deref`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/use_dyn_field_without_deref.rs)).
  On a partial value's context, the `help` says that dyn providers are not supported there, since
  the field's trait object is over the struct
  ([`builder_step_use_dyn_on_partial`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_use_dyn_on_partial.rs)).
- **A dispatched variant's associated type:** a projection mismatch directly below a dispatch walk's
  step names what gives the type. Under `#[derive_dispatch]`, the leaf names the provider the
  context wires for the payload, in place of `UseDispatch`'s inner `UseContext`. The search follows
  the impls' clauses of the provider trait or its consumer to the first local type in the
  provider's position with an impl of the trait of its own, past an aggregate provider's
  delegation. Under receiver dispatch, the search ends at the payload's own impl of the consumer
  trait, which the leaf names. The rustc-free `dispatch_mismatch_shape` and `wiring_hop` decide
  the case and each hop. A failed search keeps `UseContext` without a `help`
  ([`dispatch_associated_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_associated_type_mismatch.rs),
  [`dispatch_inner_provider_associated_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_inner_provider_associated_type_mismatch.rs),
  [`dispatch_aggregate_provider_associated_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_aggregate_provider_associated_type_mismatch.rs),
  [`dispatch_receiver_associated_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_associated_type_mismatch.rs)).
  Under `#[cgp_auto_dispatch]`, the payload's impl of the dispatched trait gives it. Any other
  trait's type comes from the enum, such as a payload's `HasErrorType` under receiver dispatch, so
  it gets no dispatch `help`
  ([`dispatch_receiver_imported_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_imported_type_mismatch.rs)).
- **A core provider without its attribute:** a `[CGP-E115]` leaf for `UseDispatch` or `UseDyn<Tag>`
  names the component's consumer trait, which lacks `#[derive_dispatch]` or `#[derive_dyn]`. The
  leaf arises only for a provider with no impl of the trait, so a component with the attribute
  never reaches it
  ([`use_dispatch_without_derive_dispatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/use_dispatch_without_derive_dispatch.rs),
  [`use_dyn_without_derive_dyn`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_dyn_without_derive_dyn.rs)).

## The wiring-without-`IsProviderFor` leaf

The one scaffolding bound that can itself be the cause is the context's own `IsProviderFor`. The
delegation blanket a consumer call routes through requires it, `delegate_components!` writes it, and
a hand-written `DelegateComponent` impl does not. So such a context passes a check of the component,
yet fails at a call. When only scaffolding fails, and the context has no such impl for the
component, the leaf is `[CGP-E128]`
([`hand_delegate_without_is_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/hand_delegate_without_is_provider.rs)).
A context that has the impl is left alone, since the delegate is then at fault.

## Decoding, classifying, and rendering a leaf

**A field name is decoded from the type,** so the replacement never needs the `--verbose` un-eliding
the [text path depends on](../driver/program.md#un-eliding-the-diagnostic).

**A "missing" `HasField` does not always mean an absent field.** The resolver inspects the struct
and its `Deref` chain to separate an absent field, a field present without the derive, a field on a
`Deref` target that has not derived it, and a field of the wrong type
([the projection rule](walk.md#an-impl-whose-trait-clauses-all-hold),
`[CGP-E004]`). Only named fields count: a tuple struct keys fields by `Index<N>`, so `Symbol!("0")`
on one is a missing field
([`symbol_tag_on_tuple_struct_check`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct_check.rs)).

**A fix is recorded only when it would work.** Adding a field is offered only for a struct with
named fields that already derives `HasField`, and not for a field a builder names, since a merge can
still leave another field unset
([`build_and_merge_missing_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/build_and_merge_missing_field.rs)).

**A partial value's state comes from its definition.** A data derive's generated type stores each
member as `<M as MapType>::Map<…>`, which pairs every marker with its member, so the leaf can name
the target struct or enum rather than the generated type.

**Any other associated type is read by normalizing the projection,** so one query covers a
`UseType<T>` wiring and a hand-written impl alike. The `abstract type` wording needs all three
things [`#[cgp_type]`](../../../cgp/reference/macros/cgp_type.md) generates, because it offers
`UseType<T>` as the fix.

**Labels are read off the obligation,** with no marker or name map. These points need care:

- **Plumbing is dropped:** routing for the context itself, table and namespace lookups, a data
  trait's list recursion, and residual scaffolding. A provider hop with a placeholder for its
  provider is dropped too, since that provider would print as `_`. The hop's children stay
  ([`error_backend_path_without_namespace`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/error_backend_path_without_namespace.rs)).
- **The context is found by type position,** here and in every reader of a provider trait's
  arguments, the fix finders and the detectors included. A component's lifetime parameters sort
  ahead of it, and indexing by raw position lands on a region, which raises a compiler bug inside
  the emitter: the panic is contained, so rustc's error stays, but the reshaping is lost
  ([the lock hazards](../rustc-diagnostic-internals.md#re-entering-the-diagnostic-context-lock-was-already-held)).
- **A redirect hop names its own table,** not the walk's context, so a hop inside an aggregate
  provider names the aggregate.
- **"Context" is used only for a type with wiring of its own.** A builder or an extractor in a
  consumer or provider hop is named in words, as in any other hop
  ([`builder_step_provider_reads_unbuilt_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_provider_reads_unbuilt_field.rs)).
- **Every hop spells its types in full,** deliberately, since a pipeline's program-sized `Code` is
  the type a reader is tracing
  ([`deep_dispatch_chain`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/verbosity/deep_dispatch_chain.rs)).
- **A seed that is itself the cause heads its chain with its own step,** so the chain names the
  operation
  ([`finalize_build_premature`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/finalize_build_premature.rs)).

Each hop is a [`DepNode`](../error-processing.md) with a code from `CGP-E101` to `CGP-E105`, and a
leaf takes one from `CGP-E110` onward. The walk emits one flat path per way a cause is reached, and
the [dependency graph](../dependency-graph-rendering.md) merges them. List types are resugared as
[Resugaring](../resugaring.md) describes.

## Tests

- [The parent document's catalog](overview.md#tests): the fixture groups that pin
  the leaves.
- [`delegate_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/delegate_leaf_shape.rs):
  the `DelegateComponent` leaf's shape over every combination of its facts, and the solver-backed
  fact read only on a blanket dead-end.
- [`bound_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/bound_leaf_shape.rs):
  an ordinary bound's shape over every combination of its facts.
- [`dispatch_owner.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/dispatch_owner.rs):
  the owner of a dispatched variant's associated type, and each hop of its search, over every
  combination of their facts.
- [`error_kind_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/error_kind_fix.rs):
  a source error's error-kind fixes over every combination of their facts.
- [`routing_hint.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/routing_hint.rs):
  a missing component's route over every combination of its facts, and which keys lie on a path.
- [`key_segment_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/key_segment_fix.rs):
  a near miss's generic key over every near miss of a one- and two-parameter path and every set of
  concretely wired positions, and the position at which a wired key holds a concrete type of its
  own, over every sequence of up to three compared segments.

## Source

- [`resolve/classify/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/classify):
  the leaf classifiers, and in `fix/` the finders of what a `help` names; `leaf.rs` holds the
  compiler reads behind the `DelegateComponent` facts.
- [`diagnosis/leaf/delegate_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/delegate_leaf_shape.rs)
  in `cargo-cgp-error-processing`: the facts trait and the shape decision, and
  [`bound_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/bound_leaf_shape.rs)
  beside it for an ordinary bound, whose facts `resolve/classify/dispatch_payload.rs` and
  `error_kind.rs` read and `bound_leaf.rs` names, and
  [`dispatch_owner.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/dispatch_owner.rs)
  for a dispatched type's owner, whose facts `resolve/classify/fix/dispatch_mismatch.rs` reads.
- [`resolve/data/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/data):
  the extensible-data traits and `read_partial`.
- [`resolve/label/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/label):
  each hop, and the list resugaring.
