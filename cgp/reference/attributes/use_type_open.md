# Open imports in `#[use_type]`

An open import, as `#[use_type(Transfers.{open Amount})]`, lets a definition build, match, and read
a struct or enum that a [`#[cgp_module]`](../macros/cgp_module.md) declares, under its bare name.

## Purpose

A module's public type is an associated type of the module's trait. A plain import with
[`#[use_type]`](use_type.md), as `Transfers.Amount`, therefore gives an opaque type, which only the
module's functions build and read. An open import also tells the compiler which struct stands behind
the type. Take it when the code outside the module writes a literal, a pattern, or a field access.
[Importing abstract types](../../guides/importing-abstract-types.md#import-a-module-type-plain-or-open)
compares the two forms.

The examples use this module:

```rust
#[cgp_type]
pub trait HasCurrencyType {
    type Currency;
}

#[cgp_module]
#[use_type(HasCurrencyType.Currency)]
pub mod transfers {
    use super::HasCurrencyType;

    pub struct Amount {
        pub currency: Currency,
        pub cents: u64,
    }

    pub enum Outcome {
        Held { amount: Amount },
        Done(Amount),
    }

    pub struct Pair(pub Amount, pub Amount);
}
```

## Syntax

`open` stands before the name in a braced list, as [the grammar](use_type.md#syntax-grammar) of
`#[use_type]` gives it:

- **A rename:** `Transfers.{open Amount as Money}`.
- **A foreign context:** `Transfers.{open Amount} in Bank`.
- **A module with [`#[generics]`](generics.md):** `Tags<u8>.{open Tag}`, with the arguments on the
  trait.
- **A type with parameters of its own:** `Tags<u8>.{open Tagged<V>}`, with one argument for each. An
  argument is a concrete type, a parameter of the importing definition, or another import, as in
  `HasCurrencyType.Currency, Tags.{open Tagged<Currency>}`.

An open import works on `#[cgp_fn]`, `#[cgp_impl]`, `#[cgp_module]`, and `#[cgp_builder]`, as
[the table of hosts](use_type.md#hosts) says. These uses are rejected or fail:

- **With a pin,** as `{open Amount = T}`, since the import is a pin already:
  ``an open import pins the type to the module's alias; remove the `= ...` ``.
- **Arguments on a plain import,** as `{Tagged<u8>}`:
  `a plain import cannot name a generic associated type; open it, …`.
- **A binding or a bound among the arguments,** as `{open Tagged<Item = u8>}`:
  ``associated bindings (`Name = ...`) are not allowed in type arguments``.
- **An alias that is out of scope.** The struct is reached through an alias of its name beside the
  trait. A definition that imports only `Transfers` fails with an `E0425`, "cannot find type
  `Amount`", on a bound that nobody wrote. Import both, as `use crate::{Amount, Transfers};`, or
  name the trait by its path, as `ledger::Transfers.{open Amount}`, which finds the alias at
  `ledger::Amount`.

## Expansion

The import pins the associated type to the module's alias, and rewrites the expressions and patterns
that name it:

```rust
#[cgp_fn]
#[use_type(HasCurrencyType.Currency, Transfers.{open Amount, open Outcome, open Pair})]
pub fn settle(&self, outcome: Outcome, pair: Pair) -> (Amount, Pair) {
    let Pair(first, second) = pair;
    match outcome {
        Outcome::Held { amount: Amount { currency, cents } } => {
            (Amount { currency, cents }, Pair(second, first))
        }
        Outcome::Done(amount) => (amount, Pair(first, second)),
    }
}
```

The impl gets the bound
`Self: Transfers<Amount = Amount<Self>, Outcome = Outcome<Self>, Pair = Pair<Self>>`. A name in the
position of a type becomes `<Self as Transfers>::Amount`, as under a plain import. In the body, the
names reach the alias with its arguments:

| Written | Becomes |
| --- | --- |
| `Amount { .. }`, as an expression or a pattern | `Amount::<Self> { .. }` |
| `Outcome::Held { .. }`, `Outcome::Done(x)` | `Outcome::<Self>::Held { .. }`, `Outcome::<Self>::Done(x)` |
| `Pair(a, b)`, called or matched | `Pair::<Self> { 0: a, 1: b }`, since Rust cannot call or match a tuple struct through an alias |

A `..` at the end of a tuple pattern stays. The macro cannot see the module, so it takes a call or a
tuple pattern of the name alone for a tuple struct, and a longer path for a variant.

### The arguments of the alias

The alias takes the lifetimes of the trait's path, then the context, then the other arguments of the
trait's path, and then the arguments of the name:

| Written | Pin | Struct expression |
| --- | --- | --- |
| `Tags<u8, bool>.{open Tag}` | `Self: Tags<u8, bool, Tag = Tag<Self, u8, bool>>` | `Tag::<Self, u8, bool> { .. }` |
| `Tags<u8>.{open Tagged<V>}` | `Self: Tags<u8, Tagged<V> = Tagged<Self, u8, V>>` | `Tagged::<Self, u8, V> { .. }` |
| `Tags<u8>.{open Tag} in Bank` | `Bank: Tags<u8, Tag = Tag<Bank, u8>>` | `Tag::<Bank, u8> { .. }` |
| `Tags<'a, u8, 3>.{open Tag}` | `Self: Tags<'a, u8, 3, Tag = Tag<'a, Self, u8, 3>>` | `Tag::<'a, Self, u8, 3> { .. }` |

A rename changes only the name in the definition: `{open Tagged<V> as Bytes}` turns `Bytes { .. }`
into `Tagged::<Self, u8, V> { .. }`.

### Lifetimes

A lifetime in the trait's path is a lifetime of the `#[cgp_fn]`'s function, or `'static`. One from
[`#[impl_generics]`](impl_generics.md) fails with an `E0261`, since the signature on the trait names
it too.

When the type borrows an abstract type, the definition repeats the outlives bound of the module,
because a bound on the module's impl does not reach another impl:

```rust
#[cgp_module]
#[generics('a, T, const N: usize)]
#[use_type(HasCurrencyType.Currency)]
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
}

#[cgp_fn]
#[use_type(HasCurrencyType.Currency, Tags<'a, u8, 3>.{open Tag})]
#[uses(HasCurrencyType<Currency: 'a>)]
pub fn read_tag<'a>(&self, currency: &'a Currency) -> u8 {
    let Tag { tag, .. } = Tag { currency, tag: 7, codes: [1, 2, 3], context: PhantomData };
    tag
}
```

`context` is an ordinary field of `Tag`, which [`#[generics]`](generics.md) asks for, and not one
that the import adds.

## Known limitations

- **A name inside a macro call is not rewritten.** `matches!(o, Outcome::Done(_))` and
  `vec![Amount { .. }]` fail with an `E0284`, "type annotations needed". The body of a macro is
  only tokens, as [the import's own limitation](use_type.md#known-limitations) says. Write the
  arguments there, as `Outcome::<Self>::Done(_)`, `Amount::<Self> { .. }`, or
  `Pair::<Self> { 0: a, 1: b }` for a tuple struct. [Module type
  use](../../errors/lowering/module-type-uses.md#a-type-without-its-context) shows the error.
- **A type without abstract types cannot be opened.** It has no alias over the context, so the pin
  fails with an `E0107`, "struct takes 0 generic arguments". Name the type directly.
- **A default does not fill an argument for a type with parameters of its own.** Beside
  `#[generics(T = u8)]`, `Tags.{open Tagged<V>}` fails with an `E0107`. Rust wants a parameter with
  a default last, so the alias of such a type has none, and the import cannot see the module. Write
  the argument, as `Tags<u8>.{open Tagged<V>}`. `Tags.{open Tag}` works.
- **A tuple pattern cannot skip its first fields.** `Pair(.., b)` fails with an `E0532`, since the
  number of fields is in the module. Write `Pair(_, b)`.
- **An argument of an opened tuple struct cannot have an attribute.** `Pair(a, #[allow(unused)] b)`
  fails with an `E0658`, since the argument becomes the value of a field. Put the attribute on the
  whole call where that is enough.
