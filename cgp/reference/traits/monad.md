# Monad traits

The monad traits `MonadicBind`, `MonadLayer`, and `MonadicTrans` define what a monad is for
[monadic handler composition](../../concepts/monadic-handlers.md): the step that runs a
continuation, the value of an output that goes on, and how two monads stack.

## Purpose

A monad in CGP is a zero-sized marker type, such as `AndThenMonadic`, and these traits give the
marker its meaning. They are plain traits and not CGP components, so they are not wired. The
[`PipeMonadic`](../providers/monad_providers.md) provider and the steps `AndThen` and `OrElse` take
them as bounds while they build a pipeline at compile time.

Each trait answers one question about a monad, and a monad implements the ones that its use needs:

| Trait | Question | Needed for |
| --- | --- | --- |
| `MonadicBind` | which step runs a continuation? | every pipeline |
| `MonadLayer` | which value of an output goes on, and how does one get back to an output? | a step of another monad inside this one |
| `MonadicTrans` | which monad stands for this one stacked over another? | `TryComputer` and `Handler`, and stacks |

They are imported from `cgp::extra::monad::traits`.

## Definition

`MonadicBind` turns a continuation into the step that runs it:

```rust
pub trait MonadicBind<Provider> {
    type Bound;
}
```

`Provider` is the continuation, the handler for the case that goes on, and `Bound` is the step. For
`AndThenMonadic` it is `AndThen<IdentMonadic, Provider>`, for `OrElseMonadic`
`OrElse<IdentMonadic, Provider>`, and for `IdentMonadic` the continuation itself.

`MonadLayer` describes one layer over an output:

```rust
pub trait MonadLayer<Output> {
    type Value;

    fn lift(value: Self::Value) -> Output;
}
```

`Value` is what goes on to the next step: `T` of a `Result<T, E>` under `AndThenMonadic`, `E` under
`OrElseMonadic`, and the whole output under `IdentMonadic`. `lift` makes an output from such a
value.

A step uses the layer *around* it, and matches its own input itself. `AndThen<M, Cont>` over a
`Result<T1, E>` has the bound `M: MonadLayer<Cont::Output, Value = Result<T2, E>>`, where `M` is
`IdentMonadic` for a single layer. For `Ok(value)` it returns what `Cont` gives, and for `Err(err)`
it returns `M::lift(Err(err))`. So both cases have the output of the continuation.

`MonadicTrans` stacks a monad over another:

```rust
pub trait MonadicTrans<M> {
    type Stacked;
}
```

`Self` is the inner layer, and `M` handles the outer structure of each output.
`OrElseMonadic: MonadicTrans<AndThenMonadic>` gives `OrElseMonadicTrans<AndThenMonadic>`, in which
`and_then` handles the outer `Result` and `or_else` the `Result` inside it. The stacked forms
implement the three traits by handing their part to `M`, so monads stack to any depth.

## Writing a monad

A monad needs `MonadicBind` and a step of its own. This one goes on with the value of a `Some`, and
stops at `None`:

```rust
use cgp::extra::handler::{Computer, ComputerComponent};
use cgp::extra::monad::providers::PipeMonadic;
use cgp::extra::monad::traits::{MonadLayer, MonadicBind};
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

impl<T> MonadLayer<Option<T>> for OptionMonadic {
    type Value = T;

    fn lift(value: T) -> Option<T> {
        Some(value)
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

`quarter(12)` returns `Some(3)`, and `quarter(6)` returns `None`. The pipeline needs no
`MonadLayer`. With that impl, `AndThenMonadicTrans<OptionMonadic>` composes handlers that return
`Option<Result<T, E>>`. The step above serves `Computer` alone: implement `AsyncComputer` for an
async pipeline too, and `MonadicTrans` for the fallible members, where `PipeMonadic` stacks the
monad over `AndThenMonadic`.

## Related constructs

These traits are consumed by the monad providers in [monad
providers](../providers/monad_providers.md): `PipeMonadic` uses `MonadicTrans` and `MonadicBind` to
fold a handler list into a single pipeline provider, while `OrElse` and `AndThen` use `MonadLayer`
in their `Computer` and `AsyncComputer` implementations to make the output of a step that stops.
The high-level picture of how the pieces fit, why a pipeline short-circuits and how the monads
compose, is in [monadic handlers](../../concepts/monadic-handlers.md). The pipelines built from
these traits implement the [`Computer`](../components/computer.md) family, so they slot into the
same wiring as the [handler combinators](../providers/handler_combinators.md) `ComposeHandlers` and
`PipeHandlers`, which compose handlers without the short-circuiting branch.

## Source

- The traits are defined in
  [crates/extra/cgp-monad/src/traits/](https://github.com/contextgeneric/cgp/tree/main/crates/extra/cgp-monad/src/traits/):
  `monadic_trans.rs`, `bind.rs`, and `layer.rs`.
- Their implementations for each monad marker are in
  [crates/extra/cgp-monad/src/monadic/](https://github.com/contextgeneric/cgp/tree/main/crates/extra/cgp-monad/src/monadic/)
  (`ident.rs`, `and_then.rs`, `or_else.rs`).

## Public pages derived from this document

The public reference is organized one page per named construct, so this document feeds **3 pages**
rather than one:
[`monadic_bind`](https://contextgeneric.dev/docs/reference/traits/monad/monadic_bind),
[`monad_layer`](https://contextgeneric.dev/docs/reference/traits/monad/monad_layer),
[`monadic_trans`](https://contextgeneric.dev/docs/reference/traits/monad/monadic_trans). A change
here is propagated to each of them, per the
[synchronization rule](../../../AGENTS.md#the-synchronization-rule); the mapping and the granularity
rule behind it are recorded in [website/pages/reference.md](../../../website/pages/reference.md).
