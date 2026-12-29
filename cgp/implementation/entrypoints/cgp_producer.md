# `#[cgp_producer]`: implementation

`#[cgp_producer]` turns a no-argument function into a
[`Producer`](../../reference/components/producer.md) provider: it evaluates the function into the
same intermediate representation (IR) `#[cgp_computer]` uses, a provider impl plus a wiring table
that promotes the whole handler family from it, and lowers that IR through `cgp-macro-core`. This
document covers how the macro is built; for the accepted syntax and the full expansion, read the
reference document [reference/macros/cgp_producer.md](../../reference/macros/cgp_producer.md).

## Entry point

The macro is the `cgp_producer` function in
[cgp-macro-extra-lib/src/cgp_producer.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-extra-lib/src/cgp_producer.rs),
forwarded from the proc-macro shim in `cgp-macro-extra`. It parses the body into a `syn::ItemFn`
and the attribute into an `Option<Ident>`, builds an `ItemCgpProducer`, and runs
`preprocess()?.eval()?` to get an `EvaluatedHandlerFn`. It then lowers that IR with the helper it
shares with `#[cgp_computer]`, which emits the function, the lowered provider, and the evaluated
wiring table. The stages live in `cgp-macro-extra-core` and are documented in the
[`cgp_producer` AST stack](../asts/cgp_producer.md).

## Pipeline

The pipeline is two stages followed by the IR's own lowering:

- **`preprocess`** validates the signature against a producer's constraints and resolves the
  provider name, the output type, and whether it is the bare `Result<T, E>`, as
  [`#[cgp_computer]`](cgp_computer.md) reads it. Each constraint is a `check_*` method that rejects
  with `Error::new_spanned`, so the caret covers the whole offending parameter list or generic
  list:
  - **No parameters**: a producer takes no input and no `self` receiver ("Producer functions
    cannot have parameters").
  - **Not `async`**: the `Producer` trait is synchronous ("Producer functions cannot be async").
  - **No generic parameters**, lifetimes included: the generated impl declares only the reserved
    context and code parameters, so any other parameter would be unconstrained ("Producer
    functions must have empty generic parameters").
  - **No `impl Trait` in the return type**, at any depth: it would become the impl's `Output`
    associated type, where `impl Trait` is not allowed ("Producer functions cannot return
    `impl Trait`").
- **`eval`** builds the IR: the provider as a `cgp-macro-core` `ItemCgpProvider` (with `new` set
  and the component given explicitly as `ProducerComponent`), and the promotion wiring as a
  `DelegateTable` parsed from quoted tokens.
- **Lowering**: `ItemCgpProvider::lower` and `DelegateTable::eval` produce the final items, the same
  calls `#[cgp_new_provider]` and `delegate_components!` make on their own input.

The provider name is the attribute identifier when one is given, otherwise the function name in
PascalCase from [`pascal_case_ident`](../framework.md#derived-names), so `r#loop` names `Loop`.

## Generated items

The macro emits the original function unchanged, then the lowered provider, then the lowered
wiring. The IR's provider impl introduces the reserved `__Context__` and `__Code__` parameters,
ignores both in its `produce` body, and calls the function:

```rust
// IR for `#[cgp_producer] fn magic_number() -> u64 { 42 }`, as an ItemCgpProvider with `new`:
impl<__Context__, __Code__> Producer<__Context__, __Code__> for MagicNumber {
    type Output = u64;

    fn produce(_context: &__Context__, _code: ::core::marker::PhantomData<__Code__>) -> Self::Output {
        magic_number()
    }
}
```

Lowering it adds the `IsProviderFor<ProducerComponent, __Context__, (__Code__)>` impl and declares
`pub struct MagicNumber;`. The IR's wiring table routes all eight handler components to one bundle
with the `:` operator, `PromoteProducer<Self>` or, for a function returning `Result<T, E>`,
`PromoteTryProducer<Self>`, so each lowers to a `DelegateComponent` impl with that bundle as its
`Delegate` plus the matching `IsProviderFor` forwarding impl. The eight include
`ComputerComponent`, which `#[cgp_computer]` never delegates because there the computer *is* the
base. Every CGP name is emitted through an `exports` marker, so the expansion resolves with only
`cgp` in scope.

The provider impl's boundary tokens (its `impl` keyword and its body) are re-spanned onto the
function identifier with `override_item_span`, so an error on the impl, such as a conflict with
another provider of the same name, points at the function rather than the whole attribute.

## Behavior and corner cases

An **omitted return type** defaults to `()`. The `Output` associated type is the return type
verbatim, whether or not it is a `Result`, which selects the bundle alone.

The signature checks, with the one on a `Result` of one argument, are the macro's only rejections,
and each one rejects rather than reinterprets. This is stricter than `#[cgp_computer]`, which
accepts parameters, `async`, and generics.
