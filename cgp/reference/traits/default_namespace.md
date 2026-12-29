# `DefaultNamespace`, `DefaultImpls1`, `DefaultImpls2`

These traits are the lookup tables that CGP itself declares for
[namespaces](../../concepts/namespaces.md). `DefaultNamespace` is the built-in namespace.
`DefaultImpls1` and `DefaultImpls2` hold the default providers that a component has for single
types and for pairs of types.

## Definition

Each trait answers a key with a `Delegate`, as an impl for that key:

```rust
pub trait DefaultNamespace<Components> {
    type Delegate;
}

pub trait DefaultImpls1<Component, Components> {
    type Delegate;
}

pub trait DefaultImpls2<Component, T2, Components> {
    type Delegate;
}
```

`Delegate` is a provider, or a [`RedirectLookup`](../providers/redirect_lookup.md) that continues
the lookup at a path. The type that has the impl, and the arguments of the trait, stand for these:

| Trait | `Self` | Arguments |
| --- | --- | --- |
| `DefaultNamespace` | the key: a component's marker, a path, or another type | the table |
| `DefaultImpls1` | the type that the default is for | the component's marker, then the table |
| `DefaultImpls2` | the first type of the pair | the component's marker, the second type, then the table |

The table is the one of the context that looks the key up. An entry is usually generic over it,
and so serves every context.

`DefaultNamespace` is in the prelude. The other two are in `cgp::core::component`.

## Who writes and reads them

Code rarely names an impl of these traits, because the macros write and read them:

| Construct | What it does |
| --- | --- |
| [`#[prefix(@app in DefaultNamespace)]`](../attributes/prefix.md) | adds the route of a component |
| [`#[default_impl(String in DefaultImpls1<ShowerComponent>)]`](../attributes/default_impl.md) | adds a provider as the default for `String` |
| [`cgp_namespace! { new AppNamespace: DefaultNamespace { .. } }`](../macros/cgp_namespace.md) | inherits every entry |
| [`namespace DefaultNamespace;`](../macros/cgp_namespace.md#joining-a-namespace) | gives a context every entry |
| [`for <T, Provider> in DefaultImpls1<ShowerComponent> { .. }`](../macros/cgp_namespace.md#copying-entries-with-a-loop) | copies the entries into a table |

The defaults take part in no lookup by themselves. A context gets them only with a loop, or with a
namespace whose body has one. [`#[default_impl]`](../attributes/default_impl.md#examples) has a
complete example.

An impl by hand has to follow the table above. One with the marker and the type exchanged
compiles, but no lookup finds it:

```rust
// right: `ShowString` is the default for `String`
impl<Components> DefaultImpls1<ShowerComponent, Components> for String {
    type Delegate = ShowString;
}
```

CGP registers nothing in `DefaultImpls2`. A default for a pair stands under both types, and a loop
has the second one as an argument:

```rust
#[cgp_impl(new ConvertLength)]
#[default_impl(String in DefaultImpls2<ConverterComponent, u64>)]
impl Converter<String, u64> {
    fn convert(&self, value: &String) -> u64 {
        value.len() as u64
    }
}

delegate_components! {
    App {
        open ConverterComponent;

        for <Source, Provider> in DefaultImpls2<ConverterComponent, u64> {
            @ConverterComponent.Source.u64: Provider,
        }
    }
}
```

## A trait of your own

The macros accept any trait of this form, with the table as the last parameter and an associated
type `Delegate`. `cgp_namespace! { new DefaultShowers }` declares one, and
`#[default_impl(String in DefaultShowers)]` registers into it. An own trait is useful for a second
set of defaults for one component, since `DefaultImpls1` has one default for each type.

## Known issues

- **`DefaultImpls2` does not take an unsized second type.** Severity: low. Confidence: confirmed.
  `DefaultImpls2<ShowerComponent, str, App>` fails with `E0277`, since the parameters of the trait
  lack `?Sized`. The first type can be unsized, but a
  [loop passes it by](../macros/cgp_namespace.md#known-issues). A fix starts at the three traits
  in `namespaces.rs`.
