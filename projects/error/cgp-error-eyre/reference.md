# cgp-error-eyre reference

The crate's four providers each implement one role of the
[shared design](../architecture.md#the-four-roles) for `eyre::Report`, and every one but the type
provider pins the context's error to `eyre::Report` through `#[use_type]`. `RaiseEyreError`
dispatches through two per-kind traits, `IntoEyreReport` and `IntoEyreContext`, documented after the
providers. The crate also re-exports
`eyre::Error`, eyre's alias for `Report`, as `cgp_error_eyre::Error`. Every report is built by
eyre's installed handler, which the crate's `auto-install` feature supplies; see
[the report handler](README.md#the-report-handler).

`UseEyreError` aggregates the type provider and `RaiseEyreError` for every error component under
`@cgp.core.error`, as its section after the type provider describes.

## `UseEyreErrorType`

`UseEyreErrorType` sets the context's abstract error type to `eyre::Report`.

### Definition

```rust
pub struct UseEyreErrorType;

#[cgp_impl(UseEyreErrorType)]
impl ErrorTypeProvider {
    type Error = eyre::Report;
}
```

### Behavior

Wired to `ErrorTypeProviderComponent`, it makes the context implement `HasErrorType` with
`Error = eyre::Report`, which the other three providers require. It is equivalent to
`UseType<eyre::Report>`.

### Context dependencies

None.

## `UseEyreError`

`UseEyreError` is the aggregate provider for every error component under `@cgp.core.error`: it
wires `UseEyreErrorType` as the error type, and `RaiseEyreError` as the raiser and the wrapper,
with a context and without one.

### Definition

```rust
pub struct UseEyreError;

delegate_components! {
    UseEyreError {
        ErrorTypeProviderComponent: UseEyreErrorType,
        [
            ErrorRaiserComponent,
            ErrorWrapperComponent,
            ErrorRaiserWithContextComponent,
            ErrorWrapperWithContextComponent,
        ]: RaiseEyreError,
    }
}
```

### Behavior

A context in `DefaultNamespace` wires it as `@cgp.core.error: UseEyreError`, which serves every
error component through this table. Its table is keyed by the bare component keys and joins no
namespace, so a context outside a namespace names it under each key, as
`ErrorTypeProviderComponent: UseEyreError`. A context that routes its raiser per source type names
it only under the other keys, since a whole-path `@cgp.core.error` entry beside per-type paths fails
with `E0119`; see [choosing-a-backend.md](../guides/choosing-a-backend.md#routing-each-source-type).
`cgp-error-tests`' `aggregate_wiring.rs` runs both wirings.

### Context dependencies

Those of `UseEyreErrorType` and `RaiseEyreError`, for each component the context uses through it.

## `RaiseEyreError`

`RaiseEyreError` raises a standard error into `eyre::Report` without formatting it, and wraps a
`'static` detail with `wrap_err`. It raises and wraps a formatted message of `#[handle_error]` as
its text.

### Definition

```rust
pub struct RaiseEyreError;

#[cgp_impl(RaiseEyreError)]
#[use_type(HasErrorType.{Error = eyre::Report})]
impl<E> ErrorRaiser<E>
where
    E: ErrorImplKind + IntoEyreReport<E::Kind>,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(RaiseEyreError)]
#[use_type(HasErrorType.{Error = eyre::Report})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: DisplayImplKind + IntoEyreContext<Detail::Kind>,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Each impl dispatches on the source's or the detail's kind, as the backends'
[architecture](../architecture.md#kind-dispatch-in-the-raise-role) explains: a standard error or a
`Display + Send + Sync + 'static` detail takes the `IsImplemented` impl of
[`IntoEyreReport`](#intoeyrereport) or [`IntoEyreContext`](#intoeyrecontext), and a formatted
message the `IsUnimplemented` one.

Raising converts the source with `From`, so the report keeps the source value: `downcast_ref::<E>()`
finds it, before and after wrapping, and it is the first link of `chain()`.

Wrapping calls `eyre::Report::wrap_err`. The result prints the outermost detail with `{}` and the
whole chain joined by `": "` with `{:#}`. With the default handler, `{:?}` prints the outermost
detail followed by a numbered `Caused by:` list; wrapping `"while loading"` and then
`String::from("while starting")` around an `io::Error` reading `no file` prints

```text
while starting

Caused by:
   0: while loading
   1: no file
```

After the chain the handler prints a `Location:` section with the file, line, and column that called
`raise_error`, since the crate enables eyre's `track-caller` feature and `raise_error` is
`#[track_caller]` through every impl; wrapping keeps that location. When `RUST_BACKTRACE` or
`RUST_LIB_BACKTRACE` is set, the handler also captures a backtrace and appends it at the end.

A formatted message, `FormattedArguments`, raises as a new report holding its text, with the same
`Location:` as a standard error, and wraps the report with its text. In a `#[handle_error]` function
with a receiver, the message reaches the provider through `RaiseErrorWithoutContext`, which the
aggregate wires.

The raiser rejects any other source that is not a standard error, and the wrapper rejects a borrowed
detail, exactly as anyhow's do; see [debugging](../guides/debugging.md).

### Context dependencies

`HasErrorType<Error = eyre::Report>`, which `UseEyreErrorType` supplies.

## `IntoEyreReport`

`IntoEyreReport<Kind>` converts a source error of the kind `Kind` into an `eyre::Report`, for
`RaiseEyreError`'s raiser.

### Definition

```rust
pub trait IntoEyreReport<Kind> {
    #[track_caller]
    fn into_eyre_report(self) -> eyre::Report;
}

impl<E> IntoEyreReport<IsImplemented> for E
where
    E: StdError + Send + Sync + 'static,
{ ... }

impl IntoEyreReport<IsUnimplemented> for FormattedArguments<'_> { ... }
```

### Behavior

The `IsImplemented` impl converts with `Into::into`, and the `IsUnimplemented` impl builds a report
from the message's text with `eyre::Report::msg`, which records the caller's location as
`Into::into` does. The trait is public because `RaiseEyreError`'s impl names it in its bounds. A
crate registers a type of its own by declaring the type's `ErrorImplKind` as `IsUnimplemented` and
implementing `IntoEyreReport<IsUnimplemented>` for it.

### Context dependencies

None.

## `IntoEyreContext`

`IntoEyreContext<Kind>` adds a detail of the kind `Kind` to an `eyre::Report` with `wrap_err`, for
`RaiseEyreError`'s wrapper.

### Definition

```rust
pub trait IntoEyreContext<Kind> {
    #[track_caller]
    fn into_eyre_context(self, report: eyre::Report) -> eyre::Report;
}

impl<Detail> IntoEyreContext<IsImplemented> for Detail
where
    Detail: Display + Send + Sync + 'static,
{ ... }

impl IntoEyreContext<IsUnimplemented> for FormattedArguments<'_> { ... }
```

### Behavior

The `IsImplemented` impl adds the detail with `report.wrap_err(self)`, and the `IsUnimplemented`
impl wraps the report with the message's text.

### Context dependencies

None.

## `DebugEyreError`

`DebugEyreError` raises any `Debug` value as a new eyre report formatted with `{:?}`, and wraps a
`Debug` detail the same way.

### Definition

```rust
pub struct DebugEyreError;

#[cgp_impl(DebugEyreError)]
#[use_type(HasErrorType.{Error = eyre::Report})]
impl<E> ErrorRaiser<E>
where
    E: Debug,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(DebugEyreError)]
#[use_type(HasErrorType.{Error = eyre::Report})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: Debug,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Raising builds `eyre!("{e:?}")`, so the report holds only the formatted message, its chain has one
link, and the source value cannot be recovered. A string raised through it keeps its quotation
marks. Wrapping formats the detail with `{:?}` and adds the `String` with `wrap_err`, so it accepts
a borrowed detail.

### Context dependencies

`HasErrorType<Error = eyre::Report>`.

## `DisplayEyreError`

`DisplayEyreError` raises any `Display` value as a new eyre report formatted with `{}`, and wraps a
`Display` detail the same way.

### Definition

```rust
pub struct DisplayEyreError;

#[cgp_impl(DisplayEyreError)]
#[use_type(HasErrorType.{Error = eyre::Report})]
impl<E> ErrorRaiser<E>
where
    E: Display,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(DisplayEyreError)]
#[use_type(HasErrorType.{Error = eyre::Report})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: Display,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Raising builds `eyre!("{e}")`, the provider to use for a `String` or another message. It keeps only
the message. Wrapping converts the detail with `to_string` and adds it with `wrap_err`, so it
accepts a borrowed detail.

### Context dependencies

`HasErrorType<Error = eyre::Report>`.

## Source

- [`Cargo.toml`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/Cargo.toml):
  the eyre features and why
- [`src/lib.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/src/lib.rs):
  the re-exports
- [`src/impls/use_eyre_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/src/impls/use_eyre_error.rs):
  the type provider and the aggregate
- [`src/impls/raise_eyre_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/src/impls/raise_eyre_error.rs)
- [`src/impls/debug_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/src/impls/debug_error.rs)
- [`src/impls/display_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-eyre/src/impls/display_error.rs)

**Public material derived from this:** the crate's README, and the item docs in its source, and the
table of providers on the page `cgp-error-eyre` of the planned
[`cgp-crates` project section](../../../website/projects/cgp-crates.md).
