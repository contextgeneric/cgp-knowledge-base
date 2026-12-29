# `#[cgp_getter]`

`#[cgp_getter]` defines a getter as a [component](cgp_component.md), so that each context chooses
by its wiring which field the getter reads.

## Purpose

The macro serves a getter whose field has different names in different contexts, or which some
contexts compute. Here, `name` reads the field `first_name`:

```rust
use cgp::core::field::impls::UseField;
use cgp::prelude::*;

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
        NameGetterComponent: UseField<Symbol!("first_name")>,
    }
}

check_components! {
    Person {
        NameGetterComponent,
    }
}

fn greet(person: &Person) {
    println!("Hello, {}!", person.name());
}
```

This is the advanced tool. For a field with the method's name,
[`#[cgp_auto_getter]`](cgp_auto_getter.md) gives the same trait without any wiring, and an
[`#[implicit]`](../attributes/implicit.md) argument needs no trait. When a single context stores
the value elsewhere, it can also implement `HasName` by hand, as any trait.

## Syntax

The trait has the form that [`#[cgp_auto_getter]`](cgp_auto_getter.md#syntax) takes, with the same
return types and limits. [`#[cgp_impl]`](cgp_impl.md) writes a provider of your own for it.

**The provider trait** has the trait's name with `Getter` in place of a leading `Has`: `HasName`
gives `NameGetter` and the key `NameGetterComponent`. An argument names it, as
`#[cgp_getter(GetName)]`. A trait whose name does not begin with `Has` needs the argument, or
fails with ``the `provider` key must be given``.

**The companion attributes** are those of a component, such as
[`#[prefix]`](../attributes/prefix.md). The macro refuses
[`#[derive_dyn]`](../attributes/derive_dyn.md) and
[`#[derive_dispatch]`](../attributes/derive_dispatch.md) with a message, since a getter reads
fields.

**A getter of another type** is a function without `self`, so a call by path as
`App::foo_bar(&foo)` can be [ambiguous](cgp_component.md#calls-by-path). Write
`<App as HasFooBar>::foo_bar(&foo)`.

## Syntax Grammar

The argument has the grammar of [`#[cgp_component]`](cgp_component.md#syntax-grammar), where only
the default of `provider` differs:

```ebnf
CgpGetterArgs -> CgpComponentArgs
```

## Expansion

The macro emits everything that `#[cgp_component(NameGetter)]` does, and implements the provider
trait for these providers, each with an `IsProviderFor` impl of the same bounds:

| Provider | Reads | For a trait with |
| --- | --- | --- |
| [`UseField<Tag>`](../providers/use_field.md) | the field that `Tag` names | one method |
| [`UseFields`](../providers/use_fields.md) | for each method the field with its name | any number of methods |
| [`WithProvider<Provider>`](../providers/with_provider.md) | what a `FieldGetter` returns, such as [`ChainGetters`](../providers/chain_getters.md) or one of your own | one method |

A tag names one field, so a trait with several methods cannot be wired to the first or the last.
`cargo cgp check` then says that `UseField<…>` "is not a provider of" the trait. Wire `UseFields`,
or write a trait for each field.

The impl for `UseField` leaves the tag open:

```rust
impl<__Context__, __Tag__> NameGetter<__Context__> for UseField<__Tag__>
where
    __Context__: HasField<__Tag__, Value = String>,
{
    fn name(__context__: &__Context__) -> &str {
        AsRef::as_ref(HasField::get_field(__context__, PhantomData::<__Tag__>))
    }
}
```

The one for `UseFields` has `Symbol!("name")` in place of `__Tag__`. The one for `WithProvider`
asks its provider under the key of the component:

```rust
impl<__Context__, __Provider__> NameGetter<__Context__> for WithProvider<__Provider__>
where
    __Provider__: FieldGetter<__Context__, NameGetterComponent, Value = String>,
{
    fn name(__context__: &__Context__) -> &str {
        AsRef::as_ref(__Provider__::get_field(__context__, PhantomData::<NameGetterComponent>))
    }
}
```

A `&mut self` getter asks for `HasFieldMut` or `MutFieldGetter`. A slice getter also bounds the
tag or the provider by `'static`, which every `Symbol!` meets. Generic code that calls
`UseField::<Tag>::items(context)` declares `Tag: 'static` too, or fails with an `E0310`.

## Known issues

[The issues](cgp_auto_getter.md#known-issues) and
[the limitations](cgp_auto_getter.md#known-limitations) of `#[cgp_auto_getter]` hold here too.
These belong to `#[cgp_getter]` alone:

- **The bound of an associated type cannot name `Self`, a supertrait's type, or an import.**
  Severity: high. Confidence: confirmed. In `type Name: Into<Self::Error>`, on a trait with the
  supertrait `HasErrorType`, the impls of the providers copy the bound, where `Self` is the
  provider. It fails with an `E0220`, and an imported type with errors on `UseFields`.
  `#[cgp_auto_getter]` and `#[cgp_component]` accept such a trait, so declare the getter with one
  of them.
- **A tag argument cannot name `Self`.** Severity: low. Confidence: confirmed. `PhantomData<Self>`
  fails with an `E0053` and `PhantomData<Self::Foo>` with an `E0220`, for the same reason.
  `parse_getter_method` replaces `Self` in the other types alone.
- **`Has` is cut off inside a word.** Severity: low. Confidence: confirmed. `trait Hashes` gives
  the provider trait `hesGetter`. Name it in the attribute.
