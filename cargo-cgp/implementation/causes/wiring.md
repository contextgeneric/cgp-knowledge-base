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
- **A table is recognized in two ways.** The structural test, that the owner is a proper part of the
  parent's `Self`, is the only one that reaches an *empty* table
  (`tests/ui/hidden/unsatisfied-dependency/empty_dispatch_table.rs`). The other, that the owner
  wires some key and has no impl of the trait, covers an aggregate provider. Having wired keys is
  not enough on its own, as a `#[cgp_computer]` provider wires its promotions
  (`tests/ui/checks/check-trait-failure/handlers/cgp_computer_no_error_type_call.rs`).
- **A redirect path off the context is never "not a provider".** The lookup ran in a provider's own
  `open` table, so the leaf is a missing dispatch entry. On a provider with its own impl, the leaf
  is kept only when one argument explains the mismatch.
- **A path recovered from a call with an inferred input ends in a placeholder.** On the context, the
  leaf drops that tail and names the path the programmer can wire. The shorter path claims that no
  entry exists for *any* value of the unknown. The leaf is therefore kept only when the solver finds
  that the lookup can hold for none
  (`tests/ui/hidden/unsatisfied-dependency/placeholder_error_route_leaf.rs`).

A namespace-lookup bound follows the same split by its table. Its trait is a namespace as [the
recognizers](../typed-resolution/recognizers.md#namespaces) tell, and its key is a path or a
component's. A provider can also bound an ordinary type by a namespace. The entry is then missing
from the namespace, and wiring the context for the type adds none, so the walk leaves such a bound
as an ordinary one (`tests/ui/checks/unregistered-namespace-path/type_lookup_in_provider_bound.rs`).
For a key that the context lacks, the walk ends at the context's own lookup, before the namespaces
it joins. A lookup bound on the context is therefore a leaf only where the program writes the bound
itself, as in a provider's `where` clause
(`tests/ui/checks/unregistered-namespace-path/namespace_lookup_in_provider_bound.rs`). Such a bound
can also name another table, and the leaf is then an entry missing from that one
(`tests/ui/checks/unregistered-namespace-path/namespace_lookup_in_another_table.rs`).

**The causes are named without the compiler.** `cargo-cgp-wiring` builds each cause of this
document. It asks its context for what it needs to know of the program, as
[the compiler's context](../architecture.md#the-compilers-context) describes. Its own questions are
how a path is spelled, how two segments of a key compare, which namespace an entry joins, which path
a component registers, and whether a bound looks a key up in a namespace.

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

A missing key gets a `help` that adds it, after any near miss, apart from
[the keys below](#keys-that-need-care):

| Case | `help` |
| --- | --- |
| Missing wiring (`CGP-E113`) | `` wire `CredentialTypeProviderComponent` to a provider in the wiring of `App` `` |
| Missing dispatch entry (`CGP-E114`) | `` add an entry for `@ComputerComponent.Sink.Digest` to `ByteSink` `` |
| A near miss | `` a similar key exists in the wiring of `App`: `@app.GreeterComponent` `` |

The fixtures are `tests/ui/checks/check-trait-failure/resolution/foreign_getter_missing_wiring.rs`,
`tests/ui/checks/check-trait-failure/missing-wiring/open_aggregate_missing_entry.rs`, and
`tests/ui/checks/unregistered-namespace-path/namespace_not_inheriting_base.rs`.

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
