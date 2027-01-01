# Handlers

The handler family is a group of CGP components that share one shape, turning an `Input` into an
`Output` under a phantom `Code` tag, and vary along three axes: synchronous or async, infallible or
fallible, and owned or borrowed input.

## The idea

A handler is a provider that maps `(context, Code, Input)` to an `Output`. The consumer method
takes a `PhantomData<Code>` to say which computation is wanted and the `Input` to compute over,
and returns an associated `Output` type. The `Code` tag carries no data. It exists so one context
can host many handlers, one per tag, and so wiring can dispatch on it. A computation that needs no
tag takes the code `()`, whose value is `PhantomData::<()>`, or `NoCode` for short.

`Output` is an associated type chosen by the provider, not a parameter the caller fixes, so the
provider decides what it returns for a given `Code` and `Input`, and downstream code reads that
choice back. The fallible and async members refine this signature, wrapping `Output` in a `Result`
or returning it from a future, without changing the correspondence.

The family exists because real computations differ along independent dimensions. Adding two
numbers needs nothing from the context; reading a file may fail and needs the context's error
type; talking to the network must be async. Instead of forcing every computation into the most
general signature, CGP gives each combination its own component.
[Promotion](#promoting-providers-between-members) then lets a provider of a simple member serve
the others, so an author writes the weakest member that fits.

## The three axes of variation

A component's name encodes its position on each axis:

| | infallible | fallible (`Result<Output, Error>`) |
| --- | --- | --- |
| **synchronous** | [`Computer`](../reference/components/computer.md) | [`TryComputer`](../reference/components/try_computer.md) |
| **async** | `AsyncComputer` (in [`Computer`](../reference/components/computer.md)) | [`Handler`](../reference/components/handler.md) |

- **Synchronous or async.** An async member's method is declared `async` and returns a future.
  `AsyncComputer` carries the `Async` prefix; `Handler` is async by definition and needs none.
- **Infallible or fallible.** A fallible member returns `Result<Output, Error>` in the context's
  abstract error type, and so has [`HasErrorType`](../reference/components/has_error_type.md) as a
  supertrait. `TryComputer` marks the fallible synchronous corner with its `Try` prefix.
- **Owned or borrowed input.** Each of the four has a `…Ref` sibling, `ComputerRef`,
  `AsyncComputerRef`, `TryComputerRef`, and `HandlerRef`, whose method takes `&Input` instead of
  `Input`.

A fifth component, [`Producer`](../reference/components/producer.md), stands apart: it takes no
input at all and produces a value from the context and a `Code` tag alone.

## Wiring like any component

Each handler component is an ordinary `#[cgp_component]`. A context calls a consumer trait, such as
`CanCompute`, `CanTryCompute`, `CanHandle`, or `CanProduce`, and a provider implements the matching
provider trait, such as `Computer`, `TryComputer`, `Handler`, or `Producer`. The context picks the
provider in its [`delegate_components!`](../reference/macros/delegate_components.md) table under the
component key, such as `ComputerComponent`. All these traits and keys are imported from
`cgp::extra::handler`; the prelude exports only the macros that define handlers, such as
`#[cgp_computer]` and `#[cgp_producer]`.

Because `Code` and `Input` are type parameters, a context can dispatch a handler on either or both.
The recommended form is the `open` statement, whose redirect appends both parameters to the lookup
path:

- `@ComputerComponent.Eval: EvalProvider` routes one `Code` whatever the input.
- `@ComputerComponent.<Code> Code.Plus<MathExpr>: EvalAdd` routes one input type whatever the code.
- A key with two concrete segments routes one pair.

The components also keep the legacy dispatchers: each input-taking component declares
`#[derive_delegate(UseDelegate<Code>)]` and `#[derive_delegate(UseInputDelegate<Input>)]`, and
`Producer`, which has no input, declares the first alone. So wiring through an inner
[`UseDelegate`](../reference/providers/use_delegate.md) or `UseInputDelegate` table still works. The
[dispatching-per-type](../guides/dispatching-per-type.md) guide converts one form to the other.

Per-type dispatch picks a provider for an input type. An input that is an enum can also be matched
on its variant, since every input-taking component carries
[`#[derive_dispatch]`](../reference/attributes/derive_dispatch.md) with `#[dispatch] input`.
`@HandlerComponent.Show.FooBar: UseDispatch`, with the provider
[`UseDispatch`](../reference/providers/use_dispatch.md), then sends each variant's payload to the
provider wired for its type under the same code, as the
[`Handler`](../reference/components/handler.md#dispatching-an-enum-input) reference describes.

## Promoting providers between members

**A provider of one member can serve the members that ask for more.** Promotion follows from what
the members mean:

- An infallible computation is a fallible one that always returns `Ok`.
- A synchronous computation is an async one whose future is ready at once.
- A producer is a computer that ignores its input.
- A computation over a borrow serves an owned input that dereferences to it, as one over `str`
  serves a `String`.

The step from an owned to a borrowed member has a condition. The provider gets the borrow as its
input, so it has to accept `&'a Input` for every lifetime `'a`. Promotion also never takes a
failure or an `await` away.

[Handler combinators](../reference/providers/handler_combinators.md#promoting-a-provider-to-another-member)
has a provider for each step, and the bundles that serve all members at once.
[`#[cgp_computer]`](../reference/macros/cgp_computer.md) and
[`#[cgp_producer]`](../reference/macros/cgp_producer.md) write a provider from a plain function
and wire it to its bundle, so a context can name that provider for each member that it answers.

## Pipelines

Handlers of one member can run in a row, each on the output of the one before, with
[`PipeHandlers`](../reference/providers/handler_combinators.md#composing-a-list-of-handlers). For
the fallible members, the pipeline stops at the first error. In
[monadic handlers](monadic-handlers.md), each output decides whether the next step runs.

A step sees the context, the code, and the output of the step before it. It does not see an earlier
output. A value that a later step needs has to stay in the output or belong to the context. For an
operation that is not a step of a pipeline, a component of its own gives the call a name and a
signature.
