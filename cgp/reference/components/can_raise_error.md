# `CanRaiseError`

`CanRaiseError<SourceError>` turns a concrete source error into a context's abstract `Self::Error`,
and its companion `CanWrapError<Detail>` adds detail to an existing abstract error.
`CanRaiseErrorWithContext` and `CanWrapErrorWithContext` do the same for a call made with a
receiver, and give the provider the context. All four build on [`HasErrorType`](has_error_type.md).

## Purpose

`CanRaiseError` lets generic code produce its context's abstract error from whatever concrete error
it meets. A provider that calls a fallible operation gets back a specific error, such as a parse
error, an I/O error, or a message string, but it must return `Self::Error`, whose concrete type it
does not know. `Context::raise_error(source)` converts the source error, and the context decides
how. Because the trait is generic over `SourceError`, one context can raise many unrelated source
errors into its one abstract error.

`CanWrapError` enriches an error as it propagates. It takes an error the context already holds and
attaches a `Detail`, such as a message, a span, or a path. Together the two traits cover the common
motions: raise a foreign error into the abstract one, then wrap context onto it on the way up.

`CanRaiseErrorWithContext` and `CanWrapErrorWithContext` serve a call made from a method with a
receiver, which has the context at hand. Their methods take `&self`, so a provider can read the
context as it builds or enriches the error, such as to add a session ID or the current action.
[`#[handle_error]`](../attributes/handle_error.md) calls them in a function with a receiver and the
plain traits in one without. A context whose providers have no use for the context names the same
raiser or wrapper for both kinds of call: the ready-made ones forward a call with a receiver to the
plain traits. For a provider of its own, it wires `RaiseErrorWithoutContext` and
`WrapErrorWithoutContext`, which do the same.

## Definition

The four traits are `#[cgp_component]`s that import the abstract error with
[`#[use_type(HasErrorType.Error)]`](../attributes/use_type.md), which adds `HasErrorType` as a
supertrait and lets the signatures write a bare `Error` for `<Self as HasErrorType>::Error`:

```rust
#[cgp_component(ErrorRaiser)]
#[prefix(@cgp.core.error.raiser in DefaultNamespace)]
#[derive_delegate(UseDelegate<SourceError>)]
#[use_type(HasErrorType.Error)]
pub trait CanRaiseError<SourceError> {
    #[track_caller]
    fn raise_error(error: SourceError) -> Error;
}

#[cgp_component(ErrorWrapper)]
#[prefix(@cgp.core.error.wrapper in DefaultNamespace)]
#[derive_delegate(UseDelegate<Detail>)]
#[use_type(HasErrorType.Error)]
pub trait CanWrapError<Detail> {
    #[track_caller]
    fn wrap_error(error: Error, detail: Detail) -> Error;
}

#[cgp_component(ErrorRaiserWithContext)]
#[prefix(@cgp.core.error.raiser in DefaultNamespace)]
#[derive_delegate(UseDelegate<SourceError>)]
#[use_type(HasErrorType.Error)]
pub trait CanRaiseErrorWithContext<SourceError> {
    #[track_caller]
    fn raise_error_with_context(&self, error: SourceError) -> Error;
}

#[cgp_component(ErrorWrapperWithContext)]
#[prefix(@cgp.core.error.wrapper in DefaultNamespace)]
#[derive_delegate(UseDelegate<Detail>)]
#[use_type(HasErrorType.Error)]
pub trait CanWrapErrorWithContext<Detail> {
    #[track_caller]
    fn wrap_error_with_context(&self, error: Error, detail: Detail) -> Error;
}
```

The four traits share one shape:

- **The plain traits' methods are associated functions**, with no `self` receiver, because building
  an error depends on the context type, not on a context value. Generic code calls
  `Context::raise_error(source)` or `Self::wrap_error(error, detail)` where only the type parameter
  is in scope. On a concrete context with the provider trait also imported, the bare
  `App::raise_error(…)` is ambiguous (`E0034 multiple applicable items in scope`), because the
  context implements `ErrorRaiser` too through the provider blanket impl; name the consumer trait,
  as `<App as CanRaiseError<String>>::raise_error(…)`.
- **The methods with a context take `&self`**, so their providers receive the context as well as
  the source or the detail.
- **The provider traits are `ErrorRaiser`, `ErrorWrapper`, `ErrorRaiserWithContext`, and
  `ErrorWrapperWithContext`**, wired with the keys `ErrorRaiserComponent`, `ErrorWrapperComponent`,
  `ErrorRaiserWithContextComponent`, and `ErrorWrapperWithContextComponent`.
- **[`#[derive_delegate(UseDelegate<...>)]`](../attributes/derive_delegate.md)** generates the
  `UseDelegate` impl for the legacy delegation table that picks a provider per `SourceError` or per
  `Detail`.
- **[`#[prefix(...)]`](../attributes/prefix.md)** registers the four components in
  `DefaultNamespace`: the two that raise under `@cgp.core.error.raiser`, and the two that wrap
  under `@cgp.core.error.wrapper`.

