# `#[cgp_new_provider]`: implementation

`#[cgp_new_provider]` is [`#[cgp_provider]`](cgp_provider.md) with the `new` keyword forced on: it
runs the identical lowering but also declares the provider struct, so a provider impl and its `Self`
type are defined in one place. This document covers only what distinguishes it from
`#[cgp_provider]`; for the accepted syntax and the full expansion, read the reference document
[reference/macros/cgp_provider.md](../../reference/macros/cgp_provider.md#cgp_new_provider).

## Entry point

The macro is driven by the `cgp_new_provider` function in
[cgp-macro-lib/src/cgp_new_provider.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_new_provider.rs).
It parses the same `ProviderArgs` and the same `syn::ItemImpl` as `#[cgp_provider]`, sets `args.new`
to enabled, and then runs the identical `ItemCgpProvider::lower`:

```rust
let mut args: ProviderArgs = parse2(attr)?;
args.new = Some(Keyword::default());
let lowered = ItemCgpProvider { args, item_impl }.lower()?;
```

Because everything downstream is shared, the argument grammar, the error paths, and the corner cases
are exactly those of `#[cgp_provider]`: the attribute takes only the optional component-type
override (the `new` keyword is implied by the macro name, not written in the argument).

## Pipeline

The pipeline is `#[cgp_provider]`'s single `ItemCgpProvider::lower` stage; the
[`cgp_provider` AST stack](../asts/cgp_provider.md) documents it in full. The only behavioral
difference is that `new` is always set, so `to_provider_struct` always emits a struct rather than
returning `None`.

## Generated items

The macro emits the provider impl (verbatim), the derived `IsProviderFor` impl, and the provider
struct, the same three items as `#[cgp_impl(new …)]` and the same first two as `#[cgp_provider]`.
See [`#[cgp_provider]`'s Generated items](cgp_provider.md#generated-items) for how the
`IsProviderFor` arguments are assembled, and its
[Behavior and corner cases](cgp_provider.md#behavior-and-corner-cases) for the struct shape (unit
struct for a plain name, `PhantomData` field for a generic provider).

## Known issues

None beyond those inherited from [`#[cgp_provider]`](cgp_provider.md#known-issues): a const argument
in the provider trait's arguments is rejected with a spanned error, and an inner-provider bound over
a lifetime-carrying component gets no `IsProviderFor` counterpart.
