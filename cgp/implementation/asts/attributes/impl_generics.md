# `#[impl_generics]`: the AST stack

`#[impl_generics(Name: Display)]` on a `#[cgp_fn]` adds generic parameters to the generated blanket
impl alone, so a type a context fixes through a field is inferred rather than exposed on the trait.
It is a modifier attribute collected by the function host; this page covers how it is parsed and
what the host injects, and the shared collection mechanism lives in the
[attribute-modifier overview](README.md). For the user-facing syntax and expansion, read the
reference document
[reference/attributes/impl_generics.md](../../../reference/attributes/impl_generics.md).

## The `impl_generics` field of `FunctionAttributes`

The attribute does not have an AST type of its own. `FunctionAttributes::parse` matches the
`impl_generics` identifier and parses the argument with
`Punctuated::<GenericParam, Comma>::parse_terminated` into the `impl_generics: Vec<GenericParam>`
field, extending it on each occurrence, so the attribute repeats and its lists concatenate. Because
the entries are [`syn::GenericParam`](https://docs.rs/syn/latest/syn/enum.GenericParam.html), a
lifetime, a const parameter, a bounded type parameter, and a parameter default all parse; the
default is rejected later by the compiler, as the host's
[Failure modes](../../entrypoints/cgp_fn.md#failure-modes) record.

## What the host injects

`PreprocessedItemCgpFn::to_item_impl` builds the blanket impl from the function's own generics,
inserts `__Context__` at position 0, then extends the parameter list with
`attributes.impl_generics`. The emitted order is therefore `__Context__`, the function's own
generics, the attribute's parameters, and `syn::Generics::to_tokens` prints lifetimes first, so a
lifetime declared in the attribute lands ahead of `__Context__` in the output. `to_item_trait` never
consults the field, which is the whole point: the trait is emitted without the parameters.

Only the field or getter predicates that the implicit arguments append to the impl's `where` clause
constrain the parameters, through their `Value = T` bindings. A parameter absent from every implicit
argument's type is therefore unconstrained, and the compiler rejects it. That failure, a parameter
named after the function, and a parameter default are the compiler-deferred failures on the
[host's page](../../entrypoints/cgp_fn.md#failure-modes).
