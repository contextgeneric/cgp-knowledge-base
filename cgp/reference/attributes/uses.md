# `#[uses(...)]`

`#[uses(...)]` names the traits that a body needs from its context. It adds them as bounds to the
impl, where callers do not see them.

## Purpose

The attribute makes a dependency on a trait read like a `use` statement. It means the same as
`where Self: CanCalculateArea`, and is the preferred form:

```rust
use cgp::prelude::*;

#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_fn]
#[uses(CanCalculateArea)]
pub fn scaled_area(&self, #[implicit] scale_factor: f64) -> f64 {
    self.area() * scale_factor * scale_factor
}
```

Every context that can calculate its area and has a `scale_factor` gets `scaled_area`, whichever
provider it chose for the area. To let callers use the trait as well, take
[`#[extend]`](extend.md).

## Syntax

The attribute takes a list of traits, with their arguments:

```rust
#[uses(RectangleArea, CanCompute<Code, Input>, Display)]
```

The traits may come from [`#[cgp_fn]`](../macros/cgp_fn.md), from a
[`#[cgp_component]`](../macros/cgp_component.md), or from plain Rust. Write all of them in one
attribute. A repeated attribute is accepted, and its traits are added.

An entry may be any bound that a `where` clause takes on `Self`, such as
`for<'a> PartialEq<&'a str>`. To fix an abstract type, as `HasErrorType<Error = String>` does,
prefer [`#[use_type]`](use_type.md) with `HasErrorType.{Error = String}`, which also gives the
type its short name.

These macros take it:

- **[`#[cgp_fn]`](../macros/cgp_fn.md) and [`#[cgp_impl]`](../macros/cgp_impl.md)**, for the impl.
- **[`#[cgp_module]`](../macros/cgp_module.md)**, on the module, for both of its impls.

The macros on a trait, as `#[cgp_component]` and
[`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md), refuse it with a message that names
`#[extend(...)]`, and [`#[cgp_builder]`](../macros/cgp_builder.md) with a message that points to
the `where` clause.

**Name the consumer trait, and not the provider trait.** `#[uses(AreaCalculator)]` fails with
``E0107 missing generics for trait `AreaCalculator` ``, since a provider trait takes the context
as a parameter. `cargo cgp check` reports it as `[CGP-E037]`, and names the consumer trait. For a
certain provider, take [`#[use_provider]`](use_provider.md). The error catalog has both this
mistake, as [a wrong component half](../../errors/lowering/wrong-component-half.md), and the
missing attribute, as [an undeclared dependency](../../errors/lowering/undeclared-dependency.md).

## Syntax Grammar

The argument is a list of bounds, which may be empty:

```ebnf
UsesArgs -> ( TypeParamBound ( `,` TypeParamBound )* `,`? )?
```

`TypeParamBound` is Rust's production, as in [`#[extend]`](extend.md#syntax-grammar). Rust refuses
`?Sized` here.

## Expansion

The bounds become one predicate on `Self` in the impl, and the trait does not change:

```rust
pub trait ScaledArea {
    fn scaled_area(&self) -> f64;
}

impl<__Context__> ScaledArea for __Context__
where
    Self: CanCalculateArea,
    CopyField: ValueGetter<Self, Symbol!("scale_factor"), Value = f64>,
{
    fn scaled_area(&self) -> f64 {
        let scale_factor: f64 =
            <CopyField as ValueGetter<Self, Symbol!("scale_factor")>>::get_value(
                self,
                PhantomData,
            );

        self.area() * scale_factor * scale_factor
    }
}
```

In a provider, the predicate names the context, as `__Context__: CanCalculateArea`. It also stands
on the provider's [`IsProviderFor`](../traits/is_provider_for.md) impl, so a check of a context
that lacks the trait names it.
