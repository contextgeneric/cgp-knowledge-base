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

The four traits are `#[cgp_component]`s of one form, and `CanRaiseError` shows it:

```rust
#[cgp_component(ErrorRaiser)]
#[prefix(@cgp.core.error.raiser in DefaultNamespace)]
#[derive_delegate(UseDelegate<SourceError>)]
#[use_type(HasErrorType.Error)]
pub trait CanRaiseError<SourceError> {
    #[track_caller]
    fn raise_error(error: SourceError) -> Error;
}
```

They differ in the method and in the path that they have in `DefaultNamespace`:

| Trait | Method | Key | Path |
| --- | --- | --- | --- |
| `CanRaiseError<SourceError>` | `raise_error(error)` | `ErrorRaiserComponent` | `@cgp.core.error.raiser` |
| `CanRaiseErrorWithContext<SourceError>` | `raise_error_with_context(&self, error)` | `ErrorRaiserWithContextComponent` | `@cgp.core.error.raiser` |
| `CanWrapError<Detail>` | `wrap_error(error, detail)` | `ErrorWrapperComponent` | `@cgp.core.error.wrapper` |
| `CanWrapErrorWithContext<Detail>` | `wrap_error_with_context(&self, error, detail)` | `ErrorWrapperWithContextComponent` | `@cgp.core.error.wrapper` |

Each provider trait has the name of its key without `Component`. The plain traits' methods lack a
receiver, because building an error depends on the context type and not on a value of it. Generic
code calls `Context::raise_error(source)` where only the type is in scope. On a concrete context
with the provider trait imported too, `App::raise_error(…)` is ambiguous (`E0034`), since the
context also implements `ErrorRaiser`. Name the consumer trait there, as
`<App as CanRaiseError<String>>::raise_error(…)`.

The four consumer traits are in the prelude. The provider traits, the component keys, and the two
forwarding providers are not, and are imported from `cgp::core::error`.

## Behavior

A context wires a provider to each component that its code calls. Most contexts take ready-made
ones:

- **An [error backend](../../../projects/error/README.md),** `cgp-error-anyhow`, `cgp-error-eyre`,
  or `cgp-error-std`, raises and wraps for its concrete error type. Its aggregate provider, such as
  `UseAnyhowError`, serves the error type and all four components. A context in `DefaultNamespace`
  wires it as `@cgp.core.error: UseAnyhowError`.
- **The [in-tree providers](../providers/error_providers.md)** work with any error type. `RaiseFrom`
  converts a source with `Into`, and `DebugError` and `DisplayError` format it into a `String`.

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

A context that dispatches on the source type has one more entry, which forwards the calls with a
context to the plain ones. Several contexts can share it through a namespace of the application:

```rust
cgp_namespace! {
    new AppNamespace: DefaultNamespace {
        @cgp.core.error.raiser.ErrorRaiserWithContextComponent: RaiseErrorWithoutContext,
    }
}

delegate_components! {
    App {
        namespace AppNamespace;

        @cgp.core.error.ErrorTypeProviderComponent: UseType<String>,
        @cgp.core.error.raiser.ErrorRaiserComponent.String: RaiseFrom,
        @cgp.core.error.raiser.ErrorRaiserComponent.ParseIntError: DebugError,
    }
}
```

An entry of a namespace is final for the contexts that join it. A context of `AppNamespace` can
therefore wire neither a raiser of its own that reads the context, nor a provider for the whole
path. Both conflict with the entry (`E0119`). `DefaultNamespace` has no such default for that
reason.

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
`CanRaiseErrorWithContext` with a [`FormattedArguments`](../types/formatted_arguments.md),
`RaiseErrorWithoutContext` forwards it to `CanRaiseError<FormattedArguments>`, and `DisplayError`
formats the message and raises the text through the `String` entry. A raiser that reads the context
implements `ErrorRaiserWithContext` instead, as
[`FormattedArguments`](../types/formatted_arguments.md#examples) shows.
