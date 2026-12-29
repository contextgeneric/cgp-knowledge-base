# `UseDyn<Tag>`

`UseDyn<Tag>` is a provider that calls the provider stored in the context's field `Tag`. A context
wires a [`#[derive_dyn]`](../attributes/derive_dyn.md) component to it when the choice of the
provider is made at runtime.

## Purpose

`UseDyn` moves the choice of a provider from the wiring to a field. Every other provider is chosen
in [`delegate_components!`](../macros/delegate_components.md) and fixed when the program compiles. A
context wired `NotifierComponent: UseDyn<Symbol!("notifier")>` calls whatever value its `notifier`
field holds: the value form of a provider, [`AsDyn<Provider>`](as_dyn.md), or a value of the user's
own type that implements the dyn-compatible trait. A new value in the field changes the provider for
later calls.

`UseDyn` reads the field through [`HasField`](../traits/has_field.md), as [`UseField`](use_field.md)
does, but the two answer different questions. `UseField<Tag>` implements a getter by returning the
field's value, and implements `Computer` and `AsyncComputer` by forwarding to the value the field
stores. `UseDyn<Tag>` implements any `#[derive_dyn]` component by calling through the trait object
in the field.

## Definition

`UseDyn` is imported from `cgp::core::component`, since it is not in the prelude:

```rust
pub struct UseDyn<Tag>(pub PhantomData<Tag>);
```

`Tag` is the field's name, a [`Symbol!`](../macros/symbol.md) for a named field or an
[`Index`](../types/index.md) for a tuple field. The struct is a name in a table and never
constructed.

## Behavior

Each `#[derive_dyn]` component generates its own impl for `UseDyn`, which
[the expansion of the attribute](../attributes/derive_dyn.md#expansion) shows. A call borrows the
field, dereferences it to the dyn value, and calls that value's method with the context and the
other arguments, through one indirect call.

The field may hold any pointer to the dyn value, such as `Box`, `Arc`, `Rc`, or `&`, because the
impl asks for `Deref` and names no pointer type. A bound on the field's type alone would reject a
`Box<dyn DynGreeter<App>>`, which does not itself implement `DynGreeter<App>`.

[`check_components!`](../macros/check_components.md) on the entry reports a missing field, or one
whose type does not dereference to the dyn value. It does not check the providers that the field may
hold. [`#[check_providers]`](../attributes/derive_dyn.md#examples) names those.

## Examples

This context stores its greeter in a field and wires the component to it:

```rust
use std::sync::Arc;

use cgp::core::component::{AsDyn, UseDyn};
use cgp::prelude::*;

#[cgp_component(Greeter)]
#[derive_dyn]
pub trait CanGreet {
    fn greet(&self) -> String;
}

#[cgp_impl(new GreetCasually)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) -> String {
        format!("Hi, {name}!")
    }
}

#[derive(HasField)]
pub struct App {
    pub name: String,
    pub greeter: Arc<dyn DynGreeter<App>>,
}

delegate_components! {
    App {
        GreeterComponent: UseDyn<Symbol!("greeter")>,
    }
}

check_components! {
    App {
        GreeterComponent,
    }
}

let app = App {
    name: "Ada".to_owned(),
    greeter: Arc::new(AsDyn::<GreetCasually>::new()),
};
assert_eq!(app.greet(), "Hi, Ada!");
```

`App` is an **environmental context** and the component is **self-targeted**.

A component with a type parameter can store one value per type through `open`, each in its own
field:

```rust
delegate_components! {
    App {
        open PriceFormatterComponent;

        @PriceFormatterComponent.Usd: UseDyn<Symbol!("usd_formatter")>,
        @PriceFormatterComponent.Eur: UseDyn<Symbol!("eur_formatter")>,
    }
}
```
