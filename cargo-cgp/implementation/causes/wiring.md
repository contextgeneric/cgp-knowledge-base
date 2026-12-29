# Missing wiring

A context or a delegation table that lacks an entry is the cause, named by the component marker or
by the whole path of the key.

## Leaves

[Provider problems](providers.md#leaves) gives the decision between these leaves and the others
behind an unmet `DelegateComponent`. A change is likely to break these corner cases:

- **The context's lookup is terminal even when an impl unifies.** A wired key would hold and never
  become a node, and the blanket a namespace join writes unifies with every key. The exception is a
  forwarding entry (`Key -> Bundle`). The context does carry that entry, so the walk descends into
  that table's lookup
  (`tests/ui/checks/check-trait-failure/missing-wiring/direct_delegation_missing_key.rs`).
- **A table is recognized in two ways.** [The lookup itself](providers.md#leaves) shows that a bound
  asks for the entry, which is the only sign of an *empty* table. A lookup that a provider trait
  makes for its component says nothing of the kind. There, an owner that wires some key and has no
  impl of the trait is an aggregate provider. Having wired keys is not enough on its own, as a
  `#[cgp_computer]` provider wires its promotions
  (`tests/ui/checks/check-trait-failure/handlers/cgp_computer_no_error_type_call.rs`).
- **A redirect path off the context is never "not a provider".** No provider trait has a path for
  its component, so the leaf is a missing dispatch entry.
- **A path recovered from a call with an inferred input ends in a placeholder.** On the context, the
  leaf drops that tail and names the path the programmer can wire. The shorter path claims that no
  entry exists for *any* value of the unknown. The leaf is therefore kept only when the solver finds
  that the lookup can hold for none
  (`tests/ui/hidden/unsatisfied-dependency/placeholder_error_route_leaf.rs`).

**A lookup in a namespace is a missing entry only where a table's own lookup leads to it.** A table
that joins a namespace, such as an aggregate provider, has no entry for the key, and one in the
table fixes the program
(`tests/ui/checks/unregistered-namespace-path/namespace_aggregate_missing_entry.rs`). The trait is a
namespace as [the recognizers](../typed-resolution/recognizers.md#namespaces) tell, and the key is a
path or a component's.

A provider can also bound a key by a namespace itself. The entry is then missing from the namespace,
and one in a table does not meet the bound, so the walk leaves it as an ordinary one:

- **How the two are told apart:** the requirement above the bound is a lookup only in the first
  case. On the context's own table, every such bound is the provider's, since the walk ends at that
  table's lookup, before the namespaces that it joins
  (`tests/ui/checks/unregistered-namespace-path/namespace_entry_required_by_provider.rs`,
  `tests/ui/checks/unregistered-namespace-path/namespace_lookup_in_another_table.rs`).
- **For an ordinary type:** a `for` loop makes such a bound for each key that it covers, as
  `Item: DefaultImpls1<ShowerComponent, Shows>` for `@ShowerComponent.Item`. The table's own lookup
  then stands directly above the bound, and the cause is the missing entry for the key of that
  lookup (`tests/ui/checks/unregistered-namespace-path/loop_type_unregistered.rs`). Below any other
  requirement, the bound is the provider's
  (`tests/ui/checks/unregistered-namespace-path/type_lookup_in_provider_bound.rs`).

**The causes are named without the compiler.** `cargo-cgp-wiring` builds each cause of this
document. It asks its context for what it needs to know of the program, as [the compiler's
context](../architecture.md#the-compilers-context) describes. Its own questions are how a path is
spelled, how two segments of a key compare, which namespace an entry joins, which path a component
registers, and which key a bound looks up in a namespace or in a table.

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Missing wiring, by marker or path | `CGP-E113` | `` missing wiring for `BarProviderComponent` on `App` `` |
| Missing dispatch entry | `CGP-E114` | `` missing entry for `Tagged<Bytes>` in provider `SinkHandlers` `` |

A missing redirect reads the same whether it came from a namespace or from `open`. Its key is the
whole path rather than the flattened item name, and each `RedirectLookup` hop names its own table
(`tests/ui/checks/unregistered-namespace-path/multi_redirect_missing.rs`,
`tests/ui/checks/check-trait-failure/missing-wiring/open_aggregate_missing_entry.rs`).

## Helps

A key that the context does not wire gets a `help` that adds it, after any near miss, apart from
[the keys below](#keys-that-need-care). An entry that a provider's table lacks (`CGP-E114`) has
none, since its headline names the key and the table already:

| Case | `help` |
| --- | --- |
| Missing wiring (`CGP-E113`) | `` wire `CredentialTypeProviderComponent` to a provider in the wiring of `App` `` |
| A near miss | `` a similar key exists in the wiring of `App`: `@app.GreeterComponent` `` |

The fixtures are `tests/ui/checks/check-trait-failure/resolution/foreign_getter_missing_wiring.rs`
and `tests/ui/checks/unregistered-namespace-path/namespace_not_inheriting_base.rs`.

**Only the entries of the context's own instance count,** for a near miss and for the statements
below. An entry of `<T> Store<T>` is one of `Store<u8>`, and one of `Store<u16>` is not
(`tests/ui/checks/unregistered-namespace-path/near_miss_in_another_instance.rs`,
`tests/ui/checks/unregistered-namespace-path/near_miss_in_a_generic_table.rs`). The comparison runs
without the solver, so that it never leaves out an entry of the instance. It still counts one for
`Pair<T, T>` as one of `Pair<u8, u16>`
(`tests/ui/checks/unregistered-namespace-path/near_miss_in_a_table_of_one_argument.rs`).

A context may wire entries for a component that no lookup reaches. The missing-wiring leaf then
carries, for its `help`, the statement that the context's wiring lacks. The decision `missing_route`
reads the context's path entries, the namespace it joins, and the path the component registers in
`DefaultNamespace`. From these, `routing_hint` chooses the join, the inheritance, or the `open`
statement. A join is a blanket entry bounded by a namespace over the context alone. Any other
blanket entry, such as a bare-key `for` loop over `DefaultImpls1<Component>`, leaves out every
routing hint, since a join beside it would overlap it
(`tests/ui/hidden/unsatisfied-dependency/log_paths_without_default_namespace.rs`,
`tests/ui/hidden/unsatisfied-dependency/log_paths_beside_default_impls_loop.rs`).

The `help` that adds the statement comes before the wiring one, and stays only when every route
names the same statement:

- **The join:** `` add `namespace DefaultNamespace;` to the wiring of `App` ``.
- **The inheritance:**
  `` make `AppNamespace` inherit `DefaultNamespace`, as `cgp_namespace! { new AppNamespace: DefaultNamespace { … } }` ``.
- **The `open` statement:**
  `` add `open ErrorRaiserComponent;` to the wiring of `App`, before its entries ``.

### Keys that need care

These keys take another `help`, or none:

- **A key holding a reference or a lifetime** gets no `help`, since the compiler erased the lifetime
  and the entry cannot be pasted as written
  (`tests/ui/checks/check-trait-failure/resolution/higher_ranked_descent.rs`).
- **A near miss that lacks the segment of one of its component's parameters,** as
  `@ComputerComponent.Shape` for a missing `@ComputerComponent.Area.Shape`, names the parameter and
  the generic key in place of the near miss:
  `` the key `@ComputerComponent.Shape` lacks a segment for the parameter `Code` of `ComputerComponent`; write it as `@ComputerComponent.<Code> Code.Shape` ``.
  `key_segment_fix` leaves it out when the context keys the input under a concrete value at that
  position, which the generic key would overlap. `concrete_position` finds such a position for each
  wired key (`tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment.rs`,
  `tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment_beside_concrete_code.rs`).
- **A fieldless variant's missing `Nil` entry** (`CGP-E113`) gets
  ``the variant `Empty` has no fields, so it dispatches its payload as `Nil`, which `use cgp::core::field::types::Nil;` imports``,
  before the wiring `help`.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`helps.rs` and `describe.rs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring/tests/wiring):
  the `help`s of a missing entry, a key that gets none, and the sentences, over the domain alone.
- [`routing.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-wiring/tests/wiring/routing.rs):
  a missing component's route over every combination of its facts, and which keys lie on a path.
- [`key_segment.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-wiring/tests/wiring/key_segment.rs):
  a near miss's generic key over every near miss of a one- and two-parameter path and every set of
  concretely wired positions, and the position at which a wired key holds a concrete type of its
  own, over every sequence of up to three compared segments.
- [`similar_wired_key.rs`, `missing_segment.rs`, `missing_route.rs`, `missing_entry.rs`, and `namespace_lookup.rs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring/tests/wiring):
  which entries of a program each decision counts, and what each cause names, over a context that
  answers from lists.
- [`cargo-cgp-rustc-wiring/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring/tests):
  the statement that a table's wiring lacks, the near miss of a key, its lacking segment, and a
  bound read as a namespace lookup, over programs that the compiler built.
- [`cargo-cgp-rustc-context/tests/rustc_context/leaves.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/leaves.rs):
  the leaf of a key that is no component's, and of a lookup in a namespace that takes no table.
- `tests/ui/checks/check-trait-failure/missing-wiring/`,
  `tests/ui/checks/unregistered-namespace-path/`, and `tests/ui/hidden/unsatisfied-dependency/`:
  most snapshots of the domain's causes.

## Source

- [`cargo-cgp-rustc-context/src/leaf.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/src/leaf.rs):
  the order in which a bound is tried as each kind of cause.
- [`cargo-cgp-rustc-wiring`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring):
  what the compiler answers on a table's join, a component's registration, a key's segments, and a
  namespace lookup.
- [`cargo-cgp-wiring`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring):
  the causes with their sentences, `help`s, and codes, and the decisions that name them.
  `routing_hint.rs` and `key_segment_fix.rs` hold the choices over plain facts.
- [`cargo-cgp-wiring-key`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/model/cargo-cgp-wiring-key):
  whether a key can be pasted as an entry.
