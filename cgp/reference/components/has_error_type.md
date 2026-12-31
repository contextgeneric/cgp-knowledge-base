# `HasErrorType`

`HasErrorType` is the abstract-type component that gives a context one shared abstract `Error` type,
so CGP code can fail without naming a concrete error type. `ErrorOf<Context>` is the alias for the
resolved type.

## Purpose

`HasErrorType` lets generic code return errors while the application chooses the error type. A
provider that can fail must produce some error, but it is generic over the context and cannot commit
to `anyhow::Error`, `std::io::Error`, or any other concrete type. Generic code therefore returns
`Result<T, Self::Error>`, or `ErrorOf<Context>`, and the context decides the concrete type once,
when it is wired.

Putting the error type on one trait is what lets errors compose across components. If each trait
declared its own associated `Error`, a context bounded by several of them would have several
unrelated error types. Instead every fallible trait imports the same `HasErrorType::Error`, so all
of them agree on one type. [`CanRaiseError` and `CanWrapError`](can_raise_error.md) build on this
shared type.

## Definition

`HasErrorType` is defined with [`#[cgp_type]`](../macros/cgp_type.md):

```rust
#[cgp_type]
#[prefix(@cgp.core.error in DefaultNamespace)]
pub trait HasErrorType {
    type Error: Debug;
}

pub type ErrorOf<Context> = <Context as HasErrorType>::Error;
```

The parts are these:

- **`Error`** is the context's abstract error. Its `Debug` bound lets generic code call `.unwrap()`
  and log errors without adding a constraint, and every concrete error wired in must implement
  `Debug`.
- **`#[cgp_type]`** makes the trait a full abstract-type component. It generates the provider
  trait `ErrorTypeProvider`, the key `ErrorTypeProviderComponent` with its [short
  name](../macros/cgp_type.md#the-key-and-its-short-name) `error_type_provider::Error`, the
  blanket impls, and a [`UseType`](../providers/use_type.md) impl, all carrying the `Debug` bound.
- **[`#[prefix(@cgp.core.error in DefaultNamespace)]`](../attributes/prefix.md)** registers the
  component in `DefaultNamespace` under the path `@cgp.core.error`, so a context that joins that
  namespace binds the error type as `type @cgp.core.error.Error = AppError;`.
- **`ErrorOf<Context>`** is the short spelling of `<Context as HasErrorType>::Error`.

`HasErrorType` is in the prelude. `ErrorOf`, `ErrorTypeProvider`, and `ErrorTypeProviderComponent`
are not, and are imported from `cgp::core::error`. The short name is imported from
`cgp::core::error::error_type_provider`.

## Behavior

A context sets its error type in one of three ways:

- **Implement the trait directly**, as in
  `impl HasErrorType for App { type Error = anyhow::Error; }`.
- **Bind the type in the table**, as in `type Error = anyhow::Error;`, which wires the key to
  [`UseType`](../providers/use_type.md). A provider of the tag-indexed [`HasType`](has_type.md)
  serves too, through [`WithProvider`](../providers/with_provider.md).
- **Wire a backend provider** from the [error backends](../../../projects/error/README.md).
  `cgp-error-anyhow`, `cgp-error-eyre`, and `cgp-error-std` each provide a provider for this
  component, such as `UseAnyhowErrorType`, that sets `Error` to the backend's type, and an aggregate
  provider, such as `UseAnyhowError`, that wires the type with the backend's raiser and wrapper.

`cgp::core::error` also carries `ErrorOnly<E>`, a zero-sized context defined in
`cgp-error`'s `contexts` module whose one trait is `HasErrorType`, with `Error = E` for any
`E: Debug`, and which implements `Default`. It stands in wherever code needs a context that has an
error type and nothing else, as a test of a fallible computation that reads nothing from its context
does with `ErrorOnly::<String>::default()`.

`HasErrorType` has no methods; it only declares the type. Constructing errors belongs to the traits
that import it: [`CanRaiseError`](can_raise_error.md) converts a source error into `Self::Error`,
and [`CanWrapError`](can_raise_error.md) adds detail to an existing one. The [in-tree
providers](../providers/error_providers.md) implement both for any error type. Keeping the
declaration apart from construction lets a context choose its error type and its raising strategy
independently.

## Examples

A component imports the abstract error, and a context fixes it to `String`:

```rust
use cgp::prelude::*;
use cgp::core::error::error_type_provider;

#[cgp_component(Validator)]
#[use_type(HasErrorType.Error)]
pub trait CanValidate {
    fn validate(&self) -> Result<(), Error>;
}

pub struct App;

delegate_components! {
    App {
        type error_type_provider::Error = String;
    }
}
```

[`#[use_type(HasErrorType.Error)]`](../attributes/use_type.md) adds `HasErrorType` as a supertrait
of `CanValidate` and rewrites the bare `Error` to `<Self as HasErrorType>::Error`. `App` binds the
error type to `String`, which satisfies the `Debug` bound. The table names the key through its
module, since a bare `Error` in this module means the imported abstract type. The same choice can
be written as a direct impl:

```rust
impl HasErrorType for App {
    type Error = String;
}
```
