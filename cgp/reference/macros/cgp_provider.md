# `#[cgp_provider]` and `#[cgp_new_provider]`

`#[cgp_provider]` stands on an impl of a provider trait in the trait's own form, and adds the
[`IsProviderFor`](../traits/is_provider_for.md) impl that every provider needs.
`#[cgp_new_provider]` does the same, and also declares the provider's struct.

## Purpose

A provider has two impls: the one of the provider trait, and one of the marker `IsProviderFor`
under the same bounds, which lets the compiler name a missing dependency. The macros write the
second impl from the first.

Write providers with [`#[cgp_impl]`](cgp_impl.md), which takes `self` and the signatures of the
consumer trait, and becomes a `#[cgp_provider]`. The raw form shown here is what generated code
looks like. Write it by hand only when you want the provider trait's own form. A concrete context,
a bound on the context, or a struct with a default is no reason for it, since `#[cgp_impl]` takes
each of them.

## Syntax

The header is an ordinary impl of the provider trait. The context is the trait's first type
argument, and the methods take it as a parameter:

```rust
pub struct RectangleArea;

#[cgp_provider]
impl<Context> AreaCalculator<Context> for RectangleArea
where
    Context: HasDimensions,
{
    fn area(context: &Context) -> f64 {
        context.width() * context.height()
    }
}
```

The optional argument is the component's key. Without it, the macro derives the key from the
trait's path in the header, and the key has to be in scope, as
[for `#[cgp_impl]`](cgp_impl.md#importing-the-component-key). Give it for a key that has another
name:

```rust
#[cgp_component {
    name: AreaComponent,
    provider: AreaCalculator,
}]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

pub struct UnitArea;

#[cgp_provider(AreaComponent)]
impl<Context> AreaCalculator<Context> for UnitArea {
    fn area(_context: &Context) -> f64 {
        1.0
    }
}
```

The macro does not compare the key with the trait. With another component's key, the impl fails,
as in
``the trait bound `UnitArea: IsProviderFor<AreaCalculatorComponent, Context>` is not satisfied``
(`E0277`).

These inputs are refused with a message, by both macros:

| Input | Message |
| --- | --- |
| an impl without a trait | `expect provider trait name to be present`, or with a key `provider impl should contain trait path` |
| a provider trait without a type argument, and so without a context | `provider impl should contain trait path containing at least one generic type parameter` |
| a const argument of the provider trait | `const arguments are not supported in provider impl trait arguments`. A const parameter of the struct is fine |
| `#[cgp_provider(new RectangleArea)]` | `unexpected token`. The word `new` belongs to `#[cgp_impl]`; use `#[cgp_new_provider]` |

### `#[cgp_new_provider]`

This macro takes the same input, and declares the struct that the header names. A struct that
exists already is then defined twice (`E0428`):

```rust
#[cgp_new_provider]
impl<Context, Inner> AreaCalculator<Context> for ScaledArea<Inner>
where
    Context: HasScale,
    Inner: AreaCalculator<Context>,
{
    fn area(context: &Context) -> f64 {
        Inner::area(context) * context.scale() * context.scale()
    }
}
```

`#[cgp_impl(new ...)]` declares the struct in the same way. Its shape follows from the provider's
parameters, and it is always `pub`:

| Provider | Struct |
| --- | --- |
| `RectangleArea` | `pub struct RectangleArea;` |
| `ScaledArea<Inner>` | `pub struct ScaledArea<Inner>(pub PhantomData<Inner>);` |
| `Both<A, B>` | `pub struct Both<A, B>(pub PhantomData<(A, B)>);` |
| `Borrowed<'a>` | `pub struct Borrowed<'a>(pub PhantomData<Life<'a>>);`, with [`Life`](../types/life.md) |

The parameters are bare names of types and lifetimes. For a default, a const, or an unsized
parameter, declare the struct by hand, and use `#[cgp_provider]`.

## Syntax Grammar

Both macros take one optional type:

```ebnf
CgpProviderArgs    -> ComponentType?
CgpNewProviderArgs -> ComponentType?

ComponentType      -> Type
```

## Expansion

The impl stays as it is, and the marker's impl stands behind it. `ScaledArea` above gives:

```rust
impl<Context, Inner> IsProviderFor<AreaCalculatorComponent, Context, ()> for ScaledArea<Inner>
where
    Context: HasScale,
    Inner: IsProviderFor<AreaCalculatorComponent, Context, ()> + AreaCalculator<Context>,
{}

/// Provider `ScaledArea` for [`AreaCalculator`].
pub struct ScaledArea<Inner>(pub ::core::marker::PhantomData<Inner>);
```

- **The bounds** are those of the impl. A bound on the component's own provider trait, as the one
  on `Inner`, gets an `IsProviderFor` bound in front, by
  [the rule of the marker](../traits/is_provider_for.md#behavior).
- **The arguments** of `IsProviderFor` are the key, the context, and the trait's other arguments.
  The context is the first type argument, since lifetimes stand in front of it. The others form a
  tuple, in which a lifetime becomes `Life<'a>`. An impl of `ReferenceGetter<'a, Context, T>`
  therefore gives `(Life<'a>, T)`.

## Known limitations

- **An own const is ambiguous as `Self::LIMIT`.** The macro leaves the impl as it is, so `Self` is
  the provider. The provider also has the consumer trait, whose const has the same name, and rustc
  reports `E0034`. Write `<Self as RateLimiter<Context>>::LIMIT`, or use `#[cgp_impl]`, which
  writes it. An own type works as `Self::Output`. A rewrite here would end the rule that the raw
  form is left alone.
