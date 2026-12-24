# Unmet bounds

An ordinary trait bound that fails is itself the cause, and so is an associated type that is another
type than the one required.

## Leaves

An ordinary bound gets one more step before it becomes `[CGP-E117]`. The driver reads facts about
the bound and the hop above it by `DefId`, and `bound_leaf_shape` in `cargo-cgp-leaf` chooses the
leaf from them. The facts are [a dispatched payload](dispatch.md#leaves) and [a raiser's source
error](errors.md#leaves), and a bound that is neither stays `[CGP-E117]`.

The causes `[CGP-E116]` and `[CGP-E117]` are named without the compiler. `ordinary_bound` and
`assoc_type_mismatch` in `cargo-cgp-bounds` ask their context for
[each fact](../architecture.md#the-compilers-context). This domain alone asks how a bound prints,
what an obligation on `UseDyn` holds, whether `#[derive_dyn]` generated a trait, and what gives the
associated type of a dispatched variant.

**An associated type other than a field's `Value` is read by normalizing the projection,** so one
query covers a `UseType<T>` wiring and a hand-written impl alike. The `abstract type` wording needs
all three things [`#[cgp_type]`](../../../cgp/reference/macros/cgp_type.md) generates, because it
offers `UseType<T>` as the fix. A mismatch on the `Delegate` of `DelegateComponent` is a leaf only
where [an unmet lookup](providers.md#leaves) would be one, so the one on a provider's own table is
dropped (`tests/ui/checks/check-trait-failure/types/delegate_type_mismatch.rs`). An associated type
that does not normalize reads as `_`. A required type that itself names an associated type keeps
that form in the sentence, with what it normalizes to beside it where the program settles that
(`tests/ui/checks/check-trait-failure/types/abstract_type_mismatch_projected.rs`).

[The call-site anchor](../typed-resolution/call-site.md#the-receiver-and-the-candidate-traits) reports an
unbounded type parameter, `[CGP-E129]`, without a walk.

An ordinary bound under `UseDyn<Tag>`'s impl, whose trait has an impl for `AsDyn`, is the field's
value lacking the trait that `#[derive_dyn]` generates. The hop above the leaf gives the `help` that
names the field and that trait. The impl's other bounds, such as the value's `Deref`, get none, and
neither does a field that `Tag` gives by its position, as `Index<0>` does
(`tests/ui/checks/check-trait-failure/field-types/use_dyn_field_of_consumer_trait.rs`,
`tests/ui/checks/check-trait-failure/field-types/use_dyn_field_without_deref.rs`,
`tests/ui/checks/check-trait-failure/field-types/use_dyn_tuple_field_of_consumer_trait.rs`).
On a partial value's context, the `help` says that dyn providers are not supported there, since the
field's trait object is over the struct
(`tests/ui/data/extensible-data/builder_step_use_dyn_on_partial.rs`).

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Abstract-type mismatch | `CGP-E116` | `` abstract type `Scalar` of `HasScalarType` on `Rectangle` is `u32`, but `f64` is required `` |
| Ordinary bound | `CGP-E117` | `` the trait bound `f64: Eq` is not satisfied `` |
| Unbounded type parameter | `CGP-E129` | `` the type parameter `Context` of `run` is not bounded by `CanGreet` `` |

An associated type outside CGP reads `associated type` and carries no `help`, since no wiring entry
fixes it (`tests/ui/checks/check-trait-failure/types/plain_assoc_type_mismatch.rs`).

## Helps

A mismatch of a CGP abstract type names both ways to reconcile the two sides, and a type parameter
the bound to add. Of the ordinary bounds, only a `UseDyn` field's value has a `help`:

| Case | `help` |
| --- | --- |
| Abstract-type mismatch (`CGP-E116`) | `` wire `ScalarTypeProviderComponent` to `UseType<f64>` in the wiring for `Rectangle`, or change the provider to work with `u32` `` |
| `UseDyn` field's value (`CGP-E117`) | `` the field `greeter` must hold `dyn DynGreeter<App>`, the trait `#[derive_dyn]` generates for `CanGreet` `` |
| The same on a partial context | `` dyn providers are not supported on a partial context, such as the builder of `Service` with `greeter` set `` |
| Unbounded type parameter (`CGP-E129`) | `` add the bound `Context: CanGreet` to `run` `` |

The fixtures are `tests/ui/checks/check-trait-failure/types/abstract_type_mismatch.rs` and
`tests/ui/hidden/unsatisfied-dependency/generic_fn_missing_bound.rs`, beside those that
[the leaves](#leaves) cite. [Dispatched payloads](dispatch.md#helps) gives the `help` of a
dispatched variant's associated type.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`cargo-cgp-bounds/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-bounds/tests):
  the `help`s and the sentences, over the domain alone. `ordinary_bound.rs` and `assoc_type.rs`
  hold what each decision names, over a program given as lists: the hint for a `UseDyn` field with
  each case that gets none, and the two types of a mismatch with the key that chooses one.
- [`bound_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-leaf/tests/leaf/bound_leaf_shape.rs):
  an ordinary bound's shape over every combination of its facts.
- [`tests/driver/bound_hints.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/bound_hints.rs):
  the hint for a `UseDyn` field, each bound that gets none, and the facts behind them, over programs
  that the compiler built.
- [`tests/driver/leaves.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/leaves.rs):
  an associated type that the compiler cannot normalize.
- `tests/ui/checks/check-trait-failure/constrained-key/`,
  `tests/ui/checks/check-trait-failure/types/`, `tests/ui/checks/check-trait-failure/field-types/`,
  `tests/ui/checks/check-trait-failure/dispatch/`, `tests/ui/checks/ordinary-trait-bound/`, and
  `tests/ui/hidden/unsatisfied-dependency/`: most snapshots of the domain's causes.

## Source

- [`classify/bound_leaf.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/bound_leaf.rs):
  the facts of the shape decision, and the leaf of each shape.
- [`classify/printed_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/printed_bound.rs)
  and
  [`classify/fix/dyn_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/fix/dyn_field.rs):
  what the compiler answers about a bound's text, an obligation on `UseDyn`, and a dyn trait.
- [`bound_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/model/cargo-cgp-leaf/src/bound_leaf_shape.rs):
  the shape decision.
- [`cargo-cgp-bounds`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-bounds):
  the causes with their sentences, `help`s, and codes, and the decisions that name them, in
  `ordinary_bound.rs`, `dyn_field.rs`, and `assoc_type.rs`.
