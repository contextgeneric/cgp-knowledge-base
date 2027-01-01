# Handler combinators

The handler combinators are the provider structs of `cgp-handler` that build, sequence, and adapt
handlers: they compose providers end to end, run a list of providers in sequence, return the input
unchanged, and lift a provider written for one member of the handler family into another.

## Purpose

The [handler family](../../concepts/handlers.md) has nine components of one shape:
[`Computer`](../components/computer.md), [`TryComputer`](../components/try_computer.md),
`AsyncComputer`, and [`Handler`](../components/handler.md), each with a `…Ref` form over a
borrowed input, and [`Producer`](../components/producer.md), which has no input. An author writes
a provider for the one that fits, and the combinators do these jobs with it:

- **Composition:** `ComposeHandlers` and `PipeHandlers` give the output of one handler to the next
  as its input.
- **Identity:** `ReturnInput` returns its input.
- **Promotion:** `Promote`, `PromoteAsync`, `PromoteRef`, `TryPromote`, and the promotion bundles
  let a provider of one member serve another.

Every combinator is a type without a value, which holds its inner providers in `PhantomData`. So
the combinators nest freely.

## Composing handlers in sequence

`ComposeHandlers<ProviderA, ProviderB>` runs two handlers back to back, feeding the first one's
output to the second as its input:

```rust
pub struct ComposeHandlers<ProviderA, ProviderB>(pub PhantomData<(ProviderA, ProviderB)>);
```

For `Computer`, it requires `ProviderA: Computer<Context, Code, Input>` and
`ProviderB: Computer<Context, Code, ProviderA::Output>`, and its `Output` is `ProviderB::Output`:

```rust
#[cgp_provider]
impl<Context, Code, Input, ProviderA, ProviderB> Computer<Context, Code, Input>
    for ComposeHandlers<ProviderA, ProviderB>
where
    ProviderA: Computer<Context, Code, Input>,
    ProviderB: Computer<Context, Code, ProviderA::Output>,
{
    type Output = ProviderB::Output;

    fn compute(context: &Context, code: PhantomData<Code>, input: Input) -> Self::Output {
        let intermediary = ProviderA::compute(context, code, input);
        ProviderB::compute(context, code, intermediary)
    }
}
```

