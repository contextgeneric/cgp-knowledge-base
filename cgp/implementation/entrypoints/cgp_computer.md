# `#[cgp_computer]`: implementation

`#[cgp_computer]` turns a plain function into a [`Computer`](../../reference/components/computer.md)
(or `AsyncComputer`) provider: it evaluates the function into an intermediate representation (IR)
of a provider impl that calls the function and a wiring table that promotes the rest of the handler
family from that base, then lowers the IR through `cgp-macro-core`. This document covers how the
macro is built; for the accepted syntax and the full expansion a user sees, read the reference
document [reference/macros/cgp_computer.md](../../reference/macros/cgp_computer.md).

## Entry point

The macro is the `cgp_computer` function in
[cgp-macro-extra-lib/src/cgp_computer.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-extra-lib/src/cgp_computer.rs),
forwarded from the proc-macro shim in `cgp-macro-extra`. It parses the body into a `syn::ItemFn`
and the attribute into an `Option<Ident>`, builds an `ItemCgpComputer`, and runs
`preprocess()?.eval()?` to get an `EvaluatedHandlerFn`, the IR it shares with
[`#[cgp_producer]`](cgp_producer.md). A lib-local helper then lowers the IR: the function
unchanged, `ItemCgpProvider::lower` for the provider, and `DelegateTable::eval` for the wiring. The
stages live in `cgp-macro-extra-core` and are documented in the
[`cgp_computer` AST stack](../asts/cgp_computer.md).

## Pipeline

The pipeline is two stages followed by the IR's own lowering, and it reads two independent facts
off the signature:

