# Dyn-incompatible generated trait

A `#[derive_dyn]` component with an `async fn` under CGP's `#[async_trait]` gets a trait for its
dyn values that is not dyn compatible, so a field that names its dyn type fails with `E0038`.

## What triggers it

[`#[derive_dyn]`](../../reference/attributes/derive_dyn.md) accepts an `async fn` as written, and
the trait it generates, `Dyn{Provider}<Context>`, has the same method. CGP's
[`#[async_trait]`](../../reference/macros/async_trait.md) leaves it an `async fn`, above
`#[cgp_component]` and below it. A trait with an `async fn` is not dyn compatible, so the generated
trait can never be used as a dyn type:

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

The `async-trait` crate below `#[cgp_component]` would box the method's future, and the macro cannot
tell that it is missing. The mistake therefore reaches the compiler as an
[acceptable failure](../../implementation/writing-guide.md#documenting-failure-modes).

## The raw diagnostic

This section describes what plain `cargo check` prints on stable `rustc`, the fallback when
`cargo-cgp` is not on hand. This is a **surfaced** class: an [`E0038`](../error_codes/e0038.md)
``the trait `DynFetcher` is not dyn compatible`` at each place the dyn type appears. The field's
type takes the error more than once, and one copy suggests writing `Self` for the dyn type, which
does not apply. A `#[derive(HasField)]` on the context repeats it with the caret on the derive.

## Where the root cause is

The root cause is **present in every copy**: a note says the trait is not dyn compatible because
the method `fetch` is `async`, with its caret on the method's name and a label on the component's
provider-trait name. The note's `help` suggests moving the method to another trait, and does not
say that the `async-trait` crate would box the future instead.

## How cargo-cgp presents it

`cargo-cgp` keeps `rustc`'s message and prints one `E0038` per place the dyn type appears, the
field's and the derive's, without the repeat at the field or its suggestion to write `Self`. It
adds no `[CGP-Exxx]` code. The fixture's header records the output as `acceptable`.

## Resolving it

Use the `async-trait` crate below `#[cgp_component]`, as `#[async_trait::async_trait]` or
`#[async_trait::async_trait(?Send)]`, which boxes each future, so the dyn-compatible trait compiles
and its providers keep the same attribute. Keep CGP's `#[async_trait]` for a component that no
context reaches through `UseDyn`, and drop `#[derive_dyn]` from it.

## Backing fixtures

- [`lowering/dyn-incompatible-trait/dyn_trait_of_cgp_async_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/dyn-incompatible-trait/dyn_trait_of_cgp_async_trait.rs):
  a field of `Box<dyn DynFetcher<App>>` on a context with `#[derive(HasField)]`; two `E0038`,
  without a `[CGP-Exxx]` code. Its `.rust.stderr` prints three on the nightly, as stable does.
- [`lowering/dyn-incompatible-trait/use_dyn_field_of_provider_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/dyn-incompatible-trait/use_dyn_field_of_provider_trait.rs):
  a `UseDyn` field of the provider trait, `Arc<dyn Greeter<App>>`; two `E0038`s, each suggesting a
  `&self` argument that does not compile, before rustc's headline for the `UseDyn` bound, whose help
  says that the field must hold `dyn DynGreeter<App>` (`local`).

## Related

- [`#[derive_dyn]`](../../reference/attributes/derive_dyn.md): the attribute, whose *Async methods*
  section says which async attribute a dyn value needs.
- [`#[async_trait]`](../../reference/macros/async_trait.md): CGP's attribute, which leaves an
  `async fn` as it is.
- [Ill-formed generated type](ill-formed-generated-type.md): the sibling class, where a generated
  bound names a type the compiler rejects.
- [`E0038`](../error_codes/e0038.md): the Rust error code this class is reported under.
