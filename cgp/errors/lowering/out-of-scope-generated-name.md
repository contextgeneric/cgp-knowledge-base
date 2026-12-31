# Out-of-scope generated name

A macro moves a name that the program wrote to a place where the name means nothing, or something
else. The compiler rejects it before it checks any bound, with "cannot find type" (`E0425` or
`E0433`), "cannot find trait" (`E0405`), or "expected trait" (`E0404`). The caret is on the name,
and nothing says that a macro moved it. `cargo-cgp` leaves these errors as they are.

| Error on stable Rust | Mistake |
| --- | --- |
| `E0433` on `Db::Row`, or `E0425` on a bare `Db` | [a parameter of the impl in a signature](#a-parameter-of-the-impl-in-a-signature) |
| `E0404`, "expected trait, found type parameter" | [a type named like its bound](#a-type-named-like-its-bound) |
| `E0433`, "use of undeclared type `Box`" | [`Box` in a `no_std` crate](#box-in-a-no_std-crate) |
| `E0425` in the turbofish of a magic method | [a turbofish type that a body declares](#a-turbofish-type-declared-in-a-handle_error-body) |
| `E0405` in an attribute of a module, or `E0425` with `E0422` in an open import | [a trait or an alias that is not imported](#a-cgp_modules-attribute-trait-or-an-open-imports-alias) |

An `E0425` on a `…Component` is no case of this class. It is a
[wrong component half](wrong-component-half.md), or an
[unresolved wiring name](../wiring/unresolved-wiring-name.md).

## A parameter of the impl in a signature

[`#[impl_generics]`](../../reference/attributes/impl_generics.md) adds a parameter to the
generated impl alone. A signature that names it stands on the trait too, which does not have it:

```rust
#[cgp_fn]
#[impl_generics(Db: Database)]
pub fn fetch_row(&self, #[implicit] database: &Pool<Db>) -> Db::Row {
    todo!() // `Db` is in scope in the impl, but the trait declares no `Db`
}
```

`&Pool<Db>` is fine, since an implicit argument leaves the signature. A return type and an
ordinary argument stay in it. [The part before a `::`](../rust-codes.md#names-that-do-not-resolve)
gives an `E0433`, "use of undeclared type `Db`", and a name alone an `E0425`, "not found in this
scope"
([`impl_generics_in_signature`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/impl_generics_in_signature.rs)).

**Make the type an [abstract type](../../concepts/abstract-types.md)** with
[`#[cgp_type]`](../../reference/macros/cgp_type.md), and import it with
[`#[use_type]`](../../reference/attributes/use_type.md). The context then fixes it, and every
signature can name it. Or keep the type out of the signature.
[Naming a type dependency](../../guides/naming-a-type-dependency.md) helps to choose.

## A type named like its bound

The impl that [`#[blanket_trait]`](../../reference/macros/blanket_trait.md) writes has a parameter
with the name of the trait's associated type. It hides a trait of that name in the bound:

```rust
use std::error::Error;

use cgp::core::macros::blanket_trait;

pub trait HasCauseType {
    type Cause;
}

#[blanket_trait]
pub trait HasError: HasCauseType<Cause = Self::Error> {
    type Error: Error; // in the generated impl, the bound names the impl's parameter
}
```

The `E0404` reads "expected trait, found type parameter `Error`", although the program wrote no
type parameter, and the trait alone would compile.

**Write the bound by its path,** as `type Error: std::error::Error`, or name the two apart.
`#[cgp_type]`, `#[cgp_getter]`, and `#[cgp_auto_getter]` accept such a type, since their impls name
the parameter `__Type__`.

## `Box` in a `no_std` crate

[`#[derive(CgpVariant)]`](../../reference/derives/derive_cgp_variant.md), `CgpData` on an enum,
and [`#[derive(ExtractField)]`](../../reference/derives/derive_extract_field.md) write a bare
`Box` for a variant without fields. `cgp` links no `alloc`, so the name resolves where the derive
is used. The prelude of `std` has it, and a `no_std` crate has to import it:

```rust
#![no_std]

extern crate std; // links std, but without its prelude

use cgp::prelude::*;

#[derive(CgpVariant)]
pub enum Status {
    Active(u64),
    Closed, // `Box::leak(Box::new(Nil))` for this variant
}
```

The caret is on the variant, and the `help:` is the fix: **`use std::boxed::Box;`,** or the same
from `alloc`. The `Box` never allocates, since `Nil` has no size. Without it, a `&mut Nil` for the
mutable extractor would need `unsafe` code.

## A turbofish type declared in a `#[handle_error]` body

[`#[handle_error]`](../../reference/attributes/handle_error.md) turns the turbofish of
`.raise_error::<E>()` into a bound on the generated impl, where a type of the body is out of
scope:

```rust
#[cgp_fn]
#[handle_error]
pub fn check_code(&self, code: u32) -> Result<u32, Error> {
    #[derive(Debug)]
    struct CodeError(u32);

    let result: Result<u32, CodeError> = Err(CodeError(code));
    result.raise_error::<CodeError>() // the bound names `CodeError` outside the body
}
```

The error says that `CodeError` is not found, a few lines below its declaration. **Declare or
import the type in the module.** The attribute's
[known limitations](../../reference/attributes/handle_error.md#known-limitations) have the reason,
and the other types that fail in this way.

## A `#[cgp_module]`'s attribute trait or an open import's alias

Two names resolve in another scope than their place suggests:

- **An attribute of a [`#[cgp_module]`](../../reference/macros/cgp_module.md)** resolves inside
  the module, where its traits and impls are. A `#[use_type(HasCurrencyType.Currency)]` gives an
  `E0405` when the module's body does not import `HasCurrencyType`. **Import the trait in the
  body,** as `use super::HasCurrencyType;`.
- **An [open import](../../reference/attributes/use_type_open.md)** names the module's alias at
  the trait's path. An item that imports the trait and not the alias gets an `E0425` and an
  `E0422` on the opened name. **Import the alias beside the trait.** rustc suggests two paths, as
  `crate::ledger::Amount` and `crate::ledger::amounts_types::Amount`. The first is the alias. The
  second is the struct behind it, which takes no context. With it, a function that builds the type
  fails, and one that only names it compiles and is missing on every context.
