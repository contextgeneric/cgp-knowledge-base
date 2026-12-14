# `UseDyn<Tag>`

`UseDyn<Tag>` is a zero-sized provider that implements a [`#[derive_dyn]`](../attributes/derive_dyn.md)
component by reading a value of the component's dyn-compatible trait from the context's field `Tag`
and calling that value's methods, so the context chooses the provider at runtime.

## Purpose

`UseDyn` moves the choice of a provider from the wiring to a field. Every other provider is chosen
in [`delegate_components!`](../macros/delegate_components.md) and fixed when the program compiles.
A context wired `NotifierComponent: UseDyn<Symbol!("notifier")>` instead calls whatever value its
`notifier` field holds: the value form of a provider, [`AsDyn<Provider>`](as_dyn.md), or a value of
the user's own type that implements the dyn-compatible trait. Assigning a new value to the field
changes the provider for later calls.

`UseDyn` reads the field through [`HasField`](../traits/has_field.md), as
[`UseField`](use_field.md) does, but the two answer different questions. `UseField<Tag>` implements
a getter by returning the field's value, and implements `Computer` and `AsyncComputer` by
forwarding to the value the field stores. `UseDyn<Tag>` implements any `#[derive_dyn]` component by
calling through the trait object in the field.

## Definition

`UseDyn` is defined in `cgp-component` and imported from `cgp::core::component`; it is not in the
prelude:

```rust
pub struct UseDyn<Tag>(pub PhantomData<Tag>);
```

`Tag` is the field's name, a [`Symbol!`](../macros/symbol.md) for a named field or an
[`Index`](../types/index.md) for a tuple field. The struct is held in `PhantomData` and never
constructed.

## Behavior

`UseDyn` has no impls of its own. A component opts in with `#[derive_dyn]`, which makes
[`#[cgp_component]`](../macros/cgp_component.md) generate an impl of its provider trait for
`UseDyn<__Tag__>`. For this component:

```rust
#[cgp_component(Greeter)]
#[derive_dyn]
pub trait CanGreet {
    fn greet(&self) -> String;
}
```

the generated impl is:

```rust
impl<__Context__, __Tag__, __Value__, __Dyn__> Greeter<__Context__> for UseDyn<__Tag__>
where
    __Context__: HasField<__Tag__, Value = __Value__>,
    __Value__: ::core::ops::Deref<Target = __Dyn__>,
    __Dyn__: ?Sized + DynGreeter<__Context__>,
{
    fn greet(__context__: &__Context__) -> String {
        <__Dyn__ as DynGreeter<__Context__>>::greet(
            ::core::ops::Deref::deref(
                HasField::get_field(__context__, ::core::marker::PhantomData::<__Tag__>),
            ),
            __context__,
        )
    }
}
```

Each call borrows the field, dereferences it to the dyn value, and calls the dyn-compatible trait's
method on that value with the context and the other arguments, through one indirect call. The field
may hold any pointer that dereferences to the dyn value, such as `Box`, `Arc`, `Rc`, or `&`, because
the bound goes through `Deref` rather than naming a pointer type. A `Box<dyn DynGreeter<App>>` does
not itself implement `DynGreeter<App>`, so a bound on the field's type alone would reject it.

The impl is paired with an `IsProviderFor` impl under the same bounds, so the
[check traits](../../concepts/check-traits.md) report a missing field, or a field whose type does
not dereference to the dyn value, by name. A component with a supertrait or an imported abstract
type adds its `where` predicates to both impls, as for every provider impl the component generates.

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
```

An `App` whose `greeter` holds `Arc::new(AsDyn::<GreetCasually>::new())` answers `app.greet()` with
`"Hi, Ada!"` for the name `Ada`. The check passes because `App` has a `greeter` field whose type
dereferences to a `DynGreeter<App>`; it does not check `GreetCasually`, which
[`#[derive_dyn]`](../attributes/derive_dyn.md#examples) shows how to check with `#[check_providers]`.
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

## Related constructs

These constructs are the ones `UseDyn` works with:

- [`#[derive_dyn]`](../attributes/derive_dyn.md): generates its impl for a component, with the
  dyn-compatible trait its field holds.
- [`AsDyn`](as_dyn.md): the value form of a provider, which the field holds to call that provider.
- [`HasField`](../traits/has_field.md) and [`#[derive(HasField)]`](../derives/derive_has_field.md):
  the field access it reads through.
- [`UseField`](use_field.md): the provider that returns a field's value, or treats it as another
  context.
- [`check_components!`](../macros/check_components.md): checks the field, and through
  `#[check_providers]` the providers the field may hold.

## Source

- The struct is defined in
  [crates/core/cgp-component/src/providers/use_dyn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-component/src/providers/use_dyn.rs).
- The `UseDyn` impl is built by `to_use_dyn_impl` in
  [crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dyn_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dyn_items.rs).
- For how it is generated and the index of tests, see the implementation document
  [implementation/asts/attributes/derive_dyn.md](../../implementation/asts/attributes/derive_dyn.md).
