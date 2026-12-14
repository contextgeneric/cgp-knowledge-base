# `AsDyn<Provider>`

`AsDyn<Provider>` is the value form of a provider: a zero-sized value that implements a
[`#[derive_dyn]`](../attributes/derive_dyn.md) component's dyn-compatible trait whenever `Provider`
implements the component's provider trait, so a context can hold the provider as a trait object and
choose it at runtime.

## Purpose

`AsDyn` turns a provider, which exists only as a type, into a value that a field can hold. A
provider is a type-level name that the wiring selects; it is never constructed, and its methods take
the context in place of `self`. A context that chooses its provider at runtime stores a trait object
in a field and wires the component to [`UseDyn`](use_dyn.md), so it needs a value whose methods call
the provider's. `AsDyn::<NotifyByEmail>::new()` is that value, and
`Arc::new(AsDyn::<NotifyByEmail>::new())` converts to an `Arc<dyn DynNotifier<App>>`.

**The dyn-compatible trait is implemented for the wrapper, not for every provider.** An impl for
every provider would also cover every context wired to a provider, because
`delegate_components!` makes a context implement the provider trait for itself. That context would
then have two methods of the same name, the consumer trait's and the dyn-compatible trait's, and a
call such as `app.notify(...)`, along with the calls `#[cgp_component]` itself generates, would fail
as ambiguous (`E0034`). The impl for `AsDyn<Provider>` alone reaches no context and no provider, and
it leaves the user free to implement the dyn-compatible trait on a type of their own, generic over
the context, which a blanket impl over every provider would conflict with (`E0119`).

## Definition

`AsDyn` is defined in `cgp-component` and imported from `cgp::core::component`; it is not in the
prelude:

```rust
pub struct AsDyn<Provider>(pub PhantomData<fn() -> Provider>);

impl<Provider> AsDyn<Provider> {
    pub const fn new() -> Self {
        Self(PhantomData)
    }
}

impl<Provider> Default for AsDyn<Provider> {
    fn default() -> Self {
        Self::new()
    }
}
```

**`AsDyn<Provider>` is `Send` and `Sync` for every provider.** It holds
`PhantomData<fn() -> Provider>` rather than `PhantomData<Provider>`, and a function pointer type is
`Send` and `Sync` whatever it returns. A dyn value therefore stays usable from other threads, and an
async method under the `async-trait` crate's default form returns a `Send` future through it: that
future holds `&AsDyn<Provider>`, which `PhantomData<Provider>` would make `Send` only for a `Sync`
provider.

## Behavior

`AsDyn` has no impls of the dyn-compatible traits of its own. Each `#[derive_dyn]` component
generates one, which calls the provider trait's method of the same name on `Provider`, passing every
argument but `&self`, and takes each associated type from the provider. For this component:

```rust
#[cgp_component(Greeter)]
#[derive_dyn]
pub trait CanGreet {
    fn greet(&self) -> String;
}
```

the generated impl is:

```rust
impl<__Context__, __Provider__> DynGreeter<__Context__> for AsDyn<__Provider__>
where
    __Provider__: Greeter<__Context__>,
{
    fn greet(&self, __context__: &__Context__) -> String {
        <__Provider__ as Greeter<__Context__>>::greet(__context__)
    }
}
```

The impl is generic over every provider and every context, and the compiler monomorphizes it for
the concrete pair where the value converts to a trait object. The provider's own dependencies, such
as the fields it reads, therefore resolve against that context at compile time, and a provider the
context cannot satisfy fails at that conversion with
``E0277 the trait bound `GreetByTitle: Greeter<App>` is not satisfied``. A higher-order provider is
a provider like any other, so a provider `PrefixMessage<Inner>` that takes its inner provider
through [`#[use_provider]`](../attributes/use_provider.md) converts as
`AsDyn<PrefixMessage<NotifyBySlack>>`.

## Examples

A function turns a configured name into the value form of the matching provider:

```rust
use std::sync::Arc;

use cgp::core::component::AsDyn;

pub fn notifier_from_config(kind: &str) -> Option<Arc<dyn DynNotifier<App> + Send + Sync>> {
    match kind {
        "email" => Some(Arc::new(AsDyn::<NotifyByEmail>::new())),
        "slack" => Some(Arc::new(AsDyn::<NotifyBySlack>::new())),
        _ => None,
    }
}
```

The `+ Send + Sync` on the trait object is accepted because `AsDyn` is both whatever the provider.
[`#[derive_dyn]`](../attributes/derive_dyn.md#examples) gives the component, the two providers, and
the `App` context that wires the field to [`UseDyn`](use_dyn.md).

## Related constructs

These constructs are the ones `AsDyn` works with:

- [`#[derive_dyn]`](../attributes/derive_dyn.md): generates its impl of a component's dyn-compatible
  trait.
- [`UseDyn`](use_dyn.md): the provider that reads the dyn value from a field and calls it.
- [`#[cgp_impl]`](../macros/cgp_impl.md): writes the providers whose value forms it holds.

## Source

- The struct is defined in
  [crates/core/cgp-component/src/providers/as_dyn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-component/src/providers/as_dyn.rs).
- The `AsDyn` impl is built by `to_as_dyn_impl` in
  [crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dyn_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dyn_items.rs).
- For how it is generated and the index of tests, see the implementation document
  [implementation/asts/attributes/derive_dyn.md](../../implementation/asts/attributes/derive_dyn.md).
