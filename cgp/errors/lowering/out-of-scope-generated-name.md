# Out-of-scope generated name

An `#[impl_generics]` parameter is named in the trait's own signature, where the generated trait
cannot see it, so the compiler rejects the generated code with `E0433` "cannot find type".

## What triggers it

This class is a *lowering* failure: the name the author wrote is real and the construct they used is
real, but the two do not meet, because the macro placed the name where it cannot resolve. It is not
a wiring mistake: the failure precedes any trait solving, so no `IsProviderFor` or
`DelegateComponent` frame appears anywhere in the output.

[`#[impl_generics]`](../../reference/attributes/impl_generics.md) adds a generic parameter to the
generated *impl* alone, which is what lets a context supply the type implicitly through the type of
a field, with no parameter on the trait for a caller to thread. The generated trait therefore does
not carry it, so a signature that names it refers to nothing:

```rust
#[cgp_fn]
#[impl_generics(Db: Database)]
pub fn fetch_row(&self, #[implicit] database: &Pool<Db>) -> Db::Row {
    todo!() // `Db` is in scope in the impl, but the trait declares no `Db`
}
```

The `&Pool<Db>` annotation is fine: that parameter is stripped from the signature and becomes a
`HasField` bound on the impl, where `Db` *is* in scope, while the `Db::Row` return type is not,
because the return type stays on the trait. The same holds for an explicit (non-implicit) parameter,
and for any other position that survives into the trait.

This is an acceptable failure CGP defers to the compiler, because the macro cannot second-guess
which of two things the author meant: promoting the type to an abstract type so it can be named, or
keeping it out of the signature so it need not be. The choice between those is the subject of
[naming a type dependency](../../guides/naming-a-type-dependency.md), and this diagnostic is the
condition that forces it.

## The raw diagnostic

This section describes plain `cargo check`, which for this class is also what the tool prints. This is
a **surfaced** class with a short diagnostic: one [`E0433`](../error_codes/e0433.md) "cannot find type `Db` in this
scope" carrying the trailing label `use of undeclared type`, with no note chain and no CGP
scaffolding, because the failure is caught during name resolution before any bound is evaluated.

The caret lands on the offending segment of the return type in the author's own signature (the code
to change) rather than on the `#[impl_generics]` attribute that scoped the parameter.

One adjacent code is worth knowing, because a grep for `E0433` will not find it. A bare name the
compiler looked up with no path context is reported as [`E0425`](../error_codes/e0425.md) instead,
with the same "cannot find type" headline but the bare label `not found in this scope`. In CGP that
is most often a generated `…Component` marker a `#[cgp_impl]` header derived, where the caret sits on
the trait's name in the header: from a trait that is not a provider trait, a
[wrong component half](wrong-component-half.md), or from a provider trait whose key the module does
not import, an [unresolved wiring name](../wiring/unresolved-wiring-name.md).

## Where the root cause is

The root cause is **present and is the entire diagnostic**: the message names the unresolved type
and the caret points at where it could not be resolved. Nothing is suppressed and there is no
cascade to wade through.

The message never says which construct introduced the name, but the caret is inside the definition
that carries the attribute, so a reader who knows `#[impl_generics]` scopes its parameter to the impl
has the answer.

## How cargo-cgp presents it

`cargo-cgp` passes this class through unchanged. It is a name-resolution error, so the
[typed resolver](../../../cargo-cgp/implementation/typed-resolution/overview.md) has no obligation to
trace, and the pass-through has `acceptable` quality: the caret is on the author's own token and the
message names what is missing.

## Resolving it

The parameter is the wrong construct for a type the signature names. Promote the type to an
[abstract type](../../concepts/abstract-types.md) with
[`#[cgp_type]`](../../reference/macros/cgp_type.md) and import it with
[`#[use_type]`](../../reference/attributes/use_type.md), so it is determined by the context and
nameable everywhere, or, when the type genuinely need not be named, keep `#[impl_generics]` and take
the value through an implicit argument instead of returning it.

## The shadowed abstract type

A related failure has the opposite cause: the name resolves, but to the wrong thing. Giving an
abstract type the same name as the trait that bounds it makes the bound resolve to the associated
type being declared rather than to the trait in scope:

```rust
#[cgp_type]
pub trait HasDatabaseType {
    type Database: Database; // the bound resolves to this very associated type
}
```

