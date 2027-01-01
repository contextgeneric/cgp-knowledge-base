# Modularity hierarchy

Plain Rust and CGP together give a hierarchy of ways to implement one interface. Each tier up to the
fourth allows more independent implementations than the one before it, and each costs more code or a
different trait. Take the lowest tier that expresses the case. The table in
[Choosing a tier](#choosing-a-tier) leads from a case to its form.

The tiers use one operation, serializing a value, as the programs of the [modular
serialization](../../examples/modular-serialization.md) example do. All snippets assume
`use cgp::prelude::*;` and `use serde::{Serialize, Serializer};`, and the one of tier 5 also
`use cgp::core::component::UseContext;`.

## The context and the target

Two questions decide which arrangement an operation has.

**What is the `Self` type?** A **value context** is the data that the operation acts on, such as a
`Vec<u8>` that is serialized. An **environmental context** is a type that carries the wiring and
what the providers need, such as an application. Both have a wiring table, and nothing in a
signature tells them apart.

**What does the operation act on?** A **self-targeted** component acts on `Self`, as `CanGreet` and
`HasErrorType` do. A **parameter-targeted** one acts on a type parameter, while `Self` supplies the
choice, as in `CanSerializeValue<Value>` and `CanCalculateArea<Shape>`. A parameter can also be a
*selector*, which only chooses the implementation: in `CanCompute<Code, Input>`, `Input` is the
target and `Code` a selector.

The answers give three shapes:

| Shape | `Self` is | Targets | Independent choices | Tier |
|---|---|---|---|---|
| **Retrofit** | a value context | `Self` | one per value type, for the whole program | 3 |
| **Application** | an environmental context | `Self` | one per context that you define | 3 |
| **Fully modular** | an environmental context | a parameter | one per context and target type | 4 |

**The number of choices is the number of context types.** `Vec<u8>` is one type, so a component
wired on it has one answer for the whole program. `App` and `TestApp` are two types, so each chooses
for itself, and that needs no type parameter. A parameter multiplies the choices by the target
types, and lets the operation use the context beside the data.

Plain Rust allows all three shapes, and CGP adds the reuse of an implementation among them. The
fully modular shape compiles without CGP, with a body for each pair of a context and a type:

```rust
pub trait CanEncodeValue<Value> {
    fn encode(&self, value: &Value) -> Vec<u8>;
}

impl CanEncodeValue<Vec<u8>> for ApiServer { /* hexadecimal */ }
impl CanEncodeValue<Vec<u8>> for Firmware { /* raw bytes */ }
```

A blanket impl can share a body, but two of them that cover one type conflict, as
[bypassing coherence](coherence.md) explains. A provider has a name of its own, so any number of
them can cover the same types, and each context picks one in its table.

## Tier 1: one implementation per interface

A blanket trait has one implementation for every type that meets its bounds. Take it when no context
will need another:

```rust
pub trait CanSerializeBytes {
    fn serialize_bytes<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error>;
}

impl<Value: AsRef<[u8]>> CanSerializeBytes for Value {
    fn serialize_bytes<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.serialize_bytes(self.as_ref())
    }
}
```

The trait keeps the bound `AsRef<[u8]>` on the impl, so its callers do not repeat it. A generic
function would hand the bound to each generic caller, as
[impl-side dependencies](impl-side-dependencies.md) explains.

[`#[cgp_fn]`](../reference/macros/cgp_fn.md) writes the trait and the impl from one function, and
can read the context's fields as arguments:

```rust
#[cgp_fn]
#[uses(AsRef<[u8]>)]
pub fn hex_string(&self) -> String {
    self.as_ref().iter().map(|byte| format!("{byte:02x}")).collect()
}
```

It moves a type parameter of the function to the trait, so `CanSerializeBytes`, whose method takes
any serializer, stays written by hand. [`#[cgp_module]`](../reference/macros/cgp_module.md) writes
one trait for a family of functions and the types that they share.

## Tier 2: one implementation per type

An ordinary trait has a different implementation for each type, and at most one for each:

```rust
impl Serialize for Vec<u8> {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.serialize_bytes(self.as_ref())
    }
}

impl<'a> Serialize for &'a [u8] {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.serialize_bytes(self)
    }
}
```

Each type needs an impl of its own, also where several share their logic. The bodies can call a
function of tier 1, but no program can choose another implementation for `Vec<u8>`.

## Tier 3: one provider per wired type

A self-targeted component has any number of named providers, and each context type picks one. The
trait keeps its signature, so its callers do not change, and a type can still implement it directly.
[`#[cgp_component]`](../reference/macros/cgp_component.md) splits the trait into a
[consumer and a provider trait](consumer-and-provider-traits.md), and
[`#[cgp_impl]`](../reference/macros/cgp_impl.md) writes a provider:

```rust
#[cgp_component(SelfSerializer)]
pub trait CanSerializeSelf {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error>;
}

#[cgp_impl(new SerializeSelfAsBytes)]
#[uses(AsRef<[u8]>)]
impl SelfSerializer {
    fn serialize<S: Serializer>(&self, serializer: S) -> Result<S::Ok, S::Error> {
        serializer.serialize_bytes(self.as_ref())
    }
}

delegate_components! {
    Vec<u8> {
        SelfSerializerComponent: SerializeSelfAsBytes,
    }
}
```

**On a value context, this is the retrofit shape.** `Vec<u8>` has one provider for the whole
program, and an entry for every `Vec<T>` conflicts with the one for `Vec<u8>`. The
[orphan rule](../errors/wiring/orphan-rule.md) limits the entry further when the wired type belongs
to another crate. The crate of the entry must then own the component, and the entry must name the
component's key itself, as above. A path as the key fails in that crate too, so neither `open` nor a
joined [namespace](namespaces.md) works on such a type.

**On an environmental context, it is the application shape,** and most CGP code has it. The
operation is about the application, such as fetching a stored object, and each application picks its
provider:

```rust
delegate_components! { App     { StorageObjectFetcherComponent: FetchS3Object } }
delegate_components! { TestApp { StorageObjectFetcherComponent: FetchLocalObject } }
```

## Tier 4: one provider per target type

A parameter-targeted component takes the value as an argument, so that `Self` is the application.
Two reasons call for it:

- **The operation needs the context beside the data.** A provider can then read the context's
  fields, use its abstract types, and call its other components. The target can be a type of your
  own: the area of a `Rectangle` may depend on a scale factor that the application holds.
- **Applications treat one type differently.** With the type in `Self`, it has one provider for the
  whole program.

```rust
#[cgp_component(ValueSerializer)]
pub trait CanSerializeValue<Value: ?Sized> {
    fn serialize<S>(&self, value: &Value, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: serde::Serializer;
}

delegate_components! {
    AppA {
        open ValueSerializerComponent;
        @ValueSerializerComponent.Vec<u8>: SerializeHex,
    }
}

delegate_components! {
    AppB {
        open ValueSerializerComponent;
        @ValueSerializerComponent.Vec<u8>: SerializeBase64,
    }
}
```

`AppA` writes a `Vec<u8>` as hexadecimal and `AppB` as base64. A crate that owns neither the
component nor `Vec` can write such an entry, since it owns the context. The
[`open` statement](../reference/macros/delegate_components.md) keys the entries on the value type,
as [dispatching](dispatching.md) explains.

This tier costs a trait of another form. Adding the parameter to an existing trait, such as
`serde::Serialize`, breaks its callers. Each context also needs an entry for every value type that
it uses, which [namespaces](namespaces.md) can share among contexts.

## Tier 5: an inner provider chosen locally

A [higher-order provider](higher-order-providers.md) takes another provider as a parameter, so one
entry decides how its inner step is done. This choice is apart from the target: a wrapper such as
`ScaledAreaCalculator<RectangleArea>` works for a self-targeted component as well. Together with
tier 4, it overrides the context's choice for one nested type:

```rust
pub struct SerializeIteratorWith<Provider = UseContext>(pub PhantomData<Provider>);

#[cgp_impl(SerializeIteratorWith<Provider>)]
impl<Value, Provider> ValueSerializer<Value>
where
    for<'a> &'a Value: IntoIterator,
    Provider: for<'a> ValueSerializer<Self, <&'a Value as IntoIterator>::Item>,
{
    fn serialize<S>(&self, value: &Value, serializer: S) -> Result<S::Ok, S::Error>
    where
        S: serde::Serializer,
    { /* serialize each item through `Provider` */ }
}

delegate_components! {
    AppA {
        open ValueSerializerComponent;
        @ValueSerializerComponent.Vec<u8>: SerializeBytes,
        @ValueSerializerComponent.Vec<Vec<u8>>: SerializeIteratorWith<SerializeHex>,
        @ValueSerializerComponent.Vec<u64>: SerializeIteratorWith,
        @ValueSerializerComponent.<'a, T> &'a T: SerializeDeref,
        @ValueSerializerComponent.[u64, String]: UseSerde,
    }
}

check_components! {
    AppA {
        ValueSerializerComponent: [Vec<u8>, Vec<Vec<u8>>, Vec<u64>],
    }
}
```

The inner vectors of a `Vec<Vec<u8>>` come out as hexadecimal, while a `Vec<u8>` by itself is
written as bytes. The entry for `Vec<u64>` does not name an inner provider, so
[`UseContext`](../reference/providers/use_context.md) sends each item back to the table of `AppA`.
The items are references, `&u64`, so the table needs the entry for `&'a T`, whose `SerializeDeref`
serializes the value behind the reference, and one for `u64`. The entry for `String` serves a
`SerializeHex` that hands its text back to the context, as the one of `cgp-serde` does.

A wrapper costs a parameter and a bound on the inner provider, so take it where a step has to differ
from the context's choice.

## A provider chosen at runtime

The tiers decide how many choices exist, and wiring makes each choice at compile time. When the
choice depends on configuration or on a test,
[`#[derive_dyn]`](../reference/attributes/derive_dyn.md) moves it to a value. The component is wired
to [`UseDyn`](../reference/providers/use_dyn.md), which calls the provider that a field of the
context holds. One context type then serves every choice, at the cost of an indirect call, and the
context must satisfy each provider that it may hold. [Choosing a provider at
runtime](runtime-choice.md) explains the arrangement.

## Choosing a tier

Ask first whether the operation is about the data or about the application, then whether it needs
the application beside the data:

| The case | The form | Tier |
|---|---|---|
| one implementation for every context | `#[cgp_fn]`, or `#[cgp_module]` for a family | 1 |
| one for each type, which nothing else would reuse | a plain trait, implemented on each type | 2 |
| several for an operation of the data, or for a trait whose signature has to stay | a component on the data's type | 3 |
| several for an operation of the application | a component on the application's context, the default | 3 |
| the operation needs the context beside the data, or applications treat one type differently | a component with the target as a parameter | 4 |
| one inner step differs from the context's choice | a provider with an inner provider | 5 |
| the choice is known only at runtime | `#[derive_dyn]` on the component, and `UseDyn` in the table | with 3 or 4 |

A tier that is too high adds parameters and wiring that nobody uses. One that is too low leads to
impls written by hand for each type, or to a choice that no application can change.

Two guides carry the decision further.
[Choosing a component's shape](../guides/choosing-a-component-shape.md) recommends a default, and
shows how a self-targeted component becomes a parameter-targeted one.
[Sizing a component](../guides/sizing-a-component.md) says which items belong in one component, at
any tier.
