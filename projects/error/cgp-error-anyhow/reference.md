# cgp-error-anyhow reference

The crate's four providers each implement one role of the
[shared design](../architecture.md#the-four-roles) for `anyhow::Error`, and every one but the type
provider pins the context's error to `anyhow::Error` through `#[use_type]`. `RaiseAnyhowError`
dispatches through two per-kind traits, `IntoAnyhowError` and `IntoAnyhowContext`, documented after
the providers. The crate also re-exports `anyhow::Error` as `cgp_error_anyhow::Error`, so a project
can name its error type without depending on anyhow directly.

`UseAnyhowError` aggregates the type provider and `RaiseAnyhowError` for every error component under
`@cgp.core.error`, as its section after the type provider describes.

## `UseAnyhowErrorType`

`UseAnyhowErrorType` sets the context's abstract error type to `anyhow::Error`.

### Definition

```rust
pub struct UseAnyhowErrorType;

#[cgp_impl(UseAnyhowErrorType)]
impl ErrorTypeProvider {
    type Error = anyhow::Error;
}
```

### Behavior

Wired to `ErrorTypeProviderComponent`, it makes the context implement `HasErrorType` with
`Error = anyhow::Error`, which is what the other three providers require. It is equivalent to
`UseType<anyhow::Error>`.

### Context dependencies

None.

## `UseAnyhowError`

`UseAnyhowError` is the aggregate provider for every error component under `@cgp.core.error`: it
wires `UseAnyhowErrorType` as the error type, and `RaiseAnyhowError` as the raiser and the wrapper,
with a context and without one.

### Definition

```rust
pub struct UseAnyhowError;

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

### Behavior

A context in `DefaultNamespace` wires it as `@cgp.core.error: UseAnyhowError`, which serves every
error component through this table. Its table is keyed by the bare component keys and joins no
namespace, so a context outside a namespace names it under each key, as
`ErrorTypeProviderComponent: UseAnyhowError`. A context that routes its raiser per source type names
it only under the other keys, since a whole-path `@cgp.core.error` entry beside per-type paths fails
with `E0119`; see [choosing-a-backend.md](../guides/choosing-a-backend.md#routing-each-source-type).
`cgp-error-tests`' `aggregate_wiring.rs` runs both wirings.

### Context dependencies

Those of `UseAnyhowErrorType` and `RaiseAnyhowError`, for each component the context uses through
it.

## `RaiseAnyhowError`

`RaiseAnyhowError` raises a standard error into `anyhow::Error` without formatting it, and wraps a
`'static` detail as anyhow context. It raises and wraps a formatted message of `#[handle_error]` as
its text.

### Definition

```rust
pub struct RaiseAnyhowError;

#[cgp_impl(RaiseAnyhowError)]
#[use_type(HasErrorType.{Error = anyhow::Error})]
impl<E> ErrorRaiser<E>
where
    E: ErrorImplKind + IntoAnyhowError<E::Kind>,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(RaiseAnyhowError)]
#[use_type(HasErrorType.{Error = anyhow::Error})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: DisplayImplKind + IntoAnyhowContext<Detail::Kind>,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Each impl dispatches on the source's or the detail's kind, as the backends'
[architecture](../architecture.md#kind-dispatch-in-the-raise-role) explains: a standard error or a
`Display + Send + Sync + 'static` detail takes the `IsImplemented` impl of
[`IntoAnyhowError`](#intoanyhowerror) or [`IntoAnyhowContext`](#intoanyhowcontext), and a formatted
message the `IsUnimplemented` one.

Raising converts the source with `From`, so the error keeps the source value: `downcast_ref::<E>()`
finds it, and it is the first link of `chain()`. The error's `{}` is the source's own message.

Wrapping calls `anyhow::Error::context` with the detail. The result prints the outermost detail with
`{}`, the whole chain joined by `": "` with `{:#}`, and the outermost detail followed by a
`Caused by:` list with `{:?}`. A wrapped error still downcasts to the original source. Wrapping
`"while loading"` and then `String::from("while starting")` around an `io::Error` reading `no file`
gives `while starting: while loading: no file` under `{:#}`.

A formatted message, `FormattedArguments`, raises as a new anyhow message holding its text, and
wraps as context holding its text: raising `FormattedArguments` of
`format_args!("port {port} is taken")` with `port` set to 8080 prints `port 8080 is taken`. In a
`#[handle_error]` function with a receiver, the message reaches the provider through
`RaiseErrorWithoutContext`, to which the provider's own entry for the component with a context
forwards it.

The raiser rejects any other source that is not a standard error, `String` included, and the
wrapper rejects a borrowed detail; see
[debugging](../guides/debugging.md#a-plain-message-routed-to-the-raise-provider) and
[a borrowed detail](../guides/debugging.md#a-borrowed-detail).

### Context dependencies

`HasErrorType<Error = anyhow::Error>`, which `UseAnyhowErrorType` supplies.

## `IntoAnyhowError`

`IntoAnyhowError<Kind>` converts a source error of the kind `Kind` into an `anyhow::Error`, for
`RaiseAnyhowError`'s raiser.

### Definition

```rust
pub trait IntoAnyhowError<Kind> {
    #[track_caller]
    fn into_anyhow_error(self) -> anyhow::Error;
}

impl<E> IntoAnyhowError<IsImplemented> for E
where
    E: StdError + Send + Sync + 'static,
{ ... }

impl IntoAnyhowError<IsUnimplemented> for FormattedArguments<'_> { ... }
```

### Behavior

The `IsImplemented` impl converts with `Into::into`, and the `IsUnimplemented` impl builds
`anyhow!("{}", self.arguments)`. The trait is public because `RaiseAnyhowError`'s impl names it in
its bounds. A crate registers a type of its own by declaring the type's `ErrorImplKind` as
`IsUnimplemented` and implementing `IntoAnyhowError<IsUnimplemented>` for it.

### Context dependencies

None.

## `IntoAnyhowContext`

`IntoAnyhowContext<Kind>` adds a detail of the kind `Kind` to an `anyhow::Error` as context, for
`RaiseAnyhowError`'s wrapper.

### Definition

```rust
pub trait IntoAnyhowContext<Kind> {
    #[track_caller]
    fn into_anyhow_context(self, error: anyhow::Error) -> anyhow::Error;
}

impl<Detail> IntoAnyhowContext<IsImplemented> for Detail
where
    Detail: Display + Send + Sync + 'static,
{ ... }

impl IntoAnyhowContext<IsUnimplemented> for FormattedArguments<'_> { ... }
```

### Behavior

The `IsImplemented` impl adds the detail with `error.context(self)`, and the `IsUnimplemented` impl
adds the message's text as context.

### Context dependencies

None.

## `DebugAnyhowError`

`DebugAnyhowError` raises any `Debug` value as a new anyhow message formatted with `{:?}`, and wraps
a `Debug` detail the same way.

### Definition

```rust
pub struct DebugAnyhowError;

#[cgp_impl(DebugAnyhowError)]
#[use_type(HasErrorType.{Error = anyhow::Error})]
impl<E> ErrorRaiser<E>
where
    E: Debug,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(DebugAnyhowError)]
#[use_type(HasErrorType.{Error = anyhow::Error})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: Debug,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Raising builds `anyhow!("{e:?}")`, so the error holds only the formatted message: its chain has one
link and the source value cannot be recovered. Raising `Rejected { code: 7 }` prints
`Rejected { code: 7 }`, and raising the string `"quoted message"` prints `"quoted message"` with its
quotation marks, since that is a string's `Debug` form.

Wrapping formats the detail with `{:?}` and adds the resulting `String` with `context`, which
accepts any `Debug` detail, borrowed or not. Wrapping `42u32` prints `42`.

### Context dependencies

`HasErrorType<Error = anyhow::Error>`.

## `DisplayAnyhowError`

`DisplayAnyhowError` raises any `Display` value as a new anyhow message formatted with `{}`, and
wraps a `Display` detail the same way.

### Definition

```rust
pub struct DisplayAnyhowError;

#[cgp_impl(DisplayAnyhowError)]
#[use_type(HasErrorType.{Error = anyhow::Error})]
impl<E> ErrorRaiser<E>
where
    E: Display,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(DisplayAnyhowError)]
#[use_type(HasErrorType.{Error = anyhow::Error})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: Display,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Raising builds `anyhow!("{e}")`, which is the provider to use for a `String` or another message:
raising `String::from("plain message")` prints `plain message`. Like `DebugAnyhowError`, it keeps
only the message, so a standard error raised through it loses its type and its own source chain.

Wrapping converts the detail with `to_string` and adds it with `context`, so it accepts a borrowed
detail that `RaiseAnyhowError` would reject.

### Context dependencies

`HasErrorType<Error = anyhow::Error>`.

## Source

- [`src/lib.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/src/lib.rs):
  the re-exports
- [`src/impls/use_anyhow_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/src/impls/use_anyhow_error.rs):
  the type provider and the aggregate
- [`src/impls/raise_anyhow_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/src/impls/raise_anyhow_error.rs)
- [`src/impls/debug_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/src/impls/debug_error.rs)
- [`src/impls/display_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-anyhow/src/impls/display_error.rs)

**Public material derived from this:** the crate's README, and the item docs in its source, and the
table of providers on the page `cgp-error-anyhow` of the planned
[`cgp-crates` project section](../../../website/projects/cgp-crates.md).