The compiler reports [`E0404`](../error_codes/e0404.md) "expected trait, found type parameter
`Database`", a type *parameter*, because `#[cgp_type]`'s expansion carries the associated type into
that position, with a "you might have meant to refer to this trait" note pointing at the real trait
and a "found this type parameter" label under the declaration. Both halves of the collision are
named, so the diagnostic is self-explanatory once read; the trap is only that the declaration reads
naturally to an author thinking "the abstract type `Database`, which implements `Database`". The fix
is to name them apart, which is why an abstract database type reads better as `Db`. This is not a
CGP defect (the collision is ordinary Rust name resolution) but it is easy to walk into when naming
an abstract type after the concrete trait it abstracts over.

## `Box` in a `no_std` crate

The third shape is a name the expansion deliberately leaves to the caller. The variant derives
([`#[derive(CgpVariant)]`](../../reference/derives/derive_cgp_variant.md), `CgpData` on an enum, and
[`#[derive(ExtractField)]`](../../reference/derives/derive_extract_field.md)) give a variant with no
fields the payload `Nil`, and the mutable extractor needs a `&mut Nil` for it. Rust does not promote
`&mut Nil` to a constant, so the expansion builds it with `Box::leak(Box::new(Nil))`, which never
allocates because `Nil` is zero-sized. `cgp` links no `alloc`, so the expansion writes `Box` bare,
resolved where the derive is used. A `std` crate has it in the prelude; a `no_std` crate that has
not imported it does not:

```rust
#![no_std]

extern crate std; // links std, but without its prelude

use cgp::prelude::*;

#[derive(CgpVariant)]
pub enum Status {
    Active(u64),
    Closed, // the mutable extractor's `Box::leak(Box::new(Nil))` for this variant
}
```

The compiler reports ``E0433: cannot find type `Box` in this scope`` with the label
``use of undeclared type `Box` `` on the empty variant, where the codegen spans the token, and a
`help` suggesting `use std::boxed::Box;` (or the `alloc` path in a crate that links `alloc`).
`cargo-cgp` passes it through unchanged, and it needs nothing more: the caret names the variant and
the suggestion is the fix. This is an acceptable failure rather than a defect, since naming `Box`
from `cgp` would make every `cgp` user link `alloc`, and the only alternative way to make a
`&'a mut Nil` is `unsafe` code.

## A turbofish type declared in a `#[handle_error]` body

In the fourth shape, the macro copies a name from a function's body into a bound outside it.
[`#[handle_error]`](../../reference/attributes/handle_error.md) turns the turbofish of
`.raise_error::<E>()` into the bound `Self: CanRaiseErrorWithContext<E>` on the generated impl, or
`Self: CanRaiseError<E>` in a function without a receiver, where a type the body declares or
imports is out of scope:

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

The compiler reports a type it cannot find, though the type is declared a few lines above the
caret: [`E0425`](../error_codes/e0425.md) ``cannot find type `CodeError` in this scope``, labeled
`not found in this scope`, on the turbofish's type. The message does not say that the name was
copied into a bound, and `cargo-cgp` passes it through unchanged. Declare or import the type at the
module's level.

