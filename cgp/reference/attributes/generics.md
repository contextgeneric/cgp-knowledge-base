# `#[generics(...)]`

`#[generics(...)]` gives the trait of a [`#[cgp_module]`](../macros/cgp_module.md) lifetime, type,
and const parameters, which every function and type of the module may name.

## Purpose

A parameter of one function belongs to its method, and another function of the module cannot name
it. `#[generics]` declares a parameter for the whole module. A context then implements the trait
once for each argument, as `Pairs<u8>` and `Pairs<String>`. Use it when a type of the module and
the functions around it share a type that is not an abstract type of the context, or when a type
borrows.

## Syntax

The attribute stands on the module, and takes the parameters with their bounds and defaults:

```rust
#[cgp_type]
pub trait HasCurrencyType {
    type Currency;
}

#[cgp_module]
#[use_type(HasCurrencyType.Currency)]
#[generics(T: PartialEq = u8)]
pub mod pairs {
    use super::HasCurrencyType;

    pub struct Pair {
        pub currency: Currency,
        pub tag: T,
    }

    pub fn pair(currency: Currency, tag: T) -> Pair {
        Pair { currency, tag }
    }

    pub fn same_tag(first: &Pair, second: &Pair) -> bool {
        first.tag == second.tag
    }
}
```

- **The functions and types name the parameter bare,** as `T`, and a type of the module keeps its
  bare name too, as `Pair`.
- **A caller names the trait with its arguments,** as
  `<App as Pairs<u8>>::pair("EUR".to_owned(), 7)`, where the compiler cannot infer them. The type
  is `Pair<App, u8>` there.
- **An import gives the arguments to the trait,** as `Pairs<u8>.Pair` or,
  [open](use_type_open.md#the-arguments-of-the-alias), `Pairs<u8>.{open Pair}`.
- **Several attributes** add their parameters in order. A `where` clause is refused, so write each
  bound at its parameter.
- **A name that has another meaning in the module** is refused, as
  [the module's reference](../macros/cgp_module.md#rejected-modules) lists.

## Syntax Grammar

The grammar covers the argument of the attribute:

```ebnf
GenericsArgs -> ( GenericParam ( `,` GenericParam )* `,`? )?
```

`GenericParam` is a
[generic parameter of Rust](https://doc.rust-lang.org/reference/items/generics.html): a lifetime,
a type, or a const, with its bounds and its default.

## Types of the module

Every type of the module takes the context and every parameter, whether it uses them or not. The
[order](../macros/cgp_module.md#the-order-of-the-parameters) puts lifetimes first, as
`Tag<'a, App, u8, 3>`. The author holds what a type does not use in a `PhantomData`, since the
macro adds no field:

| Not used | Write | Without it |
| --- | --- | --- |
| a type parameter `T` | `PhantomData<T>` | `E0392` on `T`, "type parameter `T` is never used" |
| the context, in a type that names neither `Self` nor an abstract type of it | `PhantomData<Self>` | `E0091` on the type's name, "type parameter `Context` is never used" |
| a lifetime `'a` | `PhantomData<&'a ()>` | `E0392`, "lifetime parameter `'a` is never used" |
| a const | nothing | – |

A marker then reads `pub struct Marker(pub PhantomData<(Self, T)>);`. A type alias has no fields,
so its body has to name the context and every type parameter. Put a type that should not take the
parameters into a module without them.

The alias of a type keeps the defaults, as `Pair<Context, T = u8>`. When the type has parameters
of its own, it has none, since Rust wants a parameter with a default last.

### Outlives bounds

A type that borrows an abstract type needs to know that the type lives long enough. The module
states the bound, here with `#[uses]`:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency)]
#[generics('a, T, const N: usize = 3)]
#[uses(HasCurrencyType<Currency: 'a>)]
pub mod tags {
    use super::HasCurrencyType;
    use core::marker::PhantomData;

    pub struct Tag {
        pub currency: &'a Currency,
        pub tag: T,
        pub codes: [u8; N],
        pub context: PhantomData<Self>,
    }

    pub fn make_tag(currency: &'a Currency, tag: T) -> Tag {
        Tag { currency, tag, codes: [0; N], context: PhantomData }
    }
}
```

- **`#[uses(HasCurrencyType<Currency: 'a>)]`** puts the bound on the impls.
- **`#[extend_where(Currency: 'a)]`** puts it on the trait too, so every user of the trait has to
  state it.

Without the bound, the module fails with an `E0309`, "the associated type
`<__Context__ as HasCurrencyType>::Currency` may not live long enough". A definition that opens
such a type [repeats the bound](use_type_open.md#lifetimes).

## Expansion

The parameters go to the module's traits with their bounds and defaults, and to the impls without
the defaults, as `impl<'a, __Context__, T, const N: usize> Tags<'a, T, N> for __Context__`.

## Known limitations

- **The macro does not add an outlives bound.** A bound for each type and lifetime would also bind
  those that no type borrows.
- **A default does not fill the argument of a type with parameters of its own.**
  `Tags.{open Tagged<V>}` beside `#[generics(T = u8)]` fails with an `E0107`. Write
  `Tags<u8>.{open Tagged<V>}`, as [open imports](use_type_open.md#known-limitations) explain.
