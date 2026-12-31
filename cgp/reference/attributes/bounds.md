# `#[bounds(...)]`

`#[bounds(...)]` on a `pub` type of a [`#[cgp_module]`](../macros/cgp_module.md) declares bounds
that every user of the type may rely on, as `#[bounds(Clone)]`.

## Purpose

A definition that imports a type of a module plainly, as `#[use_type(Wallets.Wallet)]`, sees an
opaque associated type. It cannot clone the type even when the struct derives `Clone`. The
attribute puts the bound on the trait, as `type Wallet: Clone;`, and each such definition may then
clone it.

The bound is a promise of the whole module. A context whose abstract types do not meet it loses
every function of the module, and the error names the abstract type, as `Opaque: Clone`, and not
the type of the module. Without the attribute, a definition can state the bound for itself, as
`where Wallet: Clone`, and other contexts keep the module.

## Syntax

The attribute goes on a `pub` struct, enum, or type alias, and takes a list with commas:

```rust
#[cgp_type]
pub trait HasCurrencyType {
    type Currency;
}

#[cgp_module]
#[use_type(HasCurrencyType.Currency)]
pub mod wallets {
    use super::HasCurrencyType;

    #[bounds(Clone)]
    #[derive(Clone)]
    pub struct Wallet {
        pub currency: Currency,
        pub cents: u64,
    }

    pub fn new_wallet(currency: Currency, cents: u64) -> Wallet {
        Wallet { currency, cents }
    }
}
```

- **The type has to meet the bound,** here through its derive. The attribute declares, and
  implements nothing.
- **A bound is a trait or a lifetime.** A `+` is refused with ``expected `,` ``, and `?Sized` is
  refused by the compiler. Several attributes on one type add their bounds.
- **A bound may name an import or a type of the module,** as `#[bounds(PartialEq<Currency>)]` or
  `#[bounds(PartialEq<Quote>)]`. A definition that imports both types plainly can then compare
  them. A private type of the module is refused by the compiler there (`E0446`).
- **On a function or a private type,** the attribute is refused, since neither has an associated
  type.
- **A type with parameters of its own** has to meet the bound for every argument. So the parameter
  carries what the derive needs, as `pub struct Tagged<T: Debug>` under `#[bounds(Debug)]`.
  Without it, the module fails with an `E0277` for `T: Debug`.

## Syntax Grammar

The grammar covers the argument of the attribute:

```ebnf
BoundsArgs -> ( TypeParamBound ( `,` TypeParamBound )* `,`? )?
```

`TypeParamBound` is a [bound of Rust](https://doc.rust-lang.org/reference/trait-bounds.html). An
empty list declares nothing.

## Expansion

The bounds go to the associated type, as `type Wallet: Clone;`. A type of the module in a bound
becomes its associated type, as `PartialEq<Self::Quote>`. The impls of the module get a predicate
on the type, as `Wallet<Self>: Clone`. For a type with parameters of its own, the impls get no
predicate, since the parameter does not exist there.

## Examples

A function clones the opaque type through the declared bound:

```rust
#[cgp_fn]
#[use_type(HasCurrencyType.Currency, Wallets.Wallet)]
pub fn twin_wallets(&self, currency: Currency, cents: u64) -> (Wallet, Wallet) {
    let wallet = Self::new_wallet(currency, cents);
    (wallet.clone(), wallet)
}
```

An [open import](use_type_open.md) needs the attribute less, since it sees the struct with its
derives.

## Known limitations

- **A type with `#[bounds]` cannot be switched off by `#[cfg]`.** The predicate on the impls then
  names a type that is gone (`E0425`), as
  [the module's limitation](../macros/cgp_module.md#known-limitations) says.
