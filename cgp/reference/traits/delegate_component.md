# `DelegateComponent`

`DelegateComponent<Key>` makes a type a table at compile time: each impl is an entry from a `Key`
to a `Delegate` type. Wiring is stored in such tables.

## Purpose

A context chooses one provider for each component, and `DelegateComponent` records the choice. The
context is the table, the component's marker the key, and the provider the value. Keys and values
are types, so the lookup happens while the compiler checks the types, and costs nothing at
runtime. [Type-level tables](../../concepts/type-level-tables.md) explains the technique in plain
Rust.

A table serves two purposes:

- **Wiring:** the key is a component's marker. The impl from
  [`#[cgp_component]`](../macros/cgp_component.md#expansion) reads the entry, and gives the
  context the provider trait and the consumer trait.
- **Dispatch:** the key is another type, such as a shape, or a path. A provider such as
  [`RedirectLookup`](../providers/redirect_lookup.md) or
  [`UseDelegate`](../providers/use_delegate.md) reads the entry.

## Definition

The trait has one associated type:

```rust
pub trait DelegateComponent<Key: ?Sized> {
    type Delegate;
}
```

`Self` is the table, and `Delegate` the value at the key: a provider, or another table. A key may
be unsized, such as `str`. The trait is not in the prelude, and comes from `cgp::core::component`.

## Behavior

The bound `Table: DelegateComponent<Key>` asks for an entry, and `Table::Delegate` reads it.

**[`delegate_components!`](../macros/delegate_components.md) writes the entries.** For each
`Key: Value`, it writes an impl of `DelegateComponent`, and one of
[`IsProviderFor`](is_provider_for.md#behavior) that passes the question for dependencies on to the
value. An entry by hand needs both. With the first impl alone, the context does not get the
provider trait, and a call fails with
``the method `greet` exists for struct `App`, but its trait bounds were not satisfied`` (`E0599`).

**Each key has one value.** Rust allows one impl for a table and a key, so a second entry fails
with `E0119`. It is reported twice, first for `IsProviderFor` and then for `DelegateComponent`, as
[conflicting wiring](../../errors/wiring/conflicting-wiring.md) describes. A key without an entry
fails with ``the trait `DelegateComponent<GreeterComponent>` is not implemented for `App` ``.

**A lookup reads one entry.** Its value can be a table too, such as an
[aggregate provider](../../concepts/aggregate-providers.md). That table is a provider by an entry
of its own, which the same impl reads in a second lookup.

**An entry for a path answers for every longer path.** The key `@GreeterComponent` becomes
`PathCons<GreeterComponent, __Wildcard__>`, for any `__Wildcard__`. `RedirectLookup` reads such an
entry with one lookup of the whole path.

**A `namespace` header is one entry for many keys.** It takes the value of each key from the
namespace's trait, which [`cgp_namespace!`](../macros/cgp_namespace.md) defines:

```rust
impl<__Key__, __Value__> DelegateComponent<__Key__> for App
where
    __Key__: MyNamespace<App, Delegate = __Value__>,
{
    type Delegate = __Value__;
}
```

An entry of the context for a key that the namespace has overlaps this impl, and fails with
`E0119`.

## Examples

A table for dispatch, and a function that reads it:

```rust
use cgp::core::component::DelegateComponent;
use cgp::prelude::*;

pub struct Rectangle;
pub struct Circle;

pub struct RectangleArea;
pub struct CircleArea;

delegate_components! {
    new AreaComponents {
        Rectangle: RectangleArea,
        Circle: CircleArea,
    }
}

fn area_provider<Shape>() -> PhantomData<<AreaComponents as DelegateComponent<Shape>>::Delegate>
where
    AreaComponents: DelegateComponent<Shape>,
{
    PhantomData
}
```

`area_provider::<Rectangle>()` has the type `PhantomData<RectangleArea>`. The entry behind it is:

```rust
impl DelegateComponent<Rectangle> for AreaComponents {
    type Delegate = RectangleArea;
}
```