The four consumer traits are in the prelude. The provider traits, the component keys, and the two
forwarding providers are not, and are imported from `cgp::core::error`.

## Behavior

A context gains these operations by wiring `ErrorRaiserComponent` and `ErrorWrapperComponent` to
providers, and `ErrorRaiserWithContextComponent` and `ErrorWrapperWithContextComponent` when its
code raises or wraps with a receiver. Most contexts wire ready-made ones rather than writing their
own:

- **The [error backends](../../../projects/error/README.md)** `cgp-error-anyhow`, `cgp-error-eyre`,
  and `cgp-error-std` provide raisers and wrappers for their concrete error types, such as
  `RaiseAnyhowError`, whose standard-error providers also raise and wrap the formatted messages of
  [`#[handle_error]`](../attributes/handle_error.md). Each backend's aggregate provider, such as
  `UseAnyhowError`, serves all four components and the error type, so a context in
  `DefaultNamespace` wires a backend as `@cgp.core.error: UseAnyhowError`.
- **The providers without a context**, `RaiseErrorWithoutContext` and `WrapErrorWithoutContext`,
  serve the two components with a context by calling the context's own `CanRaiseError` and
  `CanWrapError`, discarding the context. Each backend's and each in-tree raiser and wrapper
  forwards through them, so a context names them itself only beside a raiser or wrapper of its own.
- **The [in-tree error providers](../providers/error_providers.md)** in `cgp-error-extra` capture
  strategies independent of the error type, such as `RaiseFrom`, which converts with `Into`.
  `DebugError` and `DisplayError` format the source or detail into a `String` and forward it to the
  context's own `CanRaiseError<String>` or `CanWrapError<String>`, so they cannot serve the `String`
  key itself: `@ErrorWrapperComponent.String: DisplayError` routes the lookup back to the same entry
  and overflows with
  ``E0275 overflow evaluating the requirement `App: IsProviderFor<ErrorWrapperComponent, App, String>` ``.
  The `String` key needs a provider that builds the error, such as `RaiseFrom` or a backend's.

Different source errors often need different providers, and a context dispatches on the source type
in either of two ways. The recommended form is `open ErrorRaiserComponent;` followed by one entry
per source type, such as `@ErrorRaiserComponent.String: DisplayEyreError`. The legacy form is a
`UseDelegate` table keyed by source type. A context that joins `DefaultNamespace` wires each role
at its path. One entry then serves the calls with a context and those without one:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error.ErrorTypeProviderComponent: UseEyreErrorType,
        @cgp.core.error.raiser: RaiseEyreError,
        @cgp.core.error.wrapper: DisplayEyreError,
    }
}
```

A context names a component below the path when the two calls need different providers, or when it
dispatches on the source type, as
`@cgp.core.error.raiser.ErrorRaiserComponent.io::Error: RaiseEyreError`. An entry for the whole
path covers every path beneath it, so the two forms conflict in one table (`E0119`).

A [`#[cgp_fn]`](../macros/cgp_fn.md) function or a [`#[cgp_impl]`](../macros/cgp_impl.md) provider
can call these traits through [`#[handle_error]`](../attributes/handle_error.md)'s magic methods
instead of naming them: the attribute rewrites `raise_error!("fmt", …)`, `.raise_error()`,
`.wrap_error("fmt", …)`, and `.raise_and_wrap_error::<E>("fmt", …)` into calls of
`CanRaiseErrorWithContext` and `CanWrapErrorWithContext` in a function with a receiver, and of
`CanRaiseError` and `CanWrapError` in one without, and adds their bounds. A formatted message
reaches the providers as a [`FormattedArguments`](../types/formatted_arguments.md), so a context
wires a raiser and a wrapper for it as for any source error.

All four methods are `#[track_caller]`, and the attribute survives every layer of CGP forwarding.
Rust applies `#[track_caller]` on a trait method declaration to every impl of that method, and
`#[cgp_component]` keeps it on the provider trait's declaration. It therefore covers the consumer
blanket impl, the delegation impl, the `UseDelegate` and `RedirectLookup` impls, and every provider.
An error library that records `Location::caller()`, such as eyre with its `track-caller` feature,
records the line that called `raise_error` or `raise_error_with_context`, whether the component is
wired directly, with `open`, through a namespace path, or through a `UseDelegate` table, and through
`RaiseErrorWithoutContext`'s forwarding as well. The location survives only while every call between
the caller and the library is `#[track_caller]`. `Into::into` and eyre's constructors are, but a
helper function inside a provider needs the attribute too, or the library records the helper's line.

## Examples

A provider raises a message into the abstract error and wraps context onto it:

