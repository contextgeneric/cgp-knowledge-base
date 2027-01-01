# cgp-error-eyre

`cgp-error-eyre` makes `eyre::Report` a CGP context's abstract error type, and supplies the
providers that raise errors into it and add context to it. It suits an application that wants eyre's
customizable reports; no project in the ecosystem wires it yet.

- **Source**:
  [`crates/error/cgp-error-eyre/`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/error/cgp-error-eyre)
  in the `cgp-crates` repository, on `main`; see
  [which revision](../README.md#which-revision-these-documents-describe)
- **Crate**: `cgp-error-eyre` 0.8.0, depending on `cgp` and `eyre` 0.6.14 with the
  `auto-install` and `track-caller` features
- **`no_std`**: no, because eyre requires `std`
- **Tests**: the crate's own `tests/`, its README's doctest, and the shared files of `cgp-error-tests`
  that [testing.md](testing.md) lists

## What it provides

The crate exports one provider per role of the [shared design](../architecture.md#the-four-roles)
and re-exports `eyre::Error`, eyre's own alias for `Report`, as `cgp_error_eyre::Error`:

| Provider | Implements | Accepts | Produces |
|---|---|---|---|
| `UseEyreError` | every error component, through its wiring table | — | the aggregate of the next two rows: `UseEyreErrorType` as the error type, and `RaiseEyreError` as the raiser and the wrapper, with a context and without one |
| `UseEyreErrorType` | `ErrorTypeProvider` | — | `Error = eyre::Report` |
| `RaiseEyreError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: StdError + Send + Sync + 'static` or a formatted message; `Detail: Display + Send + Sync + 'static` or a formatted message | the source converted with `From`, or a report holding the message's text; the detail, or the message's text, added with `wrap_err` |
| `DebugEyreError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: Debug`; `Detail: Debug` | a new report formatted with `{:?}`; the formatted detail added with `wrap_err` |
| `DisplayEyreError` | `ErrorRaiser<E>`, `ErrorWrapper<Detail>` | `E: Display`; `Detail: Display` | a new report formatted with `{}`; the formatted detail added with `wrap_err` |

The raisers and wrappers also serve the components with a context, by [forwarding to the plain
ones](../architecture.md#the-four-roles).

Each entry is documented in [reference.md](reference.md), with the per-kind traits `IntoEyreReport`
and `IntoEyreContext` that `RaiseEyreError` dispatches through. The wiring is the same as for
[cgp-error-anyhow](../cgp-error-anyhow/README.md#what-it-provides) with the eyre names, and the
routing rules are in
[choosing-a-backend.md](../guides/choosing-a-backend.md#routing-each-source-type).

## A run

The program is the `parse_port` of
[cgp-error-anyhow](../cgp-error-anyhow/README.md#what-it-provides) with the context wired as
`@cgp.core.error: UseEyreError`. A `main` that returns `eyre::Result<()>` and calls
`App.parse_port("80a")?` prints this on standard error, with the default handler and no backtrace
variable set:

```text
Error: invalid port "80a"

Caused by:
    invalid digit found in string

Location:
    src/main.rs:14:9
```

Line 14 is the line of `.raise_and_wrap_error` in `parse_port`. `{}` prints `invalid port "80a"`,
and `{:#}` prints `invalid port "80a": invalid digit found in string`. With `color_eyre::install()?`
at the start of `main`, `color-eyre` prints the same chain and the same line in its own form. Called
after the first error, `color_eyre::install()` and `eyre::set_hook` both return an error.

## The report handler

Every eyre report is built by a handler, and the crate relies on eyre's `auto-install` feature to
have one. The first report the crate builds installs eyre's default handler, so the providers work
with no setup. An application that wants a different handler, such as `color-eyre`, installs it with
`eyre::set_hook` at the start of `main`: once any report exists, `set_hook` returns an error and the
default handler stays. Without `auto-install`, building a report with no hook installed panics with
"a handler must always be installed if the `auto-install` feature is disabled".

The crate also enables eyre's `track-caller` feature, so the default handler prints a `Location:`
section naming where the report was built. That is the line that called `raise_error`, for a
standard error and a formatted message alike, or the line of a magic method in a `#[handle_error]`
function, because `raise_error` and `raise_error_with_context` are `#[track_caller]` through every
impl CGP generates, `RaiseErrorWithoutContext`'s forwarding included, and through the per-kind
conversion; see
[architecture](../architecture.md#features-no_std-and-dependencies).

## Who uses it

No project in the ecosystem, and none of the worked examples, wires `cgp-error-eyre`. Its only users
are the tests.

## The catalog

- [reference.md](reference.md): the four providers, the per-kind traits, and the `Error` re-export.
- [testing.md](testing.md): what the tests pin, including the handler, and what nothing tests.
- [issues.md](issues.md): open items.

**Public material derived from this:** the crate's README, which is its docs.rs front page, and the
page `cgp-error-eyre` of the [`cgp-crates` project
section](../../../website/projects/cgp-crates.md).
