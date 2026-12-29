# Dyn-incompatible generated trait

A field holds a dyn type of a trait that a CGP macro generated and that no dyn type can have, so
the compiler reports an `E0038`. The trait is that of a
[`#[derive_dyn]`](../../reference/attributes/derive_dyn.md) component with an `async fn`, or a
provider trait.

## What triggers it

`#[derive_dyn]` writes a trait `Dyn{Provider}<Context>` with the component's methods. CGP's
[`#[async_trait]`](../../reference/macros/async_trait.md) leaves a method an `async fn`, and a
trait with one is not
[dyn compatible](https://doc.rust-lang.org/reference/items/traits.html#dyn-compatibility):

```rust
#[cgp_component(Fetcher)]
#[derive_dyn]
#[async_trait]
pub trait CanFetch {
    async fn fetch(&self, key: &str) -> String;
}

#[derive(HasField)]
pub struct App {
    pub fetcher: Box<dyn DynFetcher<App>>,
}
```

The component alone compiles. The macro cannot tell that the `async-trait` crate, which would box
the future, is missing.

A field that holds the provider trait itself, as `Box<dyn Fetcher<App>>`, fails with the same
code. The functions of a provider trait have no `self`, so no dyn type can have it.

## The raw diagnostic

The `E0038` reads ``the trait `DynFetcher` is not dyn compatible``. With `#[derive(HasField)]`, it
comes twice on the field's type and once on the derive. A note names the reason, with its caret on
the method:

- **"because method `fetch` is `async`":** the first case. The `help` asks to move the method to
  another trait, and does not mention the `async-trait` crate.
- **"because associated function `fetch` has no `self` parameter":** the field holds the provider
  trait. Two `help`s ask to change the function, which `#[cgp_component]` wrote. A check of the
  component adds an `E0277`, which names the right trait, `DynFetcher<App>`.

One copy on the field also proposes `Self` in place of the dyn type, which does not apply.

## How cargo-cgp presents it

`cargo-cgp` keeps rustc's message, without the second copy on the field and its proposal
([`dyn_trait_of_cgp_async_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/dyn-incompatible-trait/dyn_trait_of_cgp_async_trait.rs)).
For the provider trait, a `help` on the `E0277` of the check says that the field must hold
`dyn DynFetcher<App>`
([`use_dyn_field_of_provider_trait`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/dyn-incompatible-trait/use_dyn_field_of_provider_trait.rs)).

## Resolving it

- **For an `async fn`,** put the `async-trait` crate's attribute below `#[cgp_component]`, as
  `#[async_trait::async_trait]`, or with `(?Send)`. It boxes each future. The providers take the
  same attribute. [Async methods](../../reference/attributes/derive_dyn.md#async-methods) has the
  details.
- **For a component that no context reaches through `UseDyn`,** keep CGP's `#[async_trait]`, and
  drop `#[derive_dyn]`.
- **For a provider trait in the field,** write the generated one, as `Box<dyn DynFetcher<App>>`.
