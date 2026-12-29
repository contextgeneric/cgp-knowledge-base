# `AsDyn<Provider>`

`AsDyn<Provider>` is the value form of a provider. A context holds it as a trait object in a field,
and so chooses the provider of a [`#[derive_dyn]`](../attributes/derive_dyn.md) component at
runtime.

## Purpose

`AsDyn` turns a provider, which exists only as a type, into a value that a field can hold. A
provider is a type-level name that the wiring selects; it is never constructed, and its methods take
the context in place of `self`. A context that wires a component to [`UseDyn`](use_dyn.md) needs a
value whose methods call the provider's. `AsDyn::<NotifyByEmail>::new()` is that value, and
`Arc::new(AsDyn::<NotifyByEmail>::new())` converts to an `Arc<dyn DynNotifier<App>>`.

The [example of the attribute](../attributes/derive_dyn.md#examples) picks the value from a
configuration.

## Definition

`AsDyn` is imported from `cgp::core::component`, since it is not in the prelude. `new` is a
`const fn`, and `Default` gives the same value:

```rust
pub struct AsDyn<Provider>(pub PhantomData<fn() -> Provider>);
```

**`AsDyn<Provider>` is `Send` and `Sync` for every provider,** because a function pointer is both,
whatever it returns. With `PhantomData<Provider>`, it would be so only for a provider that is. A
field may therefore hold a `dyn DynNotifier<App> + Send + Sync`. An async method under the
`async-trait` crate's default form also needs it, since its future holds `&AsDyn<Provider>` and has
to be `Send`.

## Behavior

Each `#[derive_dyn]` component implements its dyn-compatible trait for `AsDyn<Provider>`, whenever
`Provider` implements the component's provider trait.
[The expansion of the attribute](../attributes/derive_dyn.md#expansion) shows the impl, which passes
each call on to the provider.

The provider meets the context where the value converts to a trait object. Its dependencies, such as
the fields it reads, resolve there at compile time. A provider that the context cannot satisfy fails
at that conversion with ``E0277 the trait bound `GreetByTitle: Greeter<App>` is not satisfied``. A
higher-order provider converts like any other, as `AsDyn<PrefixMessage<NotifyBySlack>>`.

**The trait is implemented for the wrapper, and not for every provider,** for two reasons:

- **Calls would be ambiguous.** `delegate_components!` makes a context implement the provider trait
  for itself. An impl for every provider would then cover the context too. It would have two methods
  of one name, and `app.notify(...)` would fail with `E0034`, as would the calls that
  `#[cgp_component]` generates.
- **A type of the user's own could not implement the trait.** An impl that is generic over the
  context, such as one of a test that records its calls, would conflict with a blanket impl over
  every provider (`E0119`).