The same impl exists for `TryComputer`, `AsyncComputer`, and `Handler`, and
[for no other member](#the-members-that-a-pipeline-lacks). The fallible impls short-circuit on the
first error with `?` and require `Context: HasErrorType`, and the async impls `.await` each step.
Both providers always share one context and one `Code`; only the value between them changes type.

## Composing a list of handlers

`PipeHandlers<Providers>` extends `ComposeHandlers` to a [`Product!`](../macros/product.md) list of
providers:

```rust
pub struct PipeHandlers<Providers>(pub PhantomData<Providers>);
```

It has no handler impls of its own. Instead it delegates every component to the single provider its
list folds to:

```rust
delegate_components! {
    <Component, Provider, Providers: ComposeProviders<Provider = Provider>>
    PipeHandlers<Providers> {
        Component: Provider,
    }
}
```

The private trait `ComposeProviders` does the fold. A one-element list folds to its only provider,
and `Cons<A, Cons<B, Rest>>` folds to `ComposeHandlers<A, fold(Cons<B, Rest>)>`. An empty list has
no fold, so `PipeHandlers<Product![]>` provides nothing, and the error names only the unmet bound
on `ComposeProviders`. Write [`ReturnInput`](#returning-the-input-unchanged) for a pipeline without
a stage.

So `PipeHandlers<Product![A, B, C]>` is `ComposeHandlers<A, ComposeHandlers<B, C>>`: the input
passes through `A`, then `B`, then `C`. Because the delegation is generic over the component key,
the same pipeline serves whichever of `Computer`, `TryComputer`, `AsyncComputer`, or `Handler` the
wiring asks for, provided every stage supports that member. For the fallible two, it stops at the
first error. For the infallible two, a stage whose output is a `Result` hands the whole `Result` to
the next one. [`PipeMonadic`](monad_providers.md) is the pipeline in which each output decides
whether the next step runs.

### The members that a pipeline lacks

A pipeline of two or more stages is no `…Ref` provider and no `Producer`. A list of one stage is
that stage, so it serves whatever the stage does. For the others, change what stands around the
pipeline:

- **A borrowed input:** wire `ComputerRefComponent: PromoteRef<PipeHandlers<Product![A, B]>>`. The
  first stage then gets the borrow, so it needs an input of `&'a Input` for every lifetime.
- **A producer at the start:** `PipeHandlers<Product![Five, Double]>` is a `Computer` over any
  input, such as `()`, where `Five` comes from [`#[cgp_producer]`](../macros/cgp_producer.md). For
  a producer written by hand, write `Promote<Five>` as the first stage. In a later place, a
  producer drops the value so far.
- **Stages of another member:** promote each stage, as
  `PipeHandlers<Product![Promote<Double>, TryPromote<Check>]>` for `TryComputer`. When no stage
  can fail, one promotion around the whole does the same, as
  `Promote<PipeHandlers<Product![Double, Double]>>`.

## Returning the input unchanged

`ReturnInput` is the identity handler, a unit struct that ignores the context and `Code` and returns
its input:

```rust
pub struct ReturnInput;
```

It implements `Computer`, `TryComputer`, `AsyncComputer`, and `Handler` with `Output = Input`,
wrapping the input in `Ok` for the fallible members, which therefore require
`Context: HasErrorType`. Composing it before or after a handler leaves that handler unchanged, so
it serves as a placeholder stage or as the base case of a pipeline built step by step. With a type
alias such as `type Display<Convert> = PipeHandlers<Product![Parse, Convert, Show]>`, a context
that wires `Display<ReturnInput>` leaves a stage out of a pipeline that others share. It has no
`…Ref` form.

## Promoting a provider to another member

Each promotion combinator takes one inner `Provider` and implements some target traits in terms of
the provider's source trait. Each takes exactly one step:

| Combinator | Implements | From an inner provider that is | By |
| --- | --- | --- | --- |
| `Promote<P>` | `Computer` | `Producer` | ignoring the input |
| `Promote<P>` | `TryComputer` | `Computer` | wrapping the output in `Ok` |
| `Promote<P>` | `Handler` | `AsyncComputer` | wrapping the awaited output in `Ok` |
| `PromoteAsync<P>` | `AsyncComputer` | `Computer` | running it inside an `async` method |
| `PromoteAsync<P>` | `Handler` | `TryComputer` | running it inside an `async` method |
| `TryPromote<P>` | `TryComputer` | `Computer` with `Output = Result<T, Context::Error>` | passing the result through |
| `TryPromote<P>` | `Computer` | `TryComputer` | returning the result as a plain value |
| `TryPromote<P>` | `Handler` | `AsyncComputer` with `Output = Result<T, Context::Error>` | passing the result through |
| `TryPromote<P>` | `AsyncComputer` | `Handler` | returning the result as a plain value |
| `PromoteRef<P>` | each owned-input member | its `…Ref` companion | dereferencing the input |
| `PromoteRef<P>` | each `…Ref` member | its owned-input companion, for every `&'a Input` | passing the borrow as the input |

Every `TryPromote` impl, and every impl whose target or source is fallible, requires
`Context: HasErrorType`. No step takes a failure or an `await` away: `TryPromote` gives a fallible
provider as an infallible one only by making the `Result` its output. The next stage of a pipeline
can then handle the error, as in `PipeHandlers<Product![TryPromote<Parse>, ShowReading]>` for a
`Computer`. `PromoteAsync` awaits nothing, so a slow provider blocks its thread there.

`PromoteRef` covers `Computer`, `TryComputer`, `AsyncComputer`, and `Handler`, in both directions.
The owned-input direction requires `Input: Deref<Target = Target>` and calls the inner `…Ref`
provider on `input.deref()`, so a provider that borrows a `T` serves a slot that hands it a
`Box<T>` or another smart pointer, and one that borrows a `str` serves a slot for `String`. An array
has no `Deref`, so a provider that borrows a slice cannot serve a slot for an array. The
by-reference direction requires `P: for<'a> Computer<Context, Code, &'a Input>` (or the matching
trait) and passes the borrow through. A provider written for an owned `u64` does not meet that
bound, so it cannot answer `compute_ref` through `PromoteRef`. Neither can one [whose output borrows
from its input](../components/computer.md#known-limitations).

A lift that takes two steps chains the combinators. A plain `Computer` becomes a `Handler` as
`PromoteAsync<Promote<P>>`: `Promote` makes the `TryComputer`, and `PromoteAsync` makes the
`Handler` from it.

## Promotion bundles

A promotion bundle is a delegation table, defined with
[`delegate_components!`](../macros/delegate_components.md), that wires every other member of the
family to the steps that lead there from a given base. It lets an author implement one trait and
have the bundle answer the rest. A context names it where it needs another member, as
`HandlerComponent: PromoteComputer<Double>` for a `Computer` written by hand.
[`#[cgp_computer]`](../macros/cgp_computer.md) and [`#[cgp_producer]`](../macros/cgp_producer.md)
wire their generated providers into one. The bundles are in
[`promote_all.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/extra/cgp-handler/src/providers/promote_all.rs).

`PromoteComputer<Provider>` fills in the family from a `Computer` base:

```rust
delegate_components! {
    <Provider>
    new PromoteComputer<Provider> {
        ComputerRefComponent: PromoteRef<Provider>,
        TryComputerComponent: Promote<Provider>,
        TryComputerRefComponent: PromoteRef<Promote<Provider>>,
        AsyncComputerComponent: PromoteAsync<Provider>,
        AsyncComputerRefComponent: PromoteRef<PromoteAsync<Provider>>,
        HandlerComponent: PromoteAsync<Promote<Provider>>,
        HandlerRefComponent: PromoteRef<PromoteAsync<Promote<Provider>>>,
    }
}
```

Each entry names all of its steps, from the base on. So a bundle needs only the one member that
its base implements, whether a context wires `PromoteComputer<P>` or the provider wires itself to
`PromoteComputer<Self>`, as the macros do. It has no entry for that member, which the context
wires to `P` itself. If the base also has a `TryComputer` impl of its own, no entry uses it. To
derive a member from that impl, name the step, as `HandlerComponent: PromoteAsync<P>`. No bundle
starts from a `TryComputer`, whose one step to a `Handler` is the same `PromoteAsync<P>`.

The other bundles start from other bases:

- **`PromoteTryComputer<Provider>`** starts from a `Computer` whose `Output` is a `Result`, the base
  `#[cgp_computer]` generates for a function returning `Result`. The fallible members take their
  step through `TryPromote<Provider>`, so an `Err` is their failure. The infallible ones are those
  of `PromoteComputer<Provider>`, with the `Result` as their output.
- **`PromoteProducer<Provider>`** starts from a `Producer`. `Promote<Provider>`, which ignores the
  input, is its `Computer`, and the rest are those of `PromoteComputer<Promote<Provider>>`.
- **`PromoteTryProducer<Provider>`** starts from a `Producer` whose `Output` is a `Result`, the base
  `#[cgp_producer]` generates for a function returning `Result`. `Promote<Provider>` is its
  `Computer`, and the rest are those of `PromoteTryComputer<Promote<Provider>>`.
- **`PromoteAsyncComputer<Provider>`** starts from an `AsyncComputer`, and makes a `Handler` with
  `Promote<Provider>`.
- **`PromoteHandler<Provider>`** starts from an `AsyncComputer` whose `Output` is a `Result`, and
  makes a `Handler` with `TryPromote<Provider>`.

A bundle for an infallible base also accepts one whose output is a `Result`. The fallible members
then return `Ok(Err(..))` when the base fails, so choose the bundle by the output of the base.

The async bundles fill in only the async members, because the synchronous ones cannot be derived
from an async base.

A `…Ref` entry passes the borrow on as the input, so it needs a base that takes `&'a Input` at
every lifetime. A base over an owned `u64` answers no `…Ref` entry. The exceptions are the two
bundles over a producer, whose computer takes any input.

## Dispatching on the input type

The recommended way to choose a handler by its input type is the `open` statement with a two-segment
path key. The [`RedirectLookup`](redirect_lookup.md) impl behind `open` appends every type parameter
of the consumer trait to the lookup path, so a handler component's path is `Code` then `Input`, and
a per-entry generic first segment dispatches on the input alone:

```rust
delegate_components! {
    Interpreter {
        open ComputerComponent;

        @ComputerComponent.<Code> Code.MathExpr: DispatchEval,
        @ComputerComponent.<Code> Code.Plus<MathExpr>: EvalAdd,
        @ComputerComponent.<Code> Code.Literal<Value>: EvalLiteral,
    }
}
```

Replacing `<Code> Code` with a concrete code dispatches on both parameters, as in
`@ComputerComponent.Eval.Plus<MathExpr>: EvalAdd`. The same form works inside an aggregate provider,
which is how a reusable input dispatcher is packaged. The key forms, and the restriction that a key
cannot share a table with a longer key beneath it, are in the `open` section of
[`delegate_components!`](../macros/delegate_components.md).

### The legacy form

`UseInputDelegate<Components>` is the older, table-based dispatcher for the same job, still common
in existing code and in the [dispatch combinators](dispatch_combinators.md):

```rust
pub struct UseInputDelegate<Components>(pub PhantomData<Components>);
```

It is the `Input`-keyed sibling of [`UseDelegate`](use_delegate.md), which keys on `Code`. Every
handler component except `Producer` declares both
[`#[derive_delegate(UseDelegate<Code>)]`](../attributes/derive_delegate.md) and
`#[derive_delegate(UseInputDelegate<Input>)]`, and the second generates an impl that looks the
`Input` type up in `Components` and forwards to the delegate found there:

```rust
impl<Context, Code, Input, Components, Delegate> Computer<Context, Code, Input>
    for UseInputDelegate<Components>
where
    Components: DelegateComponent<Input, Delegate = Delegate>,
    Delegate: Computer<Context, Code, Input>,
{
    type Output = <Delegate as Computer<Context, Code, Input>>::Output;

    fn compute(context: &Context, code: PhantomData<Code>, input: Input) -> Self::Output {
        <Delegate as Computer<Context, Code, Input>>::compute(context, code, input)
    }
}
```

`Context` and `Code` pass through unchanged. The listing renames the generics for reading; the
generated impl uses `__Context__`, `__Components__`, and `__Delegate__`, and looks the table up by
`(Input)`, the bare type rather than a one-element tuple. A context wires it with a nested table:
the outer entry routes a handler component to `UseInputDelegate<SomeTable>`, and the inner table
maps each input type to its provider.

## Examples

This pipeline of computers reads a factor or an addend from context fields at each stage:

```rust
use cgp::core::field::traits::HasField;
use cgp::core::field::types::Field;
use cgp::extra::handler::{CanCompute, Computer, ComputerComponent, PipeHandlers};
use cgp::prelude::*;
use core::marker::PhantomData;

#[cgp_new_provider]
impl<Context, Tag, Field> Computer<Context, Tag, u64> for Multiply<Field>
where
    Context: HasField<Field, Value = u64>,
{
    type Output = u64;

    fn compute(context: &Context, _tag: PhantomData<Tag>, input: u64) -> u64 {
        input * context.get_field(PhantomData)
    }
}

#[cgp_new_provider]
impl<Context, Tag, Field> Computer<Context, Tag, u64> for Add<Field>
where
    Context: HasField<Field, Value = u64>,
{
    type Output = u64;

    fn compute(context: &Context, _tag: PhantomData<Tag>, input: u64) -> u64 {
        input + context.get_field(PhantomData)
    }
}

#[derive(HasField)]
pub struct MyContext {
    pub foo: u64,
    pub bar: u64,
    pub baz: u64,
}

delegate_components! {
    MyContext {
        ComputerComponent:
            PipeHandlers<Product![
                Multiply<Symbol!("foo")>,
                Add<Symbol!("bar")>,
                Multiply<Symbol!("baz")>,
            ]>,
    }
}
```

The pipeline is `ComposeHandlers<Multiply<…>, ComposeHandlers<Add<…>, Multiply<…>>>`. With
`foo = 2`, `bar = 3`, and `baz = 4`, `context.compute(PhantomData::<()>, 5)` returns
`((5 * 2) + 3) * 4`. To wire the same stages to `HandlerComponent`, lift each `Computer` stage with
`PromoteAsync<Promote<…>>`, as in `PromoteAsync<Promote<Add<Symbol!("bar")>>>`, and give the context
an error type.
