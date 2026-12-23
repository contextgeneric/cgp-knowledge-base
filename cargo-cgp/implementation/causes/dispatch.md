# Dispatched payloads

A `#[cgp_auto_dispatch]` or `#[derive_dispatch]` walk reaches each variant's payload, and the cause
is a payload that lacks the trait or gives another associated type.

## Leaves

`bound_leaf_shape` decides this leaf, as [Unmet bounds](bounds.md#leaves) describes.

Its first fact is a `#[cgp_auto_dispatch]` walk's step directly above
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

The `help` facts of an associated type's mismatch come from the hop above it, in
`resolve/classify/fix/`:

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

## Leads

The lead reads as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Dispatched payload without its trait | `CGP-E130` | `` the payload `Square` of the variant `Square` does not implement `HasArea` `` |

## Helps

A dispatched payload without its trait (`CGP-E130`) gets a `help` by its payload. The payloads of
the checked crate share one, `` implement `HasArea` for `Square` and `Triangle` ``, which also says
that `#[cgp_auto_dispatch]` calls each variant's payload. A foreign payload and a fieldless variant
each get a payload struct named after the variant instead. An impl for the foreign type or for
`Nil` would conflict with the macro's blanket impl.

The mismatch of an associated type gains a `help` from the hop above it:

- **A dispatched variant's associated type** (`CGP-E116`) gets
  ``dispatch takes `Summary` from the first variant, so make `SummarizePen` give `String` ``, or
  ``make `Square`'s impl of `HasUnit` give `&str` `` for a payload's impl.

## Tests

- [`dispatch_owner.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/dispatch_owner.rs):
  the owner of a dispatched variant's associated type, and each hop of its search, over every
  combination of their facts.
- [`tests/ui/hidden/unsatisfied-dependency/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/hidden/unsatisfied-dependency)
  and [`tests/ui/checks/check-trait-failure/dispatch/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/dispatch):
  the domain's causes, end to end.

## Source

- [`classify/dispatch_payload.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/dispatch_payload.rs) and
  [`classify/fix/dispatch_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/fix/dispatch_mismatch.rs):
  the facts of a payload, and of a dispatched type's owner.
- [`bound_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/bound_leaf_shape.rs) and
  [`dispatch_owner.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/dispatch_owner.rs):
  the decisions.
