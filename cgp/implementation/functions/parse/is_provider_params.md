# `parse_is_provider_params`

`parse_is_provider_params` converts a trait's generic parameters into the tuple of types that fills
the `Params` position of an [`IsProviderFor`](../../../reference/traits/is_provider_for.md) bound.
Every provider trait carries an `IsProviderFor<Component, Context, (Params)>` supertrait, and this
function computes the `(Params)` part from the consumer trait's generics, so the marker records
exactly the extra parameters a component takes beyond its context.

The transformation is a straightforward per-parameter mapping over the trait's generics, emitting
one type per parameter because the params tuple is a tuple of *types*. A type parameter passes
through by name: `T` becomes `T`. A lifetime parameter is lifted into a type through the
[`Life`](../../../reference/types/life.md) wrapper, because a bare lifetime cannot appear as a
tuple element: `'a` becomes `Life<'a>`. Only the parameter's name matters, so any bounds or
defaults on it are dropped. Each element is rendered with `parse_internal!`, and the result is a
`Punctuated<Type, Comma>` that the caller wraps in parentheses.

## Behavior and corner cases

Lifetimes are preserved in the params tuple even though they are dropped from the redirected lookup
path. `parse_is_provider_params` emits `Life<'a>` for a lifetime, so `HasReference<'a, T>` yields
the tuple `(Life<'a>, T)`; the separate `generic_params_to_path` helper used by the
`RedirectLookup` impl keeps only type parameters, which is why a lifetime appears in
`IsProviderFor` but not in the `ConcatPath` path. Both facts are needed to read the expansion of a
component with a lifetime.

A const generic parameter is rejected with a spanned `syn::Error`,
``const generic parameters are not supported on CGP component traits``. A const value cannot appear
in the params tuple (which is a tuple of types) and CGP's type-based wiring cannot key on it, so the
`GenericParam::Const` arm returns an error rather than emitting a tuple element. Because every macro
that builds a provider trait routes through this helper, the rejection applies uniformly to
`#[cgp_component]`, `#[cgp_type]`, and `#[cgp_getter]`; the user-facing consequence is recorded in
[entrypoints/cgp_component.md](../../entrypoints/cgp_component.md).
