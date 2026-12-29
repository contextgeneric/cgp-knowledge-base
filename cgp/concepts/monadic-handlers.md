# Monadic handlers

Monadic handlers are a way to chain CGP handlers into a pipeline that automatically short-circuits
when an intermediate step produces a result the chain should stop on, threading a single `Output`
value through the whole sequence.

## Purpose

The monad layer solves the problem of sequencing handlers when some of those handlers produce a
result that should end the pipeline early. Plain handler composition with
[`ComposeHandlers`](../reference/providers/handler_combinators.md) and `PipeHandlers` feeds the
output of each provider straight into the next, which is the right behavior only when every step
always wants to continue. The moment a step can yield a value that means "stop here, this is the
final answer," straight composition is wrong: the later steps would run on a value they were never
meant to see. The classic case is a `Result`, where an `Err` should abandon the rest of the pipeline
and become the output directly, but the same shape appears whenever a step's output type carries two
possibilities, to keep going with and one to return immediately.

A monad captures exactly that branching. It describes, for a given output type, which case threads
forward into the next handler and which case short-circuits out as the final result, plus how to
lift a plain value back into that output type. With the monad chosen, a list of handlers can be
composed so that each handler runs only on the "continue" branch of the previous one, and any "stop"
value flows untouched to the end. The handler that the monad layer builds is itself an ordinary
provider for the [`Computer`](../reference/components/computer.md) family, so a monadic pipeline
plugs into the same wiring as any other handler.

CGP ships three monads. The *identity* monad threads every value forward and never short-circuits,
recovering plain composition. The *or_else* monad short-circuits on `Ok` and continues on `Err`, as
`Result::or_else` does. The *and_then* monad short-circuits on `Err` and continues on `Ok`, as
`Result::and_then` does: the early return where the first error wins. These can also be stacked, so
that a pipeline over a nested `Result<Result<T, E>, F>` short-circuits on the outer error and
applies a second monad to the inner result.

## Behavior

A monadic pipeline runs a list of handlers left to right, where each handler is invoked only on the
branch of the previous handler's output that the monad designates as "continue." The first handler
receives the pipeline's input. Its output is split by the monad: the continue case is fed as the
input to the second handler, and the short-circuit case is lifted directly into the pipeline's final
output type, skipping every remaining handler. This repeats down the list, so the pipeline's result
is either the short-circuit value of whichever handler first produced one, or the output of the
final handler if none short-circuited.

The `and_then` monad makes this concrete. Composing three handlers that each return `Result<T, E>`
under the `and_then` monad runs the first handler on the input; if it returns `Ok`, the contained
value is passed to the second handler, and so on; if any handler returns `Err`, that error becomes
the pipeline's output immediately and the remaining handlers do not run. This is the type-level
equivalent of chaining the steps with `Result::and_then`: every step has the same error type, and
none converts an error, which a `?` would do. The `or_else` monad is the mirror image: it continues
on `Err` and stops on `Ok`, which is useful for pipelines that retry or fall through until something
succeeds.

The whole construction lives in types. The monad is a zero-sized marker, the handler list is a
[type-level list](../reference/types/cons.md), and the pipeline provider that results carries no
runtime value; it is assembled by the trait machinery at compile time, so chaining handlers
monadically costs nothing at runtime beyond the branches the logic actually requires.

## Examples

The entry point is the [`PipeMonadic`](../reference/providers/monad_providers.md) provider, which
takes a monad marker and a `Product!` list of handler providers. Given an `Increment` computer that
returns `Result<u8, &str>`, incrementing on success and reporting `"overflow"` as the error,
composing three copies under the `and_then` monad runs them in sequence and stops at the first
overflow:

```rust
PipeMonadic::<AndThenMonadic, Product![Increment, Increment, Increment]>::compute(
    &context, code, 253,
)
// 253 -> Ok(254) -> Ok(255) -> Err("overflow")
```

Each `Increment` runs on the `Ok` value of the one before it; the third increment overflows, so its
`Err("overflow")` becomes the pipeline's output and no further step runs. Wiring the same list under
[`IdentMonadic`](../reference/providers/monad_providers.md) instead does not compile, because plain
composition hands each step the whole `Result` of the one before it, and `Increment` takes a `u8`.

Stacking monads handles nested results. For handlers returning `Result<Result<(), u8>, &str>`, the
stack `OrElseMonadicTrans<AndThenMonadic>` lets the `and_then` monad handle the outer `Result` and
the `or_else` monad the inner one:

```rust
PipeMonadic::<OrElseMonadicTrans<AndThenMonadic>, Product![ReturnOkErr, ReturnOkOk, ReturnOkErr]>
    ::compute(&context, code, 1)
```

An outer `Err` ends the pipeline, and so does an inner `Ok`. Only an `Ok(Err(value))` continues,
passing the `u8` to the next handler. With `ReturnOkOk` in the middle, the pipeline stops there with
`Ok(Ok(()))`.

## Related constructs

Monadic handlers build directly on the handler family: the pipelines they produce are providers for
[`Computer`](../reference/components/computer.md) and its async and fallible relatives, so the same
providers that a monadic pipeline composes are the providers any handler wiring uses.
[`PipeMonadic`](../reference/providers/monad_providers.md) is the user-facing provider, and the
monad markers `IdentMonadic`, `OrElseMonadic`, and `AndThenMonadic`, with their transformer forms
and the per-step `OrElse` and `AndThen` providers, are documented there. The trait layer that
defines what a monad *is* (which branch continues, which short-circuits, and how to lift a value)
lives in [the monad traits](../reference/traits/monad.md): `MonadicBind`, `MonadLayer`, and
`MonadicTrans`. The non-monadic composition that monadic pipelines generalize, `ComposeHandlers`
and `PipeHandlers` plus the `TryPromote` bridge between fallible and infallible handlers, is
covered in [handler combinators](../reference/providers/handler_combinators.md). The matchers among
the [dispatch combinators](../reference/providers/dispatch_combinators.md) are a use of the
`or_else` monad: each step tries one variant of an enum.

## Source

The monad layer lives in
[crates/extra/cgp-monad/src/](https://github.com/contextgeneric/cgp/tree/main/crates/extra/cgp-monad/src/),
re-exported as `cgp::extra::monad`. The pipeline provider is in `providers/pipe_monadic.rs`, the
monad markers in `monadic/{ident,and_then,or_else}.rs`, and the trait layer in `traits/`. The
behavior described here is exercised by the tests in
[crates/tests/cgp-tests/tests/monadic_handlers/](https://github.com/contextgeneric/cgp/tree/main/crates/tests/cgp-tests/tests/monadic_handlers/)
(`and_then_monadic.rs`, `or_else_monadic.rs`, `or_else_and_then_monadic_trans.rs`).
