# `#[cgp_auto_getter]`

`#[cgp_auto_getter]` implements a getter trait for every context that has the fields. Each method
reads the field with its own name.

## Purpose

The macro makes a field available under a trait, which other code can require by name:

```rust
use cgp::prelude::*;

#[cgp_auto_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

fn greet<Context: HasName>(context: &Context) {
    println!("Hello, {}!", context.name());
}
```

`Person` is a value context with a field `name`, so it has the trait without any wiring.

**To read a field in one function, take an [`#[implicit]`](../attributes/implicit.md) argument,**
which needs no trait. A getter trait serves the reads that an argument cannot express:

- **A field of a value that is not an argument.** A call returns the value, or the body builds or
  matches it. The function then bounds the value's type, as `Session: HasUserId<Self>`.
- **A field that the body writes on another type, or reads at a certain point.** Implicit
  arguments are read before the body runs, and a read from another argument cannot be mutable.
- **An accessor that other code requires by name,** through [`#[uses]`](../attributes/uses.md) or
  a supertrait.
- **A type that the field decides.** The trait gives the field's type a name, as
  [an associated type](#an-associated-type).

When contexts store the value under different names, or supply it in different ways, take
[`#[cgp_getter]`](cgp_getter.md). A single context can also implement the trait by hand:

```rust
pub struct Employee {
    pub full_name: String,
}

impl HasName for Employee {
    fn name(&self) -> &str {
        &self.full_name
    }
}
```

## Syntax

The macro stands on a trait and takes no argument. Each method takes `&self` or `&mut self`, has
no body, and returns the field in one of the forms below. A trait can have any number of methods,
and its own parameters.

[`#[extend]`](../attributes/extend.md) and [`#[use_type]`](../attributes/use_type.md) work as on a
component. The macro refuses [`#[uses]`](../attributes/uses.md) with a message.

### Return types

The return type decides which type the field must have, and how it is read:

| Return type | The field | Under `&mut self` | Its field |
| --- | --- | --- | --- |
| `&T` | `T` | `&mut T` | `T` |
| `&str` | `String` | `&mut str` | `String` |
| `&[T]` | any type with `AsRef<[T]>` | `&mut [T]` | any type with `AsMut<[T]>` |
| `Option<&T>` | `Option<T>` | `Option<&mut T>` | `Option<T>` |
| `Option<&str>` | `Option<String>` | `Option<&mut str>` | `Option<String>` |
| [`MRef<'_, T>`](../types/mref.md) | `T` | | |
| an owned `T` | `T`, which is `Copy` | | |

The macro recognizes a form [by its shape](../attributes/implicit.md#access-forms), as for an
implicit argument. Two rules differ from an argument's: a `&str` getter reads [only a
`String`](#known-issues), and the receiver decides whether the read is mutable, so a `&u32` getter
under `&mut self` asks for `HasFieldMut`.

**An owned return copies the field,** through `copy_value` from `cgp::core::field::functions`. A
type that is not `Copy` fails at the trait with an `E0277`, which `cargo cgp check` reports as
`[CGP-E071]`. Return a borrow, or bound a parameter of the trait, as `trait HasScale<T: Copy>`.

### A field of another type

The first argument may be a borrow of another type in place of `self`. The getter then reads a
field of that type, and is called as `App::foo_bar(&foo)`:

```rust
#[cgp_auto_getter]
pub trait HasFooBar: HasFooType + HasBarType {
    fn foo_bar(foo: &Self::Foo) -> &Self::Bar;
}
```

A function that needs only the value reads it with
[`#[implicit(in foo)]`](../attributes/implicit.md#sources).

### An associated type

A trait with one method can have one associated type, which the field then decides. Callers use
the type without knowing it:

```rust
#[cgp_auto_getter]
pub trait HasName {
    type Name: Display;

    fn name(&self) -> &Self::Name;
}
```

The bound of the type means the same in the impl as in the trait. It may name any of these:

- the context, as `Self`
- a supertrait's type, as `Self::Error`
- a type that [`#[use_type]`](../attributes/use_type.md) imports
- a trait or a type with the name of the associated type, as `type Error: Error`

The method returns the type as `&Self::Name`, `&mut Self::Name`, `MRef<'_, Self::Name>`, or alone
when it is `Copy`. To choose the type by the wiring, take [`#[cgp_type]`](cgp_type.md).

### A tag argument

A second argument of the type `PhantomData<T>` is allowed. It has no part in the read, and lets a
caller choose a parameter of the trait, as `context.foo(PhantomData::<Tag>)`.

### Rejected methods

The macro refuses each of these with a message: a method that is `const`, `async`, or `unsafe`, or
that has parameters or a `where` clause of its own; one without a return type; a `self` by value;
any other argument; and an item that is neither a method nor the one associated type.

## Expansion

The macro emits the trait as it stands, and one impl with a bound for each method. For `HasName`
from *Purpose*:

```rust
impl<__Context__> HasName for __Context__
where
    __Context__: HasField<Symbol!("name"), Value = String>,
{
    fn name(&self) -> &str {
        AsRef::as_ref(HasField::get_field(self, PhantomData::<Symbol!("name")>))
    }
}
```

The read is a call by path, so a method `get_field` of the context's own cannot take its place.
The supertraits of the trait stand as a predicate before the fields.

An associated type becomes the parameter `__Type__` of the impl, which the field fixes:

```rust
impl<__Context__, __Type__> HasName for __Context__
where
    __Type__: Display,
    __Context__: HasField<Symbol!("name"), Value = __Type__>,
{
    type Name = __Type__;

    fn name(&self) -> &Self::Name {
        HasField::get_field(self, PhantomData::<Symbol!("name")>)
    }
}
```

## Known issues

These hold for [`#[cgp_getter]`](cgp_getter.md) too, which shares the parser:

- **A `&str` getter reads only a `String`.** Severity: medium. Confidence: confirmed. A `Box<str>`
  or a `&'static str` field serves an implicit argument `name: &str`, and not the getter.
  `Option<&str>` and `&mut str` are the same. The getter should read every type with `AsRef<str>`,
  as a `&[u8]` one reads every type with `AsRef<[u8]>`. Return `&Box<str>`, or implement the trait
  by hand. The macro also writes the name `String` as it is, so a `no_std` crate has to import
  `alloc::string::String`, or it gets an `E0425`. `parse_field_type_with` chooses the type.
- **A `&mut self` getter cannot return a shared `Option`.** Severity: low. Confidence: confirmed.
  `fn port(&mut self) -> Option<&u16>` fails with an `E0308`, "types differ in mutability", while
  the other shared returns work. Take `&self`, or return `Option<&mut u16>`.
  `GetterMethod::to_item_fn` converts by the receiver, and not by the return type.
- **Some spellings of an argument are refused or lost.** Severity: low. Confidence: confirmed.
  `self: &Self` and a tag of the type `core::marker::PhantomData<T>` are refused, so write `&self`
  and `PhantomData<T>`. A lifetime on the receiver, as `fn name(&'a self) -> &'a str`, does not
  reach the impl, which fails with "lifetime may not live long enough". Leave it out.

## Known limitations

The macros check only what their expansion needs. Some of these cases therefore compile, or fail
with an error that does not name the cause:

- **`&Path`, `&dyn Trait`, and every other unsized type than `str` and a slice.** No context can
  have the field. Return `&PathBuf` or `&Box<dyn Trait>`. In an `Option`, `&Path` fails at the
  trait with an `E0277`, and a slice or a trait object is refused with a message.
- **A borrow that the field holds,** as `fn origin(&self) -> &'static Origin`. Return
  `&&'static Origin`, or name the type by an alias.
- **An owned value of a type that is not `Copy`.** A getter never clones, so that a clone is
  visible where it happens. Return a borrow, and clone it at the call.
- **A second method beside an associated type, a second type, or one with parameters.** The type
  is inferred from one field. The macro refuses each with a message. Write a trait for each field.
- **An associated type in another place.** `&[Self::Item]` fails with an `E0207`, a first argument
  `&Self::Item` with an `E0220`, and a `where` clause or a supertrait that names the type with an
  `E0275`. Put a bound on the type itself, as `type Item: Clone`.
- **The attributes of a component.** `#[cgp_auto_getter]` accepts `#[prefix]`,
  `#[derive_delegate]`, `#[derive_dyn]`, and `#[derive_dispatch]`, and they have no effect, since
  it defines no component. Take `#[cgp_getter]` for the first two.
- **A default body.** `#[cgp_auto_getter]` accepts one and never uses it: a context without the
  field does not get the trait. Under `#[cgp_getter]`, [`UseDefault`](../providers/use_default.md)
  can take it.
- **`#[cfg]` on a method, an `unsafe trait`, and an `extern` method.** The impl does not repeat
  them, so rustc reports an `E0407`, an `E0200`, or an `E0053`.
