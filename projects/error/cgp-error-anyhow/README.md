# cgp-error-anyhow

`cgp-error-anyhow` makes `anyhow::Error` a CGP context's abstract error type, and supplies the
providers that raise errors into it and add context to it. It is the backend the ecosystem's
projects wire, and the one to reach for first.

- **Source**:
  [`crates/error/cgp-error-anyhow/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/error/cgp-error-anyhow)
  in the `cgp-crates` repository, on `main`; see
  [which revision](../README.md#which-revision-these-documents-describe)
- **Crate**: `cgp-error-anyhow` 0.8.0, depending on `cgp` and `anyhow` 1.0.104 without
  default features
- **`no_std`**: yes, using anyhow's `no_std` mode
- **Tests**: the crate's own `tests/`, its README's doctest, and the shared files of `cgp-error-tests`
  that [testing.md](testing.md) lists

## What it provides

The crate exports one provider per role of the [shared design](../architecture.md#the-four-roles)
and re-exports `anyhow::Error` as `cgp_error_anyhow::Error`:

| Provider | Implements | Accepts | Produces |
|---|---|---|---|
| `UseAnyhowError` | every error component, through its wiring table | — | the aggregate of the next two rows: `UseAnyhowErrorType` as the error type, and `RaiseAnyhowError` as the raiser and the wrapper, with a context and without one |
| `UseAnyhowErrorType` | `ErrorTypeProvider` | — | `Error = anyhow::Error` |
| `RaiseAnyhowError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: StdError + Send + Sync + 'static` or a formatted message; `Detail: Display + Send + Sync + 'static` or a formatted message | the source converted with `From`, or a message holding the message's text; the detail, or the message's text, added with `context` |
| `DebugAnyhowError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: Debug`; `Detail: Debug` | a new message formatted with `{:?}`; the formatted detail added with `context` |
| `DisplayAnyhowError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: Display`; `Detail: Display` | a new message formatted with `{}`; the formatted detail added with `context` |

The raisers and wrappers also serve the components with a context, by [forwarding to the plain
ones](../architecture.md#the-four-roles).

Each entry is documented in [reference.md](reference.md), with the per-kind traits `IntoAnyhowError`
and `IntoAnyhowContext` that `RaiseAnyhowError` dispatches through. A context in `DefaultNamespace`
wires every error component to `UseAnyhowError` in one entry, and its `#[handle_error]` functions
then raise standard errors and formatted messages, and wrap them, through `RaiseAnyhowError`,
whether or not they take a receiver. A context that routes other source types one by one names the
aggregate only under the keys it does not route, per
[choosing-a-backend.md](../guides/choosing-a-backend.md#routing-each-source-type):

```rust
use core::num::ParseIntError;

use cgp::prelude::*;
use cgp_error_anyhow::UseAnyhowError;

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
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
    }
}
```

With that wiring, `App.parse_port("")` fails with an error whose `{}` is `no port given`, and
`App.parse_port("80a")` with one whose `{:#}` is
`invalid port "80a": invalid digit found in string`. This is the first example in the crate's own
README, which asserts both forms and runs as the crate's doctest; the README's second example, which
routes a `String` per type beside the aggregate, runs as a doctest too. `anyhow_raise_and_wrap.rs`
pins that a raised `std::io::Error` still downcasts after wrapping.

## Who uses it

Four projects wire it, each documented in its own section:

- **hypershell**: its namespace sets `UseAnyhowError`, the type provider's name in the 0.8.0 release
  it takes, raises standard errors with `RaiseAnyhowError` and two non-standard ones with
  `DebugAnyhowError`, and wraps every detail with `DebugAnyhowError`; see
  [error handling](../../hypershell/architecture/error-handling.md). Its prelude re-exports
  `cgp_error_anyhow::Error`.
- **cgp-serde**: three of its examples wire `UseAnyhowError`, as the 0.8.0 type provider, and
  `RaiseAnyhowError`; see
  [wiring a context](../../cgp-serde/guides/wiring-a-context.md).
- **cgp-examples**: every `builder` context wires the same two; see
  [builder contexts](../../cgp-examples/builder/reference/builder-contexts.md).
- **cargo-cgp**: the context of its front-end wires the aggregate `UseAnyhowError` to every error
  component; see
  [the front-end's crates](../../../cargo-cgp/implementation/executable-structure.md#the-front-ends-crates).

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
