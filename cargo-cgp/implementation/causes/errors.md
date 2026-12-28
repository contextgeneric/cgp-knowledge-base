# Source errors

A source error that an error raiser dispatches on its kind is the cause when its type has no error
kind.

## Leaves

`source_cause` in `cargo-cgp-errors` names this leaf. It asks its context for [each
fact](../architecture.md#the-compilers-context), so it needs no compiler. The cause is an
`ErrorImplKind` bound directly below an `ErrorRaiser` obligation: a source error that an error
raiser dispatches on its kind, which the type lacks. The leaf is then `[CGP-E132]`, which names the
source. Its fix facts say whether the program owns the type and which of `Display` and `Debug` the
solver confirms for it, `Display` first. They also say how the context's own `ErrorRaiserComponent`
entry routes the raiser. That entry is a redirect, from `open` or a `=> @path` entry, with the path
it reads, or the bare key wired to that raiser. A namespace's blanket join, or an entry that names
another provider, gives no route
(`tests/ui/checks/check-trait-failure/errors/user_error_routed_to_raise_provider.rs`,
`tests/ui/checks/check-trait-failure/errors/user_error_routed_through_open_entry.rs`,
`tests/ui/checks/check-trait-failure/errors/user_error_routed_through_redirect_path.rs`,
`tests/ui/checks/check-trait-failure/errors/user_error_raised_under_default_namespace.rs`). A
program's own `ErrorImplKind` bound below another provider keeps `[CGP-E117]`
(`tests/ui/checks/check-trait-failure/errors/error_kind_bound_outside_raiser.rs`).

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
The route names no provider, and it needs a formatting trait that the solver confirms. A source that
holds a reference gets no route, since the entry could not be pasted as written.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`helps.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-errors/tests/errors/helps.rs):
  the lead, the `help`s, and what a merge of two routes keeps, over the domain alone.
- [`source_cause.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/domain/cargo-cgp-errors/tests/errors/source_cause.rs):
  the cause with its format and its route, and each bound that is passed on, over a program given as
  lists.
- [`cargo-cgp-rustc-context/tests/rustc_context/error_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/rustc/cargo-cgp-rustc-context/tests/rustc_context/error_causes.rs):
  the formats and the route that are read for a source, over wiring that the compiler collected.
- [`cargo-cgp-rustc-errors/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-errors/tests):
  what the compiler answers about a source, its raiser, and an entry of the raiser's key.
- `tests/ui/checks/check-trait-failure/errors/`: most snapshots of the domain's cause.

## Source

- [`cargo-cgp-rustc-errors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-errors):
  what the compiler answers about the source and its raiser.
- [`cargo-cgp-errors`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-errors):
  the cause with its sentence, `help`s, and code, and the decision in `source_cause.rs` and
  `raiser_route.rs`.
