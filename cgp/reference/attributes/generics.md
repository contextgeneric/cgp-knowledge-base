# `#[generics(...)]`

`#[generics(...)]` gives the traits a [`#[cgp_module]`](../macros/cgp_module.md) generates type
parameters of their own, which the module's functions and types may name.

## Purpose

A module's traits take no parameters by default: a function's own generics stay on its method, as on
any trait method. `#[generics(...)]` adds parameters that the whole module shares, such as the tag
of a module that every context instantiates per tag. Both traits and both impls take them, and every
module type of the module takes the context and every parameter, so each type's alias takes the
same arguments as the trait, after the context.

## Syntax

The attribute is written beside `#[cgp_module]` and takes a comma-separated list of type parameters,
each with optional inline bounds and an optional default:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency)]
#[generics(T: Clone + Debug + PartialEq = u8)]
pub mod pairs {
    use super::HasCurrencyType;
    use core::fmt::Debug;

    #[derive(Clone, Debug, PartialEq)]
    pub struct Pair {
        pub currency: Currency,
        pub tag: T,
    }

    pub fn pair(currency: Currency, tag: T) -> Pair {
        Pair { currency, tag }
    }
}
```

Several `#[generics]` attributes on one module add their parameters in order.

## Syntax Grammar

The grammar covers the tokens inside `#[generics(...)]`:

```ebnf
GenericsArgs -> TypeParam ( `,` TypeParam )* `,`?
```

`TypeParam` is Rust's type parameter, with its bounds and default. The parser reads Rust's
`GenericParam`, and the module rejects a lifetime or a const parameter with
`` `#[generics]` takes type parameters; a lifetime or const parameter is not supported yet ``.

## Expansion

The parameters go on both traits, with their defaults, and on both impls after `__Context__`,
without their defaults, which an impl rejects. Every module type of the module takes every parameter
after its abstract types, so `Pair` becomes `__Pair<Currency, T>`, and its alias takes them after
`Context`, as `Pair<Context, T = u8>`, keeping the defaults when the type has no type or const
parameters of its own. Inside the module, a `pub` type is named `Self::Pair`, as in a module without
generics, and a private type's form over `Self` names every module generic after `Self`, as
`Mismatch<Self, T>`.

A type that does not use every parameter, or does not name the context, holds the rest in
`PhantomData`, as `pub struct Wrapper { pub inner: T, pub context: PhantomData<Self> }`, where
`Self` stands for the context; the macro adds no field, and a missing one fails with `E0392` or
`E0091`, as [`#[cgp_module]`](../macros/cgp_module.md#module-types) describes. A type that should
not take every parameter belongs in a module without them.

## Examples

A context implements the trait once per tag, and a consumer names the instantiation it needs:

```rust
let pair = <App as Pairs<u8>>::pair("EUR".into(), 7);
```

## Related constructs

`#[generics(...)]` is specific to [`#[cgp_module]`](../macros/cgp_module.md). A function's own
generics stay on its method, and [`#[impl_generics]`](impl_generics.md) adds parameters to the impls
alone. A module type is imported through the trait's instantiation, as `Pairs<u8>.Pair` with
[`#[use_type]`](use_type.md), or opened, as `Pairs<u8>.{open Pair}`, whose pin passes the trait's
arguments to the alias after the context.

## Known issues

These cases are unsupported or left to the compiler:

- **A lifetime or a const parameter is rejected,** since a module type that used one would need it
  as a parameter of its own, which the inference, reading only type paths, does not give it.
- **A module type named like a parameter, or with a type parameter named like one,** is rejected,
  and so is a parameter named `Context`, which the module types' aliases declare beside it.
- **An open import that omits a defaulted argument** of a type with type or const parameters of its
  own, as `Tags.{open Tagged<V>}` beside `#[generics(T = u8)]`, fails with `E0107` on the pin, since
  the pin passes only the trait arguments the import writes, and that type's alias keeps no default;
  write the argument, as `Tags<u8>.{open Tagged<V>}`.

## Source

- Parsing: `ModuleAttributes` in
  [crates/macros/cgp-macro-core/src/types/cgp_module/attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_module/attributes.rs),
  and the rejection `reject_non_type_generics` in `checks.rs`.
- Placement: `ItemCgpModule::preprocess` in `item.rs` builds the traits' generics and the impls'
  generics without defaults; `capture_module_generics` in `params.rs` gives every capturing type
  every module generic, and `context_alias` in `types.rs` declares them with their defaults.
- Implementation document:
  [implementation/entrypoints/cgp_module.md](../../implementation/entrypoints/cgp_module.md).
