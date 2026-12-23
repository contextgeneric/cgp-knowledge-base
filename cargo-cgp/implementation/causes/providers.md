# Provider problems

A wired type that does not provide its component is one cause, and an unmet `DelegateComponent` is
decided here between it and [the entries that a context or a table lacks](README.md#the-domains).

## Leaves

An unmet `DelegateComponent` needs real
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

- **A dead-end stays dropped because its real cause runs down another branch,** so reporting it
  would blame the wrong type
  ([`cascade_after_use_site`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/cascade_after_use_site.rs)).

The `help` facts of one leaf come from the hop above it, in `resolve/classify/fix/`:

- **A core provider without its attribute:** a `[CGP-E115]` leaf for `UseDispatch` or `UseDyn<Tag>`
  names the component's consumer trait, which lacks `#[derive_dispatch]` or `#[derive_dyn]`. The
  leaf arises only for a provider with no impl of the trait, so a component with the attribute
  never reaches it
  ([`use_dispatch_without_derive_dispatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/use_dispatch_without_derive_dispatch.rs),
  [`use_dyn_without_derive_dyn`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_dyn_without_derive_dyn.rs)).

### Wiring without `IsProviderFor`

The one scaffolding bound that can itself be the cause is the context's own `IsProviderFor`. The
delegation blanket a consumer call routes through requires it, `delegate_components!` writes it, and
a hand-written `DelegateComponent` impl does not. So such a context passes a check of the component,
yet fails at a call. When only scaffolding fails, and the context has no such impl for the
component, the leaf is `[CGP-E128]`
([`hand_delegate_without_is_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/hand_delegate_without_is_provider.rs)).
A context that has the impl is left alone, since the delegate is then at fault.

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

A core provider gains a `help` from the hop above it:

- **A core provider without its attribute** (`CGP-E115`): `UseDispatch` or `UseDyn<Tag>` on a
  component that lacks the attribute gets
  ``add `#[derive_dispatch]` to `CanEncode`, and mark the value each method dispatches on with `#[dispatch]` ``,
  or `` add `#[derive_dyn]` to `CanGreet` ``.

## Tests

- [`delegate_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/delegate_leaf_shape.rs):
  the `DelegateComponent` leaf's shape over every combination of its facts, and the solver-backed
  fact read only on a blanket dead-end.
- [`tests/ui/checks/check-trait-failure/providers/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/providers),
  [`tests/ui/checks/check-trait-failure/handlers/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/handlers),
  and [`tests/ui/hidden/unsatisfied-dependency/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/hidden/unsatisfied-dependency):
  the domain's causes, end to end.

## Source

- [`classify/fix/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/resolve/classify/fix):
  `adapter`, `core_provider`, `hand_wiring`, `other_arguments`, and `provided_components`.
- [`classify/reportable.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/reportable.rs) and
  [`classify/known.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/known.rs):
  a dead-end, and an obligation known well enough to confirm a fix.
- [`delegate_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/delegate_leaf_shape.rs):
  the facts trait and the shape decision.