```rust
use cgp::prelude::*;

#[cgp_component(Loader)]
#[use_type(HasErrorType.Error)]
pub trait CanLoad {
    fn load(&self, path: &str) -> Result<String, Error>;
}

#[cgp_impl(new LoadOrFail)]
#[uses(CanRaiseError<String>, CanWrapError<String>)]
#[use_type(HasErrorType.Error)]
impl Loader {
    fn load(&self, path: &str) -> Result<String, Error> {
        if path.is_empty() {
            let err = Self::raise_error("empty path".to_owned());
            return Err(Self::wrap_error(err, format!("while loading {path}")));
        }
        Ok(format!("contents of {path}"))
    }
}
```

The provider names neither the context nor its error type. It requires `CanRaiseError<String>` to
turn a message into the abstract error and `CanWrapError<String>` to attach context. Any context
that meets both bounds, typically by wiring an error backend, makes `load` fail with that context's
own error type.

A `#[handle_error]` method raises through `CanRaiseErrorWithContext`, and a context whose raisers do
not read the context forwards it to its plain raisers. This fieldless environmental context's error
is a `String`, and it formats each message with `DisplayError`:

```rust
use cgp::core::error::{
    ErrorRaiserComponent, ErrorRaiserWithContextComponent, ErrorTypeProviderComponent,
    RaiseErrorWithoutContext,
};
use cgp::extra::error::{DisplayError, RaiseFrom};
use cgp::prelude::*;

#[cgp_fn]
#[handle_error]
pub fn check_port(&self, port: u16) -> Result<u16, Error> {
    if port == 0 {
        return Err(raise_error!("port {port} is reserved"));
    }
    Ok(port)
}

pub struct App;

delegate_components! {
    App {
        open ErrorRaiserComponent;

        ErrorTypeProviderComponent: UseType<String>,
        @ErrorRaiserComponent.String: RaiseFrom,
        @ErrorRaiserComponent.<'a> FormattedArguments<'a>: DisplayError,
        ErrorRaiserWithContextComponent: RaiseErrorWithoutContext,
    }
}
```

`App.check_port(0)` returns `Err("port 0 is reserved")`: `raise_error!` calls
`CanRaiseErrorWithContext<FormattedArguments>`, `RaiseErrorWithoutContext` forwards it to
`CanRaiseError<FormattedArguments>`, and `DisplayError` formats the message and raises the text
through the `String` entry. A raiser that reads the context implements `ErrorRaiserWithContext`
instead, as [`FormattedArguments`](../types/formatted_arguments.md#examples) shows.

## Related constructs

These constructs are the ones the four error traits work with:

- [`HasErrorType`](has_error_type.md): the supertrait whose abstract `Error` they produce and
  enrich.
- [`FormattedArguments`](../types/formatted_arguments.md): the formatted message that
  `#[handle_error]` raises and wraps through them.
- [`#[derive_delegate]`](../attributes/derive_delegate.md) and
  [`delegate_components!`](../macros/delegate_components.md): the legacy and the `open` forms of
  per-type dispatch.
- [In-tree error providers](../providers/error_providers.md) and the
  [error backends](../../../projects/error/README.md): ready-made providers.
- [`#[handle_error]`](../attributes/handle_error.md): the magic methods that call these traits from
  a `#[cgp_fn]` function or a `#[cgp_impl]` provider.
- [Modular error handling](../../concepts/modular-error-handling.md): how these components combine
  into CGP's error strategy.

## Source

- `CanRaiseError` is defined in
  [crates/core/cgp-error/src/traits/can_raise_error.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-error/src/traits/can_raise_error.rs)
  and `CanWrapError` in
  [crates/core/cgp-error/src/traits/can_wrap_error.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-error/src/traits/can_wrap_error.rs).
- `CanRaiseErrorWithContext` is defined in
  [crates/core/cgp-error/src/traits/can_raise_error_with_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-error/src/traits/can_raise_error_with_context.rs)
  and `CanWrapErrorWithContext` in
  [crates/core/cgp-error/src/traits/can_wrap_error_with_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-error/src/traits/can_wrap_error_with_context.rs).
- `RaiseErrorWithoutContext` and `WrapErrorWithoutContext` are defined in
  [crates/core/cgp-error/src/providers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-error/src/providers.rs).
- Both build on `HasErrorType` from
  [crates/core/cgp-error/src/traits/has_error_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-error/src/traits/has_error_type.rs).
- The pluggable providers that implement them live in
  [crates/error/](https://github.com/contextgeneric/cgp-crates/tree/main/crates/error/) of the `cgp-crates` repository,
  documented in [projects/error/](../../../projects/error/README.md).

## Public pages derived from this document

The public reference is organized one page per named construct, so this document feeds **2 pages**:
[`can_raise_error`](https://contextgeneric.dev/docs/reference/components/can_raise_error) for
`CanRaiseError` and
[`can_wrap_error`](https://contextgeneric.dev/docs/reference/components/can_wrap_error) for its
companion `CanWrapError`. The traits with a context and the two forwarding providers have no public
page yet. A change here is propagated to both, per the
[synchronization rule](../../../AGENTS.md#the-synchronization-rule); the granularity rule behind the
split is recorded in [website/pages/reference.md](../../../website/pages/reference.md).
