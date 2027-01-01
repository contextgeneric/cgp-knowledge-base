# `UseDelegatedType`

`UseDelegatedType<Components>` is a zero-sized type provider that resolves an abstract CGP type by
looking its tag up in a delegation table, instead of fixing it to one concrete type.

## Purpose

`UseDelegatedType` lets one provider serve several abstract types. Its table maps each key directly
to a concrete type, and not to a provider.

**To share types between contexts, forward [a prefix of the
types](../../guides/namespaces-and-prefixes.md#sharing-abstract-types-under-a-prefix) to a bundle of
`type` statements.** A context then has one entry for all of them, and the compiler refuses a key
that is not an abstract type's. Use `UseDelegatedType` for a table that already maps tags to types.
The compiler does not check the keys of such a table.

It is the type-level counterpart of [`UseDelegate`](use_delegate.md). Both read an entry from a
[`DelegateComponent`](../traits/delegate_component.md) table keyed by a tag, but `UseDelegate`
yields a provider to call and `UseDelegatedType` yields a type.

## Definition

`UseDelegatedType` is defined in `cgp-type`, with an alias for use through
[`WithProvider`](with_provider.md):

```rust
pub struct UseDelegatedType<Components>(pub PhantomData<Components>);

pub type WithDelegatedType<Components> = WithProvider<UseDelegatedType<Components>>;
```

`Components` is a table type with a `DelegateComponent` entry for each tag the provider answers, the
kind of table `delegate_components!` builds. Neither name is in the prelude; both are imported from
`cgp::core::types`.

## Behavior

`UseDelegatedType<Components>` implements the built-in [`TypeProvider`](../components/has_type.md)
by looking the tag up in `Components`:

```rust
#[cgp_provider(TypeProviderComponent)]
impl<Context, Tag, Components, Type> TypeProvider<Context, Tag> for UseDelegatedType<Components>
where
    Components: DelegateComponent<Tag, Delegate = Type>,
{
    type Type = Type;
}
```

The table maps each tag straight to a type, not to a provider. A tag with no entry leaves the bound
unsatisfied, so the context does not implement the abstract type for that tag.

Which tag is looked up depends on how the provider is wired:

- **Directly on the built-in `HasType`**, as `TypeProviderComponent: UseDelegatedType<Table>`, the
  tag is the `Tag` of `HasType<Tag>`, so the table maps tags such as `ScalarTag` to types.
- **Through `WithDelegatedType` on a [`#[cgp_type]`](../macros/cgp_type.md) component**, the tag is
  the component's key. The `WithProvider` impl that `#[cgp_type]` generates asks for
  `TypeProvider<Context, ScalarTypeProviderComponent>`, so the table maps
  `ScalarTypeProviderComponent` to a type.

## Examples

This context resolves two `#[cgp_type]` abstract types from one table:

```rust
use cgp::prelude::*;
use cgp::core::types::WithDelegatedType;

#[cgp_type]
pub trait HasScalarType {
    type Scalar;
}

#[cgp_type]
pub trait HasIndexType {
    type Index;
}

pub struct App;
pub struct AppTypes;

delegate_components! {
    AppTypes {
        ScalarTypeProviderComponent: f64,
        IndexTypeProviderComponent: usize,
    }
}

delegate_components! {
    App {
        [
            ScalarTypeProviderComponent,
            IndexTypeProviderComponent,
        ]: WithDelegatedType<AppTypes>,
    }
}
```

When `App` resolves `Scalar`, `WithDelegatedType<AppTypes>` looks `ScalarTypeProviderComponent` up
in `AppTypes` and finds `f64`; for `Index` it finds `usize`. One entry on `App` answers both
abstract types, and the concrete choices live together in `AppTypes`.
