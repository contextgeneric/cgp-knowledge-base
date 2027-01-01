# Module type use

Code uses a type of a [`#[cgp_module]`](../../reference/macros/cgp_module.md) that it did not
open, or names one without its context. For the first mistake, the errors set two forms of one
type against each other. For the second, they ask for a parameter `Context` that nobody wrote.

| Error on stable Rust | `cargo-cgp` | Mistake |
| --- | --- | --- |
| `E0308`, an associated type of the module's trait against an item of its `…_types` module | `[CGP-E073]` | [a type that is not open](#a-type-that-is-not-open) |
| `E0609`, `E0599`, or `E0277` on such an associated type | – | [a type that is not open](#a-type-that-is-not-open) |
| `E0423` or `E0532`, "a type alias named … exists", on a tuple struct | – | [either one](#a-tuple-struct) |
| `E0284`, "cannot infer type for type parameter `Context` declared on the type alias" | `[CGP-E074]` | [a type without its context](#a-type-without-its-context) |
| `E0107`, "missing generics for type alias" | – | [a type without its context](#a-type-without-its-context) |

A mistake in the module, or in the arguments of an open import, is a
[module type parameter mismatch](module-type-parameters.md).

One type has three names in these errors. For a `Label` in the module `shape_types` with the trait
`HasShapeTypes`:

| In the error | What it is |
| --- | --- |
| `<__Context__ as shape_types::HasShapeTypes>::Label` | the associated type of the module's trait |
| `shape_types::shape_types_types::Label<…>` | the struct or enum itself, in the module's inner module |
| "the type alias `Label`" | the alias over the context, which a program names as `Label<App>` |

## A type that is not open

A plain import, as `#[use_type(HasShapeTypes.Label)]`, gives an opaque type, which the definition
can only pass on. An [open import](../../reference/attributes/use_type_open.md) tells the compiler
which struct or enum it is. The type of a field needs an import of its own, also when the struct
around it is open:

```rust
#[cgp_fn]
#[uses(IsBlank)]
#[use_type(HasShapeTypes.{open Shape})] // needs `open Label` too
pub fn is_blank_shape(&self, shape: Shape) -> bool {
    self.is_blank(shape.label)
}
```

The field has the type `shape_types::shape_types_types::Label<…>`, and `is_blank` takes
`<Self as HasShapeTypes>::Label`. The error depends on the use:

| Use of the closed type | Error |
| --- | --- |
| a field of an open struct passed on, or a closed value put into one | `E0308` |
| a literal with braces, as `Label { name }` ([`cgp_module_plain_import_struct_literal`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/module-type-uses/cgp_module_plain_import_struct_literal.rs)) | `E0308` |
| a pattern with fields, as `let Label { name } = label;` or `Slot::Held(_)` | `E0308` |
| a field that is read, as `label.name` | `E0609`, "no field `name`" |
| a call of a variant, as `Slot::Held(name)`, or a variant without fields, as `Slot::Empty` | `E0599`, "no associated function or constant named `Held`" |
| a method or a bound of the struct | `E0599` or `E0277` |

rustc never says that the type is not open. For the `E0308`, it proposes to constrain the
associated type to the struct. For the others, it says that a field, a variant, or an impl is
missing, although the struct has it.

`cargo-cgp` rewords the `E0308` of a value as `[CGP-E073]`, "the module type `Label` of
`HasShapeTypes` is not open here", with the import to write. The other uses, patterns included,
keep rustc's error. So does a value where an import fixes the abstract type, as
`HasNameType.{Name = String}`.

**Open the type,** as `HasShapeTypes.{open Shape, open Label}`:

- **On another context than the definition's,** add an `in`, as
  `HasShapeTypes.{open Label} in Item`.
- **For two types of one name,** rename one, as
  `Tags.{open Tagged<u8>, open Tagged<u32> as Tagged2}`, since an attribute takes each name once.
- **To pass a value on,** keep the plain import. To copy one, the module can declare
  [`#[bounds(Clone)]`](../../reference/attributes/bounds.md).

When the types still differ after that, the two sides have different arguments. A `Tag` of
`Tags<u8>` cannot stand where one of `Tags<u16>` belongs. The `[CGP-E073]` does not say so. Once
both are open, rustc's `E0308` shows the two arguments.

## A type without its context

The alias `Amount<Context>` stands for the struct
`amount_types::Amount<<Context as HasQuantityType>::Quantity>`. Many contexts can have one
`Quantity`, so the compiler cannot infer the context from the struct, also where the signature
names it:

```rust
pub fn double(amount: &Amount<App>) -> Amount<App> {
    let doubled = Amount { quantity: amount.quantity * 2 }; // `Amount::<App> { .. }`
    doubled
}
```

The `E0284` stands on the name in an expression or a pattern, with the label "cannot infer type
for type parameter `Context` declared on the type alias `Amount`". As the type of an argument or
of a `let`, a bare `Amount` gives an `E0107`, "missing generics for type alias". A definition that
uses the type without any import gets the same two errors. A type that mentions `Self` holds the
context, so the compiler can infer it there.

`#[use_type]` writes the context into each name of an open type, and `#[cgp_module]` into those of
its own types. **Neither reads the call of another macro,** so `matches!(slot, Slot::Empty)` and
`vec![Slot::Empty]` fail with the `E0284` in a definition too.

`cargo-cgp` rewords the `E0284` as `[CGP-E074]`, "the context of the module type `Amount` cannot
be inferred", and its `help` has the form to write. In the call of a macro, a note says why the
context is missing. The `help` takes the context from the signature, which [can be the wrong
one](../../../cargo-cgp/issues/usability.md#getters-module-types-and-rewritten-bodies) where that
names the type of another context.

**Write the context after the name of the type:**

- **In plain code:** `Amount::<App> { .. }`, `Balance::<App>::Held(..)`, and `Amount<App>` as a
  type.
- **In a macro's call, in a definition:** `Slot::<Self>::Empty`, or the struct itself, as
  `slot_types_types::Slot::Empty`. `if let` in place of `matches!` needs neither.
- **In a module with [`#[generics]`](../../reference/attributes/generics.md):** the module's
  parameters follow, as `Slot::<Self, T>::Empty`.
- **In a definition that did not import the type:** open it.

[The name of a type in the module](../../reference/macros/cgp_module.md#the-name-of-a-type-in-the-module)
lists the places that `#[cgp_module]` does not reach.

## A tuple struct

Rust cannot call or match a tuple struct through an alias, so `Fee(quantity)` gives an `E0423`,
"cannot find function, tuple struct or tuple variant `Fee` in this scope", and an `E0532` as a
pattern. A note says that a type alias named `Fee` exists in another namespace. For the call,
rustc's `help:` imports the struct from the inner module, as `use crate::amount_types_types::Fee;`.
That import takes the place of the alias, and `Fee<App>` in a signature then means another type,
which fails with an `E0308`.

**In a definition, open the type,** and `#[use_type]` rewrites both. **In plain code, name the
struct by its path,** as `amount_types_types::Fee(quantity)`, or write
`Fee::<App> { 0: quantity }`.
