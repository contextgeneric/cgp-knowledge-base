# `#[use_provider]`

`#[use_provider]` writes the bound of a higher-order provider's inner provider for you, filling in
the context argument that a provider trait adds at its first position.

## Purpose

`#[use_provider]` keeps higher-order providers looking like ordinary providers. A higher-order
provider takes another provider as a generic parameter and delegates part of its work to it, such as
a `ScaledAreaCalculator` that multiplies whatever an `InnerCalculator` computes. Provider traits
move the original `Self` into a leading `Context` parameter, so the inner provider must be bound as
`InnerCalculator: AreaCalculator<Self>`, not `InnerCalculator: AreaCalculator`. That extra `<Self>`
surprises a reader, because the consumer trait it mirrors has no such parameter.

`#[use_provider]` lets the author leave it out. Writing
`#[use_provider(InnerCalculator: AreaCalculator)]` adds the `Self` argument and puts the completed
bound in the impl's `where` clause, so the source says `InnerCalculator: AreaCalculator` while the
generated code says `InnerCalculator: AreaCalculator<Self>`. This keeps the provider trait reading
like the consumer trait it came from, and it is the idiomatic way to declare a higher-order
provider's inner dependency.

The attribute supplies only the bound. The body still calls the inner provider as an associated
function, `InnerCalculator::area(self)`, passing the context explicitly, because the inner provider
is named directly rather than reached through the context's wiring. Calling `self.area()` instead
would dispatch to whatever provider the context itself wires for `AreaCalculator`, which is usually
not what a higher-order provider means.

## Syntax

`#[use_provider]` is an attribute on a [`#[cgp_impl]`](../macros/cgp_impl.md) or
[`#[cgp_fn]`](../macros/cgp_fn.md) definition. It takes a comma-separated list of providers. Each
one is a provider type, a colon, and its bounds joined by `+`:

```rust
#[use_provider(InnerCalculator: AreaCalculator)]
```

`InnerCalculator` is the provider type, usually a generic parameter of the impl, and
`AreaCalculator` is the provider trait whose context argument the macro fills in. The trait may
carry further generic arguments, which keep their order after the inserted `Self`. A lifetime
argument, as in `#[use_provider(Inner: Namer<'a>)]` on a component with a lifetime, stays ahead of
it.

A comma starts the next provider, and `+` adds a bound to the present one, as in
`#[use_provider(Inner: TraitA + TraitB)]`. List all inner providers in one attribute, as for
[`#[uses]`](uses.md) and [`#[use_type]`](use_type.md):

```rust
#[use_provider(A: AreaCalculator, P: PerimeterCalculator)]
```

Stacked attributes give the same bounds. A provider without a bound fails with ``expected `:` ``,
and so does a trait after a comma that should be a `+`.

Each bound is written as in a `where` clause, without the context. It may bind an associated type,
as `Count: Computer<Code, Input, Output = u32>`, take any lifetime, as `Pick: for<'a> Picker<'a>`,
or be a lifetime, as `Inner: Greeter + 'static`. The macro adds the context to every trait in the
list, so a bound on an ordinary trait, such as `Inner: Clone`, goes into the `where` clause
instead.

On any other host, such as [`#[cgp_component]`](../macros/cgp_component.md), the attribute is not
collected and reaches the compiler as an unknown attribute.

## Syntax Grammar

The attribute argument is a comma-separated list of providers, each with the bounds it must satisfy:

```ebnf
UseProviderArgs -> UseProviderArg ( `,` UseProviderArg )* `,`?

UseProviderArg  -> ProviderType `:` ( ProviderBound ( `+` ProviderBound )* `+`? )?

ProviderType    -> Type
ProviderBound   -> TypeParamBound
```

