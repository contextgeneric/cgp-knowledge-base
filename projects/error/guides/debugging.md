# Debugging backend wiring

Most mistakes with a backend are a source or detail type routed to a provider whose bounds it does
not meet, and a `check_components!` block that lists the types the context must accept turns each
into a compile error at the wiring site. Check the context first, then read the error with
[`cargo cgp check`](../../../cargo-cgp/reference/usage.md), which leads with the unmet bound. Each
section below shows a small program that triggers one mistake, what `cargo cgp check` reports, the
root cause, and the fix. The outputs were produced by the local cargo-cgp build against the `cgp`
source these documents describe; the anyhow crate stands in for all three, since the providers share
their bounds.

## A plain message routed to the raise provider

The raise provider accepts standard errors and the formatted messages of `#[handle_error]`, so a
`String` or another plain message cannot go through it. This context sends every source type to
`RaiseAnyhowError` and then checks `String`:

```rust
delegate_components! {
    App {
        ErrorTypeProviderComponent: UseAnyhowErrorType,
        ErrorRaiserComponent: RaiseAnyhowError,
    }
}

check_components! {
    App {
        ErrorRaiserComponent: String,
    }
}
```

`cargo cgp check` reports `E0277` tagged `[CGP-E001]`, "`String` has no error kind: it does not
implement `core::error::Error`", on the check entry, with the root cause `[CGP-E132]` and the chain
running from `CanRaiseError<String>` for `App` through `ErrorRaiser<String>` for
`RaiseAnyhowError`. Its help replaces the bare key with `open ErrorRaiserComponent;` and an entry
that routes `String` to a raiser that formats it through `Display`. The root cause is the
provider's `E: ErrorImplKind` bound: `String` lacks a kind, since the [kind
trait](../../../cgp/reference/traits/impl_kind.md)'s blanket impl covers only standard errors and
nothing declares `String` `IsUnimplemented`. Plain `cargo check` names that blanket impl's unmet
bound, "the trait bound `String: std::error::Error` is not satisfied". Route `String` to the
formatting provider instead, with `open ErrorRaiserComponent;` and
`@ErrorRaiserComponent.String: DisplayAnyhowError`. The `cargo-cgp` fixture
[`string_routed_to_raise_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/string_routed_to_raise_provider.rs)
pins the same output for the std backend's `RaiseBoxedStdError`.

## A raiser without its error type

A raiser or wrapper works only on a context whose error is the crate's type, so wiring one without
the type provider leaves nothing to pin. This context wires `RaiseAnyhowError` and no
`ErrorTypeProviderComponent`:

```rust
delegate_components! {
    App {
        ErrorRaiserComponent: RaiseAnyhowError,
    }
}

check_components! {
    App {
        ErrorRaiserComponent: io::Error,
    }
}
```

`cargo cgp check` reports `[CGP-E001]` with the root cause `[CGP-E113]`, both reading "the
abstract type `Error` of `HasErrorType` is not bound on `App`". The tree shows the missing
`HasErrorType` twice, once as the consumer trait's supertrait and once as the provider's pin. Its
help proposes a statement `type Error = ..;`. Add `ErrorTypeProviderComponent: UseAnyhowErrorType`,
or bind the same type with `type Error = anyhow::Error;`.

## Two backends on one context

The providers of different backends cannot be mixed, because each pins the context's error to its
own type. This context sets a boxed standard error and raises with anyhow's provider:

```rust
delegate_components! {
    App {
        ErrorTypeProviderComponent: UseBoxedStdErrorType,
        ErrorRaiserComponent: RaiseAnyhowError,
    }
}

check_components! {
    App {
        ErrorRaiserComponent: io::Error,
    }
}
```

`cargo cgp check` reports `E0271` tagged `[CGP-E005]`: the abstract type `Error` of `HasErrorType`
on `App` is `Box<dyn std::error::Error + Send + Sync>`, but `cgp_error_anyhow::Error`, the crate's
re-export of `anyhow::Error`, is required. The message does not have a help. The root cause is the
`#[use_type(HasErrorType.{Error = anyhow::Error})]` pin on `RaiseAnyhowError`. Use the raiser from
the same crate as the type provider, here `RaiseBoxedStdError`.

## A `String` routed back to itself

The generic `DebugError` and `DisplayError` from `cgp-error-extra` format a value and raise the
resulting `String` through the context again, so they cannot be the provider for `String` itself.
This context formats `ParseIntError` with `DebugError` and also routes `String` to `DebugError`:

```rust
delegate_components! {
    App {
        open ErrorRaiserComponent;

        ErrorTypeProviderComponent: UseAnyhowErrorType,
        @ErrorRaiserComponent.ParseIntError: DebugError,
        @ErrorRaiserComponent.String: DebugError,
    }
}

check_components! {
    App {
        ErrorRaiserComponent: ParseIntError,
    }
}
```

`cargo cgp check` reports `E0275` tagged `[CGP-E020]`: the wiring for `CanRaiseError<ParseIntError>`
never resolves, because the lookup leads back to itself. `DebugError` for `String` needs
`CanRaiseError<String>`, which is `DebugError` for `String` again, and the tool's help names
`DebugError` as the provider to replace for `String`. Route `String` to a provider that builds the
error itself: `@ErrorRaiserComponent.String: DisplayAnyhowError`. The generic `DebugError` for
`ParseIntError` then works, or the backend's `DebugAnyhowError` can replace it and skip the round
trip.

## A borrowed detail

The anyhow and eyre wrappers in the raise role store the detail inside the error, so they need it to
be `'static`. This provider wraps each error with the path it was given, a borrowed `&str`, and the
context wires `RaiseAnyhowError` as its wrapper:

```rust
#[cgp_impl(new LoadFile)]
#[uses(CanRaiseError<io::Error>, for<'a> CanWrapError<&'a str>)]
#[use_type(HasErrorType.Error)]
impl Loader {
    fn load(&self, path: &str) -> Result<String, Error> {
        std::fs::read_to_string(path)
            .map_err(Self::raise_error)
            .map_err(|e| Self::wrap_error(e, path))
    }
}

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseAnyhowErrorType,
        [ErrorRaiserComponent, ErrorWrapperComponent]: RaiseAnyhowError,
        LoaderComponent: LoadFile,
    }
}

check_components! {
    App {
        LoaderComponent,
    }
}
```

`cargo cgp check` passes this through as a plain `E0477`, "the type `&'a str` does not fulfill the
required lifetime", noting that the type must satisfy the static lifetime, on the `LoaderComponent`
check entry. It carries no dependency chain, so the link to the wrapper has to be inferred: the only
`'static` bound in reach is the `Detail: Display + Send + Sync + 'static` of `IntoAnyhowContext`'s
impl for displayable details, which `RaiseAnyhowError`'s wrapper requires through `DisplayImplKind`.
Wire the wrapper to `DisplayAnyhowError` or `DebugAnyhowError`, which copy the detail into a string
and accept a borrow; with `ErrorWrapperComponent: DisplayAnyhowError` the program compiles. Without
the check entry, the mistake appears at a call of `load`, where both rustc and `cargo cgp check`
name no type: rustc says "implementation of `std::fmt::Display` is not general enough", and the tool
"higher-ranked lifetime error". The std backend has no such bound, since `RaiseBoxedStdError`
converts the detail to a string too.

## A custom eyre handler installed too late

`cgp-error-eyre` installs eyre's default report handler the first time a report is built, so a
custom handler must be installed before any error is raised. `eyre::set_hook` returns
`Err(InstallError)` once a handler exists, and a probe that raised one report and then called
`set_hook` got that error. Install `color-eyre` or another handler at the start of `main`, and check
the result of `set_hook` rather than discarding it, since a discarded error leaves the default
handler in place without any sign.

**Public material derived from this:** the `/cgp` skill's [error
backends](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/error-backends.md)
reference, and the wiring mistakes on the page on the error backends of the [`cgp-crates` project
section](../../../website/projects/cgp-crates.md).
