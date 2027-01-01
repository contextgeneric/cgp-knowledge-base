# Architecture of the error backends

Each backend fixes a context's abstract error to one concrete type through four providers that play
the same four roles in every crate, and an aggregate provider that wires two of them to every error
component. This document states that shared design once, so the per-crate references only record
what differs. The error components themselves, `HasErrorType`, `CanRaiseError`, `CanWrapError`, and
their counterparts with a context, are documented in [cgp/](../../cgp/README.md): see
[`HasErrorType`](../../cgp/reference/components/has_error_type.md),
[`CanRaiseError` and `CanWrapError`](../../cgp/reference/components/can_raise_error.md), and the
[modular error handling](../../cgp/concepts/modular-error-handling.md) concept.

## The four roles

Every crate exports one provider per role, and a context wires each role to the component it
implements. The roles are the same across the crates; only the concrete type and the method that
builds or extends it change.

| Role | Implements | anyhow | eyre | std |
|---|---|---|---|---|
| Set the error type | `ErrorTypeProvider` | `UseAnyhowErrorType` | `UseEyreErrorType` | `UseBoxedStdErrorType` |
| Raise a standard error intact, wrap a detail as context | `ErrorRaiser`, `ErrorWrapper` | `RaiseAnyhowError` | `RaiseEyreError` | `RaiseBoxedStdError` |
| Format with `{:?}` | `ErrorRaiser`, `ErrorWrapper` | `DebugAnyhowError` | `DebugEyreError` | `DebugBoxedStdError` |
| Format with `{}` | `ErrorRaiser`, `ErrorWrapper` | `DisplayAnyhowError` | `DisplayEyreError` | `DisplayBoxedStdError` |

