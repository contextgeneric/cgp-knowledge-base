# Monad providers

`PipeMonadic` chains a list of handlers and decides after each step whether the next one runs. A
marker, `AndThenMonadic`, `OrElseMonadic`, or `IdentMonadic`, says which half of a step's output
goes on, and the steps `AndThen` and `OrElse` do the branching. The traits behind the markers let a
program define a monad of its own.

## Purpose

These providers implement [monadic handler composition](../../concepts/monadic-handlers.md) for the
[`Computer`](../components/computer.md) family. A pipeline is a provider like any other, so a
context wires it under a handler component.

`PipeHandlers` already stops at the first error for `TryComputer` and `Handler`, so a pipeline that
only has to do that needs no monad. [Choosing a pipeline](#choosing-a-pipeline) has the provider for
each case.

None of the names is in the prelude. They are imported from these modules:

- **`cgp::extra::monad::providers`:** `PipeMonadic`.
- **`cgp::extra::monad::monadic::{ident, and_then, or_else}`:** the markers and the steps.
- **`cgp::extra::monad::traits`:** `MonadicBind`, `MonadLayer`, and `MonadicTrans`, for
  [a monad of your own](#writing-a-monad).

## Monad markers

A marker decides which half of a step's output goes on to the next step:

| Marker | Goes on with | Stops at |
| --- | --- | --- |
| `IdentMonadic` | the whole output | nothing |
| `AndThenMonadic` | the value of an `Ok` | the first `Err` |
| `OrElseMonadic` | the error of an `Err` | the first `Ok` |

Each `Result` marker is named after the `Result` combinator that its pipeline matches.
`PipeMonadic<AndThenMonadic, Product![A, B, C]>` computes `a.and_then(b).and_then(c)`, and
`OrElseMonadic` a chain of `or_else` calls. Every step, the last one included, therefore returns a
`Result`. Under `AndThenMonadic` all steps have one error type, and under `OrElseMonadic` one
success type. No step converts either, as a `?` would. `PipeMonadic<IdentMonadic, …>` is the same as
[`PipeHandlers`](handler_combinators.md).

### Stacked markers

`AndThenMonadicTrans<M>` and `OrElseMonadicTrans<M>` branch on a `Result` inside another one. The
base `M` handles the outer `Result`, and the named layer the value that `M` goes on with. A stack
therefore goes on from one place of the nested type:

| Marker | Output of a step | Goes on with |
| --- | --- | --- |
| `AndThenMonadicTrans<AndThenMonadic>` | `Result<Result<T, E1>, E2>` | `T` of an `Ok(Ok(_))` |
| `OrElseMonadicTrans<AndThenMonadic>` | `Result<Result<T, E1>, E2>` | `E1` of an `Ok(Err(_))` |
| `AndThenMonadicTrans<OrElseMonadic>` | `Result<T1, Result<T2, E>>` | `T2` of an `Err(Ok(_))` |
| `OrElseMonadicTrans<OrElseMonadic>` | `Result<T1, Result<T2, E>>` | `E` of an `Err(Err(_))` |

Every other value stops the pipeline. Swapping the two names of a stack does not reverse the layers.
It asks for another output type. Stacks nest further, as
`AndThenMonadicTrans<AndThenMonadicTrans<AndThenMonadic>>`.

## The pipeline provider

`PipeMonadic<M, Providers>` composes the [`Product!`](../macros/product.md) list `Providers` under
the marker `M`. It serves `Computer`, `AsyncComputer`, `TryComputer`, and `Handler`, and neither the
`…Ref` members nor `Producer`. A list of one provider behaves as that provider, and an empty list
provides nothing.

### Choosing a pipeline

The same marker means another pipeline for the fallible members, because they already have a
`Result` outside, which holds the context's error. `L` stands for the list of steps:

| Goal | `Computer`, `AsyncComputer` | `TryComputer`, `Handler` |
| --- | --- | --- |
| stop at the first error | `PipeMonadic<AndThenMonadic, L>` | `PipeHandlers<L>` |
| go on after an error, until a step succeeds | `PipeMonadic<OrElseMonadic, L>` | [the `Computer` pipeline, promoted](#a-fallback-on-the-contexts-error) |
| branch on a `Result` inside the success | `PipeMonadic<AndThenMonadicTrans<AndThenMonadic>, L>`, or with `OrElseMonadicTrans` | `PipeMonadic<AndThenMonadic, L>`, or with `OrElseMonadic` |

For `TryComputer` and `Handler`, these rules follow:

- **The context's error always stops the pipeline.** The marker speaks of the value inside the
  success alone. `PipeMonadic` applies it to that value by stacking it over `AndThenMonadic`.
- **`IdentMonadic` is the marker for a plain value.** A pipeline of several steps that return
  `Result<T, Error>` works under `AndThenMonadic` for `ComputerComponent`, and fails with `E0277`
  for `HandlerComponent`. The error names `ComposeHandlers<TryPromote<…>, …>`, and `cargo cgp check`
  a step:
  ``[CGP-E127] `AndThen<AndThenMonadic, …>` implements `AsyncComputer` only with `Input = Result<_, _>`, not `Input = u8` ``.
- **One pipeline can answer its members differently.** With steps that return
  `Result<Result<T, E>, E>`, `PipeMonadic<OrElseMonadic, L>` goes on after an outer `Err` in
  `compute`, and stops at it in `try_compute`.

### How the list is composed

For `Computer` and `AsyncComputer`, the list `[A, B, C]` becomes
`ComposeHandlers<A, Bind<ComposeHandlers<B, Bind<C>>>>`. `Bind<P>` is the step that the marker makes
of a continuation `P`, such as `AndThen<IdentMonadic, P>`. The fallible members wrap each provider
in [`TryPromote`](handler_combinators.md), which turns its failure into a `Result` output. They
compose the list under the stacked marker, and wrap the whole in `TryPromote` again. These types
appear in the compiler's errors on a pipeline.

## Bind providers

`AndThen<M, Cont>` and `OrElse<M, Cont>` are the steps that `PipeMonadic` composes, and each can
stand in a `PipeHandlers` list by itself. Both implement `Computer` and `AsyncComputer` for an input
that is a `Result`:

- **`AndThen<M, Cont>`** runs `Cont` on the value of an `Ok`, and returns an `Err` without running
  it.
- **`OrElse<M, Cont>`** runs `Cont` on the error of an `Err`, and returns an `Ok` without running
  it. The error of `Cont` can have a different type from that of the input.

`M` is the layer around the step's own `Result`, and `IdentMonadic` when there is none. It says how
the half that stops becomes a whole output of `Cont`.

## Examples

`Increment` is a computer from a function that returns a `Result`:

```rust
use cgp::extra::handler::PipeHandlers;
use cgp::extra::monad::monadic::and_then::{AndThen, AndThenMonadic};
use cgp::extra::monad::monadic::ident::IdentMonadic;
use cgp::extra::monad::providers::PipeMonadic;
use cgp::prelude::*;

#[cgp_computer]
pub fn increment(value: u8) -> Result<u8, &'static str> {
    value.checked_add(1).ok_or("overflow")
}
```

An environmental context wires the pipeline that stops at the first error under `ComputerComponent`
through `AndThenMonadic`, and under `HandlerComponent` through `PipeHandlers`:

```rust
use cgp::core::error::error_type_provider;
use cgp::extra::handler::{ComputerComponent, HandlerComponent};

pub struct App;

delegate_components! {
    App {
        type error_type_provider::Error = &'static str;

        ComputerComponent: PipeMonadic<AndThenMonadic, Product![Increment, Increment, Increment]>,
        HandlerComponent: PipeHandlers<Product![Increment, Increment, Increment]>,
    }
}
```

`App.compute(PhantomData::<()>, 253)` returns `Err("overflow")`, after the values 254 and 255.
`App.handle(PhantomData::<()>, 253).await` fails with the same error, as the context's own.

The step can also be written by hand.
`PipeHandlers<Product![Increment, AndThen<IdentMonadic, Increment>]>` is what `PipeMonadic` makes of
a list of two, and gives `Ok(3)` for `1`.

### A fallback on the context's error

To go on after an error of the context, compose the steps as computers and promote the result.
`Fallback` takes the error of `Primary`:

```rust
use cgp::extra::handler::{PromoteAsync, TryComputerComponent, TryPromote};
use cgp::extra::monad::monadic::or_else::OrElseMonadic;

#[cgp_computer]
fn primary(value: u8) -> Result<u8, &'static str> {
    if value < 10 { Ok(value) } else { Err("too large") }
}

#[cgp_computer]
fn fallback(error: &'static str) -> Result<u8, &'static str> {
    if error == "too large" { Ok(0) } else { Err(error) }
}

type WithFallback = PipeMonadic<OrElseMonadic, Product![Primary, Fallback]>;

pub struct Service;

delegate_components! {
    Service {
        type error_type_provider::Error = &'static str;

        TryComputerComponent: TryPromote<WithFallback>,
        HandlerComponent: PromoteAsync<TryPromote<WithFallback>>,
    }
}
```

`Service.try_compute(PhantomData::<()>, 20)` returns `Ok(0)`. `PipeMonadic<OrElseMonadic, …>` wired
directly does not serve `Service`, since it looks for a `Result` inside the success.

## Writing a monad

A monad is a marker with an impl of `MonadicBind`, whose `Bound` is a step of its own. This one goes
on with the value of a `Some`, and stops at `None`:

```rust
use cgp::extra::handler::{Computer, ComputerComponent};
use cgp::extra::monad::providers::PipeMonadic;
use cgp::extra::monad::traits::MonadicBind;
use cgp::prelude::*;

pub struct OptionMonadic;

pub struct OnSome<Cont>(pub PhantomData<Cont>);

impl<Cont> MonadicBind<Cont> for OptionMonadic {
    type Bound = OnSome<Cont>;
}

#[cgp_provider]
impl<Context, Code, T, U, Cont> Computer<Context, Code, Option<T>> for OnSome<Cont>
where
    Cont: Computer<Context, Code, T, Output = Option<U>>,
{
    type Output = Option<U>;

    fn compute(context: &Context, code: PhantomData<Code>, input: Option<T>) -> Option<U> {
        Cont::compute(context, code, input?)
    }
}

#[cgp_computer]
fn half(value: u8) -> Option<u8> {
    (value % 2 == 0).then_some(value / 2)
}

fn quarter(value: u8) -> Option<u8> {
    PipeMonadic::<OptionMonadic, Product![Half, Half]>::compute(&(), PhantomData::<()>, value)
}
```

`quarter(12)` returns `Some(3)`, and `quarter(6)` returns `None`. This is all that a pipeline for
`Computer` needs. Each further use asks for one more part:

| Use | What it needs |
| --- | --- |
| `AsyncComputer` | an `AsyncComputer` impl of the step |
| a `Result` marker inside this one, as `AndThenMonadicTrans<OptionMonadic>` | `MonadLayer` for the marker |
| `TryComputer` and `Handler`, or this marker inside another | `MonadicTrans`, and a step that takes the layer around it; for `Handler`, also its `AsyncComputer` impl |
| both of the last two, as `AndThenMonadicTrans<OptionMonadic>` for `TryComputer` | also `MonadLayer` for the stacked form, as `OrElseMonadicTrans` has it |

### The layer over an output

`MonadLayer<Output>` says which value of an output goes on, and how one gets back to an output:

```rust
impl<T> MonadLayer<Option<T>> for OptionMonadic {
    type Value = T;

    fn lift(value: T) -> Option<T> {
        Some(value)
    }
}
```

With it, `AndThenMonadicTrans<OptionMonadic>` composes handlers that return `Option<Result<T, E>>`.
The inner `AndThen` asks the option how its `Err` becomes a whole output, `Some(Err(e))`.

### Stacking over another monad

A marker that stands inside another one names its stacked form through `MonadicTrans`. The step then
has to make the outer output when it stops, so it takes the outer layer `M` as a parameter, as
`AndThen` and `OrElse` do. This step replaces the one above, and serves a single layer as
`OnSome<IdentMonadic, Cont>`:

```rust
pub struct OptionMonadic;

pub struct OptionMonadicTrans<M>(pub PhantomData<M>);

pub struct OnSome<M, Cont>(pub PhantomData<(M, Cont)>);

impl<Cont> MonadicBind<Cont> for OptionMonadic {
    type Bound = OnSome<IdentMonadic, Cont>;
}

impl<M> MonadicTrans<M> for OptionMonadic {
    type Stacked = OptionMonadicTrans<M>;
}

impl<M, Cont> MonadicBind<Cont> for OptionMonadicTrans<M>
where
    M: MonadicBind<OnSome<M, Cont>>,
{
    type Bound = M::Bound;
}

#[cgp_provider]
impl<Context, Code, T, U, M, Cont> Computer<Context, Code, Option<T>> for OnSome<M, Cont>
where
    Cont: Computer<Context, Code, T>,
    M: MonadLayer<Cont::Output, Value = Option<U>>,
{
    type Output = Cont::Output;

    fn compute(context: &Context, code: PhantomData<Code>, input: Option<T>) -> Cont::Output {
        match input {
            Some(value) => Cont::compute(context, code, value),
            None => M::lift(None),
        }
    }
}
```

`PipeMonadic<OptionMonadic, …>` now serves `TryComputer` for steps that return
`Result<Option<T>, Error>`. It stops at the context's error and at an `Ok(None)`.
