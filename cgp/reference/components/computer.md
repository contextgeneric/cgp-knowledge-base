# `Computer`

`Computer` and its siblings are the infallible members of the
[handler family](../../concepts/handlers.md): components that turn an `Input` into an `Output` under
a phantom `Code` tag, in synchronous and async forms, taking the input by value or by reference.

## Purpose

The computer components are for computations that always succeed. One that can fail is a
[`TryComputer`](try_computer.md) or a [`Handler`](handler.md), and one without an input a
[`Producer`](producer.md). Adding two numbers, formatting a value, or projecting a field never
fails, so returning a `Result` and requiring the context's error type would be noise. A `Computer`
provider names an `Output` type and produces it from the context, a `Code` tag, and an `Input`,
with no failure path.

It is the member a provider author reaches for first, because
[promotion](../providers/handler_combinators.md#promoting-a-provider-to-another-member) makes the
fallible and async members from it, and no promotion takes a failure or an `await` away.

The four computer components differ along two axes:

| | owned `Input` | borrowed `&Input` |
| --- | --- | --- |
| **synchronous** | `Computer` (`CanCompute`) | `ComputerRef` (`CanComputeRef`) |
| **async** | `AsyncComputer` (`CanComputeAsync`) | `AsyncComputerRef` (`CanComputeAsyncRef`) |

The async members suit a computation that must await, such as reading a socket, and still cannot
fail. The by-reference members suit a computation that only reads its input.

## Definition

Each computer component is a `#[cgp_component]`. The synchronous, owned-input one is:

```rust
#[cgp_component(Computer)]
#[prefix(@cgp.extra.handler in DefaultNamespace)]
#[derive_delegate(UseDelegate<Code>)]
#[derive_delegate(UseInputDelegate<Input>)]
#[derive_dispatch]
pub trait CanCompute<Code, Input> {
    type Output;

    fn compute(&self, _code: PhantomData<Code>, #[dispatch] input: Input) -> Self::Output;
}
```

The parts are these:

- **`compute`** takes the context as `&self`, a `PhantomData<Code>` naming which computation is
  wanted, and the `Input` by value, and returns the associated `Output`. The provider trait
  `Computer<Context, Code, Input>` has the same method with the context as an explicit first
  argument, and `ComputerComponent` is its key.
- **The two `#[derive_delegate(...)]` attributes** generate the `UseDelegate` and
  `UseInputDelegate` impls for the legacy delegation tables that dispatch on `Code` and on `Input`.
  See [dispatching per type](../../guides/dispatching-per-type.md).
- **`#[prefix(@cgp.extra.handler in DefaultNamespace)]`** registers the component in
  `DefaultNamespace` under `@cgp.extra.handler`, as every handler-family component is.
- **`#[derive_dispatch]` with `#[dispatch] input`** implements the provider trait for
  [`UseDispatch`](../providers/use_dispatch.md), so a context dispatches an enum input to the
  provider of each variant's payload, as [`Handler`](handler.md#dispatching-an-enum-input)
  describes for the whole family.

`CanComputeRef` is identical except that `compute_ref` takes `#[dispatch] input: &Input`, and that
its parameter is `Input: ?Sized`. So `str` and a slice can be the input of a borrowed member.

The async members declare an `async` method under [`#[async_trait]`](../macros/async_trait.md). Its
future is not boxed, and nothing promises that it is `Send`:

```rust
#[async_trait]
#[cgp_component(AsyncComputer)]
#[prefix(@cgp.extra.handler in DefaultNamespace)]
#[derive_delegate(UseDelegate<Code>)]
#[derive_delegate(UseInputDelegate<Input>)]
#[derive_dispatch]
pub trait CanComputeAsync<Code, Input> {
    type Output;

    async fn compute_async(
        &self,
        _code: PhantomData<Code>,
        #[dispatch] input: Input,
    ) -> Self::Output;
}
```

`CanComputeAsyncRef` is its by-reference counterpart, with `compute_async_ref` taking
`#[dispatch] input: &Input` over the same `Input: ?Sized`. None of the four imports `HasErrorType`,
because none can fail.

Every name of the four components is imported from `cgp::extra::handler`, because the prelude
exports none of the handler family: the consumer traits `CanCompute`, `CanComputeRef`,
`CanComputeAsync`, and `CanComputeAsyncRef`, the provider traits `Computer`, `ComputerRef`,
`AsyncComputer`, and `AsyncComputerRef`, their four keys, and the
[handler combinators](../providers/handler_combinators.md). A provider written with `#[cgp_impl]`
or `#[cgp_provider]` on `Computer` also needs `ComputerComponent` in scope, because the macro
names the key as `{Trait}Component`, unless its header names the trait by path:
`impl<Code> cgp::extra::handler::Computer<Code, u64>` derives
`cgp::extra::handler::ComputerComponent`.

The `#[prefix]` registration decides how a context that joins `DefaultNamespace` wires these
components. It binds a provider at the prefixed path, as
`@cgp.extra.handler.ComputerComponent: Double`, and a bare `ComputerComponent: Double` entry in the
same table conflicts with the
namespace's own entry for that key (`E0119`). A context that does not join the namespace wires the
bare key as usual.

## Implementations

A computer provider is an ordinary provider: a zero-sized struct implementing the provider trait
for a generic context, with `Output` chosen per `Code` and `Input`. These sources supply one
without writing the impl:

- **[`#[cgp_computer]`](../macros/cgp_computer.md)** turns a plain function into a provider that
  also answers the other members.
- **The [handler combinators](../providers/handler_combinators.md)** build a computer from other
  handlers: `PipeHandlers` runs them in a row, `ReturnInput` returns its input, and the promotion
  providers let a provider of one member serve another.
- **[`UseField<Tag>`](../providers/use_field.md)** hands the computation to the value in the
  context's field `Tag`, whose type has to implement `CanCompute` itself. It serves `Computer` and
  `AsyncComputer`.

A `Computer` written by hand serves another member of the family through a
[bundle](../providers/handler_combinators.md#promotion-bundles), as
`HandlerComponent: PromoteComputer<Double>`. The borrowed members have a condition of their own:
the computer has to take `&'a Input` for every lifetime `'a`. One over an owned `u64` answers
`compute`, `try_compute`, and `compute_async`, but not `compute_ref`, and the check reports
``required for `Double` to implement `for<'a> Computer<App, (), &'a u64>` ``.

## Examples

This provider doubles a `u64`, and a context calls it through `CanCompute` and, by promotion,
through `CanTryCompute`:

```rust
use core::marker::PhantomData;
use cgp::extra::handler::{CanCompute, CanTryCompute, PromoteComputer};
use cgp::extra::handler::{Computer, ComputerComponent, TryComputer, TryComputerComponent};
use cgp::prelude::*;
use cgp::core::error::error_type_provider;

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
        type error_type_provider::Error = String;

        ComputerComponent: Double,
        TryComputerComponent: PromoteComputer<Double>,
    }
}

check_components! {
    App {
        [ComputerComponent, TryComputerComponent]: ((), u64),
    }
}

pub fn demo() {
    assert_eq!(App.compute(PhantomData::<()>, 21), 42);
    assert_eq!(App.try_compute(PhantomData::<()>, 21), Ok(42));
}
```

`Double` implements `Computer` for any context and any `Code`, with `u64` as both input and output.
`App` wires `ComputerComponent` to it, so `compute` returns `42`, and wires `TryComputerComponent`
through the `PromoteComputer` bundle, so `try_compute` returns `Ok(42)`. The fallible member needs
the context's error type, which `App` sets to `String`. In practice
[`#[cgp_computer]`](../macros/cgp_computer.md) writes such a provider from
`fn double(input: u64) -> u64` and wires every promotion itself.

A `ComputerRef` provider reads a borrowed input, and `PromoteRef` lets it answer an owned input that
dereferences to it:

```rust
use core::marker::PhantomData;
use cgp::extra::handler::{ComputerComponent, ComputerRefComponent};
use cgp::prelude::*;
use cgp::extra::handler::{CanCompute, CanComputeRef, ComputerRef, PromoteRef};

#[cgp_new_provider]
impl<Context, Code> ComputerRef<Context, Code, str> for TextLength {
    type Output = usize;

    fn compute_ref(_context: &Context, _code: PhantomData<Code>, input: &str) -> usize {
        input.len()
    }
}

pub struct App;

delegate_components! {
    App {
        ComputerRefComponent: TextLength,
        ComputerComponent: PromoteRef<TextLength>,
    }
}

check_components! {
    App {
        ComputerRefComponent: ((), str),
        ComputerComponent: ((), String),
    }
}
```

`App.compute_ref(PhantomData::<()>, "abc")` reads the text without taking it, and
`App.compute(PhantomData::<()>, "abc".to_owned())` hands over a `String` that `PromoteRef`
dereferences for `TextLength`.

A call without a code passes `PhantomData::<()>`, or the constant `NoCode` from
`cgp::extra::handler`, which has this value.

An async provider declares `async fn` in its impl. Wiring `AsyncComputerComponent` to
`PromoteAsync<Double>` instead answers the same call from the synchronous `Double`:

```rust
use core::marker::PhantomData;
use cgp::extra::handler::{
    AsyncComputerRef, AsyncComputerRefComponent, CanComputeAsync, CanComputeAsyncRef,
};
use cgp::extra::handler::{AsyncComputer, AsyncComputerComponent};
use cgp::prelude::*;

#[cgp_new_provider]
impl<Context, Code> AsyncComputer<Context, Code, u64> for DoubleAsync {
    type Output = u64;

    async fn compute_async(_context: &Context, _code: PhantomData<Code>, input: u64) -> u64 {
        input * 2
    }
}

#[cgp_new_provider]
impl<Context, Code> AsyncComputerRef<Context, Code, str> for CountWords {
    type Output = usize;

    async fn compute_async_ref(
        _context: &Context,
        _code: PhantomData<Code>,
        input: &str,
    ) -> usize {
        input.split_whitespace().count()
    }
}

pub struct App;

delegate_components! {
    App {
        AsyncComputerComponent: DoubleAsync,
        AsyncComputerRefComponent: CountWords,
    }
}

pub async fn run(app: &App, text: &str) -> (u64, usize) {
    (
        app.compute_async(PhantomData::<()>, 21).await,
        app.compute_async_ref(PhantomData::<()>, text).await,
    )
}
```

The futures need an executor to run, which CGP leaves to the application.

## Known issues

- **`UseField` serves two of the nine members.** Severity: low. Confidence: confirmed. An entry
  such as `TryComputerComponent: UseField<Symbol!("inner")>` fails with an `E0277`, and so does
  one for `ProducerComponent` or a `…Ref` member. A context that holds another context in a field
  therefore forwards some members and not others. Until the impls exist, write the forwarding
  provider by hand. For a fallible member, a fix has to ask that both contexts have the same error
  type.

## Known limitations

- **A borrowed member cannot return a borrow of its input.** The associated type `Output` stands
  on the trait, and only the method names the lifetime of the borrow. So one `Output` has to serve
  every lifetime, for a provider written by hand and for a promoted one. Use the owned member over
  a reference, as `Computer<Context, Code, &'a String>` with `Output = &'a str`. A redesign would
  give `Output` a lifetime parameter, in four traits and in every provider of them.
- **A call by path is ambiguous where both traits are imported.** A context that wires
  `ComputerComponent` implements `Computer` as well as `CanCompute`, so
  `App::compute(&App, PhantomData::<()>, 21)` fails with
  [`E0034`](../macros/cgp_component.md#calls-by-path) in a module that imports both. The same holds
  for every member of the family. A call on a provider fails too, as `Double::compute(…)`, when the
  provider would also serve itself as the context. A provider that reads a field, for example, does
  not serve itself, so the call compiles. Write `App.compute(…)` or
  `<App as CanCompute<(), u64>>::compute(…)`, or import only one of the traits. Another name for
  each provider's method would avoid it.
