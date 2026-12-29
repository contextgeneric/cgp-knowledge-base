# Type-level macros: implementation

`Symbol!`, `Product!`, `product!`, `Sum!`, `Struct!`, and `Enum!` each parse their input and print
one type, or one expression for `product!`. The references say what each one accepts and expands to:

| Macro | Parsed into | Printed by |
| --- | --- | --- |
| [`Symbol!`](../../reference/macros/symbol.md) | `Symbol`, from a string literal | its own `ToTokens` |
| [`Product!`](../../reference/macros/product.md) | `ProductType`, a list of types | `cons_type` |
| [`product!`](../../reference/macros/product.md) | `ProductExpr`, a list of expressions | `cons_expr` |
| [`Sum!`](../../reference/macros/sum.md) | `SumType`, a list of types | `either_type` |
| [`Struct!`](../../reference/macros/struct.md) | `StructType`, which holds a `syn::Fields` | `struct_shape` |
| [`Enum!`](../../reference/macros/enum.md) | `EnumType`, which holds `syn::Variant`s | `enum_shape` |

The functions of the last column are in `types/shape/` of `cgp-macro-core`, and the parser of fields
is in `functions/shape/`. [`Path!`](../asts/path.md) has a document of its own, since the wiring
macros share its types.

## The encoder

One encoder writes every shape. `StructType` and `EnumType` hold the form that a declaration has
in `syn`, so they call the same `struct_shape` and `enum_shape` as
[`#[derive(HasFields)]`](derive_cgp_data.md#fields-and-conversions). A `Struct!` or an `Enum!` can
therefore not drift from the derived `Fields`. Both functions also take the tokens that stand
before the type of each field. The derive passes `&'__a` there for its borrowed shape, and the
macros pass nothing, since a user writes the borrow in the field's type.

The parts below describe each field once, so that a shape, a pattern, and a constructor cannot
disagree on its name, its place, or the order:

- **`Entry`** has a field's tag, its type, the member that reaches it, the reserved name that a
  pattern binds, and its span. `field_entries` gives the entries of any `syn::Fields`.
  [`#[derive(HasField)]`](derive_cgp_data.md) and the builder's impls use them too.
- **`Payload`** is what a struct or a variant holds: `Bare` for the one unnamed field of a variant,
  and `List` for anything else. A struct is always a `List`, because a walk over the fields reads
  `Cons` and `Nil`, and no trait could tell a bare type from a list for it.
- **`cons_type`, `cons_expr`, and `either_type`** fold a list. `cons_expr` also writes patterns,
  which look like the values. The conversions of an enum nest `Either` by themselves, since the
  depth is the variant's position.

The derives in `types/cgp_data/` depend on `types/shape/`, and not the other way round.

## The form of a `Struct!` body

`parse_shape_fields` reads from the entries whether a body is named or positional, because a macro
cannot see the delimiter of its own invocation. The first entry decides, and each later one has to
agree. In a variant of `Enum!`, the delimiter is visible and decides instead. `parse_variant_fields`
runs the same loop with the form given.

`peek_named_entry` classifies an entry on a fork: it is named when a name and a single `:` come
first. Two inputs make this harder than it looks:

- **A path type:** `syn` finds a `Token![:]` in the first half of a `::`. So the function also asks
  that no `::` stands there, or `core::marker::PhantomData<u8>` would be a field named `core`.
- **A type from another macro:** a `$ty:ty` fragment of `macro_rules!` arrives in a group without a
  visible delimiter. It is positional, since no type begins with a name and a single `:`.

The fork first skips attributes and a visibility, which a shape refuses. The entry is then still
read in its own form, and the error names what is refused.

## What `syn` accepts and a shape refuses

The parsers of `syn` serve declarations, so they accept more than a shape can hold. The code around
them refuses the rest:

- **A `pub` on a variant:** `syn`'s parser of a variant reads the visibility and drops it, so nobody
  could refuse it afterwards. It also accepts a discriminant. `parse_variant` therefore reads each
  variant itself, and refuses an attribute on it too.
- **The name `_`:** `Field::parse_named` takes it, for a syntax of unnamed fields that Rust does not
  have.
- **Attributes, a field's visibility, and a name given twice:** `validate_shape_fields` refuses them
  after the parse, with `_`. It compares the names without `r#`, since `r#a` and `a` have the same
  tag. `EnumType` compares the names of variants in the same way.

Two likely mistakes would reach `syn`'s parser of types, whose message lists every token that a type
can begin with. `peek_named_entry` reports them first: a keyword as a field's name, and a literal in
the place of a type.

## A name and a literal

`Symbol::from_ident` strips the `r#` of a raw name, and `Symbol!` takes its literal as it is. A
field `r#type` has the tag `Symbol!("type")` for that reason, while no derive gives a field the tag
`Symbol!("r#type")`. The derives, the getters, and the [paths](../asts/path.md) build their symbols
from names.

## Spans

In the tokens of a symbol, only the angle brackets and the commas have the span of the name or the
literal. `quote_spanned!` stamps what its template spells out, and nothing that is put into it. The
names `Symbol`, `Chars`, and `Nil` come from the [export markers](../macros/export_constructs.md),
which print at the call site, and the characters and the length are made there as well.

An editor needs the names of the types to stay away from the field. rust-analyzer takes
[every token on a range for the one that the user wrote](../README.md#spans), so go-to-definition on
a field would otherwise offer `Symbol`, `Chars`, and `Nil`. As it is, a field's name leads to the
field alone under the derives, and to nothing in a `Struct!` or an `Enum!`.

The number of an `Index` has the span of its field, and the type of a field keeps the tokens that
the user wrote. No test in `cgp` looks at these spans.
