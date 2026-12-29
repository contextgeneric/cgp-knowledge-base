# `IsProviderFor`

`IsProviderFor<Component, Context, Params>` is the marker trait that every provider trait has as a
supertrait. It repeats what a provider needs, so that the compiler can name a dependency that is
missing.

## Purpose

A provider lists its dependencies in the `where` clause of its impl. When one is missing, stable
Rust often says only that the provider trait is not implemented. The impl from
[`#[cgp_component]`](../macros/cgp_component.md#expansion) that reads a wiring table is a second
candidate for the same trait, and with two candidates, Rust does not say why each one failed. The
next-generation trait solver, which the nightly of `cargo-cgp` uses, names the cause in more of
these cases.

`IsProviderFor` has one candidate for each provider: an empty impl under the bounds of the
provider's own impl. So Rust follows it and reports the bound that fails. The macros write the
trait and its impls, and [`check_components!`](../macros/check_components.md) asks for them. Users
meet the name in an error, where ``X: IsProviderFor<…>`` means that the provider `X` lacks
something for this context. [Check traits](../../concepts/check-traits.md#what-a-check-adds)
explains the idea.

## Definition

The trait is empty:

```rust
pub trait IsProviderFor<Component: ?Sized, Context, Params: ?Sized = ()> {}
```

- **`Self`** is the provider.
- **`Component`** is the component's key. In a table that dispatches on a type, it is that type,
  which may be unsized, such as `str`.
- **`Context`** is the context that the provider serves.
- **`Params`** holds the other parameters of the provider trait: `()` for none, the parameter
  itself for one, and a tuple for several. A lifetime becomes [`Life<'a>`](../types/life.md), so
  `HasReference<'a, T>` has `(Life<'a>, T)`.

One parameter stands alone, and not in a tuple. The generated code writes `(Shape)`, which is the
type `Shape` in parentheses. A bound on `(Rectangle,)` is another one, and rustc then adds
``help: for that trait implementation, expected `Rectangle`, found `(Rectangle,)` ``.

The trait is not in the prelude, and comes from `cgp::core::component`.

## Behavior

Three macros write the parts that lead from a check to the missing dependency:

- [`#[cgp_component]`](../macros/cgp_component.md) makes it a supertrait, as in
  `pub trait FooGetterAt<Context, I, J>: IsProviderFor<FooGetterAtComponent, Context, (I, J)>`. A
  provider without the marker therefore cannot implement the trait.
- [`#[cgp_impl]`](../macros/cgp_impl.md) and [`#[cgp_provider]`](../macros/cgp_provider.md) write
  the marker's impl beside each provider impl. An impl written without them fails, as the class
  [provider impl without the macro](../../errors/lowering/provider-impl-without-macro.md)
  describes.
- [`delegate_components!`](../macros/delegate_components.md) writes one for each entry of a table,
  whatever its key, which passes the question on to the entry's value:

```rust
impl<__Context__, __Params__: ?Sized> IsProviderFor<FooGetterAtComponent, __Context__, __Params__>
    for MyAppComponents
where
    GetFooValue: IsProviderFor<FooGetterAtComponent, __Context__, __Params__>,
{}
```

So a dependency is still named when tables stand between the context and the provider, as with an
[aggregate provider](../../concepts/aggregate-providers.md).

**A provider that calls another provider of the same component asks for its marker too.** The
marker's impl has the `where` clause of the provider's impl. In it, each bound on the component's
own provider trait gets an `IsProviderFor` bound in front:

```rust
#[cgp_impl(new ScaledArea<Inner>)]
#[use_provider(Inner: AreaCalculator)]
impl<Inner> AreaCalculator {
    fn area(&self, #[implicit] scale: f64) -> f64 {
        Inner::area(self) * scale * scale
    }
}

// the marker's impl, apart from the bound for `scale`
impl<Context, Inner> IsProviderFor<AreaCalculatorComponent, Context, ()> for ScaledArea<Inner>
where
    Inner: IsProviderFor<AreaCalculatorComponent, Context, ()> + AreaCalculator<Context>,
{}
```

The added bound leads an error through `ScaledArea` to what `Inner` lacks. The impls for
[`RedirectLookup`](../providers/redirect_lookup.md) and
[`UseDelegate`](../providers/use_delegate.md) have it on the value that they look up, so an error
also passes through `open`, a namespace, and a table of `UseDelegate`. A bound on the provider
trait of another component gets none, since the macro knows only its own component's key.

## Examples

`GreetHello` needs a field `name`, and `App` has none:

```rust
use cgp::prelude::*;

#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

#[cgp_impl(new GreetHello)]
impl Greeter {
    fn greet(&self, #[implicit] name: &str) {
        println!("Hello, {name}!");
    }
}

#[derive(HasField)]
pub struct App {
    pub first_name: String,
}

delegate_components! {
    App {
        GreeterComponent: GreetHello,
    }
}

check_components! {
    App {
        GreeterComponent,
    }
}
```

The check asks for `GreetHello: IsProviderFor<GreeterComponent, App>`. The marker's impl has the
bound for the field, so the error names the missing `HasField<Symbol!("name")>`.

The marker can also be asked for directly, as `#[check_providers(...)]` in `check_components!`
does for a provider that the context is not wired to:

```rust
fn assert_provider()
where
    GreetHello: IsProviderFor<GreeterComponent, App>,
{}
```

## Known issues

- **With a lifetime parameter, a dependency behind two providers is not named.** Severity: medium.
  Confidence: confirmed. For a component such as `CanName<'a, T>`, the marker's impl lacks the
  added bound, since the macro looks for the context in the first argument of the inner bound, and
  finds the lifetime. For `Wrap<Wrap<GetName>>`, rustc then stops at
  `Wrap<GetName>: Namer<'_, App, u32>`, and never names what `GetName` lacks. A check with
  `#[check_providers(...)]` that lists `GetName` names it, and so does `cargo cgp check`. The
  wiring itself works. A fix would skip the lifetimes in `visitors/replace_provider.rs`, and lift
  them to `Life<'a>`.
