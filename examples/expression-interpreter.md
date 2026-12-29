# Expression interpreter

The program evaluates a small arithmetic language, and converts its expressions to Lisp. Each
operator is a type and each operation on it a provider, so new operators and new operations come
without a change to old code. It fits any recursive data that has to stay open in both directions,
which is the [expression problem](https://en.wikipedia.org/wiki/Expression_problem).

The contexts are **environmental contexts** and the components are **parameter-targeted**:
`Interpreter` only carries wiring, and the expression is the input of the handler. One language can
therefore have several operations. See the
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The program

The crate [`expression`](https://github.com/contextgeneric/cgp-examples/tree/main/expression) holds
the program, on `cgp` 0.8.0. `cargo test -p cgp-example-expression` evaluates an expression in two
languages and converts one. [Its section](../projects/cgp-examples/expression/README.md) documents
every item.

## What it demonstrates

1. **The closed form.**
   [`classic/`](https://github.com/contextgeneric/cgp-examples/blob/main/expression/src/classic/add_mult.rs)
   has one enum and one function with a `match`. A new operator changes every such function.
2. **Operators as types.** `Plus<Expr>` and the
   [other types](https://github.com/contextgeneric/cgp-examples/tree/main/expression/src/types) are
   generic over the expression inside them, so several languages share them.
3. **A provider for each operator.**
   [`EvalAdd`](https://github.com/contextgeneric/cgp-examples/blob/main/expression/src/providers/eval/add.rs)
   is a [`Computer`](../cgp/reference/components/computer.md) for `Plus`. It evaluates the operands
   through the context, and names neither the enum nor the number type.
4. **Assembly.**
   [`add_mult.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/expression/src/contexts/add_mult.rs)
   has the enum, and a table that [`open`](../cgp/reference/macros/delegate_components.md) keys by
   the type of the input. The entry of the enum is `DispatchEval`, a provider for this context alone
   around [`MatchWithValueHandlers`](../cgp/reference/providers/dispatch_combinators.md). The enum
   contains itself, so its provider would need itself in a bound, and the compiler overflows with
   `E0275`. The wrapper has no `where` clause, which ends the cycle.
5. **A second operation.** Conversion to Lisp adds entries and changes none.
   [`PlusToLisp`](https://github.com/contextgeneric/cgp-examples/blob/main/expression/src/providers/to_lisp/add.rs)
   builds a small enum with the two variants that it needs, and
   [upcasts](../cgp/reference/traits/cast.md) it into the target, whose type is
   [abstract](../cgp/reference/macros/cgp_type.md).
6. **One provider for all binary operators.**
   [`BinaryOpToLisp`](https://github.com/contextgeneric/cgp-examples/blob/main/expression/src/providers/to_lisp/binary.rs)
   takes the operator as a [`Symbol!`](../cgp/reference/macros/symbol.md) and reads both operands
   through a getter trait.
   [`add_mult_binary_op.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/expression/src/contexts/add_mult_binary_op.rs)
   wires it.
7. **Dispatch on the operation too.** In
   [`add_mult_code.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/expression/src/contexts/add_mult_code.rs),
   the codes `Eval` and `ToLisp` are the first segment of each key, so one component serves both
   operations.
8. **A larger language.**
   [`add_mult_neg.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/expression/src/contexts/add_mult_neg.rs)
   adds subtraction and negation over signed numbers. The old providers serve it as they are. It has
   no conversion to Lisp, and compiles, since wiring is
   [checked only where it is used](../cgp/concepts/check-traits.md).
