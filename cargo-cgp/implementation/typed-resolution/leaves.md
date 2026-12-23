# Leaves by domain

Each part describes the leaves of one domain. [Root causes](../causes/README.md) holds the rules.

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

## Decoding, classifying, and rendering a leaf

## Tests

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
