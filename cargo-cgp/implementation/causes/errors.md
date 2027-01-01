# Source errors

A type without an error kind is the cause where a provider or a function asks for the kind. An error
raiser does so for its source. The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

## Leaves

`source_cause` in `cargo-cgp-errors` names this leaf, `[CGP-E132]`. It asks its context for [each
fact](../architecture.md#the-compilers-context), so it needs no compiler. A bound on
`ErrorImplKind` gives the leaf below each of these requirements: a component of the program
(`tests/ui/checks/check-trait-failure/errors/error_kind_bound_outside_raiser.rs`), a `#[cgp_fn]`
(`tests/ui/hidden/unsatisfied-dependency/error_kind_bound_in_cgp_fn.rs`), or CGP's `ErrorRaiser`.
Where an abstract type itself asks for the kind, [that cause](bounds.md#leaves) comes first, since
only its message names the abstract type.

**Without a raiser, the leaf names the type to change.** A `Box<ConfigError>` lacks `Error` only
because `ConfigError` does, so the leaf is on `ConfigError`
(`tests/ui/checks/check-trait-failure/errors/error_kind_bound_on_wrapped_error.rs`).
`type_without_error` follows the bounds of each `Error` impl to that type. It finds no such type
where an impl fails for another reason, or for more than one. It also finds none where the type
inside declares the kind `IsUnimplemented`, which rules `Error` out. The bound then stays an
ordinary one, `[CGP-E117]`. Below an error raiser, the leaf names the whole source, since the
context can route it to another raiser as it is.

**The context itself keeps its own message.** The [walk](../typed-resolution/walk.md) follows a
bound on the context into the impl, so it ends at `App: std::error::Error`, below the kind.

The fix facts of the leaf serve its `help`s:

- **The type:** whether the program can implement `Error` for it, and which of `Display` and `Debug`
  the solver confirms for it, `Display` first. The program can where it owns the type and has no
  impl for it yet. A second impl would conflict with one whose bound fails, such as that of a
  `Traced<E>` (`tests/ui/checks/check-trait-failure/errors/wrapped_error_raised.rs`).
- **The route,** only below an `ErrorRaiser`: the `ErrorRaiserComponent` entry of the context that
  the raiser serves. That context can differ from the one that the walk is at. The entry is a
  redirect, from `open` or a `=> @path` entry, with the path it reads, or the bare key wired to that
  raiser. A namespace's blanket join, or an entry that names another provider, gives no route
  (`tests/ui/checks/check-trait-failure/errors/user_error_routed_to_raise_provider.rs`,
  `tests/ui/checks/check-trait-failure/errors/user_error_routed_through_open_entry.rs`,
  `tests/ui/checks/check-trait-failure/errors/user_error_routed_through_redirect_path.rs`,
  `tests/ui/checks/check-trait-failure/errors/user_error_raised_under_default_namespace.rs`).

The context belongs to the identity of the leaf, since each context has a route of its own. Two
contexts that raise one type therefore give two leaves, which the output [states
once](../typed-resolution/output.md#the-coded-headline)
(`tests/ui/checks/check-trait-failure/errors/error_raised_in_two_contexts.rs`).

## Leads

The lead reads as follows:

| Leaf | Code | Reads as |
| --- | --- | --- |
| Type without an error kind | `CGP-E132` | `` `ConfigError` has no error kind: it does not implement `core::error::Error` `` |

## Helps

A type without an error kind (`CGP-E132`) gets
`` implement `core::error::Error` for `ConfigError` `` where the program can write that impl. Below
an error raiser, a route `help` follows in the form of the context's wiring. A bare key gets
`` or replace `ErrorRaiserComponent: RaiseBoxedStdError` with `open ErrorRaiserComponent;` and one entry for each source type the context raises, with `ConfigError`'s routed to a raiser that formats it through `Debug` ``,
and a redirect, from `open` or a `=> @path` entry, gets the source's entry under the path it reads.
The route names no provider, and it needs a formatting trait that the solver confirms. A source that
holds a reference, or is an array or a slice, gets no route, since the entry could not be pasted as
written.
