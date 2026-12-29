# `#[use_provider]`: the AST stack

`#[use_provider(Inner: AreaCalculator)]` completes an inner provider's bound for a higher-order
provider: the one thing it does is finish the bound by inserting the context as its leading type
argument, so the user's `: AreaCalculator` becomes `AreaCalculator<Self>`, and move the completed
bound onto the impl's `where` clause. It is a modifier attribute collected by a host macro; this
page covers its AST types and what it injects, and the shared collection mechanism lives in the
[attribute-modifier overview](README.md). For the user-facing syntax and expansion, read the
reference document
[reference/attributes/use_provider.md](../../../reference/attributes/use_provider.md).

## `UseProviderAttribute`

Each provider of the attribute's list parses into a `UseProviderAttribute`: a `provider_type` (the
inner provider parameter, e.g. `Inner`), a colon, and a `+`-separated list of `bounds`, each a
`TypeParamBound`. A comma ends the bounds, so the parser reads them one by one instead of to the
end of the input.

The completion happens in two methods. `to_type_param_bounds(context_type)` clones the bounds and
**inserts the context at index 0 of the arguments of each trait bound**, so `AreaCalculator`
becomes `AreaCalculator<Self>` and a bound that already carries parameters keeps them after the
context. A lifetime bound has no place for the context and stays as it is. Position 0 sits ahead of
any lifetime argument, which would be invalid Rust on its own. The next method re-parses the
finished predicate through `parse_internal!`, which puts lifetimes first again (see
[Generic-parameter insertion and lifetime
ordering](../../README.md#generic-parameter-insertion-and-lifetime-ordering)).
`to_provider_bounds(context_type)` then wraps the completed bounds into a single
`provider_type: bounds` `where` predicate:

```rust
// #[use_provider(Inner: AreaCalculator)]  becomes the where-predicate:
Inner: AreaCalculator<Self>
```

## `UseProviderAttributes`

`UseProviderAttributes` holds the `Vec<UseProviderAttribute>` a host collected.
`to_predicates(self_type)` returns each entry's `to_provider_bounds(self_type)` predicate, in order.
Its `self_type` is the impl's context type, which fills the inserted leading argument. The host adds
the predicates through `#[use_type]`'s
[`add_late_predicates`](use_type.md#usetypeattributes-and-the-three-step-transform), so a bound may
name an imported type, as `#[use_provider(Inner: Encoder<Message>)]`.

## What the hosts inject

`#[use_provider]` is accepted on `#[cgp_impl]` (collected into `CgpImplAttributes`) and on
`#[cgp_fn]` and `#[cgp_module]` (collected into `FunctionAttributes`), and it contributes only the
completed `where` predicate on the provider parameter. There is no call-site rewriting: the body
still calls the inner provider explicitly through the associated-function form
(`Inner::area(self)`), so the attribute's whole job is the bound, not the invocation.
