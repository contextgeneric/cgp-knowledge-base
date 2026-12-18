# `UseDispatch<Inner>`

`UseDispatch<Inner>` is a zero-sized provider that implements a
[`#[derive_dispatch]`](../attributes/derive_dispatch.md) component by matching the value each method
marks with `#[dispatch]` on its enum variant and calling `Inner` with the variant's payload, the
same context, and the method's other arguments.

## Purpose

`UseDispatch` lets a context wire an extensible enum once and have each variant reach the provider
of its payload. A context that encodes `Foo` with `EncodeFoo` and `Bar` with `EncodeBar` wires
`@EncoderComponent.FooBar: UseDispatch`, and a call with `FooBar::Bar(bar)` then returns what the
call with `bar` returns. When the component dispatches on its receiver, the enum is the context, and
`AreaCalculatorComponent: UseDispatch` on the enum makes it call each payload's own implementation.

The `Inner` parameter decides how each payload is served:

- **`UseDispatch`, with the default `Inner = UseContext`:** each payload goes back through the
  context's own wiring, so the context's entry for the payload's type decides. A payload that is
  itself an enum wired to `UseDispatch` dispatches again.
- **`UseDispatch<Provider>`:** one provider serves every variant, without an entry per payload, as
  `UseDispatch<EncodeDebug>` for a provider that formats any `Debug` value.

The name describes matching on the value's variant, not the per-type dispatch that `open` and
[namespaces](../../concepts/namespaces.md) perform on a type parameter; a context uses both
together, the second to reach the enum's `UseDispatch` entry and the first to reach each payload's.

## Definition

`UseDispatch` is defined in `cgp-component` and imported from `cgp::core::component`; it is not in
the prelude:

```rust
pub struct UseDispatch<Inner = UseContext>(pub PhantomData<Inner>);
```

The struct is held in `PhantomData` and never constructed. Its rustdoc states the law that every
generated impl meets: for all enums `E` with a variant `V(P)` and all `p: P`, a method called with
`E::V(p)` in the marked position returns what `Inner`'s method returns for `p`, with the same
context and other arguments.

## Behavior

`UseDispatch` has no impls of its own. A component opts in with `#[derive_dispatch]`, which makes
[`#[cgp_component]`](../macros/cgp_component.md) generate an impl of its provider trait for
`UseDispatch<__Inner__>`, beside a hidden walk trait per method that tries each variant of the
enum's [`HasFields`](../traits/has_fields.md) list in turn through
[`ExtractField`](../traits/extract_field.md). For a component that dispatches on `value: &T`, the
impl requires `T: HasFields + HasExtractorRef` and the walk over `T::Fields` for every extractor
lifetime, and its method calls the walk with `value.extractor_ref()`.
[`#[derive_dispatch]`'s Expansion](../attributes/derive_dispatch.md#expansion) gives the full
expansion, for each marked form and for receiver dispatch.

The impl is paired with an `IsProviderFor` impl under the same bounds, so the
[check traits](../../concepts/check-traits.md) report a variant whose payload lacks a provider, or
whose provider disagrees on an associated type, by the payload's name: an unsatisfied
`UseContext: Encoder<Partial, Bar>` for an unwired `Bar`, and a type mismatch resolving
`<UseContext as Summarizer<Mismatched, Bar>>::Summary == String` for a `Bar` provider whose
`Summary` differs from the other variants'.

A reader of `@EncoderComponent.FooBar: UseDispatch` reaches each variant's behavior in two steps:
from `UseDispatch`'s impl to the walk, then through `Inner`, by default `UseContext`, to the
context's entry for the payload. The walk is generated and hidden, so the payload's entry is the one
to read.

## Examples

[`#[derive_dispatch]`'s Examples](../attributes/derive_dispatch.md#examples) give a context that
dispatches an argument and an enum that dispatches its receiver. A named inner provider serves every
variant of an enum whose payloads differ in type:

```rust
delegate_components! {
    App {
        open WriterComponent;

        @WriterComponent.{Foo, Bar}: WriteDebug,
        @WriterComponent.FooBar: UseDispatch,
        @WriterComponent.Nested: UseDispatch<WriteDebug>,
    }
}
```

`FooBar`'s variants reach `WriteDebug` through their own entries, while `Nested`'s reach it
directly, without an entry for each payload type; `WriteDebug` needs only each payload's `Debug`.

## Related constructs

These constructs are the ones `UseDispatch` works with:

- [`#[derive_dispatch]`](../attributes/derive_dispatch.md): generates its impl for a component, with
  the `#[dispatch]` markers that choose the dispatched value.
- [`UseContext`](use_context.md): its default inner provider, which sends each payload back through
  the context's wiring.
- [`#[derive(CgpData)]`](../derives/derive_cgp_data.md): derives the variant list and the extractors
  it reads.
- [`UseDyn`](use_dyn.md): the other shared provider that a companion attribute implements, which
  calls a provider stored in a field.
- [Dispatch combinators](dispatch_combinators.md): `MatchWithValueHandlers` and the other matchers,
  which serve `Computer` and `AsyncComputer` through a list of handlers.
- [`check_components!`](../macros/check_components.md): checks the enum's entry, and through it
  each payload's provider.

## Source

- The struct is defined in
  [crates/core/cgp-component/src/providers/use_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-component/src/providers/use_dispatch.rs).
- The `UseDispatch` impl and the walks are built in
  [crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs).
- For how it is generated and the index of tests, see the implementation document
  [implementation/asts/attributes/derive_dispatch.md](../../implementation/asts/attributes/derive_dispatch.md).

## Public pages derived from this document

The public reference gives this provider the page
[`use_dispatch`](https://contextgeneric.dev/docs/reference/providers/use_dispatch), which its
rustdoc links. A change here is propagated to that page, per the [synchronization
rule](../../../AGENTS.md#the-synchronization-rule).
