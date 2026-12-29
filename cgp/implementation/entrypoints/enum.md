# `Enum!`: implementation

`Enum!` is a function-like macro that turns the body of an enum declaration into that enum's
type-level `HasFields` shape. This document covers how the macro reads the variants and why its
expansion matches `#[derive(HasFields)]` by construction; for the accepted syntax and the full
expansion a user sees, read the reference document
[reference/macros/enum.md](../../reference/macros/enum.md).

## Entry point

The macro is driven by the thin `Enum` function in
[cgp-macro-lib/src/enum_type.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/enum_type.rs),
which parses the body into an `EnumType`, calls its `eval`, and emits the result:

```rust
let enum_type: EnumType = parse2(body)?;
Ok(enum_type.eval()?.to_token_stream())
```

Every rejection happens while parsing `EnumType`. The AST type is documented in the
[`shape` AST stack](../asts/shape.md).

## Pipeline

The macro is a parse-then-`eval` step, following [`Struct!`](struct.md). Parsing reads the body
into the `Punctuated<syn::Variant, Comma>` an enum declaration holds, and `eval` hands that list to
`enum_shape`, the encoder [`#[derive(HasFields)]`](derive_has_fields.md) runs on an enum's own
variants. Lowering into the derive's input form is again what keeps the two from drifting: there is
one encoder, and it encodes each variant's payload as it does a `Struct!` body.

## Generated items

`Enum!` emits a single type, a sum of one `Field` entry per variant, ending in `Void`:

```rust
// Enum! { Empty, Circle(u32), Triangle { base: u32 } }
Either<
    Field<Symbol!("Empty"), Nil>,
    Either<
        Field<Symbol!("Circle"), u32>,
        Either<Field<Symbol!("Triangle"), Cons<Field<Symbol!("base"), u32>, Nil>>, Void>,
    >,
>
```

An empty body emits `Void`. The encoder emits `Either`, `Field`, `Void`, and the payload's own names
through the [export markers](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/exports.rs).

## Behavior and corner cases

**Each variant is read by a local parser, not by `syn::Variant::parse`.** `syn`'s variant parser
parses and silently discards a visibility, since it is meant for a declaration where the compiler
reports a misplaced `pub` later, and it accepts a discriminant. `parse_variant` therefore reads the
variant itself: it rejects any attribute with `reject_non_empty_attributes`, rejects a `pub` before
it can be discarded, reads the name, and rejects a `=` discriminant after the fields. The fields
inside the variant's braces or parentheses are read by `parse_variant_fields`, the loop that reads a
`Struct!` body with the form fixed by the delimiter instead of detected. Each entry therefore goes
through the same keyword and literal checks and the same `validate_shape_fields`, so a field rule
and its message hold identically inside a variant. An entry whose form contradicts the delimiter,
such as `V { u8 }` or `V(a: u8)`, is rejected with a message naming the delimiter's form.

**A variant's delimiter is visible, so it keeps its Rust meaning.** Unlike the `Struct!` invocation
delimiter, the parentheses or braces after a variant name are tokens inside the body. Braces
therefore always hold named fields and parentheses positional ones, and no content-based detection
is needed or applied.

**Duplicate variant names are rejected,** compared without `r#`, as Rust rejects them in a
declaration. Two entries with the same tag would make every per-variant lookup ambiguous.

**The payload rules come from the encoder.** A unit variant, `V()`, and `V {}` all carry `Nil`, one
positional field carries its bare type, several carry an `Index`-keyed product, and named fields
carry a `Symbol!`-keyed product. The equivalences this produces, such as `V { a: u32 }` being
`V(Struct! { a: u32 })`, are what lets cargo-cgp print a variant list in its shortest spelling.

## Known issues

**An alias imported with `#[use_type]` is not rewritten inside the body**, for the reason recorded
in [`Struct!`](struct.md#known-issues) and under
[`#[use_type]`](../asts/attributes/use_type.md#known-issues).
