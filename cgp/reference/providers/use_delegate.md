# `UseDelegate<Components>`

`UseDelegate<Components>` is a provider that takes the provider for a type argument from the table
`Components`. With it, a component with a parameter has another provider for each type.

It is the older form of dispatch. New code writes the entries into the context's own table with
the `open` statement of [`delegate_components!`](../macros/delegate_components.md), as
[dispatching per type](../../guides/dispatching-per-type.md) describes. `UseDelegate` stays for
existing code, and is expected to be deprecated.

## Definition

The type is in the prelude, and is only a name for its table:

```rust
pub struct UseDelegate<Components>(pub PhantomData<Components>);
```

`Components` is a type with an entry of [`DelegateComponent`](../traits/delegate_component.md) for
each type that the component serves.

## Behavior

`UseDelegate` has no impl by itself. A component gets one by
[`#[derive_delegate(UseDelegate<Shape>)]`](../attributes/derive_delegate.md), whose reference
shows the impl, the wiring with a nested table, and which key the table has. Without the
attribute, a check of a context that wires the component to `UseDelegate` fails, as in
``the trait bound `UseDelegate<T>: IsProviderFor<AreaCalculatorComponent, App, Rectangle>` is not satisfied``.

CGP's own components for errors and handlers have the attribute. The handler components also
dispatch on their input, through [`UseInputDelegate`](handler_combinators.md).
[`UseDelegatedType`](use_delegated_type.md) reads a type from a table in the same way.
