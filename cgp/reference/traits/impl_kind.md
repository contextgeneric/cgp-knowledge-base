# `ErrorImplKind`, `DisplayImplKind`, `IsImplemented`, `IsUnimplemented`

`ErrorImplKind` and `DisplayImplKind` are kind traits: each records, for one foreign trait,
whether a type implements it, as the marker `IsImplemented` or `IsUnimplemented`, so one provider
can serve both kinds of type through impls keyed on the marker.

## Purpose

The kind traits let one provider serve types that implement a foreign trait and types that do not.
An error backend such as `cgp-error-anyhow` converts every `core::error::Error` that is
`Send + Sync + 'static` into its error type with one impl of `ErrorRaiser`. A second impl for a type
that does not implement `Error`, such as
[`ArgumentsWithContext`](../types/arguments_with_context.md), conflicts with the first:

```rust
impl<Context, E: Error + Send + Sync + 'static> ErrorRaiser<Context, E> for RaiseAnyhowError { … }
impl<Context, C> ErrorRaiser<Context, ArgumentsWithContext<'_, C>> for RaiseAnyhowError { … }
```

The compiler reports `E0119`, because coherence assumes the crate that owns `ArgumentsWithContext`
could implement `Error` for it in a later version. A kind trait removes the overlap: the provider
keeps one impl, bounded on the type's kind, and a helper trait gives one impl per kind. The two
helper impls are keyed on different markers, so they never overlap. The three error backends'
standard-error providers and the in-tree `DisplayError` serve the message types this way, and the
backends' [architecture](../../../projects/error/architecture.md#kind-dispatch-in-the-raise-role)
lists their helper traits.

A kind trait can ask about any foreign trait: it answers "does this type implement trait T?" with a
type, and only the crate that owns a type can answer "no" for it, because only that crate could
implement T for the type. `cgp-base-types` defines the two kind traits CGP's error handling needs,
keyed on `Error` for raising and on `Display` for wrapping, and shares the two markers, so another
kind trait can reuse them.

## Definition

The traits are reached through `cgp::core::base::traits` and the markers through
`cgp::core::base::types`; none is in the prelude. Each trait has one associated type, and a
blanket impl gives every implementing type the kind `IsImplemented`:

```rust
pub struct IsImplemented;
pub struct IsUnimplemented;

pub trait ErrorImplKind {
    type Kind;
}

impl<T: core::error::Error> ErrorImplKind for T {
    type Kind = IsImplemented;
}

pub trait DisplayImplKind {
    type Kind;
}

impl<T: core::fmt::Display> DisplayImplKind for T {
    type Kind = IsImplemented;
}
```

`cgp-base-types` gives both message types the kind `IsUnimplemented` for both traits:
`ArgumentsWithContext<'_, Context>` for every `Context: ?Sized`, and `FormattedArguments<'_>`.

## Behavior

Each trait states one law, which the compiler enforces rather than a test:

- **`ErrorImplKind`:** for all `T: Error`, `<T as ErrorImplKind>::Kind` is `IsImplemented`.
- **`DisplayImplKind`:** for all `T: Display`, `<T as DisplayImplKind>::Kind` is `IsImplemented`.

The blanket impl is the only route to `IsImplemented`, and a type that implements the foreign trait
cannot also declare `IsUnimplemented`: the declaration overlaps the blanket impl. For a type that
implements `Error`, this declaration fails:

```rust
impl ErrorImplKind for NotError {
    type Kind = IsUnimplemented;
}
```

The compiler rejects it with ``error[E0119]: conflicting implementations of trait `ErrorImplKind`
for type `NotError` ``. The same check holds the other way: once a crate declares a type
`IsUnimplemented`, adding an `Error` impl for it later fails that crate's build, so the promise
cannot silently break.

A type that implements neither the foreign trait nor the kind trait lacks a kind, and a provider
bounded on the kind trait rejects it. A type that implements `Display` always has the kind
`IsImplemented` for `DisplayImplKind`, so its crate cannot route it to the `IsUnimplemented` side.

A provider keyed on a kind trait adds one lookup for a reader who traces a call through it: from the
source type to its `Kind`, then to the helper impl for that kind.

## Examples

A raiser into `String` serves standard errors, `FormattedArguments`, and a type of the application's
own through `ErrorImplKind`. The helper trait `IntoMessage` has one impl per kind, and the provider
bounds the source on both traits:

```rust
use core::error::Error;

use cgp::core::base::traits::ErrorImplKind;
use cgp::core::base::types::{IsImplemented, IsUnimplemented};
use cgp::core::error::{ErrorRaiser, ErrorRaiserComponent};
use cgp::prelude::*;

pub trait IntoMessage<Kind> {
    fn into_message(self) -> String;
}

impl<E: Error> IntoMessage<IsImplemented> for E {
    fn into_message(self) -> String {
        format!("error: {self}")
    }
}

impl IntoMessage<IsUnimplemented> for FormattedArguments<'_> {
    fn into_message(self) -> String {
        format!("message: {}", self.arguments)
    }
}

#[cgp_impl(new RaiseMessage)]
#[use_type(HasErrorType.{Error = String})]
impl<E> ErrorRaiser<E>
where
    E: ErrorImplKind + IntoMessage<E::Kind>,
{
    fn raise_error(e: E) -> String {
        e.into_message()
    }
}
```

The application registers its own type by declaring its kind and giving it the helper impl for that
kind:

```rust
pub struct Rejected(pub u16);

impl ErrorImplKind for Rejected {
    type Kind = IsUnimplemented;
}

impl IntoMessage<IsUnimplemented> for Rejected {
    fn into_message(self) -> String {
        format!("rejected with {}", self.0)
    }
}
```

A fieldless environmental context `App` that wires `ErrorTypeProviderComponent` to `UseType<String>`
and `ErrorRaiserComponent` to `RaiseMessage` then raises an `io::Error` as `"error: disk full"`, a
`FormattedArguments` of `format_args!("port {}", 80)` as `"message: port 80"`, and `Rejected(404)`
as `"rejected with 404"`, all through the one wiring entry.

## Related constructs

- [`ArgumentsWithContext` / `FormattedArguments`](../types/arguments_with_context.md): the message
  types both kind traits classify as `IsUnimplemented`.
- [`CanRaiseError` / `CanWrapError`](../components/can_raise_error.md): the components whose
  providers dispatch on the kinds.
- The [error backends](../../../projects/error/README.md) and
  [`DisplayError`](../providers/error_providers.md): the providers that dispatch on the kinds.
- [`MapType`](map_type.md): another set of zero-sized markers that express a state as a type, there a
  field's presence in a builder or extractor.

## Source

- The kind traits and the message types' impls are defined in
  [crates/core/cgp-base-types/src/traits/impl_kind.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-base-types/src/traits/impl_kind.rs).
- `IsImplemented` and `IsUnimplemented` are defined in
  [crates/core/cgp-base-types/src/types/impl_kind.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-base-types/src/types/impl_kind.rs).
