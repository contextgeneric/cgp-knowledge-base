# cgp-error-anyhow

`cgp-error-anyhow` makes `anyhow::Error` a CGP context's abstract error type, and supplies the
providers that raise errors into it and add context to it. It is the backend the ecosystem's
projects wire, and the one to reach for first.

- **Source**:
  [`crates/standalone/error/cgp-error-anyhow/`](https://github.com/contextgeneric/cgp/tree/main/crates/standalone/error/cgp-error-anyhow)
  in the `cgp` repository, on `main`; see
  [which revision](../README.md#which-revision-these-documents-describe)
- **Crate**: `cgp-error-anyhow` 0.8.0, depending on `cgp-core` and `anyhow` 1.0.104 without
  default features
- **`no_std`**: yes, using anyhow's `no_std` mode
- **Tests**: the `anyhow_*` files, `readme_anyhow.rs`, and the shared files of the
  `error_backends` target that [testing.md](testing.md) lists

## What it provides

The crate exports one provider per role of the [shared design](../architecture.md#the-four-roles)
and re-exports `anyhow::Error` as `cgp_error_anyhow::Error`:

| Provider | Implements | Accepts | Produces |
|---|---|---|---|
| `UseAnyhowError` | `ErrorTypeProvider` | — | `Error = anyhow::Error` |
| `RaiseAnyhowError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: StdError + Send + Sync + 'static` or a formatted message; `Detail: Display + Send + Sync + 'static` or a formatted message | the source converted with `From`, or a message holding the message's text; the detail, or the message's text, added with `context` |
| `DebugAnyhowError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: Debug`; `Detail: Debug` | a new message formatted with `{:?}`; the formatted detail added with `context` |
| `DisplayAnyhowError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: Display`; `Detail: Display` | a new message formatted with `{}`; the formatted detail added with `context` |

Each entry is documented in [reference.md](reference.md), with the per-kind traits
`IntoAnyhowError` and `IntoAnyhowContext` that `RaiseAnyhowError` dispatches through. A context
whose sources are standard errors and the formatted messages of `#[handle_error]` wires
`UseAnyhowError` and `RaiseAnyhowError` in two lines, and routes other source types per
[choosing-a-backend.md](../guides/choosing-a-backend.md#routing-each-source-type):

```rust
use core::num::ParseIntError;

use cgp::core::error::{ErrorRaiserComponent, ErrorTypeProviderComponent, ErrorWrapperComponent};
use cgp::prelude::*;
use cgp_error_anyhow::{RaiseAnyhowError, UseAnyhowError};

#[cgp_fn]
#[handle_error]
fn parse_port(&self, raw: &str) -> Result<u16, Error> {
    if raw.is_empty() {
        return Err(raise_error!("no port given"));
    }
    raw.parse::<u16>()
        .raise_and_wrap_error::<ParseIntError>("invalid port {raw:?}")
}

pub struct App;

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseAnyhowError,
        [ErrorRaiserComponent, ErrorWrapperComponent]: RaiseAnyhowError,
    }
}
```

With that wiring, `App.parse_port("")` fails with an error whose `{}` is `no port given`, and
`App.parse_port("80a")` with one whose `{:#}` is
`invalid port "80a": invalid digit found in string`. This is the example in the crate's own README,
which asserts both forms and which `readme_anyhow.rs` compiles and runs. `anyhow_raise_and_wrap.rs`
pins that a raised `std::io::Error` still downcasts after wrapping.

## Who uses it

Three projects wire it, each documented in its own section:

- **hypershell**: its namespace sets `UseAnyhowError`, raises standard errors with
  `RaiseAnyhowError` and two non-standard ones with `DebugAnyhowError`, and wraps every detail with
  `DebugAnyhowError`; see [error handling](../../hypershell/architecture/error-handling.md). Its
  prelude re-exports `cgp_error_anyhow::Error`.
- **cgp-serde**: three of its examples wire `UseAnyhowError` and `RaiseAnyhowError`; see
  [wiring a context](../../cgp-serde/guides/wiring-a-context.md).
- **cgp-examples**: every `builder` context wires the same two; see
  [builder contexts](../../cgp-examples/builder/reference/builder-contexts.md).

The worked examples [modular serialization](../../../examples/modular-serialization.md),
[application builder](../../../examples/application-builder.md), and
[shell-scripting DSL](../../../examples/shell-scripting-dsl.md) wire it too.

## The catalog

- [reference.md](reference.md): the four providers, the per-kind traits, and the `Error` re-export.
- [testing.md](testing.md): what the tests pin and what nothing tests.
- [issues.md](issues.md): open items.

**Public material derived from this:** the crate's README, which is its docs.rs front page, and the
`anyhow` walkthrough of the planned
[error backends project section](../../../website/projects/error-backends.md).
