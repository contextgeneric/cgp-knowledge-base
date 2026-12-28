# `#[bounds(...)]`

`#[bounds(...)]` on a `pub` type of a [`#[cgp_module]`](../macros/cgp_module.md) declares the bounds
of the type's associated type, so every consumer that imports the type may use them.

## Purpose

A consumer that imports a module type plainly, as `#[use_type(Transfers.Amount)]`, sees an opaque
associated type, so it cannot clone the type even when its struct derives `Clone`.
`#[bounds(Clone)]` declares the bound on the trait, `type Amount: Clone;`, so every consumer may
clone it. The bound is a promise of the whole module: its impls require it, so a context whose
abstract types do not meet it loses every function of the module.

## Syntax

The attribute goes on a `pub` struct, enum, or type alias inside the module, and takes a
comma-separated list of bounds:

```rust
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
}
```

Several `#[bounds]` attributes on one type add their bounds in order.

## Syntax Grammar

The grammar covers the tokens inside `#[bounds(...)]`:

```ebnf
BoundsArgs -> TypeParamBound ( `,` TypeParamBound )* `,`?
```

`TypeParamBound` is Rust's bound, a trait or a lifetime. It may name a type that the module imports
with [`#[use_type]`](use_type.md), as `#[bounds(PartialEq<Currency>)]`.

## Expansion

The bounds go on the trait's associated type, as `type Wallet: Clone;`, and a predicate over the
type's value goes last on both impls, as `Wallet<Self>: Clone`. A type without abstract types takes
the predicate over itself, as `Marker: Clone`. A type with its own type parameters declares
`type Tagged<T>: Debug;` without an impl predicate, since `Tagged<Self, T>: Debug` would name `T`
outside its scope, so the impl must meet the bound for every `T`, and the type's own parameters
carry the bounds its derives need, as `pub struct Tagged<T: Debug>`. The macro removes the attribute
from the emitted item.

## Examples

A consumer clones the opaque type through the declared bound:

```rust
#[cgp_fn]
#[use_type(HasCurrencyType.Currency, Wallets.Wallet)]
pub fn twin_wallets(&self, #[implicit] currency: &Currency, cents: u64) -> (Wallet, Wallet) {
    let wallet = Self::new_wallet(currency.clone(), cents);
    (wallet.clone(), wallet)
}
```

Without the attribute, a consumer writes the bound itself, as `where Wallet: Clone`, which holds on
every context whose abstract types let the derive apply.

## Related constructs

`#[bounds(...)]` is specific to the types of a [`#[cgp_module]`](../macros/cgp_module.md). A plain
import with [`#[use_type]`](use_type.md) relies on it, and an
[open import](use_type.md#open-imports) needs it less, since it sees the struct itself.

## Known issues

These cases are rejected or worth recognizing:

- **On a function, or on a private module type,** the attribute is rejected, since neither has an
  associated type to carry the bounds.
- **The bound restricts the whole module:** a context that fails it loses every function, and the
  error names the context's type that fails the bound, such as `Opaque: Clone`, rather than the
  module type.
- **`#[cfg]` on a type with `#[bounds]`** leaves the predicate on the impls when the configuration
  is off, which is unsupported, since attributes on `where` predicates are unstable.

## Source

- Parsing: `parse_type_bounds` in
  [crates/macros/cgp-macro-core/src/types/cgp_module/attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_module/attributes.rs),
  and the rejections in `reject_item_attributes` in `checks.rs`.
- Emission: the associated type and its predicate in `assoc_type` in `item.rs`, and the removal of
  the attribute in `without_bounds_attribute` in `types.rs`.
- Implementation document:
  [implementation/entrypoints/cgp_module.md](../../implementation/entrypoints/cgp_module.md).
