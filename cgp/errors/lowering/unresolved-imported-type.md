# Unresolved imported abstract type

A [`#[use_type]`](../../reference/attributes/use_type.md) import names an associated type that its
trait does not declare. The compiler reports an `E0576` at each use of the name, and not at the
import, where the mistake is.

## What triggers it

The macro replaces each bare use of an imported name with `<Self as Trait>::Name`. It cannot see
which types the trait declares, so a misspelled name reaches the compiler:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar;
}

#[cgp_fn]
#[use_type(HasScalarType.Scalr)] // the trait declares `Scalar`
pub fn get_scalar(&self) -> Scalr {
    todo!()
}
```

A name that belongs to another trait, or that a rename left behind, fails in the same way. An
import that nothing uses gives no error. Two forms add errors at the import, or give one there
alone: a pin, as `{Scalr = u8}`, and an open import, as `{open Labl}`, get an `E0220`, "associated
type not found".

Imports whose `in` clauses name each other, as `#[use_type(HasA.A in B, HasB.B in A)]`, are no
case of this class.
[The macro refuses them](../../reference/attributes/use_type.md#grounding-and-order) with a
message on the cycle.

## The raw diagnostic

The `E0576` reads "cannot find associated type `Scalr` in trait `HasScalarType`". Its caret is on
the name in the signature or the body, and nothing mentions the import. For a similar name, or the
only type of the trait, a note shows the declaration.

**The `help:` is wrong.** It corrects the name at the caret alone. The attribute then still
imports `Scalr`, so nothing declares `Scalar`, and an `E0425` follows, "cannot find type `Scalar`
in this scope".

## How cargo-cgp presents it

`cargo-cgp` keeps rustc's message and replaces the `help:` with the edit that compiles:
``rename `Scalr` to `Scalar` in the `#[use_type]` import from `HasScalarType` and in each use of `Scalr` ``.
For an import with an alias, as `{Scalr as Value}`, it names the import alone. It writes the trait
as the import does, also where another crate exports the trait under a new name.

The error has no `[CGP-Exxx]` code. When the trait declares no type that the import can mean, it
adds no `help`
([`use_type_unknown_assoc_no_candidate`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/unresolved-imported-type/use_type_unknown_assoc_no_candidate.rs)).
A path that the program wrote itself, `<Self as HasScalarType>::Scalr`, keeps rustc's `help:`,
which is right there. [Undeclared
requirements](../../../cargo-cgp/implementation/reshapes/undeclared-requirements.md) has the
conditions.

## Resolving it

**Correct the name in the import and in each use.** To keep the short name, import the type under
it, as `#[use_type(HasScalarType.{Scalar as Scalr})]`. For a type of another trait, import it from
that trait.

A name that no import declares at all is an [undeclared dependency](undeclared-dependency.md).
