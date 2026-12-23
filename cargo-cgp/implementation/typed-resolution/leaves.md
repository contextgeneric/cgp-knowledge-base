# Leaves by domain

Each part describes the leaves of one domain. [Root causes](../causes/README.md) holds the rules.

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

## Decoding, classifying, and rendering a leaf

## Tests

- [`dispatch_owner.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/dispatch_owner.rs):
  the owner of a dispatched variant's associated type, and each hop of its search, over every
  combination of their facts.
- [`error_kind_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/error_kind_fix.rs):
  a source error's error-kind fixes over every combination of their facts.

## Source

- [`diagnosis/leaf/delegate_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/delegate_leaf_shape.rs)
  in `cargo-cgp-error-processing`: the facts trait and the shape decision, and
  [`bound_leaf_shape.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/bound_leaf_shape.rs)
  beside it for an ordinary bound, whose facts `resolve/classify/dispatch_payload.rs` and
  `error_kind.rs` read and `bound_leaf.rs` names, and
  [`dispatch_owner.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/dispatch_owner.rs)
  for a dispatched type's owner, whose facts `resolve/classify/fix/dispatch_mismatch.rs` reads.
