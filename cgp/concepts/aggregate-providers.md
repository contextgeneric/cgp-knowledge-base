# Aggregate providers

An aggregate provider is a zero-sized provider whose implementation is a delegation table rather
than a method body: it dispatches each component to a sub-provider, so a group of component wirings
can be bundled once and reused by many contexts as a single unit.

## Wiring an aggregate provider

The [`delegate_components!`](../reference/macros/delegate_components.md) macro usually defines the
wiring of a concrete context, the type a caller holds and invokes methods on. But its target need
not be a context at all. With a leading `new` keyword, the macro defines a fresh zero-sized struct
and gives *it* a delegation table:

```rust
delegate_components! {
    new GeometryComponents {
        AreaCalculatorComponent: RectangleArea,
        PerimeterCalculatorComponent: RectanglePerimeter,
    }
}
```

`GeometryComponents` is an **aggregate provider**: a marker type, never instantiated, whose only
content is the [`DelegateComponent`](../reference/traits/delegate_component.md) table that maps
`AreaCalculatorComponent` to `RectangleArea` and `PerimeterCalculatorComponent` to
`RectanglePerimeter`. It aggregates a set of related component wirings under one name so they can be
adopted together, the way a small library of behaviors is packaged for reuse.

## How a context uses one

A context adopts the whole bundle by delegating a group of components to the aggregate provider in
one entry. Because the aggregate provider carries its own table for those components, the context
does not repeat the individual wirings:

```rust
delegate_components! {
    Rectangle {
        [AreaCalculatorComponent, PerimeterCalculatorComponent]: GeometryComponents,
    }
}
```

After this, `Rectangle` implements both `CanCalculateArea` and `CanCalculatePerimeter`, and each
call resolves through `Rectangle`'s table to `GeometryComponents`, then through
`GeometryComponents`' table to the leaf provider. Swapping every context that uses the bundle to a
different set of behaviors is a matter of editing the bundle once, not each context. This is the
same benefit a [namespace](namespaces.md) gives, reached by a lighter mechanism: an aggregate
provider is delegated to explicitly, component by component, rather than joined and inherited by
path.

## Aggregates as providers

The defining property of an aggregate provider, and the one that governs how it is checked, is that
it is a **provider**, occupying the delegate position in a wiring, and is *never its own context*.
Tracing a call makes this concrete. When `rect.area()` resolves, the context type stays `Rectangle`
through the entire chain:

- `Rectangle: CanCalculateArea` holds because `Rectangle: AreaCalculator<Rectangle>` (the consumer
  blanket impl).
- `Rectangle: AreaCalculator<Rectangle>` holds because `Rectangle` delegates
  `AreaCalculatorComponent` to `GeometryComponents` and
  `GeometryComponents: AreaCalculator<Rectangle>` (the provider blanket impl).
- `GeometryComponents: AreaCalculator<Rectangle>` holds because `GeometryComponents` delegates
  `AreaCalculatorComponent` to `RectangleArea` and `RectangleArea: AreaCalculator<Rectangle>`.

The context argument is `Rectangle` at every step; `GeometryComponents` appears only in the
`Self`/delegate position, never as the `Context`. So a leaf provider like `RectangleArea` reads its
fields and finds its trait dependencies on `Rectangle`, the real context, not on the bundle.
`GeometryComponents` has no fields, and no call ever resolves with the bundle in the context
position; it is pure routing. This is why an aggregate provider is a *provider* in the exact sense
of the [consumer/provider duality](consumer-and-provider-traits.md): it is something a context
delegates *to*, not something that is used *as* a context.

That is a statement about how a call resolves rather than about which impls exist, and the
difference matters as soon as anything asks the question. A leaf provider that needs nothing from
its context implements its provider trait for *every* context, the bundle included, so
`GeometryComponents: AreaCalculator<GeometryComponents>`, and with it the consumer trait
`GeometryComponents: CanCalculateArea`, really does hold whenever the bundled providers are
context-agnostic. Nothing calls it and the type system has no reason to reject it, so the impl sits
there unused and harmless. It stops being harmless only when a check treats its existence as
evidence, which is what the next section is about.

## Composing aggregate providers

