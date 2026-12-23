# Unmet bounds

An ordinary trait bound that fails is itself the cause, and so is an associated type that is another
type than the one required.

## Leaves

An ordinary bound gets one more step before it becomes `[CGP-E117]`. The driver reads facts about
the bound and the hop above it by `DefId`, and `bound_leaf_shape` in `cargo-cgp-error-processing`
chooses the leaf from them.

**Any other associated type is read by normalizing the projection,** so one query covers a
`UseType<T>` wiring and a hand-written impl alike. The `abstract type` wording needs all three
things [`#[cgp_type]`](../../../cgp/reference/macros/cgp_type.md) generates, because it offers
`UseType<T>` as the fix.

The `help` facts of one leaf come from the hop above it, in `resolve/classify/fix/`:

- **A `UseDyn` component's bound:** an ordinary bound under `UseDyn<Tag>`'s impl, whose trait has an
  impl for `AsDyn`, is the field's value lacking the trait `#[derive_dyn]` generates. Its `help`
  names the field and that trait. The impl's other bounds, such as the value's `Deref`, get none
  ([`use_dyn_field_of_consumer_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/use_dyn_field_of_consumer_trait.rs),
  [`use_dyn_field_without_deref`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/use_dyn_field_without_deref.rs)).
  On a partial value's context, the `help` says that dyn providers are not supported there, since
  the field's trait object is over the struct
  ([`builder_step_use_dyn_on_partial`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/builder_step_use_dyn_on_partial.rs)).

## Leads

The leads read as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Abstract-type mismatch | `CGP-E116` | `` abstract type `Error` of `HasErrorType` on `App` is `String`, but `AppError` is required `` |
| Ordinary bound | `CGP-E117` | `` the trait bound `f64: Eq` is not satisfied `` |
| Unbounded type parameter | `CGP-E129` | `` the type parameter `Context` of `run` is not bounded by `CanGreet` `` |

One corner of the wording is easy to break:

- **An associated type outside CGP reads `associated type` and carries no `help`,** since no wiring
  entry fixes it
  ([`plain_assoc_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/plain_assoc_type_mismatch.rs)).

## Helps

A `UseDyn` field gains a `help` from the hop above it:

- **A `UseDyn` field's value** (`CGP-E117`) gets
  ``the field `greeter` must hold `dyn DynGreeter<App>`, the trait `#[derive_dyn]` generates for `CanGreet` ``,
  or on a partial context
  ``dyn providers are not supported on a partial context, such as the builder of `Service` with `greeter` set``.

## Tests

- [`bound_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/bound_leaf_shape.rs):
  an ordinary bound's shape over every combination of its facts.
- [`tests/ui/checks/check-trait-failure/constrained-key/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/constrained-key),
  [`tests/ui/checks/check-trait-failure/types/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/types),
  [`tests/ui/checks/check-trait-failure/field-types/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/field-types),
  [`tests/ui/checks/ordinary-trait-bound/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/ordinary-trait-bound),
  and [`tests/ui/hidden/unsatisfied-dependency/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/hidden/unsatisfied-dependency):
  the domain's causes, end to end.

## Source

- [`classify/bound_leaf.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/bound_leaf.rs) and
  [`classify/fix/dyn_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/fix/dyn_field.rs):
  the leaf that an ordinary bound is, and a `UseDyn` field's hint.
- [`bound_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/bound_leaf_shape.rs):
  the shape decision.
