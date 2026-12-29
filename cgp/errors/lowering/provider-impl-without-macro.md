# Provider impl without the macro

A provider trait is implemented for a provider struct by a plain `impl`, without `#[cgp_provider]`
or `#[cgp_impl]`. The compiler rejects the impl with an `E0277` on `IsProviderFor`.

## What triggers it

A provider trait has [`IsProviderFor`](../../reference/traits/is_provider_for.md) as a supertrait,
so its impl needs one of `IsProviderFor` beside it.
[`#[cgp_provider]`](../../reference/macros/cgp_provider.md) and
[`#[cgp_impl]`](../../reference/macros/cgp_impl.md) write both. A plain impl lacks the second:

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self) -> String;
}

pub struct GreetHello;

impl<Context> Greeter<Context> for GreetHello { // no `#[cgp_provider]`
    fn greet(_context: &Context) -> String {
        "hello".to_owned()
    }
}
```

## The raw diagnostic

The cause is **the headline**,
`` the trait bound `GreetHello: IsProviderFor<GreeterComponent, Context>` is not satisfied ``,
with the caret on the struct in the impl's header. It does not say that a macro writes the missing
impl. The `help:` lists types that implement `IsProviderFor`, which have nothing to do with the
mistake.

A check of a context that wires the provider adds a second `E0277`, and a call an `E0599`.

## How cargo-cgp presents it

`cargo-cgp` names the macro, and leaves the list out:

```text
error[E0277]: [CGP-E039] the impl of `Greeter` for `GreetHello` is written without `#[cgp_provider]`
  = help: add `#[cgp_provider]` to the impl of `Greeter`, or write the provider with `#[cgp_impl]`
```

- **A check that fails for this reason alone** is dropped. One that would fail with the macro too
  stays with its own cause, as a missing field, or other parameters than the impl's.
- **A call** keeps rustc's `E0599`, which goes with the fix
  ([`provider_impl_without_macro_called`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/provider-impl-without-macro/provider_impl_without_macro_called.rs)).
- **An impl that a `macro_rules!` macro writes,** or one for a tuple, a primitive, or an alias,
  gets a `[CGP-E002]` that the provider trait "is not implemented", over rustc's list. The cause
  is the same ([a known
  fault](../../../cargo-cgp/issues/usability.md#component-halves-and-provider-impls)).

## Resolving it

Add `#[cgp_provider]` to the impl. Or write the provider with `#[cgp_impl(new GreetHello)]`, the
usual form, which declares the struct and keeps `self` for the context.

A header that names the wrong trait is a [wrong component half](wrong-component-half.md).