`ProviderType` is the type the inner provider occupies. `ProviderBound` is Rust's own
[bound](https://doc.rust-lang.org/reference/trait-bounds.html), whose trait leaves out the leading
context argument that the attribute inserts. Parenthesized arguments, as in `Fn(A) -> B`, are
rejected, since they have no place for the context. An empty list of bounds parses, and requires
nothing.

## Expansion

`#[use_provider]` changes nothing in the body; it completes the bound and adds it to the `where`
clause. Take this higher-order provider, where `ScaledAreaCalculator` scales the area an inner
calculator produces:

```rust
#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new ScaledAreaCalculator<InnerCalculator>)]
#[use_provider(InnerCalculator: AreaCalculator)]
impl<InnerCalculator> AreaCalculator {
    fn area(&self, #[implicit] scale_factor: f64) -> f64 {
        InnerCalculator::area(self) * scale_factor * scale_factor
    }
}
```

The attribute takes `InnerCalculator: AreaCalculator`, inserts `Self` as the trait's first argument,
and adds the result to the impl's `where` clause. After this step the impl is the same as writing
the `<Self>` by hand:

```rust
#[cgp_impl(new ScaledAreaCalculator<InnerCalculator>)]
impl<InnerCalculator> AreaCalculator
where
    InnerCalculator: AreaCalculator<Self>,
{
    fn area(&self, #[implicit] scale_factor: f64) -> f64 {
        InnerCalculator::area(self) * scale_factor * scale_factor
    }
}
```

The provider rewrite of [`#[cgp_impl]`](../macros/cgp_impl.md) then turns `Self` into the context,
and the bound reaches the provider's `IsProviderFor` impl as well. Because that bound names the
component's own provider trait, [`#[cgp_provider]`](../macros/cgp_provider.md) also adds the
matching `InnerCalculator: IsProviderFor<…>` bound, which is how a dependency missing inside the
inner provider surfaces through the wrapper.

A bound may name a type that [`#[use_type]`](use_type.md) imports, as
`#[use_provider(Inner: Encoder<Message>)]`. The generated bound names the type through its trait, as
`Inner: Encoder<Self, <Self as HasMessageType>::Message>`.

`#[cgp_fn]` works the same way. Here a function binds a provider and calls it:

```rust
#[cgp_fn]
#[use_provider(RectangleAreaCalculator: AreaCalculator)]
fn rectangle_area(&self) -> f64 {
    RectangleAreaCalculator::area(self)
}
```

This expands to the blanket impl with the completed bound, where the macro supplied the `<Self>`:

```rust
trait RectangleArea {
    fn rectangle_area(&self) -> f64;
}

impl<__Context__> RectangleArea for __Context__
where
    RectangleAreaCalculator: AreaCalculator<Self>,
{
    fn rectangle_area(&self) -> f64 {
        RectangleAreaCalculator::area(self)
    }
}
```

In both hosts the body is untouched, so it calls the inner provider as an associated function and
passes `self` as the context.

## Examples

A complete higher-order provider starts from the base component and a concrete provider:

```rust
use cgp::prelude::*;

#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new RectangleAreaCalculator)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}
```

`ScaledAreaCalculator` then wraps any inner calculator and scales its result, declaring the inner
dependency with `#[use_provider]`:

```rust
#[cgp_impl(new ScaledAreaCalculator<InnerCalculator>)]
#[use_provider(InnerCalculator: AreaCalculator)]
impl<InnerCalculator> AreaCalculator {
    fn area(&self, #[implicit] scale_factor: f64) -> f64 {
        let base_area = InnerCalculator::area(self);
        base_area * scale_factor * scale_factor
    }
}
```

A context can now wire `AreaCalculatorComponent` to `ScaledAreaCalculator<RectangleAreaCalculator>`,
which computes the rectangle's area through `RectangleAreaCalculator` and scales it. The author
never wrote `InnerCalculator: AreaCalculator<Self>`. The
[area calculation](../../../examples/area-calculation.md) example develops this provider in full.

## Related constructs

These constructs are the ones `#[use_provider]` works with:

- [`#[cgp_impl]`](../macros/cgp_impl.md) and [`#[cgp_fn]`](../macros/cgp_fn.md): the two hosts, with
  [`#[cgp_module]`](../macros/cgp_module.md) at the module level, where a module type in the bound
  stays as written.
- [`#[uses]`](uses.md): the counterpart for a bound on the context itself rather than on a separate
  provider.
- [Higher-order providers](../../concepts/higher-order-providers.md): the pattern this attribute
  serves.
- [`#[cgp_provider]`](../macros/cgp_provider.md): adds the `IsProviderFor` counterpart of an
  inner-provider bound.
- [`check_components!`](../macros/check_components.md): whose `#[check_providers(...)]` form checks
  each layer of a higher-order provider separately.

## Source

- Parsing: `UseProviderAttribute` in
  [crates/macros/cgp-macro-core/src/types/attributes/use_provider/attribute.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/use_provider/attribute.rs);
  its `to_type_param_bounds` inserts the context type as each trait's first argument, and
  `to_provider_bounds` builds the `where` predicate.
- Bound insertion: `to_predicates` in `attributes.rs`, which builds one predicate per provider, and
  `add_late_predicates` of `#[use_type]`, which appends them.
- Collection and application: collected for `#[cgp_impl]` in
  `types/attributes/cgp_impl_attributes.rs` and for `#[cgp_fn]` in `types/attributes/function.rs`,
  and applied in `types/cgp_impl/item.rs` and `types/blanket_trait/builder.rs`.
- Implementation document (the internal AST type, the bound completion, and the index of tests and
  snapshots):
  [implementation/asts/attributes/use_provider.md](../../implementation/asts/attributes/use_provider.md).
