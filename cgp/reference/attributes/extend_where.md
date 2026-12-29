# `#[extend_where(...)]`

`#[extend_where(...)]` adds `where` predicates to the trait that a
[`#[cgp_fn]`](../macros/cgp_fn.md) or a [`#[cgp_module]`](../macros/cgp_module.md) defines, and
not only to its impl.

## Purpose

The `where` clause of a `#[cgp_fn]` goes on the impl alone, where callers do not see it. That is
right for a dependency. A condition on a parameter of the trait may belong on the trait itself, so
that a type which breaks it fails where the trait is named:

```rust
use core::ops::Mul;

use cgp::prelude::*;

#[cgp_fn]
#[extend_where(Scalar: Clone)]
pub fn rectangle_area<Scalar>(
    &self,
    #[implicit] width: Scalar,
    #[implicit] height: Scalar,
) -> Scalar
where
    Scalar: Mul<Output = Scalar>,
{
    width * height
}
```

A bound `Context: RectangleArea<NoClone>`, for a type without `Clone`, now fails with an `E0277`
and the note "required by a bound in `RectangleArea`". With the predicate on the impl alone, Rust
accepts that bound, and an error comes only where a concrete context has to meet it.

**Callers do not inherit the predicate.** Code that is generic over `Scalar` has to state
`Scalar: Clone` itself before it can name `RectangleArea<Scalar>`. Only a bound on `Self` is
passed on, and [`#[extend]`](extend.md) is the shorter form for it.

## Syntax

The attribute takes a list of `where` predicates, and may be repeated. Each one names its own
subject, so it can bound a parameter, an associated type, or a borrow, as
`for<'a> &'a Values: IntoIterator`. [`#[uses]`](uses.md) and [`#[extend]`](extend.md) take bounds
on the context alone.

On a `#[cgp_module]`, the predicates go on both traits and both impls. Beside
[`#[builder]`](builder.md), a predicate on anything but `Self` makes the step fail, which is
[an issue of the step](builder.md#known-issues).

No other macro takes the attribute. A [`#[cgp_component]`](../macros/cgp_component.md) trait has a
`where` clause of its own, which is part of the trait, and a
[`#[cgp_impl]`](../macros/cgp_impl.md) block defines no trait. On both, it fails with
``cannot find attribute `extend_where` in this scope``.
[`#[cgp_builder]`](../macros/cgp_builder.md) refuses it with a message.

## Syntax Grammar

The argument is a list of predicates, which may be empty:

```ebnf
ExtendWhereArgs -> ( WherePredicate ( `,` WherePredicate )* `,`? )?
```

`WherePredicate` is Rust's production for one entry of a `where` clause.

## Expansion

Each predicate stands on the trait and is repeated on the impl. The function above becomes:

```rust
pub trait RectangleArea<Scalar>
where
    Scalar: Clone,
{
    fn rectangle_area(&self) -> Scalar;
}

impl<__Context__, Scalar> RectangleArea<Scalar> for __Context__
where
    Scalar: Mul<Output = Scalar>,
    Scalar: Clone,
    CopyField: ValueGetter<Self, Symbol!("width"), Value = Scalar>,
    CopyField: ValueGetter<Self, Symbol!("height"), Value = Scalar>,
{
    fn rectangle_area(&self) -> Scalar { /* ... */ }
}
```