- **`preprocess`** resolves the provider name, rebinds each parameter positionally as `arg_i`
  (keeping only its type), reads the return type, and records whether the function is `async` and
  whether it returns `Result<T, E>`. It rejects a `self` receiver ("Computer functions cannot have
  a receiver") and `impl Trait` anywhere in a parameter type ("Computer function parameters cannot
  use `impl Trait`; declare a generic parameter instead") or in the return type ("Computer
  functions cannot return `impl Trait`"), each through `Error::new_spanned`. The `impl Trait`
  search is the `find_impl_trait` visitor.
- **`eval`** builds the IR from those facts: the provider impl as an `ItemCgpProvider` with `new`
  set and its component given explicitly (`ComputerComponent` or `AsyncComputerComponent`), and
  the promotion wiring as a `DelegateTable` parsed from quoted tokens.
- **Lowering** turns the IR into the final items, exactly as `#[cgp_new_provider]` and
  `delegate_components!` would on the same input.

The two facts choose the expansion:

- **Sync vs. async**: `async` selects an `AsyncComputer` base with an `async fn compute_async` that
  `.await`s the call, instead of a `Computer` base with `compute`.
- **Value vs. `Result`**: the return type is re-parsed as a `MaybeResultType`, a speculative parser
  that reports whether it is written as the bare `Result<T, E>`. This choice does not change the
  base impl (the `Output` associated type is the return type verbatim); it only selects the
  promotion bundle.

## Generated items

The macro emits the original function unchanged, then the lowered provider (the base impl, its
`IsProviderFor` impl, and the provider struct), then the lowered wiring. The IR's base impl writes
the parameter types inside parentheses as the input type and destructures it back into the
positional bindings before calling the function:

```rust
// IR for `#[cgp_computer] fn add(a: u64, b: u64) -> u64 { a + b }`, as an ItemCgpProvider with `new`:
impl<__Context__, __Code__> Computer<__Context__, __Code__, (u64, u64)> for Add {
    type Output = u64;

    fn compute(
        _context: &__Context__,
        _code: ::core::marker::PhantomData<__Code__>,
        (arg_0, arg_1): (u64, u64),
    ) -> Self::Output {
        add(arg_0, arg_1)
    }
}
```

The function's own generics and `where` clause carry over onto the impl, and the reserved
`__Context__` and `__Code__` parameters are appended after them, so a generic function stays
generic in its provider. The IR's wiring table routes every remaining handler component to a
promotion bundle with the `->` operator, chosen by the two facts:

- **sync, value** → `PromoteComputer<Self>`, over the seven non-`Computer` components.
- **sync, `Result`** → `PromoteTryComputer<Self>`, over the same seven components.
- **async, value** → `PromoteAsyncComputer<Self>`, over the smaller async set
  (`AsyncComputerRefComponent`, `HandlerComponent`, `HandlerRefComponent`).
- **async, `Result`** → `PromoteHandler<Self>`, over the same async set.

The async branches delegate fewer components because the synchronous members of the family are not
derivable from an async base. Every CGP name is emitted through an `exports` marker, so the
expansion resolves with only `cgp` in scope and no local item can capture a name.

The base impl's boundary tokens are re-spanned onto the function identifier with
`override_item_span`, so an error on the impl, such as two computers declaring the same provider,
points at the function rather than the whole attribute. The provider name derived from the function
is spanned on the function identifier too.

## Behavior and corner cases

**A type or const parameter that no argument type names is rejected.** The function's generics move
onto the base impl, whose trait arguments carry only the input types, so a parameter only the output
uses, as in `fn parse<T: FromStr>(value: String) -> Option<T>`, would be constrained by nothing and
fail with `E0207`. `reject_output_only_params` rejects it during `preprocess`, on the parameter,
saying to take an argument whose type names it or to write the provider by hand on a provider
generic over it. A parameter that another parameter's bound or a `where` predicate names is left to
the compiler, since an associated-type bound such as `I: IntoIterator<Item = T>` on an input `I`
determines `T`. A type macro is only tokens to `syn`, so the search reads its tokens and counts any
token of the parameter's name, accepting `pair: Product![T, T]` and leaving any doubt to the
compiler. Accepting the output-only form would need the provider struct itself to be generic over
the parameter (`Parse<T>`), which changes how it is named and wired.

**Parameter patterns are discarded.** Each input is rebound positionally as `arg_i`, so a `mut`
binding or a destructuring pattern in the source signature is replaced by a plain binding, and the
function itself keeps its own pattern.

**The input type is parenthesized, not always a tuple.** The parameter types are joined with commas
and no trailing comma, so two parameters give the tuple `(u64, u64)`, a single parameter gives
`(u64)`, which is the type `u64` itself, and no parameters give `()`.

**A reference parameter is kept verbatim**, so `fn f(value: &Value)` has the input type `&Value`.
The `PromoteComputer` bundle's `…Ref` entries then make the provider serve the `…Ref` components as
well.

**The `Result` detection is purely syntactic, by design.** `MaybeResultType` forks the token stream
and checks whether the return type's first token is the identifier `Result`. If it is, the parser
demands exactly `<`, a type, `,`, a type, and `>`, and anything else after `Result`, such as the
one-argument alias `Result<u64>`, is rejected with "A `Result` return type must be written as
`Result<T, E>`, naming its error type". If the first token is not `Result`, any type is accepted as
the value case, so a qualified `core::result::Result<u64, String>` is a plain value and its error
is wrapped in `Ok` rather than propagated. Only the bare two-argument form selects the fallible
bundles, which the reference states as [a
limitation](../../reference/macros/cgp_computer.md#known-limitations).

**A raw function name is unrawed** before it becomes the provider name, so `r#type` names `Type`.

An **omitted return type** defaults to `()`, so a unit-returning function produces a value-case
`Computer` with `Output = ()`.

## Failure modes

**A `Result` error type that differs from the context's fails at the call.** The fallible bundles
pass the function's `Err` through unconverted, so `try_compute` and `handle` require the context's
abstract error type to equal the function's. The macro has no view of the context it will be called
with, so it defers the mismatch to the compiler, which reports `E0271` at the call with a note
pointing at the function's return type:

```rust
#[cgp_computer]
fn checked_add(a: u64, b: u64) -> Result<u64, String> { /* … */ }

// App wires ErrorTypeProviderComponent: UseType<()>, so this fails with E0271:
CheckedAdd::try_compute(&App, PhantomData::<()>, (1, 2));
```

The class is a [check-trait
failure](../../errors/checks/check-trait-failure.md#when-a-function-returns-another-error-type),
and the `cargo-cgp` fixture
[`checks/check-trait-failure/types/computer_result_error_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/computer_result_error_mismatch.rs)
pins it.

## Known issues

**Argument-position `impl Trait` is rejected rather than lowered.** It is sugar for an anonymous
generic parameter, which the macro otherwise accepts, so the correct behavior would be to rewrite
each one into a fresh named type parameter. The macro rejects it with a spanned error instead.
