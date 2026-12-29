# `Producer`

`Producer` is the no-input member of the [handler family](../../concepts/handlers.md): a
synchronous, infallible component that produces an `Output` from the context and a phantom `Code`
tag alone.

## Purpose

`Producer` is for computations that take no input and yield a value, such as a default
configuration, a constant, or a value read entirely from the context. The rest of the family threads
an `Input` through every method; `Producer` is the case where that input is absent. It is the
simplest member: synchronous, infallible, and inputless.

A producer still feeds the rest of the family.
[Promotion](../providers/handler_combinators.md#promoting-a-provider-to-another-member) turns it
into any computer or handler by ignoring the input that member supplies, which is how a constant
or a context-derived value enters
[a pipeline](../providers/handler_combinators.md#the-members-that-a-pipeline-lacks).

## Definition

`Producer` is a `#[cgp_component]` whose consumer trait `CanProduce` has no `Input` parameter:

```rust
#[cgp_component(Producer)]
#[prefix(@cgp.extra.handler in DefaultNamespace)]
#[derive_delegate(UseDelegate<Code>)]
pub trait CanProduce<Code> {
    type Output;

    fn produce(&self, _code: PhantomData<Code>) -> Self::Output;
}
```

The parts are these:

- **`produce`** takes the context as `&self` and a `PhantomData<Code>` naming which value to
  produce, and returns the associated `Output`. The provider trait is `Producer<Context, Code>`,
  wired with `ProducerComponent`.
- **`#[derive_delegate(UseDelegate<Code>)]`** generates the `UseDelegate` impl for the
  [legacy table](../../guides/dispatching-per-type.md) that dispatches on `Code`. There is no
  `UseInputDelegate`, since there is no input.
- **`#[prefix(@cgp.extra.handler in DefaultNamespace)]`** registers the component under
  `@cgp.extra.handler`, like the rest of the family.

`Producer` does not import `HasErrorType`, because it cannot fail. `Producer`,
`ProducerComponent`, and the consumer trait `CanProduce` are imported from `cgp::extra::handler`.

## Implementations

A `Producer` provider implements the provider trait for a generic context and chooses its `Output`.
A constant producer has the minimal shape:

```rust
#[cgp_new_provider]
impl<Context, Code> Producer<Context, Code> for MagicNumber {
    type Output = u64;

    fn produce(_context: &Context, _code: PhantomData<Code>) -> u64 {
        42
    }
}
```

A context wires the input-taking members of such a provider through the bundle
[`PromoteProducer<P>`](../providers/handler_combinators.md#promotion-bundles), as
`TryComputerComponent: PromoteProducer<MagicNumber>`. The promoted member accepts an input of any
type, a borrow included, so the `…Ref` members work too.

A provider from [`#[cgp_producer]`](../macros/cgp_producer.md) is wired to its own bundle. A
context names it for any member directly, and each one returns the produced value whatever input
it is given:

```rust
#[cgp_producer]
fn default_port() -> u16 {
    8080
}

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
        [ComputerComponent, HandlerComponent]: DefaultPort,
    }
}
```

`App.compute(PhantomData::<()>, ())` returns `8080`, and `App.handle(PhantomData::<()>, ())`
resolves to `Ok(8080)`. The fallible members need the context's error type to form their `Result`.
They return `Ok` here, since the function returns no `Result`, and
[fail with the `Err`](../macros/cgp_producer.md#syntax) of one that does.

## Examples

A context wires a producer and calls it:

```rust
use core::marker::PhantomData;
use cgp::extra::handler::{Producer, ProducerComponent};
use cgp::prelude::*;
use cgp::extra::handler::CanProduce;

#[cgp_new_provider]
impl<Context, Code> Producer<Context, Code> for MagicNumber {
    type Output = u64;

    fn produce(_context: &Context, _code: PhantomData<Code>) -> u64 {
        42
    }
}

pub struct App;

delegate_components! {
    App {
        ProducerComponent: MagicNumber,
    }
}

check_components! {
    App {
        ProducerComponent: (),
    }
}

pub fn demo() {
    assert_eq!(App.produce(PhantomData::<()>), 42);
}
```

`App` delegates `ProducerComponent` to `MagicNumber`, so it implements
`CanProduce<(), Output = u64>` and `produce` returns `42`. The component is self-targeted: with no
input, the operation describes the context, and `Code` is a selector naming which value is wanted.
`#[cgp_producer]` writes this provider from `fn magic_number() -> u64 { 42 }`.
