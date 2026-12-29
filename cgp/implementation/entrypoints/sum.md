# `Sum!`: implementation

`Sum!` is a function-like macro that expands a comma-separated list of types into an `Either`/`Void`
chain, the type-level coproduct CGP uses to represent an enum's variants. This document covers how
the macro parses its list and emits the chain; for the accepted syntax and the full expansion a user
sees, read the reference document [reference/macros/sum.md](../../reference/macros/sum.md).

## Entry point

The macro is driven by the thin `Sum` function in
[cgp-macro-lib/src/sum.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/sum.rs),
which parses the body into a `SumType`, calls its `eval`, and emits the result:

```rust
let sum_type: SumType = parse2(body)?;
Ok(sum_type.eval()?.to_token_stream())
```

The body is parsed as a comma-separated list of types, so a malformed element fails at `parse2`. The
single AST type is documented in the [`sum` AST stack](../asts/sum.md).

## Pipeline

The macro is a parse-then-`eval` step with no further stages, mirroring `Product!` exactly but over
a different list. `SumType::parse` reads a `Punctuated<Type, Comma>`, and `eval` folds it into the
chain and re-parses through [`parse_internal!`](../macros/parse_internal.md). The
[`sum` AST document](../asts/sum.md) covers the type.

## Generated items

`Sum!` emits a single type: a right-nested chain of `Either` terminated by `Void`, one `Either` per
element.

```rust
// Sum![A, B, C]
Either<A, Either<B, Either<C, Void>>>
```

The chain is built by folding right-to-left onto `Void`, so an empty `Sum![]` is just `Void`.
`Either` and `Void` are emitted through the
[export markers](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/exports.rs).

## Behavior and corner cases

The only structural difference from `Product!` is the terminator: a sum folds onto `Void` rather
than `Nil`. This is what makes an empty sum uninhabited: `Void` is an empty enum with no values, so
an empty choice cannot be constructed, whereas an empty product (`Nil`) is a valid unit-like value.
Otherwise the parsing is identical: a trailing comma is accepted through `parse_terminated`, and an
empty body is valid.