Aggregate providers nest, because a delegate is allowed to be another `DelegateComponent` carrier
rather than a leaf. One bundle can delegate a component to a second bundle, which delegates it
onward, and the resolution walks each table in turn, all while the context argument stays fixed on
the real context at the end of the chain. The
[`IsProviderFor`](../reference/traits/is_provider_for.md) forwarding impl that each
`delegate_components!` entry generates chains the same way, so a dependency left unmet several
bundles deep still propagates back to the context where the component is finally checked, rather
than vanishing at a bundle boundary. Layering bundles this way is how a base set of behaviors is
extended or specialized without rewriting the base. [Type-level tables](type-level-tables.md#prototype-chains)
shows the same chain in plain Rust, with a bundle as a table in its middle.

## Checking an aggregate as a context

An aggregate provider must be wired with plain
[`delegate_components!`](../reference/macros/delegate_components.md), never
[`delegate_and_check_components!`](../reference/macros/delegate_and_check_components.md), and this
is a correctness rule, not merely a stylistic one. The check that `delegate_and_check_components!`
derives asserts [`CanUseComponent`](../reference/traits/can_use_component.md) on the *target*, which
asks whether the target can use each component *as a context*: whether the target both delegates the
component and satisfies the chosen provider's real dependencies for itself. That is a question about
a role the bundle never plays, so whatever answer comes back is uninformative, and **which answer
comes back depends on the bundled provider**. A leaf provider with no impl-side dependencies has a
provider impl generic over every context, so the assertion holds vacuously, exactly as the previous
section describes, and the check passes while proving nothing about the bundle. A leaf provider that
needs anything from its context makes the assertion fail, blaming the bundle for a field or a type
the real context would have supplied: a bundled `RectangleArea` reading a `width` field reports that
`GeometryComponents: CanUseComponent<AreaCalculatorComponent>` is unsatisfied because
`GeometryComponents` does not implement `HasField<Symbol!("width")>`. Neither result describes a
situation that occurs at runtime, and neither names the actual mistake, which is why plain
`delegate_components!` is the rule rather than a preference.

An aggregate provider is verified indirectly instead, at the place where it is actually used.
Checking a real context that delegates a component to the bundle exercises the whole chain, because
[`check_components!`](../reference/macros/check_components.md) on that context walks through the
bundle's `IsProviderFor` forwarding down to the leaf provider's bounds. When a bundle needs
verifying on its own, to localize which layer of a nested stack is broken, the
`#[check_providers(...)]` form of `check_components!` asserts `IsProviderFor` directly on the named
aggregate provider *for a concrete context*, which is the provider-side check the bundle's role
calls for, rather than the context-side `CanUseComponent` check. Both routes verify the bundle
through a real context; neither treats the bundle as a context itself. See
[check traits](check-traits.md) for the mechanics of both check forms.

## Aggregate providers versus namespaces

An aggregate provider and a [namespace](namespaces.md) are the two ways CGP packages reusable
wiring, and they differ in how a context adopts the package. A context adopts an aggregate provider
by *delegating* to it explicitly, either by naming the components in a key such as
`[A, B]: TheBundle` or, as the next section shows, by naming a namespace path that holds them, so
the context states which components come from the bundle. A context adopts a namespace by *joining*
it with a `namespace` header, inheriting every entry the namespace resolves and adding its own
entries only at the paths the namespace leaves open. The aggregate provider is the more direct,
table-to-table mechanism and is the natural choice for a small, explicitly-delegated bundle of
behaviors; the namespace adds path-keyed lookup and inheritance for preset-style configuration that
scales across many components. Both are resolved entirely at compile time through
`DelegateComponent`, and both are providers-not-contexts in the checking sense.

## Aggregate providers behind namespace paths

The two mechanisms combine: a context that joins a namespace can forward a whole path to an
aggregate provider in one entry, so the bundle supplies every component registered under that path
without the context naming any of them. With the user components registered under `@app.core.user`
by [`#[prefix]`](../reference/attributes/prefix.md), a bundle keyed by the bare component names
serves the whole path:

```rust
delegate_components! {
    new UserComponents {
        UserCreatorComponent: CreateUser,
        UserGetterComponent: GetUser,
    }
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        @app.core.user: UserComponents,
    }
}
```

The lookup that reaches the bundle is keyed by the bare component name. The namespace redirects
`App`'s lookup of `UserCreatorComponent` to the path `@app.core.user.UserCreatorComponent`, the
`@app.core.user` entry matches that path, and `UserComponents` is then asked for the provider trait
of `UserCreatorComponent`, which its plain entry answers.

That rule decides how a bundle one level up must be written. A bundle that groups several paths
under a parent, so a context can forward `@app.core` to it, is itself keyed by paths, and a lookup
arriving with the bare name matches none of them. It must therefore join the namespace too, which
redirects the bare name to its path again inside the bundle:

```rust
delegate_components! {
    new CoreComponents {
        namespace DefaultNamespace;

        @app.core.user: UserComponents,
        @app.core.post: PostComponents,
    }
}
```

Without the `namespace` line, a context forwarding `@app.core` to this bundle fails its checks with
the bundle reported as having no entry for the bare component name, `[CGP-E114]` in
[`cargo-cgp`](../../cargo-cgp/error-code.md). The
[namespaces and prefixes guide](../guides/namespaces-and-prefixes.md#forwarding-a-path-to-a-bundle)
shows when to organize wiring this way.

## Related constructs

An aggregate provider is defined and consumed through
[`delegate_components!`](../reference/macros/delegate_components.md), whose `new` keyword emits the
bundle struct and table. Its table is the
[`DelegateComponent`](../reference/traits/delegate_component.md) trait, and each entry also
generates the [`IsProviderFor`](../reference/traits/is_provider_for.md) forwarding that keeps
dependencies diagnosable across nested bundles. Because it is a provider and not a context, it is
checked through a real context with [`check_components!`](../reference/macros/check_components.md)
or its `#[check_providers(...)]` form rather than with
[`delegate_and_check_components!`](../reference/macros/delegate_and_check_components.md); see
[check traits](check-traits.md). It is the lighter sibling of the [namespace](namespaces.md) as a
reusable-wiring mechanism, and it rests on the
[consumer/provider duality](consumer-and-provider-traits.md) that distinguishes what is delegated to
from what is used as a context.

## Source

The `new` keyword that defines a bundle struct alongside its table is handled in the
delegation-table parser at
[crates/macros/cgp-macro-core/src/types/delegate_component/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/delegate_component/)
(the table and `new` handling in `table/main.rs`, the `DelegateComponent`/`IsProviderFor` impl
construction in `mapping/eval.rs`). The `DelegateComponent` trait an aggregate provider carries is
defined in
[crates/core/cgp-component/src/traits/delegate_component.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-component/src/traits/delegate_component.rs),
and the `IsProviderFor` marker whose forwarding chains through bundles is in
[crates/core/cgp-component/src/traits/is_provider.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-component/src/traits/is_provider.rs).
