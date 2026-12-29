# `Handler`

`Handler` and `HandlerRef` are the most general members of the
[handler family](../../concepts/handlers.md): async, fallible components that turn an `Input` into
an `Output` under a phantom `Code` tag and return a `Result` in the context's abstract error type.

## Purpose

`Handler` is for computations that must both await and fail, such as a call to a remote service.
Every other member of the family drops one of these properties: without failure a `Handler` is an
[`AsyncComputer`](computer.md), without asynchrony it is a [`TryComputer`](try_computer.md), and
without both it is a [`Computer`](computer.md).

That generality makes `Handler` the bound for generic code that should accept any computation.
Every simpler provider can be
[promoted](../providers/handler_combinators.md#promoting-a-provider-to-another-member) to a
`Handler`, and no promotion goes back. So a provider author implements the weakest member that
fits, and the wiring lifts it to `Handler` where a handler is needed.

## Definition

`Handler` is a `#[cgp_component]` under [`#[async_trait]`](../macros/async_trait.md) that imports
the abstract error with [`#[use_type(HasErrorType.Error)]`](../attributes/use_type.md):

```rust
#[async_trait]
#[cgp_component(Handler)]
#[prefix(@cgp.extra.handler in DefaultNamespace)]
#[derive_delegate(UseDelegate<Code>)]
#[derive_delegate(UseInputDelegate<Input>)]
#[derive_dispatch]
#[use_type(HasErrorType.Error)]
pub trait CanHandle<Code, Input> {
    type Output;

    async fn handle(
        &self,
        _tag: PhantomData<Code>,
        #[dispatch] input: Input,
    ) -> Result<Self::Output, Error>;
}
```

The parts are these:

- **`handle`** is the async counterpart of `try_compute` and the fallible counterpart of
  `compute_async`. Its future is not boxed, and nothing promises that it is `Send`. The provider
  trait is `Handler<Context, Code, Input>`, wired with `HandlerComponent`.
- **`#[use_type(HasErrorType.Error)]`** adds [`HasErrorType`](has_error_type.md) as a supertrait
  and rewrites the bare `Error` to `<Self as HasErrorType>::Error`.
- **The `#[derive_delegate(...)]` and [`#[prefix(...)]`](../attributes/prefix.md) attributes** are
  the same as on every handler-family component:
  [legacy delegation tables](../../guides/dispatching-per-type.md) on `Code` and `Input`, and
  registration under `@cgp.extra.handler` in `DefaultNamespace`.
- **`#[derive_dispatch]` with `#[dispatch] input`** implements the provider trait for
  [`UseDispatch`](../providers/use_dispatch.md), as
  [Dispatching an enum input](#dispatching-an-enum-input) describes.

`HandlerRef`, with consumer trait `CanHandleRef`, is identical except that `handle_ref` takes
`#[dispatch] input: &Input`, whose type may be unsized, such as `str`.

The consumer traits `CanHandle` and `CanHandleRef`, the provider traits `Handler` and
`HandlerRef`, and the keys `HandlerComponent` and `HandlerRefComponent` are imported from
`cgp::extra::handler`.

## Implementations

A `Handler` provider implements the provider trait for a generic context with an error type. The
crate's `ReturnInput` shows the minimal shape, awaiting nothing and succeeding with its input:

```rust
#[cgp_provider]
impl<Context, Code, Input> Handler<Context, Code, Input> for ReturnInput
where
    Context: HasErrorType,
{
    type Output = Input;

    async fn handle(
        _context: &Context,
        _code: PhantomData<Code>,
        input: Input,
    ) -> Result<Self::Output, Context::Error> {
        Ok(input)
    }
}
```

Many contexts wire a `Handler` that was written as a simpler member. A provider from
[`#[cgp_computer]`](../macros/cgp_computer.md) or [`#[cgp_producer]`](../macros/cgp_producer.md)
stands in the table directly. One that was written by hand goes through a
[bundle](../providers/handler_combinators.md#promotion-bundles), as
`HandlerComponent: PromoteComputer<Double>` for a `Computer`, or through the
[steps](../providers/handler_combinators.md#promoting-a-provider-to-another-member) by name, as in
the example below.

## Dispatching an enum input

Every handler-family component with an input carries
[`#[derive_dispatch]`](../attributes/derive_dispatch.md) with `#[dispatch] input`: `CanCompute`,
`CanComputeRef`, `CanTryCompute`, `CanTryComputeRef`, `CanComputeAsync`, `CanComputeAsyncRef`,
`CanHandle`, and `CanHandleRef`. Each provider trait therefore has an impl for
[`UseDispatch`](../providers/use_dispatch.md). That impl matches an enum input on its variant, and
calls the provider wired for the payload with the same context and code. A context wires the enum
beside its payloads, per code and input, through `open`:

```rust
delegate_components! {
    App {
        open HandlerComponent;

        @HandlerComponent.Show.Foo: HandleFoo,
        @HandlerComponent.Show.Bar: HandleBar,
        @HandlerComponent.Show.FooBar: UseDispatch,
    }
}
```

`App.handle(PhantomData::<Show>, FooBar::Bar(bar))` then awaits what
`App.handle(PhantomData::<Show>, bar)` does, an error included. The `Code` parameter passes through
unchanged, and every variant's provider must give the same `Output`. `CanProduce` takes no input,
so it does not carry the attribute.

`UseDispatch` serves the fallible members as well as `Computer` and `AsyncComputer`, the only
members that the value matchers among the
[dispatch combinators](../providers/dispatch_combinators.md) implement. For a concrete context and
an owned or a borrowed input, the dispatched future of an async member is `Send` when each
variant's is, as [`#[derive_dispatch]`](../attributes/derive_dispatch.md#expansion) describes.

## Examples

A generic function bounded by `CanHandle` accepts any handler the context wires:

```rust
use core::marker::PhantomData;
use cgp::extra::handler::Handler;
use cgp::prelude::*;
use cgp::extra::handler::CanHandle;

async fn run_with<Context, Code>(
    context: &Context,
    input: String,
) -> Result<Context::Output, Context::Error>
where
    Context: CanHandle<Code, String>,
{
    context.handle(PhantomData::<Code>, input).await
}
```

`run_with` works for any context whose `HandlerComponent` answers the given `Code` with a `String`
input. The provider behind it may be a genuine `Handler` or a simpler one lifted by promotion.
Handlers also run in a row, through
[`PipeHandlers`](../providers/handler_combinators.md#composing-a-list-of-handlers) or as
[monadic handlers](../../concepts/monadic-handlers.md).

A context answers that bound with a synchronous computer lifted in two steps:

```rust
use core::marker::PhantomData;
use cgp::extra::handler::{Computer, ComputerComponent, HandlerComponent};
use cgp::prelude::*;
use cgp::core::error::ErrorTypeProviderComponent;
use cgp::extra::handler::{CanHandle, Promote, PromoteAsync};

#[cgp_new_provider]
impl<Context, Code> Computer<Context, Code, u64> for Double {
    type Output = u64;

    fn compute(_context: &Context, _code: PhantomData<Code>, input: u64) -> u64 {
        input * 2
    }
}

pub struct App;

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
        HandlerComponent: PromoteAsync<Promote<Double>>,
    }
}

check_components! {
    App {
        HandlerComponent: ((), u64),
    }
}
```

`App.handle(PhantomData::<()>, 21).await` returns `Ok(42)`.

A `HandlerRef` provider awaits and may fail over a borrowed input. This one raises a `String`
message into a context whose error type is `String`, so `RaiseFrom` raises it through the identity
`From` impl:

```rust
use core::marker::PhantomData;
use cgp::extra::handler::{CanHandleRef, HandlerRef, HandlerRefComponent};
use cgp::prelude::*;
use cgp::core::error::{ErrorRaiserComponent, ErrorTypeProviderComponent};
use cgp::extra::error::RaiseFrom;

#[cgp_impl(new NonEmptyLength)]
#[uses(CanRaiseError<String>)]
#[use_type(HasErrorType.Error)]
impl<Code> HandlerRef<Code, String> {
    type Output = usize;

    async fn handle_ref(
        &self,
        _code: PhantomData<Code>,
        input: &String,
    ) -> Result<Self::Output, Error> {
        if input.is_empty() {
            return Err(Self::raise_error("empty request".to_owned()));
        }

        Ok(input.len())
    }
}

pub struct App;

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
        ErrorRaiserComponent: RaiseFrom,
        HandlerRefComponent: NonEmptyLength,
    }
}
```

`App.handle_ref(PhantomData::<()>, &request).await` returns `Ok(request.len())` for a non-empty
request and `Err("empty request".to_owned())` for an empty one.

## Known limitations

- **A call by path is ambiguous where both traits are imported,** as `App::handle(…)` with
  `CanHandle` and `Handler`. [`Computer`](computer.md#known-limitations) has the reason and the
  ways around, and the limit on what a borrowed member can return.