This shape is a defect of the macro, unlike the other shapes, which are acceptable failures. The
explanation of the defect and the fix it would need stay with the attribute's
[known issues](../../reference/attributes/handle_error.md#known-issues).

## A `#[cgp_module]`'s attribute trait or an open import's alias

Two names reach generated code that resolves them in another scope than the author expects. A
[`#[cgp_module]`](../../reference/macros/cgp_module.md)'s attributes resolve inside the module,
where its traits and impls live, so a module-level `#[use_type(HasCurrencyType.Currency)]` whose
body does not import `HasCurrencyType` fails with `E0405` on the attribute. An
[open import](../../reference/attributes/use_type.md) pins the type to the module's alias at the
trait's path, so a consumer that imports the trait but not the alias fails with `E0425` and
`E0422` on the opened name. Both are acceptable failures, and `cargo-cgp` passes them through;
the fix is a `use` of the trait in the module's body, or of the alias beside the trait.

## Backing fixtures

- [`lowering/out-of-scope-generated-name/cgp_module_attribute_trait_not_imported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/cgp_module_attribute_trait_not_imported.rs):
  a module-level `#[use_type]` whose trait the module's body does not import; the snapshots pin
  `E0405` on the attribute's trait (`acceptable`).
- [`lowering/out-of-scope-generated-name/cgp_module_open_alias_not_in_scope.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/cgp_module_open_alias_not_in_scope.rs):
  an open import from a consumer that imports the module's trait without its alias; the snapshots
  pin `E0422` and `E0425` on the opened name (`acceptable`).

- [`lowering/out-of-scope-generated-name/impl_generics_in_signature.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/impl_generics_in_signature.rs):
  an `#[impl_generics(Db: Database)]` parameter named as the return type `Db::Row`; its snapshots
  pin the `E0433` with the caret on the return type and the pass-through, and the fixture doubles as
  the recorded forcing condition for promoting an inferred type to an abstract one.
- [`lowering/out-of-scope-generated-name/no_std_empty_variant_without_box.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/no_std_empty_variant_without_box.rs):
  the [`Box` sibling](#box-in-a-no_std-crate): a `no_std` crate deriving
  `CgpVariant` over an empty variant without `Box` in scope, its snapshots pinning the `E0433` on
  the variant and rustc's suggested import. Its working counterpart,
  [`ok/no_std_empty_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/no_std_empty_variant.rs),
  imports `Box` and compiles clean.
- [`lowering/out-of-scope-generated-name/cgp_type_name_shadows_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/cgp_type_name_shadows_bound.rs):
  the [shadowed abstract type](#the-shadowed-abstract-type), pinning the `E0404` and both
  of its landmark notes.
- [`lowering/out-of-scope-generated-name/turbofish_type_declared_in_body.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/out-of-scope-generated-name/turbofish_type_declared_in_body.rs):
  the [turbofish sibling](#a-turbofish-type-declared-in-a-handle_error-body): a
  `.raise_error::<CodeError>()` naming a type the body declares, its snapshots pinning the `E0425` on
  the turbofish's type in every pass (`usability`, since the caret on a turbofish in a
  `#[handle_error]` body is enough to find the cause).
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_generic.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_generic.rs):
  the adjacent `E0425` shape: a `#[cgp_impl]` header names the consumer trait
  `CanCalculateArea<Rectangle>` where the provider trait `AreaCalculator` belongs, so the derived
  `CanCalculateAreaComponent` marker does not exist; the `.rust.stderr` pins `E0425` with the caret
  on the trait's name in the header, beside an `E0107` on the same name, and the `.cgp.stderr` leads
  with `[CGP-E032]`. The shape is cataloged as a [wrong component half](wrong-component-half.md).
- [`ok/abstract_db_transaction.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/abstract_db_transaction.rs):
  the clean-compile counterpart: the same two abstract types named in both components' signatures,
  where promoting them is what makes naming them legal. Two further `ok/` fixtures pin the positions
  a `#[use_type]` alias reaches, so neither is a case of this class:
  [`use_type_alias_in_expr_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/use_type_alias_in_expr_path.rs)
  for an alias qualifying an expression path, and
  [`use_type_pin_nested_alias.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/ok/use_type_pin_nested_alias.rs)
  for one nested inside an equality pin's right-hand side.

## Related

- [`#[cgp_fn]`](../../reference/macros/cgp_fn.md): the host of `#[impl_generics]`.
- [`#[handle_error]`](../../reference/attributes/handle_error.md): the attribute whose turbofish
  bound names a body's type outside the body.
- [Naming a type dependency](../../guides/naming-a-type-dependency.md): the prescriptive guide this
  class is the failure mode of: which of the two homes a type dependency belongs in, and the
  conditions that force the climb.
- [Unresolved imported abstract type](unresolved-imported-type.md): the sibling lowering class,
  where a `#[use_type]` import names an associated type the trait does not declare (`E0576`).
- [Ill-formed generated type](ill-formed-generated-type.md): the third lowering class, where the
  generated type resolves but is not well-formed.
- [`E0433`](../error_codes/e0433.md), [`E0425`](../error_codes/e0425.md), and
  [`E0404`](../error_codes/e0404.md): the Rust codes this class and its adjacent shapes are reported
  under.
- [Debugging CGP compile errors](../../guides/debugging.md): the prescriptive playbook this catalog
  supports.
