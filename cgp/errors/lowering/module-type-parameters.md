# Module type parameter mismatch

A type of a [`#[cgp_module]`](../../reference/macros/cgp_module.md) does not use a parameter that
the macro gives it, lacks a bound that the parameter needs, or gets the wrong arguments from an
[open import](../../reference/attributes/use_type_open.md). The macros add no field, no bound, and
no check, so the compiler reports each mistake on the generated items. `cargo-cgp` keeps rustc's
errors here.

| Error on stable Rust | Mistake |
| --- | --- |
| `E0392`, "parameter `T` is never used", or `E0091` on `T` or `Context` | [an unused parameter](#an-unused-parameter) |
| `E0309`, an associated type "may not live long enough" | [a borrowed abstract type without its bound](#a-borrowed-abstract-type-without-its-bound) |
| `E0277`, "the size for values of type `Self` cannot be known" | [a private type over an unsized context](#a-private-type-over-an-unsized-context) |
| `E0107` on a name in `#[use_type]` | [wrong arguments in an open import](#wrong-arguments-in-an-open-import) |
| `E0107` on the name of an open type in a signature or a body, with an `E0277` | [arguments on the name of an open type](#arguments-on-the-name-of-an-open-type) |

A mistake at a place that uses a type of a module, such as an `E0308` or an `E0284`, is a
[module type use](module-type-uses.md).

The errors name items that the program did not write. A type `Tag` becomes the inner item
`tags_types::Tag`, over the abstract types, and the alias `Tag<Context>`, over the context.
[Module types](../../reference/macros/cgp_module.md#module-types) shows both, with the order of
their parameters.

## An unused parameter

In a module with [`#[generics]`](../../reference/attributes/generics.md), every type takes all
parameters of the module, whatever its body mentions, and its alias takes the context too:

```rust
#[cgp_module]
#[generics(T)]
#[use_type(HasCurrencyType.Currency)]
pub mod tags {
    use super::HasCurrencyType;

    pub struct Tag {
        pub currency: Currency, // the generated `Tag<Currency, T>` never uses `T`
    }
}
```

The error depends on the item that has the parameter:

- **`E0392` on `T` or `'a` in `#[generics]`:** a struct or an enum does not use it.
- **`E0091` on the type's name, about `Context`:** a struct or an enum mentions neither an
  abstract type nor `Self`, so its alias does not use the context. For a type alias, the caret is
  on the alias.
- **`E0091` on `T` in `#[generics]`:** a type alias of the module does not use it.

**Use each parameter in a field.** `PhantomData<T>` serves for a type, `PhantomData<&'a ()>` for a
lifetime, and `PhantomData<Self>` for the context. A const needs no field. A type alias has no
fields, so it names the context and each type parameter in its body, as
`(Currency, PhantomData<T>)`. It can leave out a lifetime. Move a type that should not take the
parameters into a module of its own.

## A borrowed abstract type without its bound

A type that holds `&'a Currency` needs the currency to live for `'a`. The impl of the module's
trait names the type over any context, and nothing states the bound there:

```rust
#[cgp_module]
#[generics('a)]
#[use_type(HasCurrencyType.Currency)]
pub mod views {
    use super::HasCurrencyType;

    pub struct View {
        pub currency: &'a Currency, // the impl needs `Currency: 'a`
    }
}
```

The `E0309` names `<__Context__ as HasCurrencyType>::Currency`, with the caret on `#[cgp_module]`,
a label on the `'a`, and on stable a note on the field. The `help:` proposes a `where` after the
attribute, `#[cgp_module] where …`, which is no Rust. `cargo-cgp` drops that `help:`.

**State the bound on the module,** as `#[uses(HasCurrencyType<Currency: 'a>)]` or
`#[extend_where(Currency: 'a)]`.
[Outlives bounds](../../reference/attributes/generics.md#outlives-bounds) compares the two. A
definition that opens the type fails in the same way under its own attribute, and repeats the
bound. A plain import needs none.

## A private type over an unsized context

The signature of a private function stands in a private trait of the module, where the context may
be unsized. A private type that mentions `Self` takes the context as a parameter, which has to be
sized:

```rust
#[cgp_module]
pub mod holders {
    use core::marker::PhantomData;

    struct Holder {
        context: PhantomData<Self>, // the generated `Holder<__Context__>` needs a sized context
    }

    fn take(holder: Holder) -> u8 { // needs `where Self: Sized`
        let _ = holder;
        1
    }
}
```

The `E0277` has its caret on `#[cgp_module]`, and a note on the type's name says that `Holder`
requires the bound. A type that holds a `Holder` fails too. A `pub` type and a function's body do
not: the signature names a `pub` type through the trait, and the body stands in the impl, where
the context is sized.

**Follow the first `help:`,** which adds `where Self: Sized` to the function. `#[extend(Sized)]`
on the module does it for all functions. The second `help:`, `struct Holder: ?Sized`, is no Rust.

## Wrong arguments in an open import

An open import sets the associated type equal to the module's alias.
[The alias takes](../../reference/attributes/use_type_open.md#the-arguments-of-the-alias) the
arguments of the trait's path and those of the name. The import cannot see the module, so a wrong
count reaches the compiler. Here the module `tags` has `#[generics(T = u8)]` and a type
`Tagged<V>`:

```rust
#[cgp_fn]
#[use_type(Tags.{open Tagged<u32>})] // the alias takes `Context`, `T`, and `V`
pub fn value_of(&self, tagged: Tagged) -> u32 {
    let Tagged { value, .. } = tagged;
    value
}
```

The `E0107` stands on the name in the import, and again on each literal and pattern of the type.
The one on the import is the one to fix. Its text tells the mistakes apart:

| `E0107` | Mistake | Write |
| --- | --- | --- |
| "type alias takes 3 generic arguments but 2 generic arguments were supplied", with the note "`Context`, `T`, `V`" | an argument that a default of the module would fill, for a type with parameters of its own | the argument on the trait, as `Tags<u8>.{open Tagged<u32>}` |
| "struct takes 0 generic arguments but 1 generic argument was supplied" | a type that mentions neither an abstract type nor `Self`, in a module without `#[generics]`, and so has no alias | the type's name, without an import |
| "missing generics for associated type" | no argument for a type with parameters of its own | the argument on the name, as `open Tagged<u32>` |
| "associated type takes 0 lifetime arguments", or "0 generic arguments" | an argument that the type does not take | the name without it |

rustc's `help:` for the omitted default is wrong on each of its errors. On the import it adds the
argument to the name, as `Tagged<u32, V>`, where it fails again, and on a pattern it leaves out the
comma too, as `Tagged<u32V>`.
[The import's limitations](../../reference/attributes/use_type_open.md#known-limitations) say why
the default does not count.

## Arguments on the name of an open type

The import gives the type its arguments once, and the bare name stands for the result. A name with
arguments of its own is the alias, whose first parameter is the context:

```rust
#[cgp_fn]
#[use_type(Tags<u8>.{open Tagged<u32>})]
pub fn value_of(&self, tagged: Tagged<u32>) -> u32 { // the import makes this `Tagged`
    let Tagged { value, .. } = tagged;
    value
}
```

The `E0107` reads "type alias takes 3 generic arguments but 1 generic argument was supplied". The
`u32` stands in the place of the context, so `E0277` errors follow, which ask `u32` for the
abstract type, as `` `u32: DelegateComponent<CurrencyTypeProviderComponent>` ``.

**Write the name bare,** as `tagged: Tagged`, in signatures and in bodies.
