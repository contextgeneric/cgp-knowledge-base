# Provider problems

A wired type that does not provide its component is one cause, and an unmet `DelegateComponent` is
decided here between it and [the entries that a context or a table lacks](README.md#the-domains).

## Leaves

An unmet `DelegateComponent` needs real judgment, since it depends on who owns the lookup:

| Owner | Leaf |
| --- | --- |
| The context | Missing wiring (`[CGP-E113]`), by marker or whole path |
| A table a provider holds as a parameter, or an aggregate provider | Missing dispatch entry (`[CGP-E114]`) |
| A type with no impl of the provider trait | Not a provider (`[CGP-E115]`) |
| A provider with its own impl, one argument explaining the mismatch | Provider for other arguments (`[CGP-E127]`) |
| A provider with its own impl, otherwise | Dropped as a routing dead-end |

The choice among these rows runs without the compiler. `delegate_leaf_shape` in
`cargo-cgp-providers` picks the shape of an `UnmetLookup`. The lookup itself says whether its owner
is the context, and which obligation is above it. The decision asks its context for
[each other fact](../architecture.md#the-compilers-context) that a row turns on:

- whether the key is a path (`CanSplitPath`),
- whether the lookup is a blanket dead-end (`CanRecognizeBlanketDeadEnd`),
- which other arguments the provider takes (`CanFindOtherArguments`),
- whether the lookup reads a table inside the provider above it (`CanRecognizeDispatchLookup`),
- whether the owner wires some other key (`CanFindOwnerImpl`).

The order of the rows is therefore tested without a compiler. The finder of the other arguments runs
the trait solver, so the decision asks for it at most once, and only on a blanket dead-end.

**`unmet_lookup_cause` names the cause that a shape is.** The causes of the first two rows come from
[the crate of missing wiring](wiring.md#leaves), and those of the others from this domain. The
function gives the context's own leaf, since the causes of two domains fit no enum of one, or drops
the lookup as a dead-end. A [mismatch on the `Delegate` of an entry](bounds.md#leaves) asks only
whether the lookup is a dead-end, through `CanRecognizeDeadEndLookup` of `cargo-cgp-facts`.

**An obligation is read as a place for a provider only when every type in it is known.** The
decisions on the other arguments, and on [the fixes](#helps) for a type that is no provider, start
from such a `ProviderSlot`. A type that a call leaves open and a parameter give none, since a fix
that the solver confirms there would be confirmed for a guess. An associated type gives none either,
also where the program settles it, since the obligation does not hold the type that it stands for.

**The other arguments are judged one position at a time,** over all the impls that the provider's
type has of the trait. An argument is rejected when no impl takes it, whatever else those impls
take, and the cause is named only when exactly one is. Two impls that accept one argument each
therefore name nothing, although neither fits. An impl whose header names an associated type
accepts any type there, so a mismatch with it is not named.

**An empty table that the provider's type does not hold is taken for a wired type.** A provider can
look a key up in a table that its context names by an associated type. Such a table is neither the
context nor a part of the provider, and without an entry nothing shows that it is a table. The leaf
is then `[CGP-E115]` on the table, where an entry is missing. Its fixes are found for the provider
above the lookup, so a `help` can credit the table with a component that this provider provides
(`tests/ui/checks/check-trait-failure/providers/table_from_associated_type.rs`).

A context that is [required over every lifetime](../typed-resolution/walk.md#re-rooting-at-another-context)
is not recognized as the context either, so its missing wiring reads as `[CGP-E115]` too
(`tests/ui/checks/check-trait-failure/resolution/every_lifetime_context_unwired.rs`).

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
another instance of a generic context counts as well, and hides the cause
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

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`helps.rs`, `describe.rs`, and `hops.rs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-providers/tests/providers):
  the `help`s, the sentences, and the step above a not-a-provider leaf, over the domain alone.
- [`delegate_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-providers/tests/providers/delegate_leaf_shape.rs):
  the `DelegateComponent` leaf's shape over every combination of its facts, and the solver-backed
  fact read only on a blanket dead-end.
- [`unmet_lookup_cause.rs`, `other_arguments.rs`, `adapters.rs`, `provided_components.rs`, `core_provider.rs`, and `hand_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-providers/tests/providers):
  what each decision names, over a program given as lists: the cause of a lookup, the one rejected
  argument, the fixes for a type that is no provider with their limits and order, and the entry
  written by hand.
- [`tests/driver/unmet_lookups.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/unmet_lookups.rs):
  a dead-end, a lookup in a provider's table, and the other arguments, over programs that the
  compiler built.
- [`tests/driver/provider_slots.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/provider_slots.rs):
  which obligations are a place for a provider, and what is read of one.
- [`tests/driver/provider_fixes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/provider_fixes.rs)
  and
  [`hand_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/hand_wiring.rs):
  the same decisions on the fixes and on `[CGP-E128]`, over programs that the compiler built.
- `tests/ui/checks/check-trait-failure/providers/`, `tests/ui/checks/check-trait-failure/handlers/`,
  and `tests/ui/hidden/unsatisfied-dependency/`: most snapshots of the domain's causes.

## Source

- [`classify/fix/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/classify/fix):
  `adapter`, `core_provider`, `hand_wiring`, `other_arguments`, and `provided_components`, what the
  compiler answers to the decision of the same subject.
- [`classify/reportable.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/reportable.rs)
  and
  [`classify/known.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/known.rs):
  the reading of an unmet lookup with its two shapes off the context, and of an obligation known
  well enough to confirm a fix.
- [`cargo-cgp-providers`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-providers):
  the causes with their sentences, `help`s, and codes, and the decisions that name them.
  `delegate_leaf_shape.rs` holds the shape decision, and `unmet_lookup.rs` what it asks that no
  other domain does.
