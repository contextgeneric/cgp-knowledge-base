# `#[default_impl]`

`#[default_impl(Key in Namespace)]` on a [`#[cgp_impl]`](../macros/cgp_impl.md) provider registers
the provider under a key of a [namespace](../../concepts/namespaces.md), beside its own code.

## Purpose

Entries usually stand in the body of a [`cgp_namespace!`](../macros/cgp_namespace.md), one for each
key. With the attribute, a provider brings its own entry, so a new implementation is one place to
edit. This suits a component with one provider for each type, such as a formatter or a codec.

The registration is a binding like any other: contexts take it by joining the namespace, and
[cannot replace it](../../concepts/namespaces.md#bindings-are-final).
[Organizing wiring with namespaces and prefixes](../../guides/namespaces-and-prefixes.md#registering-a-provider-with-default_impl)
says when to use the attribute.

## Syntax

The argument is a key, the keyword `in`, and the namespace. The key has one of two forms:

- **A path** binds the provider at that path of a namespace. A context that joins the namespace has
  the provider without an entry of its own:

  ```rust
  #[cgp_impl(new GreetHello)]
  #[default_impl(@app.GreeterComponent in AppNamespace)]
  impl Greeter {
      fn greet(&self) -> String {
          "Hello!".to_owned()
      }
  }
  ```

- **A type** registers a default for one type of a component, usually in
  [`DefaultImpls1`](../traits/default_namespace.md), whose argument is the component. A context
  takes these defaults with a `for` loop, as the [example](#examples) shows:

  ```rust
  #[cgp_impl(new ShowString)]
  #[default_impl(String in DefaultImpls1<ShowerComponent>)]
  impl Shower<String> {
      fn show(&self, value: &String) -> String {
          value.clone()
      }
  }
  ```

These rules hold for the key:

- **A component with a [prefix](prefix.md) is registered by its path.** Its bare marker already has
  the route in the namespace, so `GreeterComponent in AppNamespace` conflicts with it (`E0119`).
  `cargo cgp check` names the path to write, as
  [`[CGP-E013]`](../../errors/wiring/namespace-override-conflict.md). A component without a prefix
  is registered by its marker.
- **A path is written in full,** with the marker and a segment for each type parameter of the
  component, as `@app.ShowerComponent.u32`. The segments are those of [`Path!`](../macros/path.md).
  The path takes no groups.
- **A key can name the parameters of the provider's impl.** `Vec<T>`, `&'a str`, `[u8; N]`, and
  `@app.ShowerComponent.T` each register a generic provider, with the impl's `T`, `'a`, or `N`.

The namespace can be any trait with the parameter for the table last and an associated type
`Delegate`: one of `cgp_namespace!`, `DefaultNamespace`, `DefaultImpls1`, `DefaultImpls2`, or your
own. The macro adds the argument for the table, so leave it out.

Write one attribute for each registration. The same provider can have several keys and several
namespaces. Two registrations for one key in one namespace conflict (`E0119`), with a caret on each
key.

## Syntax Grammar

The argument has one pair of a key and a namespace:

```ebnf
DefaultImplArgs -> Key `in` NamespacePath

Key             -> Type | Path

Path            -> `@` PathSegment ( `.` PathSegment )*
PathSegment     -> Type

NamespacePath   -> TypePath GenericArgs?
```

`Path` is the production of [`Path!`](../macros/path.md). The leading `@` tells it from a type.

## Expansion

The attribute adds one impl, for the key, whose `Delegate` is the provider. The two registrations
above give:

```rust
impl<__Components__> AppNamespace<__Components__>
    for PathCons<Symbol!("app"), PathCons<GreeterComponent, Nil>>
{
    type Delegate = GreetHello;
}

impl<__Components__> DefaultImpls1<ShowerComponent, __Components__> for String {
    type Delegate = ShowString;
}
```

The parameter `__Components__` stands for the table of the context, so one registration serves every
context.

The impl also takes over the generic parameters of the provider's impl, with the bounds that stand
beside them. **It leaves out the `where` clause.** In that clause, `Self` is the context, and in the
registration it would be the key. So the bounds of [`#[uses]`](uses.md),
[`#[use_type]`](use_type.md), [`#[implicit]`](implicit.md), and [`#[use_provider]`](use_provider.md)
do not hinder a registration. They are checked when a context uses the provider.

## Examples

`App` takes the registered defaults for `CanShow` with a loop, and adds a type that has none:

```rust
use cgp::core::component::DefaultImpls1;
use cgp::prelude::*;
use core::fmt::Display;

#[cgp_component(Shower)]
#[prefix(@app in DefaultNamespace)]
pub trait CanShow<T> {
    fn show(&self, value: &T) -> String;
}

#[cgp_impl(new ShowString)]
#[default_impl(String in DefaultImpls1<ShowerComponent>)]
impl Shower<String> {
    fn show(&self, value: &String) -> String {
        value.clone()
    }
}

#[cgp_impl(new ShowWithDisplay)]
impl<T> Shower<T>
where
    T: Display,
{
    fn show(&self, value: &T) -> String {
        format!("{value}")
    }
}

pub struct App;

delegate_components! {
    App {
        namespace DefaultNamespace;

        for <T, Provider> in DefaultImpls1<ShowerComponent> {
            @app.ShowerComponent.T: Provider,
        }

        @app.ShowerComponent.u64: ShowWithDisplay,
    }
}

check_components! {
    App {
        ShowerComponent: [String, u64],
    }
}
```

`App` is an environmental context, and the component is parameter-targeted. An entry for `String`
beside the loop would conflict with the registered default. `DefaultImpls1` is not in the prelude.

## Known limitations

- **A path can be registered only in the namespace's own crate.** Elsewhere, the registration fails
  with `E0210`, since a path is a type of `cgp` and Rust's
  [orphan rule](../../errors/wiring/orphan-rule.md) asks for a local type. In another crate, define
  a namespace that inherits this one, and register there. A type key needs a local type too: the key
  itself, or the component in `DefaultImpls1<LocalComponent>`.
- **A bare parameter is not a type key.** In `DefaultImpls1`, the keys `T`, `&'a T`, and `Box<T>`
  fail with `E0210` under the same rule. Register at a path, as `@app.ShowerComponent.T`, or write
  an entry.
- **A shorter path is never found.** `#[default_impl(@app.ShowerComponent in AppNamespace)]` on an
  `impl Shower<u8>` compiles, and a context has "missing wiring for `@app.ShowerComponent.u8`". An
  entry of a table or a namespace's body differs, since it covers every longer path.
- **Each parameter has to stand in the key.** The provider `ShowWithDisplay` above cannot register
  for `String`, since nothing in the registration fixes its `T`. The compiler rejects it with
  `E0207`, and `cargo cgp check` with [`[CGP-E018]`](../../errors/wiring/unconstrained-generic.md).
  The explicit form `impl<Context> Shower<String> for Context` fails in the same way for `Context`.
  Write an entry in the namespace's body, or use the short form `impl Shower<String>`.
- **A bound beside a parameter narrows the default.** With `impl<T: Display> Shower<Vec<T>>`, the
  default exists only for a `T: Display`, and for another type `cargo cgp check` reports missing
  wiring without naming `Display`. Write the bound in the `where` clause, so that the error names
  it. Two bounds have to stay beside the parameter: `?Sized`, which the default loses otherwise, and
  one that the key's type needs itself, as for `struct Wrap<T: Display>`.
- **A direct impl has nothing to register.** On [`#[cgp_impl(Self)]`](../macros/cgp_impl.md), the
  registration names the key as its own provider. It compiles, and a context that takes the default
  fails. Leave the attribute out.

The macro copies the provider's header and does not examine it, so that a reader can predict the
registration. The last four cases follow from that.
