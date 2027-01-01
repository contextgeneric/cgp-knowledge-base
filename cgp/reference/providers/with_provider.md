# `WithProvider<Provider>`

`WithProvider<Provider>` is a zero-sized adapter that turns a foundational provider, one
implementing `TypeProvider` or `FieldGetter`, into a provider of a specific CGP component.

## Purpose

`WithProvider` lets a provider written once against a generic trait serve many named components. The
foundational traits [`TypeProvider`](../components/has_type.md) and
[`FieldGetter`](../traits/has_field.md) do not know which component they serve: a `TypeProvider`
supplies a type for a tag, and a `FieldGetter` reads a field for a tag. A component such as
`HasNameType` or `HasName` has its own provider trait, `NameTypeProvider` or `NameGetter`, and a
context wires that. `WithProvider<Provider>` implements the component's provider trait by forwarding
to the foundational one, so a type provider or field getter written once serves every type or getter
component.

Users rarely write `WithProvider` in full, because its common uses have aliases:

| Alias | Expands to | Defined in | In the prelude |
| --- | --- | --- | --- |
| `WithContext` | `WithProvider<UseContext>` | `cgp-component` | no, `cgp::core::component` |
| `WithType<Type>` | `WithProvider<UseType<Type>>` | `cgp-type` | no, `cgp::core::types` |
| `WithDelegatedType<Components>` | `WithProvider<UseDelegatedType<Components>>` | `cgp-type` | no, `cgp::core::types` |
| `WithField<Tag>` | `WithProvider<UseField<Tag>>` | `cgp-field` | no, `cgp::core::field::impls` |
| `WithFieldRef<Tag, Value>` | `WithProvider<UseFieldRef<Tag, Value>>` | `cgp-field` | no, `cgp::core::field::impls` |

## Definition

`WithProvider` is defined in `cgp-component` and imported from `cgp::core::component`; it is not in
the prelude:

```rust
pub struct WithProvider<Provider>(pub PhantomData<Provider>);
```

`Provider` is the foundational provider being adapted, held in `PhantomData` and never constructed.

## Behavior

`WithProvider` has no impls of its own in `cgp-component`. [`#[cgp_type]`](../macros/cgp_type.md)
and [`#[cgp_getter]`](../macros/cgp_getter.md) generate one for each component they define, keyed by
the component's marker:

- **A type component** gets an impl that takes its associated type from the inner `TypeProvider`:

```rust
impl<__Provider__, __Type__, __Context__> NameTypeProvider<__Context__>
    for WithProvider<__Provider__>
where
    __Provider__: TypeProvider<__Context__, NameTypeProviderComponent, Type = __Type__>,
{
    type Name = __Type__;
}
```

- **A getter component with exactly one method** gets an impl that reads through the inner
  `FieldGetter`. A getter with several methods gets none, since one field getter cannot serve
  several methods:

```rust
impl<__Context__, __Provider__> NameGetter<__Context__> for WithProvider<__Provider__>
where
    __Provider__: FieldGetter<__Context__, NameGetterComponent, Value = String>,
{
    fn name(__context__: &__Context__) -> &str {
        ::core::convert::AsRef::as_ref(
            __Provider__::get_field(
                __context__,
                PhantomData::<NameGetterComponent>,
            ),
        )
    }
}
```

A `&mut self` getter bounds the inner provider by `MutFieldGetter` instead. A slice getter bounds
the value by `AsRef<[T]>` rather than fixing it, and the inner provider by `'static`. Each generated
impl is paired with an [`IsProviderFor`](../traits/is_provider_for.md) impl, so dependencies reach
the [check traits](../../concepts/check-traits.md).

The component's own marker is the tag passed to the foundational provider, which decides what each
alias reads:

- **`WithType<T>`** ignores the tag and supplies `T`, as [`UseType`](use_type.md) does.
- **`WithDelegatedType<Table>`** looks the component's marker up in `Table`, through
  [`UseDelegatedType`](use_delegated_type.md). The values of `Table` are the types themselves. A
  `type` statement in it makes the abstract type the provider `UseType<T>`, and not `T`.
- **`WithField<Tag>`** reads the context's `Tag` field and ignores the marker.
  [`UseField`](use_field.md) is also a `TypeProvider`, so wired to a type component it sets the
  abstract type to that field's type.
- **`WithFieldRef<Tag, Value>`** reads the `Tag` field and borrows it as `&Value` through
  `AsRef<Value>`, as [`UseFieldRef`](use_field_ref.md) does.
- **`WithContext`** asks the context itself, through [`UseContext`](use_context.md): for a getter it
  reads the context's `HasField` entry keyed by the component's marker, and for a type component it
  reads the context's `HasType` keyed by the marker. So `type TypeProviderComponent = String;`
  beside `NameTypeProviderComponent: WithContext` makes `Name` resolve to `String`, and a getter
  wired to `WithContext` needs a hand-written `HasField<NameGetterComponent>` impl, since no derive
  keys a field by a component marker.

The aliases are not all interchangeable with their bare inner providers:

- **`WithType<T>` and `UseType<T>`** are equivalent on every `#[cgp_type]` component, which gets
  both a `UseType` and a `WithProvider` impl.
- **`WithField<Tag>` and `UseField<Tag>`** are equivalent on a single-method getter, which gets both
  impls. On a `#[cgp_type]` component only `WithField` works, since the macro generates no `UseField`
  impl; the bare `UseField<Symbol!("width")>` fails with `E0277`, while `WithField` reaches
  `UseField`'s own `TypeProvider` impl and sets the type to the field's.
- **`WithContext` and `UseContext`** differ. Wired to a component, `UseContext` calls the context's
  own consumer trait for that same component, a cycle reported as
  ``error[E0275]: overflow evaluating the requirement `Person: IsProviderFor<NameGetterComponent, Person>` ``,
  while `WithContext` reaches the context's generic `HasField` or `HasType` entry instead.
- **`WithFieldRef` and `WithDelegatedType`** have no bare equivalent on a named component, because
  `UseFieldRef` and `UseDelegatedType` implement only the foundational traits.

## Examples

This getter reads a field whose name differs from the method's:

```rust
use cgp::prelude::*;
use cgp::core::field::impls::WithField;

#[cgp_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[derive(HasField)]
pub struct Person {
    pub first_name: String,
}

delegate_components! {
    Person {
        NameGetterComponent: WithField<Symbol!("first_name")>,
    }
}
```

`WithField<Symbol!("first_name")>` is `WithProvider<UseField<Symbol!("first_name")>>`. The
generated `WithProvider` impl forwards `name()` to `UseField`'s `FieldGetter::get_field`, which
reads `first_name`. For this getter the plain `UseField<Symbol!("first_name")>` works as well,
through the `UseField` impl `#[cgp_getter]` also generates. The aliases matter for providers that
exist only as a foundational impl. A `FieldGetter` that you write yourself is one: wired as
`WithProvider<ReadName>` it serves the getter, and wired bare it fails with an `E0277`, since it
does not implement `NameGetter`.
