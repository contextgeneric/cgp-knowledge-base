# In-tree error providers

The in-tree error providers raise and wrap errors for any context, whatever concrete error type the
context chose. They are in `cgp-error-extra`, and a context names them in its wiring.

## Purpose

These providers give a context common ways to handle errors without an error library.
[`CanRaiseError`](../components/can_raise_error.md) and `CanWrapError` say what a context can do
with errors: raise a foreign one into its abstract `Self::Error`, or attach detail to one. The
providers supply the how for the cases that need no particular backend.

They complement the [error backends](../../../projects/error/README.md) `cgp-error-anyhow`,
`cgp-error-eyre`, and `cgp-error-std`, whose providers serve one concrete error type each. A context
typically wires a backend for its error type, and these providers for what cuts across types. The
backends'
[architecture](../../../projects/error/architecture.md#what-a-backend-adds-over-the-generic-providers)
sets out what a backend adds.

Import the providers from `cgp::extra::error`, and the wiring keys from `cgp::core::error`. None is
in the prelude.

## The providers

Each provider accepts the sources or details that its bound allows:

| Provider | Raises | Wraps | Accepts | Effect |
| --- | --- | --- | --- | --- |
| `RaiseFrom` | yes | no | an `E` with `Context::Error: From<E>` | converts it with `into()` |
| `ReturnError` | yes | no | an `E` that is `Context::Error` itself | returns it |
| `RaiseInfallible` | yes | no | `core::convert::Infallible` | is never called |
| `PanicOnError` | yes | no | an `E: Debug` | panics with its `Debug` output |
| `DiscardDetail` | no | yes | any detail | drops the detail and returns the error |
| `DebugError` | yes | yes | any `Debug` value | formats it with `{:?}`, and passes the `String` on |
| `DisplayError` | yes | yes | any `Display` value, or a formatted message | formats it with `to_string()`, and passes the `String` on |

`DebugError` and `DisplayError` need the feature `alloc`, which is off by default. Enable it on the
`cgp` dependency.

### `RaiseFrom`

`RaiseFrom` is the default choice where the context's error has a `From` impl for the source. One
entry then covers every such source. For a source without the impl, as a `ParseIntError` on a
context whose error is a `String`, `check_components!` reports
``error[E0277]: the trait bound `String: From<ParseIntError>` is not satisfied``.

### `ReturnError`, `RaiseInfallible`, and `PanicOnError`

These three serve particular sources:

- **`ReturnError`** is for generic code that raises a value which already is the context's error.
  `RaiseFrom` works there too, through `impl<T> From<T> for T`. `ReturnError` states the intent. A
  context with `cgp-error-anyhow` needs one of the two for an `anyhow::Error` from code outside CGP.
  `RaiseAnyhowError` rejects that source, because `anyhow::Error` does not implement
  `core::error::Error`.
- **`RaiseInfallible`** lets a context wire code that is generic over a fallible step, although the
  step it chose cannot fail. `Infallible` implements `core::error::Error`, so a context whose raiser
  takes every standard error, such as `RaiseAnyhowError`, does not need it.
- **`PanicOnError`** is for a context that treats an error as a fault of the program, such as in a
  test. The context still wires an error type. A `String` source `"unrecoverable"` panics with
  `"\"unrecoverable\""`, since the message is its `Debug` output.

### `DiscardDetail`

`DiscardDetail` serves a context whose error type cannot carry detail, or that leaves it out on
purpose. Code that wraps its errors then runs on the context unchanged.

### `DebugError` and `DisplayError`

`DebugError` and `DisplayError` turn a source or a detail into a `String`, and hand it to the
context's own `CanRaiseError<String>` or `CanWrapError<String>`. The context therefore wires one
rule for `String`, and routes other types through these two to reach it. A `ParseIntError` becomes
`"ParseIntError { kind: InvalidDigit }"` through `DebugError`, and `"invalid digit found in string"`
through `DisplayError`.

Both also take the formatted message of [`#[handle_error]`](../attributes/handle_error.md), a
[`FormattedArguments`](../types/formatted_arguments.md), as its text. The message implements no
`Display`, so `DisplayError` tells it apart by its [`DisplayImplKind`](../traits/impl_kind.md),
through the trait `IntoDisplayString`, which an error can name.

**Never wire the `String` key itself to either of them.** The provider would format the string and
raise the result through its own entry again. `check_components!` reports
``error[E0275]: overflow evaluating the requirement `App: IsProviderFor<ErrorRaiserComponent, App, String>` ``,
as for every [wiring cycle](../../errors/wiring/wiring-cycle.md). The `String` key needs a provider
that finishes the job, such as `RaiseFrom` or a backend's.

## Calls with a context

Every provider above also serves the [components with a context](../components/can_raise_error.md),
so one provider can stand under both keys:

```rust
delegate_components! {
    App {
        open {ErrorRaiserComponent, ErrorRaiserWithContextComponent};
        type error_type_provider::Error = String;

        @[ErrorRaiserComponent, ErrorRaiserWithContextComponent].String: RaiseFrom,
        @[ErrorRaiserComponent, ErrorRaiserWithContextComponent].ParseIntError: DebugError,
    }
}
```

A provider does so by forwarding to `RaiseErrorWithoutContext` or `WrapErrorWithoutContext`. These
two live beside the components, in `cgp::core::error`. They call the context's own `CanRaiseError`
or `CanWrapError` for every type that it accepts, and keep the caller's `#[track_caller]` location.
A context names them itself beside a plain raiser of its own.

**The entry under the plain key builds the error.** The provider under the key with a context only
forwards, so these two rules follow:

- **The plain key needs its own entry.** A context that wires a raiser under the key with a context
  alone has nothing to forward to, and a raise with a receiver fails for the missing plain raiser.
- **Two different providers do not mix.** With `DisplayError` under the plain key and `DebugError`
  under the key with a context, `DisplayError` formats both.

## Examples

A context usually meets several types of source, and opens the raiser to give each its provider.
This one uses `String` as its error type, raises a `String` directly, formats a `ParseIntError`, and
ignores wrapping detail:

```rust
use core::num::ParseIntError;
use cgp::prelude::*;
use cgp::core::error::{ErrorRaiserComponent, error_type_provider, ErrorWrapperComponent};
use cgp::extra::error::{DebugError, DiscardDetail, RaiseFrom};

pub struct App;

delegate_components! {
    App {
        open ErrorRaiserComponent;
        type error_type_provider::Error = String;

        ErrorWrapperComponent: DiscardDetail,
        @ErrorRaiserComponent.String: RaiseFrom,
        @ErrorRaiserComponent.ParseIntError: DebugError,
    }
}

fn parse<Context>(input: &str) -> Result<u64, Context::Error>
where
    Context: CanRaiseError<ParseIntError> + CanWrapError<&'static str>,
{
    input
        .parse()
        .map_err(|e| Context::wrap_error(Context::raise_error(e), "while parsing"))
}

assert_eq!(parse::<App>("x"), Err("ParseIntError { kind: InvalidDigit }".to_owned()));
```

The raised `ParseIntError` goes through `DebugError`, which formats it and raises the text through
the `String` entry. `DiscardDetail` drops the `"while parsing"`.
