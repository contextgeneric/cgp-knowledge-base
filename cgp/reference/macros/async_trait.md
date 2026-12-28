# `#[async_trait]`

`#[async_trait]` lets a trait declare `async fn` methods without a warning, by allowing the lint
`async_fn_in_trait` on the trait. It changes neither a signature nor a body.

## Purpose

A bare `async fn` in a public trait compiles, and the compiler warns with the `async_fn_in_trait`
lint, because callers cannot require an auto-trait, such as `Send`, of the future it returns. CGP
declares its async methods in that form all the same, and recovers a `Send` bound
[where one is needed](../../concepts/send-bounds.md). The attribute states that choice once for a
trait and for what [`#[cgp_component]`](cgp_component.md) or [`#[cgp_fn]`](cgp_fn.md) generates from
it.

The future is exactly the one that the method's body produces: it is not boxed, and nothing promises
that it is `Send`. In this the attribute differs from the one of the same name in the `async-trait`
crate, which boxes each future, as a `Send` one unless `?Send` is given. A component whose provider
is [chosen at runtime](../attributes/derive_dyn.md#async-methods) needs that crate.

## Syntax

`#[async_trait]` is an attribute on a trait definition and is written without arguments:

```rust
#[async_trait]
pub trait CanFetchStorageObject {
    async fn fetch_storage_object(&self, object_id: &str) -> anyhow::Result<Vec<u8>>;
}
```

A method may have a default body, which is the body of an ordinary `async fn`.

### Stacking with other macros

The attribute's place depends on the macro beside it:

- **With `#[cgp_component]`**, the attribute may stand above or below it. Above, it allows the lint
  on the trait, and the component macro copies that `#[allow]` onto what it generates. Below, the
  component macro copies the attribute itself, as its [Known issues](cgp_component.md#known-issues)
  record for any attribute that it does not know.
- **With `#[cgp_fn]`**, which builds the trait from a function, it goes below `#[cgp_fn]` on the
  `async fn`, and is copied onto the trait and the impl.
- **With [`#[cgp_module]`](cgp_module.md)**, it goes below `#[cgp_module]` on the module.

The component form looks like this:

```rust
#[async_trait]
#[cgp_component(StorageObjectFetcher)]
pub trait CanFetchStorageObject {
    async fn fetch_storage_object(&self, object_id: &str) -> anyhow::Result<Vec<u8>>;
}
```

and the `#[cgp_fn]` form like this:

```rust
#[cgp_fn]
#[async_trait]
pub async fn fetch_storage_object(
    &self,
    #[implicit] storage_client: &Client,
    object_id: &str,
) -> anyhow::Result<Vec<u8>> {
    /* ... */
}
```

## Expansion

The macro adds one attribute to the trait:

```rust
#[allow(async_fn_in_trait)]
pub trait CanFetchStorageObject {
    async fn fetch_storage_object(&self, object_id: &str) -> anyhow::Result<Vec<u8>>;
}
```

It adds the `#[allow]` after the trait's own attributes, so it overrides a `#[deny]` there and in
the crate. On any other item, the macro does nothing. The macros that generate a trait with its
impls rely on this, since they copy the attribute onto both.

An impl of the trait writes its method as an `async fn` too, or as a method that returns
`impl Future<Output = T>`.

## Examples

The most common use declares an async component, whose providers implement its method with an
ordinary `async fn`:

```rust
use cgp::prelude::*;

#[async_trait]
#[cgp_component(StorageObjectFetcher)]
pub trait CanFetchStorageObject {
    async fn fetch_storage_object(&self, object_id: &str) -> anyhow::Result<Vec<u8>>;
}

#[cgp_impl(new FetchS3Object)]
impl StorageObjectFetcher {
    async fn fetch_storage_object(
        &self,
        #[implicit] storage_client: &Client,
        #[implicit] bucket_id: &str,
        object_id: &str,
    ) -> anyhow::Result<Vec<u8>> {
        let output = storage_client
            .get_object()
            .bucket(bucket_id)
            .key(object_id)
            .send()
            .await?;

        Ok(output.body.collect().await?.into_bytes().to_vec())
    }
}
```

The same operation as a single implementation uses [`#[cgp_fn]`](cgp_fn.md) with `#[async_trait]`
below it, as Syntax shows.

## Related constructs

These constructs are the ones `#[async_trait]` is used with:

- [`#[cgp_component]`](cgp_component.md): builds the consumer and provider traits of an async
  component.
- [`#[cgp_fn]`](cgp_fn.md): generates an async trait and blanket impl from a function.
- [`#[cgp_impl]`](cgp_impl.md): writes providers for an async component with ordinary `async fn`
  bodies, which need no attribute.
- [`delegate_components!`](delegate_components.md) and [`check_components!`](check_components.md):
  treat an async component exactly like a synchronous one, since wiring is independent of asyncness.

## Known limitations

- **An argument, and an item other than a trait, give no error.** `#[async_trait(?Send)]` compiles
  as `#[async_trait]` does, although `?Send` is an option of the `async-trait` crate, and the
  attribute on a function has no effect. The macro stays simple instead of checking for either.
- **A crate that forbids the lint cannot use the attribute.** `#![forbid(async_fn_in_trait)]` gives
  `E0453` on each use, since Rust lets nothing lower a forbidden lint. `#![deny(async_fn_in_trait)]`
  works.
- **`#[track_caller]` on an `async fn` has no effect,** and Rust warns about it with
  `ungated_async_fn_track_caller`. Write the method as `fn f(&self) -> impl Future<Output = T>`
  where a provider reads its caller's location before it returns the future.

## Source

- The macro:
  [crates/macros/cgp-async-macro/src/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-async-macro/src/),
  with the attribute in `lib.rs` and what it adds in `allow_async_fn.rs`.
- Prelude re-export:
  [crates/main/cgp-core/src/prelude.rs](https://github.com/contextgeneric/cgp/blob/main/crates/main/cgp-core/src/prelude.rs),
  so `use cgp::prelude::*;` brings it into scope.
- What a change of the macro has to keep:
  [implementation/entrypoints/async_trait.md](../../implementation/entrypoints/async_trait.md).
