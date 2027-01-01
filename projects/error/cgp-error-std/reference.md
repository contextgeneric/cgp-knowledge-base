# cgp-error-std reference

The crate's four providers each implement one role of the [shared
design](../architecture.md#the-four-roles) for a boxed standard error, and every one but the type
provider pins the context's error to `cgp_error_std::Error` through `#[use_type]`. The providers
build two error types of the crate's own, `StringError` for a formatted message and `WrapError` for
a detail around another error, and `RaiseBoxedStdError` dispatches through two per-kind traits,
`IntoBoxedError` and `IntoBoxedContext`; the traits and the types are documented after the
providers.

`UseBoxedStdError` aggregates the type provider and `RaiseBoxedStdError` for every error component
under `@cgp.core.error`, as its section after the type provider describes.

## `UseBoxedStdErrorType`

`UseBoxedStdErrorType` sets the context's abstract error type to `Error`, a boxed standard error.

### Definition

```rust
pub struct UseBoxedStdErrorType;

#[cgp_impl(UseBoxedStdErrorType)]
impl ErrorTypeProvider {
    type Error = crate::Error;
}
```

### Behavior

Wired to `ErrorTypeProviderComponent`, it makes the context implement `HasErrorType` with
`Error = Box<dyn core::error::Error + Send + Sync + 'static>`. It is equivalent to
`UseType<cgp_error_std::Error>`.

### Context dependencies

None.

## `UseBoxedStdError`

`UseBoxedStdError` is the aggregate provider for every error component under `@cgp.core.error`: it
wires `UseBoxedStdErrorType` as the error type, and `RaiseBoxedStdError` as the raiser and the
wrapper, with a context and without one.

### Definition

```rust
pub struct UseBoxedStdError;

delegate_components! {
    UseBoxedStdError {
        ErrorTypeProviderComponent: UseBoxedStdErrorType,
        [
            ErrorRaiserComponent,
            ErrorWrapperComponent,
            ErrorRaiserWithContextComponent,
            ErrorWrapperWithContextComponent,
        ]: RaiseBoxedStdError,
    }
}
```

### Behavior

A context in `DefaultNamespace` wires it as `@cgp.core.error: UseBoxedStdError`, which serves every
error component through this table. Its table is keyed by the bare component keys and joins no
namespace, so a context outside a namespace names it under each key, as
`ErrorTypeProviderComponent: UseBoxedStdError`. A context that routes its raiser per source type
names it only under the other keys, since a whole-path `@cgp.core.error` entry beside per-type paths
fails with `E0119`; see
[choosing-a-backend.md](../guides/choosing-a-backend.md#routing-each-source-type).
`cgp-error-tests`' `aggregate_wiring.rs` runs both wirings.

### Context dependencies

Those of `UseBoxedStdErrorType` and `RaiseBoxedStdError`, for each component the context uses
through it.

## `RaiseBoxedStdError`

`RaiseBoxedStdError` boxes a standard error without formatting it, and wraps a `Display` detail in a
`WrapError`. It raises a formatted message of `#[handle_error]` as a `StringError` holding its text,
and wraps with its text.

### Definition

```rust
pub struct RaiseBoxedStdError;

#[cgp_impl(RaiseBoxedStdError)]
#[use_type(HasErrorType.{Error = crate::Error})]
impl<E> ErrorRaiser<E>
where
    E: ErrorImplKind + IntoBoxedError<E::Kind>,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(RaiseBoxedStdError)]
#[use_type(HasErrorType.{Error = crate::Error})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: DisplayImplKind + IntoBoxedContext<Detail::Kind>,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Each impl dispatches on the source's or the detail's kind, as the backends'
[architecture](../architecture.md#kind-dispatch-in-the-raise-role) explains: a standard error or a
`Display` detail takes the `IsImplemented` impl of [`IntoBoxedError`](#intoboxederror) or
[`IntoBoxedContext`](#intoboxedcontext), and a formatted message the `IsUnimplemented` one.

Raising boxes the source, so `downcast_ref::<E>()` on the boxed error finds it and the error prints
as the source prints. A formatted message, `FormattedArguments`, raises as a boxed `StringError`
holding its text.

Wrapping converts the detail with `to_string`, or takes a message's text, and boxes a `WrapError`
holding it and the wrapped error. The result downcasts to `WrapError`, prints the detail with `{}`,
and prints the chain with `{:#}` or `{:?}`: wrapping `"while loading"` and then
`String::from("while starting")` around an `io::Error` reading `no file` prints `while starting` and
`while starting: while loading: no file`. Because the detail is formatted into a `String`, any
`Display` detail works, borrowed or not.

### Context dependencies

`HasErrorType<Error = cgp_error_std::Error>`, which `UseBoxedStdErrorType` supplies.

## `IntoBoxedError`

`IntoBoxedError<Kind>` converts a source error of the kind `Kind` into the boxed `Error`, for
`RaiseBoxedStdError`'s raiser.

### Definition

```rust
pub trait IntoBoxedError<Kind> {
    #[track_caller]
    fn into_boxed_error(self) -> Error;
}

impl<E> IntoBoxedError<IsImplemented> for E
where
    E: StdError + Send + Sync + 'static,
{ ... }

impl IntoBoxedError<IsUnimplemented> for FormattedArguments<'_> { ... }
```

### Behavior

The `IsImplemented` impl boxes the error, and the `IsUnimplemented` impl boxes a `StringError`
holding the message's text. The trait is public because `RaiseBoxedStdError`'s impl names it in its
bounds. A crate registers a type of its own by declaring the type's `ErrorImplKind` as
`IsUnimplemented` and implementing `IntoBoxedError<IsUnimplemented>` for it.

### Context dependencies

None.

## `IntoBoxedContext`

`IntoBoxedContext<Kind>` formats a detail of the kind `Kind` as the message of a `WrapError`, for
`RaiseBoxedStdError`'s wrapper.

### Definition

```rust
pub trait IntoBoxedContext<Kind> {
    #[track_caller]
    fn into_boxed_context(self) -> String;
}

impl<Detail> IntoBoxedContext<IsImplemented> for Detail
where
    Detail: Display,
{ ... }

impl IntoBoxedContext<IsUnimplemented> for FormattedArguments<'_> { ... }
```

### Behavior

The `IsImplemented` impl converts the detail with `to_string`, and the `IsUnimplemented` impl gives
the message's text.

### Context dependencies

None.

## `DebugBoxedStdError`

`DebugBoxedStdError` raises any `Debug` value as a `StringError` formatted with `{:?}`, and wraps a
`Debug` detail in a `WrapError` the same way.

### Definition

```rust
pub struct DebugBoxedStdError;

#[cgp_impl(DebugBoxedStdError)]
#[use_type(HasErrorType.{Error = crate::Error})]
impl<E> ErrorRaiser<E>
where
    E: Debug,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(DebugBoxedStdError)]
#[use_type(HasErrorType.{Error = crate::Error})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: Debug,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Raising formats the value with `{:?}` and boxes a `StringError` holding the message, so the boxed
error downcasts to `StringError` and never to the original type. Raising `Rejected { code: 7 }`
gives a `StringError` whose `message` is `Rejected { code: 7 }`; a string keeps its quotation marks.
Wrapping formats the detail with `{:?}` into a `WrapError`.

### Context dependencies

`HasErrorType<Error = cgp_error_std::Error>`.

## `DisplayBoxedStdError`

`DisplayBoxedStdError` raises any `Display` value as a `StringError` formatted with `{}`, and wraps
a `Display` detail in a `WrapError` the same way.

### Definition

```rust
pub struct DisplayBoxedStdError;

#[cgp_impl(DisplayBoxedStdError)]
#[use_type(HasErrorType.{Error = crate::Error})]
impl<E> ErrorRaiser<E>
where
    E: Display,
{
    fn raise_error(e: E) -> Error { ... }
}

#[cgp_impl(DisplayBoxedStdError)]
#[use_type(HasErrorType.{Error = crate::Error})]
impl<Detail> ErrorWrapper<Detail>
where
    Detail: Display,
{
    fn wrap_error(error: Error, detail: Detail) -> Error { ... }
}
```

### Behavior

Raising converts the value with `to_string` into a boxed `StringError`, the provider to use for a
`String` or another message. Wrapping does the same with the detail into a `WrapError`. As a wrapper
it behaves exactly like `RaiseBoxedStdError`'s, which has the same bound.

### Context dependencies

`HasErrorType<Error = cgp_error_std::Error>`.

## `Error`

`Error` is the boxed standard error that `UseBoxedStdErrorType` makes the context's error type.

### Definition

```rust
pub type Error = Box<dyn StdError + Send + Sync + 'static>;
```

### Behavior

It is a plain alias, so every standard-library facility for boxed errors applies: `?` converts a
standard error into it, `downcast_ref` recovers a concrete type, and `source()` walks the chain. It
satisfies `HasErrorType`'s `Debug` bound through the boxed error's own `Debug`.

## `StringError`

`StringError` is a standard error that holds only a message, which the formatting providers build
from a value that is not itself a standard error, and `RaiseBoxedStdError` from a formatted
message.

### Definition

```rust
pub struct StringError {
    pub message: String,
}

impl From<String> for StringError { ... }
impl Debug for StringError { ... }
impl Display for StringError { ... }
impl Error for StringError {}
```

### Behavior

Both `{}` and `{:?}` print the message unquoted, and `source()` returns `None`. It is constructed
from a `String` with `From`.

## `WrapError`

`WrapError` is a standard error that holds a detail message and the error it wraps, which every
wrapper in the crate builds.

### Definition

```rust
pub struct WrapError {
    pub detail: String,
    pub source: Error,
}

impl Display for WrapError { ... }
impl Debug for WrapError { ... }
impl StdError for WrapError {
    fn source(&self) -> Option<&(dyn StdError + 'static)> { ... }
}
```

### Behavior

`source()` returns the wrapped error. `{}` prints the detail alone, so a reporter that walks
`source()` prints each message once. `{:#}` and `{:?}` print the detail followed by the `Display` of
every error down the chain, each joined by `": "`; a three-level chain reading `outer`, `middle`,
`inner` prints `outer` and `outer: middle: inner`. The chain form prints each link with plain `{}`,
so a nested `WrapError` contributes its detail alone and the walk continues past it.

## Source

- [`src/lib.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/src/lib.rs):
  the re-exports
- [`src/types/error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/src/types/error.rs)
- [`src/types/string.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/src/types/string.rs)
- [`src/types/wrap.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/src/types/wrap.rs)
- [`src/impls/use_boxed.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/src/impls/use_boxed.rs):
  the type provider and the aggregate
- [`src/impls/raise_boxed.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/src/impls/raise_boxed.rs)
- [`src/impls/debug_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/src/impls/debug_error.rs)
- [`src/impls/display_error.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/error/cgp-error-std/src/impls/display_error.rs)

**Public material derived from this:** the crate's README, and the item docs in its source, and the
table of providers on the page `cgp-error-std` of the planned
[`cgp-crates` project section](../../../website/projects/cgp-crates.md).
