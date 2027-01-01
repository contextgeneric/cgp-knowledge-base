# `HasField`

`HasField<Tag>` reads the field that the type `Tag` names. `#[derive(HasField)]` implements it for
each field of a struct.

## Purpose

A provider that is generic over its context cannot write `context.name`. It asks for the field by
name in a bound instead, `Context: HasField<Symbol!("name"), Value = String>`, and any context
with such a field satisfies it.

You rarely write that bound yourself. [`#[implicit]`](../attributes/implicit.md) arguments and the
[getter macros](../macros/cgp_auto_getter.md) generate it. The context only needs the derive.
[`HasFields`](has_fields.md) describes all fields at once.

## The derive

The derive goes on a struct, and takes no arguments. An enum or a union is refused with
``expected `struct` ``:

```rust
use cgp::prelude::*;

#[derive(HasField)]
pub struct Person {
    pub name: String,
    pub age: u8,
}
```

The tag of a named field is the [`Symbol!`](../macros/symbol.md) of its name, without the `r#` of
a raw name. The tag of a tuple field is its position, as [`Index<0>`](../types/index.md). A struct
without fields gets no impls.

Each field has two impls, as those of `name`:

```rust
impl HasField<Symbol!("name")> for Person {
    type Value = String;

    fn get_field(&self, key: PhantomData<Symbol!("name")>) -> &Self::Value {
        &self.name
    }
}

impl HasFieldMut<Symbol!("name")> for Person {
    fn get_field_mut(&mut self, key: PhantomData<Symbol!("name")>) -> &mut Self::Value {
        &mut self.name
    }
}
```

They keep the struct's generic parameters and its `where` clause.

## Definition

```rust
pub trait HasField<Tag> {
    type Value;

    fn get_field(&self, _tag: PhantomData<Tag>) -> &Self::Value;
}

pub trait HasFieldMut<Tag>: HasField<Tag> {
    fn get_field_mut(&mut self, tag: PhantomData<Tag>) -> &mut Self::Value;
}
```

The derive is in the prelude. The traits come from `cgp::core::field::traits`. The `PhantomData`
argument has no value. It only says which field is meant.

**A wrong tag gives one of two errors,** by the number of fields. A struct with several gives an
unmet bound (`E0277`), whose tag spells the name. With a single field, rustc takes the only impl
there is, and reports the tag as a mismatched argument (`E0308`). It compares the lengths of the
names, "expected `4`, found `5`", or, for names of one length, the first two characters that
differ, "expected `'a'`, found `'m'`".

## Examples

A provider with the bound written by hand:

```rust
use cgp::core::field::traits::HasField;
use cgp::prelude::*;

#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

#[cgp_impl(new GreetHello)]
impl Greeter
where
    Self: HasField<Symbol!("name"), Value = String>,
{
    fn greet(&self) {
        println!("Hello, {}!", self.get_field(PhantomData));
    }
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

delegate_and_check_components! {
    Person {
        GreeterComponent: GreetHello,
    }
}
```

The bare `PhantomData` works here because the bound names one tag. `#[implicit] name: &str` gives
the same provider without the bound and the call.

## Reading through a pointer

A type has every field that its `Deref` target has. A `Box<Person>`, an `Arc<Person>`, a lock
guard, and a newtype with a `Deref` impl all answer `get_field`. `HasFieldMut` does the same
through `DerefMut`.

**A context with a `Deref` impl of its own can clash with the derive.** The impl through `Deref`
and the derived one would cover the same tag (`E0119`). The target decides which fields can
derive:

| `Deref` target | Fields that derive |
| --- | --- |
| a struct of your crate, a reference to one, or a `Box` or a `Pin` of one | those whose names the target does not derive |
| an unsized type, such as `str`, `[u8]`, or a trait object | all |
| any other type of another crate, such as `String`, `Vec<u8>`, or `Arc<T>` | none |
| a type parameter | none |

