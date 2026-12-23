# Missing wiring

A context or a delegation table that lacks an entry is the cause, named by the component marker or
by the whole path of the key.

## Leaves

[Provider problems](providers.md#leaves) gives the decision between these leaves and the others behind an
unmet `DelegateComponent`. These corner cases are the ones a change is likely to break:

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

A namespace-lookup bound follows the same split by its table. It is recognized by a lone `Delegate`
associated type plus CGP evidence (CGP's own trait, an impl keyed by a marker or path, or a parent
showing the same), so a user's namespace is caught and a lookalike is not.

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Missing wiring, by marker or path | `CGP-E113` | `` missing wiring for `BarProviderComponent` on `App` `` |
| Missing dispatch entry | `CGP-E114` | `` missing entry for `Tagged<Bytes>` in provider `SinkHandlers` `` |

One corner of the wording is easy to break:

- **A missing redirect reads the same whether it came from a namespace or from `open`,** with the
  whole path as the key rather than its flattened item name, and each `RedirectLookup` hop names its
  own table
  ([`multi_redirect_missing`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/unregistered-namespace-path/multi_redirect_missing.rs),
  [`open_aggregate_missing_entry`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/open_aggregate_missing_entry.rs)).

## Helps

A missing-wiring leaf also carries, for its `help`, the statement its context's wiring lacks when no
lookup reaches the entries the context wires for the component. The driver reads the context's path
entries, the namespace it joins, and the path the component registers in `DefaultNamespace`. The
rustc-free `routing_hint` then chooses the join, the inheritance, or the `open` statement. A join is
a blanket entry bounded by a namespace over the context alone. Any other blanket entry, such as a
bare-key `for` loop over `DefaultImpls1<Component>`, leaves out every routing hint, since a join
beside it would overlap it
([`log_paths_without_default_namespace`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_without_default_namespace.rs),
[`log_paths_beside_default_impls_loop`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/log_paths_beside_default_impls_loop.rs)).

A missing component whose entries the context wires where no lookup reaches them (`CGP-E113`) gets
a `help` that adds the missing statement, before the wiring one: `` add `namespace DefaultNamespace;` to the wiring of `App` ``,
`` make `AppNamespace` inherit `DefaultNamespace`, as `cgp_namespace! { new AppNamespace: DefaultNamespace { … } }` ``,
or `` add `open ErrorRaiserComponent;` to the wiring of `App`, before its entries ``. It too stays
only when every route names the same one.

These cases need care:

- **A key holding a reference or a lifetime** gets no `help`, since the compiler erased the lifetime
  and the entry cannot be pasted as written
  ([`higher_ranked_descent`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/higher_ranked_descent.rs)).
- A near miss that lacks the segment of one of its
  component's parameters, as `@ComputerComponent.Shape` for a missing
  `@ComputerComponent.Area.Shape`, names the parameter and the generic key in place of the near
  miss:
  `` the key `@ComputerComponent.Shape` lacks a segment for the parameter `Code` of `ComputerComponent`; write it as `@ComputerComponent.<Code> Code.Shape` ``.
  The rustc-free `key_segment_fix` leaves it out when the context keys the input under a concrete
  value at that position, which the generic key would overlap. The rustc-free `concrete_position`
  finds such a position for each wired key
  ([`dispatch_handler_key_without_code_segment`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment.rs),
  [`dispatch_handler_key_without_code_segment_beside_concrete_code`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/dispatch_handler_key_without_code_segment_beside_concrete_code.rs)).
- **A fieldless variant's missing `Nil` entry** (`CGP-E113`) gets
  ``the variant `Empty` has no fields, so it dispatches its payload as `Nil`, which `use cgp::core::field::types::Nil;` imports``,
  before the wiring `help`.

## Tests

- [`routing_hint.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/routing_hint.rs):
  a missing component's route over every combination of its facts, and which keys lie on a path.
- [`key_segment_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/key_segment_fix.rs):
  a near miss's generic key over every near miss of a one- and two-parameter path and every set of
  concretely wired positions, and the position at which a wired key holds a concrete type of its
  own, over every sequence of up to three compared segments.
- [`tests/ui/checks/check-trait-failure/missing-wiring/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/missing-wiring),
  [`tests/ui/checks/unregistered-namespace-path/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/unregistered-namespace-path),
  and [`tests/ui/hidden/unsatisfied-dependency/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/hidden/unsatisfied-dependency):
  the domain's causes, end to end.

## Source

- [`classify/leaf.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/leaf.rs):
  the compiler reads behind the `DelegateComponent` facts.
- [`classify/fix/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/classify/fix):
  `routing`, `key_segment`, and `near_miss`.
- [`routing_hint.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/routing_hint.rs) and
  [`key_segment_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/key_segment_fix.rs):
  the decisions.
