# `Product!` and `product!`: implementation

`Product!` and `product!` are function-like macros that expand a comma-separated list into a
`Cons`/`Nil` chain: a type at the type level for `Product!`, a matching value for `product!`. This
document covers how each parses its list and emits the chain; for the accepted syntax and the full
expansion a user sees, read the reference document
[reference/macros/product.md](../../reference/macros/product.md).

## Entry point

The two macros are driven by the `Product` and `product` functions in
[cgp-macro-lib/src/product.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/product.rs),
which follow the same shape: parse the body into an AST type, call its `eval`, and emit the result.

```rust
// Product!
let product_type: ProductType = parse2(body)?;
Ok(product_type.eval()?.to_token_stream())

// product!
let product_expr: ProductExpr = parse2(body)?;
Ok(product_expr.eval()?.to_token_stream())
```

Both parse the body as a comma-separated list, so a malformed element fails at `parse2`. The two AST
types are documented together in the [`product` AST stack](../asts/product.md).

## Pipeline

Each macro is a parse-then-`eval` step with no further stages. `Product!`'s `Parse` impl reads a
`Punctuated<Type, Comma>` and `product!`'s reads a `Punctuated<Expr, Comma>`; each `eval` folds its
list into the chain and re-parses the result through
[`parse_internal!`](../macros/parse_internal.md), validating `Product!`'s output as a `syn::Type`
and `product!`'s as a `syn::Expr`. The [`product` AST document](../asts/product.md) covers both
types.

## Generated items

`Product!` emits a single type: a right-nested chain of `Cons` terminated by `Nil`, one `Cons` per
element.

```rust
// Product![A, B, C]
Cons<A, Cons<B, Cons<C, Nil>>>
```

`product!` emits a value of that type using the `Cons` tuple-struct constructor rather than the type
form, so the value's type is exactly what `Product!` builds over the corresponding element types:

```rust
// product![a, b, c]
Cons(a, Cons(b, Cons(c, Nil)))
```

The chain is built by folding right-to-left onto `Nil`, so an empty `Product![]` (or `product![]`)
is just `Nil`. `Cons` and `Nil` are emitted through the
[export markers](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/exports.rs).

## Behavior and corner cases

The two macros parse at the level they emit at: `Product!` reads its elements as types and
`product!` reads them as expressions, so a `product!` element may be any expression (a literal, a
method call, an arithmetic expression) and not just a path that also parses as a type. Parsing and
re-parsing at the right level is what keeps each macro in its position: `product!`'s `syn::Expr`
output is valid in expression context and `Product!`'s `syn::Type` output in type context. A
trailing comma is accepted on both because the list is parsed with `parse_terminated`, and an empty
body is valid and yields `Nil` (a value for `product!`, a type for `Product!`).

Because `eval` re-parses its output through `parse_internal!`, a fold that produced malformed tokens
would surface as a spanned `syn::Error` rather than raw token garbage, though with `Cons`/`Nil` and
well-formed elements this path does not normally fail.