A `String` has no `HasField` impl at all. Rust refuses the derive beside it because its crate
could add one later. For a context around a `String`, `type Target = str` is therefore the form
that works.

## The provider side

A getter component reads a field through a provider. These traits, in the same module, are what
such a provider implements. [`WithProvider`](../providers/with_provider.md) wires one to a
component:

| Trait | Reads |
| --- | --- |
| `FieldGetter<Context, Tag>` | a borrow, as `HasField` does |
| `MutFieldGetter<Context, Tag>` | a mutable borrow, as `HasFieldMut` does |
| [`ValueGetter`](value_getter.md) | an owned value |
| `FieldMapper<Context, Tag>` | a borrow of a part of the field, which a closure picks |

[`UseField<Tag>`](../providers/use_field.md) is the usual provider. It reads its own `Tag`,
whatever tag it is asked for. `UseContext` reads the tag that it is asked for, from the context's
own `HasField`.

### A field of a field

Two reads after one another fail in a provider that is generic over the inner type:

```rust
#[cgp_impl(new ReadPort)]
impl<Config> PortReader
where
    Self: HasField<Symbol!("config"), Value = Config>,
    Config: HasField<Symbol!("port"), Value = u16>,
{
    fn port(&self) -> &u16 {
        self.get_field(PhantomData::<Symbol!("config")>).get_field(PhantomData)
    }
}
```

rustc says that "the parameter type `Config` may not live long enough" (`E0311`), and proposes the
bound `Config: 'a`. A free function can take it. The method of a component cannot, since its trait
fixes the lifetimes. `map_field` reads both fields in one borrow, and needs no bound:

```rust
<UseField<Symbol!("config")>>::map_field(self, PhantomData::<()>, |config| {
    config.get_field(PhantomData)
})
```

[`ChainGetters`](../providers/chain_getters.md) does the same for a list of getters, without a
provider of your own.

## Known issues

- **A mutable read through a pointer needs a `'static` target.** Severity: medium. Confidence:
  confirmed. For a context that holds a borrow, such as `Request<'a>`, a `&mut Box<Request>` or a
  lock guard does not implement `HasFieldMut` (`E0597` or `E0521` at the caller, or `E0310` in
  generic code).
  A shared read works. Pass the target, as `f(&mut *request)`. A fix would give `DerefMap` in
  `has_field.rs` a mutable counterpart.
- **`UseContext` does not implement `MutFieldGetter`.** Severity: low. Confidence: confirmed. A
  getter with `&mut self` cannot be wired to `WithContext` for that reason (`E0277`). Use
  `WithField<Tag>`. A fix is one impl over `HasFieldMut`.
- **A constant called `key` breaks the derive.** Severity: low. Confidence: confirmed. The
  generated methods have a parameter of that name, which Rust reads as the constant (`E0308`). A
  const parameter `key` of the struct does the same. Rename it. A fix would reserve the name, as
  `__key__`. The names `tag` and `_tag` [break other
  derives](../derives/derive_cgp_data.md#known-issues).
- **A deprecated struct warns at its own derive.** Severity: low. Confidence: confirmed. The impls
  use the struct, and do not carry `#[allow(deprecated)]`.

## Known limitations

- **A private type in a public struct.** The impl of a public trait shows the field's type, which
  Rust refuses for a private one (`E0446`). Make the type `pub` inside a private module, or the
  struct less visible. A redesign would have to leave out marked fields.
- **A last field without a size,** such as `[u8]` or `T: ?Sized` (`E0277`). `type Value` has the
  usual `Sized` bound, since each user of `Value` would otherwise have to write it. Put the field
  into a `Box`.
- **A `#[repr(packed)]` struct** with a field that needs alignment (`E0793`). Rust allows no
  reference to such a field. Write the impls for the aligned fields by hand.
- **`map_field` with a generic tag** needs `Tag: 'static` (`E0310`). Rust proves how long the
  field lives from the context and the tag, and the trait cannot name the lifetime of the call.
  Every tag of CGP is `'static`.