The type provider decides the context's `Error`. The other three work only on a context whose
`Error` is already the crate's type, so a context wires the type provider alongside whichever
raisers and wrappers it uses; wiring a raiser without it fails, as
[the debugging guide](guides/debugging.md#a-raiser-without-its-error-type) shows.

The raise role keeps the source error. `RaiseAnyhowError` converts through `From`, `RaiseEyreError`
the same, and `RaiseBoxedStdError` boxes the value, so in all three the original error stays
reachable with `downcast_ref` and as the first link of the error chain. The two formatting roles
throw the value away: they render it into a string and build a fresh error from the string, which is
how they accept values that are not standard errors at all, such as `String` or a plain
`#[derive(Debug)]` struct. A context therefore routes each source type by what that type is, and
[choosing-a-backend.md](guides/choosing-a-backend.md#routing-each-source-type) gives the table.

The raise role also serves the formatted message of
[`#[handle_error]`](../../cgp/reference/attributes/handle_error.md),
[`FormattedArguments`](../../cgp/reference/types/formatted_arguments.md), which is not a standard
error: each raise provider raises a message as an error holding its text, and wraps with its text.
So the one-line wiring `[ErrorRaiserComponent, ErrorWrapperComponent]: RaiseAnyhowError` serves a
context whose sources are standard errors and messages, and [kind
dispatch](#kind-dispatch-in-the-raise-role) explains how one provider serves both.

The raise role and the two formatting roles serve the components with a context too. Each of these
providers has a table with two entries, which hand the call to `RaiseErrorWithoutContext` or
`WrapErrorWithoutContext`, and so to the raiser or wrapper that the context wires for the plain
component. The provider under the plain key therefore builds the error, whichever backend provider
stands under the key with a context.

## The aggregate provider

Each crate's aggregate provider, `UseAnyhowError`, `UseEyreError`, or `UseBoxedStdError`, wires the
type role and the raise role to every error component under `@cgp.core.error`:

```rust
delegate_components! {
    UseAnyhowError {
        ErrorTypeProviderComponent: UseAnyhowErrorType,
        [
            ErrorRaiserComponent,
            ErrorWrapperComponent,
            ErrorRaiserWithContextComponent,
            ErrorWrapperWithContextComponent,
        ]: RaiseAnyhowError,
    }
}
```

A context in `DefaultNamespace` wires it as `@cgp.core.error: UseAnyhowError`, and a
`#[handle_error]` function then raises and wraps through the raise role whether or not it has a
receiver. The table is keyed by bare component keys and joins no namespace. The namespace entry
finds each component in it by its bare key, and a context outside a namespace names the aggregate
under each key instead. The aggregate leaves the formatting roles out. A context that routes source
types to them opens its raiser and names the aggregate only under the keys it does not route, as
[choosing-a-backend.md](guides/choosing-a-backend.md#routing-each-source-type) shows.

## How the providers are written

Every provider is a unit struct declared on its own with a `///` comment, followed by one
`#[cgp_impl]` block per component it implements. The error type is imported with the equality form
of `#[use_type]`, which both pins the context's error to the crate's type and lets the signature
name it as the bare `Error`:

```rust
pub struct RaiseAnyhowError;

#[cgp_impl(RaiseAnyhowError)]
#[use_type(HasErrorType.{Error = anyhow::Error})]
impl<E> ErrorRaiser<E>
where
    E: ErrorImplKind + IntoAnyhowError<E::Kind>,
{
    fn raise_error(e: E) -> Error {
        e.into_anyhow_error()
    }
}
```

The `#[use_type]` pin becomes the impl-side dependency `Self: HasErrorType<Error = anyhow::Error>`,
which is why a context must set its error type to the crate's own. The bounds on `E` and `Detail`
stay in ordinary `where` clauses, since they constrain the source or detail type rather than the
context; a raise provider's bounds name a per-kind trait, which [kind
dispatch](#kind-dispatch-in-the-raise-role) explains. The type providers do not need a pin and write
`type Error = anyhow::Error;` directly. The attribute forms are documented in
[`#[cgp_impl]`](../../cgp/reference/macros/cgp_impl.md) and
[`#[use_type]`](../../cgp/reference/attributes/use_type.md).

## Kind dispatch in the raise role

Each raise provider keeps one `ErrorRaiser` impl and one `ErrorWrapper` impl, and serves standard
errors and formatted messages through a per-kind trait keyed on the source's kind. Two direct impls,
one for `E: StdError + Send + Sync + 'static` and one for `FormattedArguments`, overlap under
coherence and fail with `E0119`, because coherence assumes `cgp-base-types` could implement `Error`
for the message type later. The [kind traits](../../cgp/reference/traits/impl_kind.md) remove the
overlap: the raiser bounds the source on `ErrorImplKind` and on the per-kind trait for its kind, and
the wrapper bounds the detail on `DisplayImplKind` the same way.

| Crate | Raiser's per-kind trait | Wrapper's per-kind trait |
|---|---|---|
| `cgp-error-anyhow` | `IntoAnyhowError<Kind>` | `IntoAnyhowContext<Kind>` |
| `cgp-error-eyre` | `IntoEyreReport<Kind>` | `IntoEyreContext<Kind>` |
| `cgp-error-std` | `IntoBoxedError<Kind>` | `IntoBoxedContext<Kind>` |

Each trait has one impl for `IsImplemented` and one for each message type under `IsUnimplemented`.
The `IsImplemented` impl converts a standard error with the library's own conversion and adds a
displayable detail with the library's own call, under the [`Send + Sync + 'static`
bounds](#the-send--sync--static-bounds). The `IsUnimplemented` impls format the message's
`arguments` into its text. Raising keys on `Error` because the `IsImplemented` raise impls require
it, and wrapping keys on `Display` because the wrap impls accept any displayable detail. Each
conversion method is `#[track_caller]`, so `IntoEyreReport` passes the caller's location to eyre,
which records it when it builds a report, as
[the features section](#features-no_std-and-dependencies) describes. Neither anyhow nor the boxed
error records a location, and eyre's `wrap_err` takes none.

The dispatch adds one lookup when reading a raise provider: from the source type to its `Kind`, then
to the per-kind impl, which sits beside the provider in the same file. A source that is neither a
standard error nor a message lacks a kind, so `cargo cgp check` names `ErrorImplKind` as the unmet
bound, as [the debugging guide](guides/debugging.md#a-plain-message-routed-to-the-raise-provider) shows.

The per-kind traits are public, because the providers' public impls name them in their bounds, and a
crate registers a type of its own with a backend by declaring the type's kind `IsUnimplemented` and
implementing the backend's per-kind trait for it.

## What a backend adds over the generic providers

The generic providers in `cgp-error-extra` already cover two of the four roles.
`UseType<anyhow::Error>` sets the error type exactly as `UseAnyhowErrorType` does, since
[`HasErrorType`](../../cgp/reference/components/has_error_type.md) is a `#[cgp_type]` component, and
`RaiseFrom` raises a standard error exactly as `RaiseAnyhowError`'s raiser does, since both convert
through `From`. `RaiseFrom` goes one step further: through the reflexive `From<T> for T` it also
re-raises a value that is already the context's error, which the backend raisers cannot, because
neither `anyhow::Error`, `eyre::Report`, nor a boxed `dyn Error` is itself a standard error. The
`generic_equivalents.rs` test of `cgp-error-anyhow` pins both facts. What a backend adds is the rest:

- **Attaching a detail.** No generic provider stores a detail in the error by itself:
  `DiscardDetail` drops it, and the generic `DebugError` and `DisplayError` format it and forward
  the `String` to the context's own `CanWrapError<String>`, which still needs a provider. Each
  backend's wrappers attach it with the library's own mechanism (`anyhow::Error::context`,
  `eyre::Report::wrap_err`, or a `WrapError`), so they can be that provider.
- **Formatting straight into the concrete type.** The generic
  [`DebugError` and `DisplayError`](../../cgp/reference/providers/error_providers.md) format a value
  and hand the string back to the context's own `CanRaiseError<String>`, so they still need some
  other provider for `String`. A backend's `Debug…`/`Display…` providers build the concrete error
  from the string themselves, so they can be that provider. Wiring the generic `DebugError` for
  `String` instead makes the lookup recurse, as
  [the debugging guide](guides/debugging.md#a-string-routed-back-to-itself) shows.
- **A named type to import.** Each crate re-exports its error type as `Error`, which is what
  hypershell's prelude re-exports to its users.

## The `Send + Sync + 'static` bounds

The raise role's `IsImplemented` conversions require `E: StdError + Send + Sync + 'static`, and the
anyhow and eyre wrappers' require `Detail: Display + Send + Sync + 'static`. The bounds come from
the libraries, not from CGP: `anyhow::Error` and `eyre::Report` are thread-safe, type-erased boxes
that can be downcast, so anything stored inside them must be sendable, shareable, and free of
borrows. `Box<dyn Error + Send + Sync>` imposes the same on what `RaiseBoxedStdError` boxes. The std
wrapper is the exception, since it converts the detail to a `String` before storing it and therefore
needs only `Detail: Display`. The message carries none of these bounds: its conversions format the
message into a `String` first, so a message may borrow its arguments.

The practical consequence is that a borrowed detail such as a `&'a str` taken from a function
argument cannot go through `RaiseAnyhowError` or `RaiseEyreError` as a wrapper, while a
`&'static str` literal can. The formatting wrappers copy the detail into a string first and accept a
borrowed detail, which is why hypershell wraps every detail with `DebugAnyhowError`; see
[the debugging guide](guides/debugging.md#a-borrowed-detail).

## The namespace paths

`HasErrorType` registers in `DefaultNamespace` under the prefix `@cgp.core.error`, the two
components that raise under `@cgp.core.error.raiser`, and the two that wrap under
`@cgp.core.error.wrapper`. A context that joins `DefaultNamespace` therefore wires a backend by
path rather than by component name: the whole prefix to the aggregate, as
`@cgp.core.error: UseAnyhowError`, or one path per role, for instance
`@cgp.core.error.raiser: RaiseAnyhowError`. A path goes further down to one component and one
source type, as `@cgp.core.error.raiser.ErrorRaiserComponent.std::io::Error`. An entry does not mix
with one further down its own path, because it overlaps every path beneath it and fails with
`E0119`. Nothing else about the backends changes under a namespace; the providers are the same
structs, reached by a different key.
[choosing-a-backend.md](guides/choosing-a-backend.md#the-wiring-forms) shows each wiring form, and
the mechanism is in [namespaces](../../cgp/concepts/namespaces.md).

## Features, `no_std`, and dependencies

The crates differ in what they need from the platform, and the difference follows the library each
wraps. `cgp-error-anyhow` is `#![no_std]` and builds anyhow with `default-features = false`, which
anyhow supports as its `no_std` mode; if another crate in the graph enables anyhow's `std` feature,
feature unification turns it on here too and adds what anyhow's `std` mode brings, such as backtrace
capture. `cgp-error-std` is `#![no_std]` and needs only `alloc`. `cgp-error-eyre` is not `no_std`,
because eyre itself requires `std`.

`cgp-error-eyre` enables eyre's `auto-install` and `track-caller` features. Without `auto-install`,
eyre has no report handler until the application calls `eyre::set_hook`, and every report the crate
builds panics. With it, eyre installs its default handler the first time a report is built, after
which `set_hook` returns an error, so an application that wants `color-eyre` or another handler
installs it before raising anything.

`track-caller` makes the handler record where a report was built, and the location is the caller's
line because every function between the caller and eyre is `#[track_caller]`. `raise_error` and
`wrap_error` are declared `#[track_caller]` in `cgp-error`, which Rust applies to every impl,
including the forwarding impls CGP generates; see
[`CanRaiseError`](../../cgp/reference/components/can_raise_error.md#behavior). Inside the providers,
the calls that build a report are `#[track_caller]` too: `RaiseEyreError`'s per-kind conversion
`IntoEyreReport::into_eyre_report`, which calls `Into::into` for a standard error and
`eyre::Report::msg` for a message, and the `eyre!` macro in the formatting providers, so the
location passes through them to eyre. The generic `RaiseFrom` converts with `Into::into` as well, so
it records the caller's line for an eyre context in the same way.

Each crate depends on the `cgp` facade, as every crate in the `cgp-crates` repository does. The
facade gives the crate the paths an application uses, so the crate names the error components
through `cgp::core::error`, and its README's examples compile as its own doctests. The dependency
must keep the name `cgp`, because CGP's macros emit paths through `::cgp`.

## Source

- [`crates/error/cgp-error-anyhow/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/error/cgp-error-anyhow)
- [`crates/error/cgp-error-eyre/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/error/cgp-error-eyre)
- [`crates/error/cgp-error-std/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/error/cgp-error-std)
- [`crates/core/cgp-error/src/traits/`](https://github.com/contextgeneric/cgp/tree/main/crates/core/cgp-error/src/traits):
  the components the providers implement

**Public material derived from this:** the crates' READMEs, and the `/cgp` skill's
[error backends](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/error-backends.md)
reference, and the page on the error backends of the planned
[`cgp-crates` project section](../../website/projects/cgp-crates.md).
