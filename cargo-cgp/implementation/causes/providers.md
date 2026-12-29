# Provider problems

A wired type that does not provide its component is one cause, and an unmet `DelegateComponent` is
decided here between it and [the entries that a context or a table lacks](README.md#the-domains).

## Leaves

An unmet `DelegateComponent` needs real judgment, since it depends on who owns the lookup:

| Owner | Leaf |
| --- | --- |
| The context | Missing wiring (`[CGP-E113]`), by marker or whole path |
| A table: a type that a bound looks a key up in, or an aggregate provider | Missing dispatch entry (`[CGP-E114]`) |
| A type with no impl of the provider trait | Not a provider (`[CGP-E115]`) |
| A provider with its own impl, one argument explaining the mismatch | Provider for other arguments (`[CGP-E127]`) |
| A provider with its own impl, otherwise | Dropped as a routing dead-end |

The choice among these rows runs without the compiler. `delegate_leaf_shape` in
`cargo-cgp-providers` picks the shape of an `UnmetLookup`. The lookup itself says whether its owner
is the context, and which obligation is above it. The decision asks its context for
[each other fact](../architecture.md#the-compilers-context) that a row turns on:

- whether the key is a path, for a lookup on the context (`CanSplitPath`),
- which trait the obligation above asks for, and of which type (`CanReadBoundParts`),
- whether the key is that trait's component (`CanReadComponentKey`, `CanMatchKey`),
- whether the owner has an impl of its own of that trait, or wires some key (`CanFindOwnerImpl`),
- which other arguments the provider takes (`CanFindOtherArguments`).

The order of the rows is therefore tested without a compiler. The finder of the other arguments runs
the trait solver, so the decision asks for it at most once, and only for a provider with an impl of
its own.

**A lookup says how its owner is meant.** The delegation blanket of a provider trait looks the
trait's own component up in the table of the type that the trait is asked of. Only such a lookup is
about a type that was wired as a provider, and `is_forwarded_lookup` recognizes it. Any other lookup
is a bound, so its owner is a table, and the cause is the missing entry. The table can be empty.
These bounds look an entry up:

- **On another type:** a dispatcher's own parameter
  (`tests/ui/hidden/unsatisfied-dependency/empty_dispatch_table.rs`), a table that the context
  names by an associated type
  (`tests/ui/checks/check-trait-failure/providers/table_from_associated_type.rs`), or a table that
  an entry of another one forwards to
  (`tests/ui/checks/check-trait-failure/missing-wiring/forwarding_to_empty_table.rs`).
- **On the provider itself, for another key:** a provider that asks for an entry of its own table
  (`tests/ui/checks/check-trait-failure/missing-wiring/provider_table_missing_entry.rs`).
- **Through a trait that is no component:** a blanket trait over tables
  (`tests/ui/checks/check-trait-failure/missing-wiring/table_behind_blanket_trait.rs`), or an entry
  that asks for another entry of its table
  (`tests/ui/checks/check-trait-failure/missing-wiring/entry_needs_entry_of_its_table.rs`).

A provider that asks for its own component in its own table cannot be told from the blanket, so that
lookup is dropped, and the compiler's error stays
(`tests/ui/checks/check-trait-failure/missing-wiring/provider_asks_for_its_own_component.rs`).

**`unmet_lookup_cause` names the cause that a shape is.** The causes of the first two rows come from
[the crate of missing wiring](wiring.md#leaves), and those of the others from this domain. The
function gives the context's own leaf, since the causes of two domains fit no enum of one, or drops
the lookup as a dead-end. A [mismatch on the `Delegate` of an entry](bounds.md#leaves) is
another cause, and never a dead-end.

**An obligation is read as a place for a provider only when every type in it is known.** The
decisions on the other arguments, and on [the fixes](#helps) for a type that is no provider, start
from such a `ProviderSlot`. A type that a call leaves open and a parameter give none, since a fix
that the solver confirms there would be confirmed for a guess. An associated type gives none either,
also where the program settles it, since the obligation does not hold the type that it stands for.

**The other arguments are judged one position at a time,** over all the impls that the provider's
type has of the trait. An argument is rejected when no impl takes it, whatever else those impls
take, and the cause is named only when exactly one is. Two impls that accept one argument each
therefore name nothing, although neither fits. An associated type in a header counts as the type
that it stands for, and the message names that type
(`tests/ui/checks/check-trait-failure/providers/provider_for_associated_type.rs`).

**A mismatch with an associated type of the impl's own parameter gives no cause.** For a header such
as `Shower<Self::Value>`, the walk compares the types before the program settles that one. It takes
the impl for a match whose bounds all hold, and the error keeps the compiler's notes
(`tests/ui/checks/check-trait-failure/providers/provider_for_associated_type_of_parameter.rs`). When
another part of the argument differs, the cause is named, and the argument reads as the impl writes
it, as `(u8, <_ as HasValue>::Value)`.

**An impl for another instance of the provider's type gives no cause either.** Where `Say<u8>` is
wired and only `Say<u16>` has an impl, no argument of the trait explains the mismatch, so the
compiler's notes stay
(`tests/ui/checks/check-trait-failure/providers/provider_for_another_instance.rs`).

[Missing wiring](wiring.md#leaves) gives the corner cases of the first two rows. A dead-end stays
dropped because its real cause runs down another branch, so reporting it would blame the wrong type
(`tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs`).

A `[CGP-E115]` leaf for the core provider `UseDispatch` or `UseDyn<Tag>` reads its `help` facts from
the hop above it. It names the component's consumer trait, which lacks `#[derive_dispatch]` or
`#[derive_dyn]`. The leaf arises only for a provider with no impl of the trait, so a component with
the attribute never reaches it
(`tests/ui/checks/check-trait-failure/dispatch/use_dispatch_without_derive_dispatch.rs`,
`tests/ui/checks/check-trait-failure/providers/use_dyn_without_derive_dyn.rs`).

### Wiring without `IsProviderFor`

The context's own `IsProviderFor` is the one scaffolding bound that can itself be the cause. The
delegation blanket a consumer call routes through requires it, `delegate_components!` writes it, and
a hand-written `DelegateComponent` impl does not. A context with such an impl therefore passes a
check of the component, yet fails at a call. When only scaffolding fails, and the context has no
`IsProviderFor` impl for the component, the leaf is `[CGP-E128]`
(`tests/ui/hidden/unsatisfied-dependency/hand_delegate_without_is_provider.rs`). A context that has
the `IsProviderFor` impl, for the component or for every key, is left alone, since the delegate is
then at fault
(`tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_called.rs`). The impl of
another instance of a generic context does not count
(`tests/ui/hidden/unsatisfied-dependency/hand_delegates_beside_macro_wiring.rs`). Where the
program's own macro wrote the `DelegateComponent` impl, the leaf has no `help`, since the source
holds a call of the macro in place of the impl
(`tests/ui/hidden/unsatisfied-dependency/hand_delegate_written_by_macro.rs`).

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Not a provider | `CGP-E115` | `` `NotAGreeter` is not a provider of `Greeter` `` |
| Provider for other arguments | `CGP-E127` | `` `GreetPerson` implements `Greeter` only for `Person`, not `Robot` `` |
| Wiring without `IsProviderFor` | `CGP-E128` | `` the wiring of `GreeterComponent` on `App` has no `IsProviderFor` impl `` |

These corners of the wording are easy to break:

- **The step above a not-a-provider leaf reads as a requirement,**
  ``provider trait `Greeter` required of provider `NotAGreeter` with context `App` ``, rather than
  as the impl the provider lacks.
- **A provider for other arguments names no fix,** since only the reader knows whether the wiring or
  the provider should change. Several impls join with "or", and an impl's own generic parameters
  print as `_`.

## Helps

The `help`s read as follows, for `CGP-E115` where the row names no code:

| Case | `help` |
| --- | --- |
| The type provides other components | `` `SayBye` provides `Farewell`: wire it under `FarewellComponent`, or wire a provider of `Greeter` here `` |
| An adapter makes it a provider | `` wire `WithProvider<ReadDisplayName>` in place of `ReadDisplayName`, with `use cgp::core::component::WithProvider;` in scope `` |
| `UseField` on a getter of several methods | `` wire `UseFields` in place of `UseField<Symbol!("width")>`, which reads each method's field by the method's name `` |
| `UseDelegate` without `#[derive_delegate]` | `` dispatch with `open AreaCalculatorComponent;` and one `@AreaCalculatorComponent.Shape: <provider>` entry per type, in place of `UseDelegate<AreaTable>` `` |
| `UseDispatch` without `#[derive_dispatch]` | `` add `#[derive_dispatch]` to `CanEncode`, and mark the value each method dispatches on with `#[dispatch]` `` |
| `UseDyn<Tag>` without `#[derive_dyn]` | `` add `#[derive_dyn]` to `CanGreet` `` |
| Wiring without `IsProviderFor` (`CGP-E128`) | `` replace the hand-written `DelegateComponent` impl with `delegate_components! { App { GreeterComponent: GreetHello } }` `` |

The fixtures are `tests/ui/checks/check-trait-failure/providers/wrong_component_provider_check.rs`,
`tests/ui/checks/check-trait-failure/providers/field_getter_wired_bare.rs`,
`tests/ui/checks/check-trait-failure/providers/getter_multi_method_use_field.rs`, and
`tests/ui/checks/check-trait-failure/providers/use_delegate_without_derive.rs`, beside those that
[the leaves](#leaves) cite. The solver confirms an adapter, another component, and `UseFields`, as
[the premises of every `help`](README.md#the-fix-helps) say. `UseDelegate` gets its `help` only on a
component with parameters whose trait has a `RedirectLookup` impl.

For a context with a lifetime, the `help` of `CGP-E128` writes `View<'_>`, which compiles
(`tests/ui/hidden/unsatisfied-dependency/hand_delegate_of_borrowing_context.rs`).

**No adapter is known by its name.** An impl of the provider trait counts when its `Self` is a type
with one argument, and that argument is a type parameter that the impl bounds by a trait.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`helps.rs`, `describe.rs`, and `hops.rs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-providers/tests/providers):
  the `help`s, the sentences, and the step above a not-a-provider leaf, over the domain alone.
- [`delegate_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-providers/tests/providers/delegate_leaf_shape.rs):
  the `DelegateComponent` leaf's shape over every combination of its facts, and the solver-backed
  fact read only for a provider with an impl of its own.
- [`unmet_lookup_cause.rs`, `other_arguments.rs`, `adapters.rs`, `provided_components.rs`, `core_provider.rs`, and `hand_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-providers/tests/providers):
  what each decision names, over a program given as lists: the cause of a lookup, the one rejected
  argument, the fixes for a type that is no provider with their limits and order, and the entry
  written by hand.
- [`cargo-cgp-rustc-providers/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-providers/tests):
  over programs that the compiler built: a bound read as a lookup, the other arguments, which
  obligations are a place for a provider, and the same decisions on the fixes and on `[CGP-E128]`.
- [`leaf_order.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/leaf_order.rs):
  a lookup of the component and one of another key, on a provider with an impl of its own.
- `tests/ui/checks/check-trait-failure/providers/`, `tests/ui/checks/check-trait-failure/handlers/`,
  and `tests/ui/hidden/unsatisfied-dependency/`: most snapshots of the domain's causes.

## Source

- [`cargo-cgp-rustc-providers`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-providers):
  `adapter`, `core_provider`, `hand_wiring`, `other_arguments`, and `provided_components`, what the
  compiler answers to the decision of the same subject, `reportable`, the reading of an unmet
  lookup, and `known`, that of an obligation known well enough to confirm a fix.
- [`cargo-cgp-providers`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-providers):
  the causes with their sentences, `help`s, and codes, and the decisions that name them.
  `delegate_leaf_shape.rs` holds the shape decision, and `unmet_lookup.rs` what it asks that no
  other domain does.
