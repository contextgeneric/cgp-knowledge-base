# `#[use_provider]`

`#[use_provider(Inner: AreaCalculator)]` states what a provider or function needs of an inner
provider, without the context argument that a provider trait takes.

## Purpose

A [higher-order provider](../../concepts/higher-order-providers.md) takes another provider as a
parameter, and calls it for a part of its work. The bound on that parameter has the context as an
argument, `Inner: AreaCalculator<Self>`, which the consumer trait does not have and which readers
stumble over. `#[use_provider]` adds the argument, so the bound reads like the trait.

The attribute adds the bound alone. The body calls the inner provider by its name and passes the
context, as `Inner::area(self)`. A call `self.area()` would go to the provider that the context
wires, which is usually the outer one.

## Syntax

The attribute stands below [`#[cgp_impl]`](../macros/cgp_impl.md),
[`#[cgp_fn]`](../macros/cgp_fn.md), or [`#[cgp_module]`](../macros/cgp_module.md). On a module, it
holds for every function. Here it stands on a provider:

```rust
#[cgp_impl(new ScaledArea<Inner>)]
#[use_provider(Inner: AreaCalculator)]
impl<Inner> AreaCalculator {
    fn area(&self, #[implicit] scale: f64) -> f64 {
        Inner::area(self) * scale * scale
    }
}
```

- **Several providers** stand in one list, as
  `#[use_provider(A: AreaCalculator, P: PerimeterCalculator)]`. A `+` adds a bound to the same
  provider. Several attributes work as well.
- **Arguments of the trait** follow its name as usual, as `Inner: AreaCalculator<Shape>` or
  `Inner: Namer<'a>`. The macro puts the context in front of the types.
- **A bound can be any bound of Rust,** such as `Count: Computer<Code, Input, Output = u32>`,
  `Pick: for<'a> Picker<'a>`, or `Inner: Greeter + 'static`. A trait with parentheses, as
  `Fn(A) -> B`, is refused.
- **Every trait gets the context,** so an ordinary trait does not belong here. `Inner: Clone`
  fails with `E0107`, and goes into the `where` clause.
- **The provider can be a certain one,** as `#[use_provider(RectangleArea: AreaCalculator)]` on a
  `#[cgp_fn]`. The function then uses `RectangleArea`, whatever the context wires.
- **On a CGP module,** a type of the module has its bare name, as `ByText: Encoder<Amount>`.
  `Amount<Self>` fails with an `E0107`.
- **A provider needs its colon.** `#[use_provider(Inner)]`, or a comma where a `+` was meant,
  fails with ``expected `:` ``.

On another macro, such as `#[cgp_component]`, the attribute is unknown to the compiler.

## Syntax Grammar

The argument is a list of providers with their bounds:

```ebnf
UseProviderArgs -> UseProviderArg ( `,` UseProviderArg )* `,`?

UseProviderArg  -> ProviderType `:` ( ProviderBound ( `+` ProviderBound )* `+`? )?

ProviderType    -> Type
ProviderBound   -> TypeParamBound
```

`ProviderBound` is a [bound of Rust](https://doc.rust-lang.org/reference/trait-bounds.html), whose
trait leaves the context out. An empty list of bounds parses, and requires nothing.

## Expansion

The bound goes into the `where` clause with `Self` as the first type argument. The provider above
is the same as:

```rust
#[cgp_impl(new ScaledArea<Inner>)]
impl<Inner> AreaCalculator
where
    Inner: AreaCalculator<Self>,
{
    fn area(&self, #[implicit] scale: f64) -> f64 {
        Inner::area(self) * scale * scale
    }
}
```

`#[cgp_impl]` then turns `Self` into the context. When the bound is on the component's own
provider trait, the marker's impl asks for `Inner: IsProviderFor<…>` too, by
[the rule of the marker](../traits/is_provider_for.md#behavior). In a `#[cgp_fn]`, the bound
stands on the function's impl, and callers do not see it.

A bound can name a type that [`#[use_type]`](use_type.md) imports, as `Inner: Encoder<Message>`.
The generated bound names it through its trait, as
`Inner: Encoder<Self, <Self as HasMessageType>::Message>`.
