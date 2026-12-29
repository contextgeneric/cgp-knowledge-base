# `PathCons`

`PathCons<Head, Tail>` is the cell of a type-level path: a list of segments that ends in
[`Nil`](../macros/product.md), which a wiring table can hold as one key.

## Purpose

A `PathCons` list stands in expansions and in rustc's errors where the source has an `@` path.
`@app.GreeterComponent` is `PathCons<Symbol<3, Chars<'a', …>>, PathCons<GreeterComponent, Nil>>`.
A lowercase name is a [`Symbol!`](../macros/symbol.md), and other segments are types, as
[`Path!`](../macros/path.md) describes. Write a path with that macro, or with `@` in a table, and
not with `PathCons`.

A path says which entry to look up, and not which provider serves it. The same path can lead to
different providers in different tables. [`RedirectLookup`](../providers/redirect_lookup.md) looks
it up.

## Definition

The type has two parameters and no data:

```rust
pub struct PathCons<Head: ?Sized, Tail: ?Sized>(pub PhantomData<Head>, pub PhantomData<Tail>);
```

`Head` is the first segment, and `Tail` the rest. Both may be unsized, so `str` can be a segment,
as in `@app.ShowerComponent.str`. The elements of a [`Cons`](../macros/product.md) list, by
contrast, are values of a struct, which have a size.

`PathCons` is not in the prelude. It comes from `cgp::core::base::types`.

## Behavior

**The end of the list says whether a path is complete.** The target of a redirect ends in `Nil`, and
so does the key of a [`#[default_impl]`](../attributes/default_impl.md). A key that is written with
`@` in a table ends in a generic parameter, `__Wildcard__`, and so covers every longer path. When
such a key is redirected, as in `@cgp.core.error => @app`, the target ends in the same parameter,
which carries the rest of the path over.

**A redirect appends the type parameters of its component.** Take a component `CanShow<A, B>` that
a table redirects to `@app.shower`. The call for `u8` and `u16` looks up `@app.shower.u8.u16`. The
parameters stand in the order of the trait, and lifetimes are left out.
[`RedirectLookup`](../providers/redirect_lookup.md#behavior) has the generated impl.

## Joining two paths

`ConcatPath` puts a second path in the place of the first one's `Nil`. The impls of
`RedirectLookup` use it to append the parameters:

```rust
pub trait ConcatPath<Other: ?Sized> {
    type Output: ?Sized;
}
```

You need it only to compute a path in generic code. It comes from `cgp::core::base::traits`:

```rust
use cgp::core::base::traits::ConcatPath;
use cgp::prelude::*;

type Joined = <Path!(@a.b) as ConcatPath<Path!(@c.d)>>::Output; // Path!(@a.b.c.d)
```

## Examples


The entry of a namespace that redirects a component has a route as its value:

```rust
use cgp::prelude::*;

cgp_namespace! {
    new MyNamespace {
        GreeterComponent => @app.GreeterComponent,
    }
}

// expands to
impl<__Table__> MyNamespace<__Table__> for GreeterComponent {
    type Delegate = RedirectLookup<
        __Table__,
        PathCons<Symbol!("app"), PathCons<GreeterComponent, Nil>>,
    >;
}
```
