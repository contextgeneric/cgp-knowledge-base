# Dispatching

Dispatching on an enum sends the value to the handler of its current variant. Each variant's
payload has an implementation of its own, and a context chooses it, in place of a `match` that
holds the code of every variant.

This page is about dispatching on the *value* of an enum. Choosing a provider per *type* through
wiring, with the `open` statement of
[`delegate_components!`](../reference/macros/delegate_components.md#dispatching-per-type-with-open)
or the legacy [`UseDelegate`](../reference/providers/use_delegate.md) tables, is a different
mechanism, covered by the [dispatching per type](../guides/dispatching-per-type.md) guide. The two
often meet: a context wires an enum type to `UseDispatch` or to one of the matchers below through
`open`. The opposite direction, a record that is built from the results of several functions, is the
subject of [application builders](application-builders.md).

## Choosing how to dispatch

Start with [`UseDispatch`](../reference/providers/use_dispatch.md) for an enum that a context wires.
The matchers of the [dispatch combinators](../reference/providers/dispatch_combinators.md) serve the
cases that it leaves out. Choose by what the handlers need:

| Case | Use |
| --- | --- |
| One function handles one enum | A `match`, which checks for a missing variant as well |
| A context wires the enum for a component with [`#[derive_dispatch]`](../reference/attributes/derive_dispatch.md), as every handler component with an input is | `UseDispatch`, which also serves the fallible and async components, and takes arguments beside the enum in a component of your own |
| Each payload implements a plain trait, without a component | [`#[cgp_auto_dispatch]`](../reference/macros/cgp_auto_dispatch.md) |
| The input of a handler is a pair of the enum and further arguments, as `(Shape, f64)` | `MatchFirstWithValueHandlers`, with its borrowed forms |
| The input of `CanCompute` itself is a borrow, as `&Shape` or `&mut Shape` | `CanComputeRef` with `UseDispatch` for a shared borrow, and otherwise `MatchWithValueHandlersRef` or `MatchWithValueHandlersMut` |
| A provider needs the variant's name, such as to tell variants without fields apart | `MatchWithFieldHandlers` |
| Two variants with the same payload type need different handlers | `MatchWithHandlers` with a list, since `UseDispatch` chooses by the payload's type |
| One handler takes a group of variants as a smaller enum | `DowncastAndHandle` in the list of `MatchWithHandlers` |

The [extensible shapes](../../examples/extensible-shapes.md) and the [expression
interpreter](../../examples/expression-interpreter.md) dispatch an enum.

Two limits come from the type of the enum:

- **An enum that borrows,** as `Event<'a>`. A component that takes a reference, such as
  `CanComputeRef`, dispatches it only when what it borrows is `'static`, through `UseDispatch` and
  the matchers alike. `MatchWithValueHandlersRef` under `CanCompute`, whose input is the reference,
  takes any lifetime.
- **An enum that contains itself,** as `Group(Vec<Shape>)` in `Shape`. A provider of the payload
  that is generic over the context requires the enum's provider, which requires it in turn, and the
  compiler reports an overflow. [Write that provider for the concrete
  context](../reference/attributes/derive_dispatch.md#known-limitations).

## Purpose

A `match` has the code of every variant in one place. Another enum with some of the same payloads
repeats their arms, and an application that wants other code for one variant needs another
function. With a provider for each payload, two enums share the providers of the payloads that they
have in common, and each context names its own provider for a payload. A provider can also read
what it needs from the context, where each caller of a function would have to pass it.

Two choices meet when a context wires an enum. The compiler chooses a provider by the type of a
payload. The variant is known only at runtime, so `UseDispatch` tests the value, takes the payload
out, and calls the context again with it. The provider of that call is already chosen.

## Matching a variant to a handler

A matcher tries each variant in turn and stops at the one that is present. It converts the input
into its *extractor*, the partial enum from [`HasExtractor`](../reference/traits/extract_field.md)
in which every variant is still possible, and runs a list of per-variant handlers over it. Each
handler tries one variant. If the value is that variant, the handler runs the variant's own handler
on the payload and reports success. Otherwise it reports failure and hands back a *remainder*: the
extractor with that variant ruled out in its type. The next handler receives the remainder, so each
miss narrows the variants still in play.

The narrowing makes the match provably exhaustive without a wildcard arm. After the last handler,
every variant has been ruled out, so the remainder is an uninhabited type, and the matcher
discharges it with `finalize_extract`, which is sound because no such value can exist. Adding a
variant without adding its handler leaves the final remainder inhabited, so the code fails to
compile until the variant is handled: the guarantee of a concrete `match`, recovered for a generic
one. `UseDispatch` and `#[cgp_auto_dispatch]` walk the variants through the same extractors, and
give the same guarantee.

The loop is a monadic pipeline. Each handler returns `Result<Output, Remainder>`, `Ok` for a match
and `Err` for a miss, and the matcher runs the list under the `or_else` monad, which continues on
`Err` and stops at the first `Ok`. The list is built from small adapters: one that tries a single
variant and forwards its payload, and one that strips the variant name so the payload's own computer
sees the bare value. A convenience matcher builds this list from the enum's variants, so wiring an
enum to a matcher needs only the matcher's name.

## How the pieces fit together

A matcher rests on three layers:

1. **The extensible-data derives** give [an enum](extensible-variants.md) the extractor traits, and
   expose its variant list through [`has_fields`](../reference/traits/has_fields.md).
2. **The [`extract_field`](../reference/traits/extract_field.md) family** turns the list into
   extraction of one variant at a time, with a remainder.
3. **The [handler components](handlers.md)** provide the uniform `(context, Code, Input) -> Output`
   interface of every handler. A matcher is a handler provider itself: a
   [`PipeMonadic`](../reference/providers/monad_providers.md) pipeline under the `or_else` monad. The
   matchers and their adapters implement `Computer` and `AsyncComputer`.

To turn a Rust trait with one impl per type into a variant-dispatching impl over an enum,
[`#[cgp_auto_dispatch]`](../reference/macros/cgp_auto_dispatch.md) implements the trait for every
extensible enum, walking the variant list with the extractor traits and calling each payload's own
impl, so none of these providers has to be named and the trait needs no component.

A component can match on a variant through its own provider trait instead.
[`#[derive_dispatch]`](../reference/attributes/derive_dispatch.md) on a `#[cgp_component]` trait,
with `#[dispatch]` on one argument or the receiver of each method, generates an impl for
[`UseDispatch`](../reference/providers/use_dispatch.md) that walks the enum's variant list with the
extractor traits, without a matcher or a monad. A context wires the enum as
`@EncoderComponent.FooBar: UseDispatch` beside its payloads, and an enum that is itself the context
wires `AreaCalculatorComponent: UseDispatch`. The handler components carry the attribute, so
`UseDispatch` also serves `TryComputer` and `Handler`, which the matchers do not implement. The
walk's errors name the payload whose provider is missing. `#[cgp_auto_dispatch]` generates its
dispatch through the same walk, with the payload's own impl in the provider's place.
