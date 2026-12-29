# `CanUseComponent`

`CanUseComponent<Component, Params>` holds when a context is wired for a component, and the chosen
provider has everything that it needs. It is the bound that
[`check_components!`](../macros/check_components.md) asserts.

## Purpose

A wiring table accepts an entry without a look at the provider's dependencies. `CanUseComponent`
asks for both at one place, so a mistake is reported at the wiring and not at a distant call. It
names the component by its key, so one trait serves every component. Application code does not
name it. [Check traits](../../concepts/check-traits.md) explains why a method call can hide the
cause.

## Definition

The trait is empty, and has one impl:

```rust
pub trait CanUseComponent<Component, Params: ?Sized = ()> {}

impl<Context, Component, Params: ?Sized> CanUseComponent<Component, Params> for Context
where
    Context: DelegateComponent<Component>,
    Context::Delegate: IsProviderFor<Component, Context, Params>,
{
}
```

`Self` is the context, `Component` the key, and `Params` the component's other parameters, in the
form that [`IsProviderFor`](is_provider_for.md#definition) gives them. The trait is not in the
prelude, and comes from `cgp::core::component`.

## Behavior

The two bounds are the two ways in which wiring can fail, and an error says which one it was:

- **`Context: DelegateComponent<Component>`:** the context has no entry for the component. rustc
  says that ``the trait `DelegateComponent<GreeterComponent>` is not implemented for `App` ``. Add
  the entry.
- **`Context::Delegate: IsProviderFor<…>`:** the provider lacks something for this context. The
  error names the bound that fails, such as a missing field. Supply it.

**A context that implements the consumer trait itself fails the first bound,** since it has no
entry. Its trait works, so leave the component out of the check. An entry would give a second impl
of the trait, which conflicts with the first one (`E0119`). Rust checks the impl where it stands.

A check asks the entry's value, while a call asks the context, whose impl of `IsProviderFor`
passes the question on to the same value. So both have the same answer.

[`check_components!`](../macros/check_components.md#expansion) shows the code that asserts the
bound. [`delegate_and_check_components!`](../macros/delegate_and_check_components.md) asserts it
too, for each entry whose key is a component's name. A table that is an
[aggregate provider](../../concepts/aggregate-providers.md) is no context. A check on it passes
without meaning, or blames the table for what the contexts have to bring.

## Examples

The bound can be written by hand, here for a `Person` whose provider needs a field `name`:

```rust
use cgp::core::component::CanUseComponent;
use cgp::prelude::*;

#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) {
        println!("Hello, {name}!");
    }
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

delegate_components! {
    Person {
        GreeterComponent: GreetHello,
    }
}

fn assert_wiring()
where
    Person: CanUseComponent<GreeterComponent>,
{}
```

With the field called `first_name`, the first bound still holds. The second one fails, and the
error names the missing field.
