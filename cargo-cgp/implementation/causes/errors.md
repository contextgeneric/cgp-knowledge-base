# Source errors

A source error that an error raiser dispatches on its kind is the cause when its type has no error
kind.

## Leaves

`bound_leaf_shape` decides this leaf, as [Unmet bounds](bounds.md#leaves) describes, after the fact of [a
dispatched payload](dispatch.md#leaves).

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

## Leads

The lead reads as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Source error without an error kind | `CGP-E132` | `` `ConfigError` has no error kind: it does not implement `core::error::Error` `` |

## Helps

A source error without an error kind (`CGP-E132`) gets
`` implement `core::error::Error` for `ConfigError` `` for a type of the checked crate. A route
`help` follows in the form of the context's wiring. A bare key gets
`` or replace `ErrorRaiserComponent: RaiseBoxedStdError` with `open ErrorRaiserComponent;` and one entry for each source type the context raises, with `ConfigError`'s routed to a raiser that formats it through `Debug` ``,
and a redirect, from `open` or a `=> @path` entry, gets the source's entry under the path it reads.
The route names no provider, and it needs a formatting trait that the solver confirms.

## Tests

- [`error_kind_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/tests/error_processing/error_kind_fix.rs):
  a source error's error-kind fixes over every combination of their facts.
- [`tests/ui/checks/check-trait-failure/errors/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/checks/check-trait-failure/errors):
  the domain's causes, end to end.

## Source

- [`classify/error_kind.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/resolve/classify/error_kind.rs):
  the facts of the source and of its route.
- [`error_kind_fix.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/diagnosis/leaf/error_kind_fix.rs):
  the decision.
