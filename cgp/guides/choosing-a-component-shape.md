# Choosing a component's shape

Defining a component settles two things before you write its body: what goes in the `Self` position,
and whether the operation acts on `Self` or on a type parameter. This guide is about making that
choice deliberately rather than by copying whichever example you read last.

The decision matters because it fixes how many independent choices the wiring can ever express, and
because it cannot be revised later without a breaking change to the trait. It is also the decision
most likely to be made by accident: the two arrangements look almost identical in a snippet, so an
author who patterns a new component after a tutorial usually inherits the tutorial's shape without
noticing there was an alternative.

## Default to an operation about the application

**Start by asking what the operation is *about*, and default to the answer "the application".** Most
operations in a real program, such as fetching a stored object, querying a user, running the server,
or loading the config, are things the application does, so the natural `Self` is a type standing for
the application and the component targets that `Self`. This is the shape most CGP code is in, it
needs no type parameter, and it already gives per-application choice:

```rust
#[cgp_component(StorageObjectFetcher)]
pub trait CanFetchStorageObject {
    fn fetch_storage_object(&self, object_id: &str) -> anyhow::Result<Vec<u8>>;
}

#[cgp_impl(new FetchS3Object)]
impl StorageObjectFetcher { /* fetch the object from Amazon S3 */ }

#[cgp_impl(new FetchLocalObject)]
impl StorageObjectFetcher { /* read the object from a folder a test fills */ }

delegate_components! { App     { StorageObjectFetcherComponent: FetchS3Object } }
delegate_components! { TestApp { StorageObjectFetcherComponent: FetchLocalObject } }
```

`App` and `TestApp` are **environmental contexts**: types whose job is to carry choices and whatever
data the providers need, frequently no data at all, so `pub struct App;` is a complete context. When
one choice is not enough, define a second context, since [the number of choices is the number of
context types](../concepts/modularity-hierarchy.md#the-context-and-the-target). The two sections
below give the cases that this shape does not fit.

## Use a value context for the data's operations

Put the data in `Self` when the operation really is a property of the data rather than of the
application, such as computing a shape's area or formatting a value, or when you are adding
alternatives to an existing trait whose signature you cannot change. The wired type is then a
**value context**, and the component is still self-targeted:

```rust
#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

delegate_components! { Rectangle { AreaCalculatorComponent: RectangleArea } }
```

The cost is the one thing this shape cannot do: **the wired type gets one provider for the whole
program.** That is fine for `Rectangle`, which you own and which has one sensible area. It is a real
constraint for a foreign type: `Vec<u8>` wired to one encoder cannot be encoded differently by two
applications, and the crate of the entry has to own the component and name its key without a path,
as [the tier of this shape](../concepts/modularity-hierarchy.md#tier-3-one-provider-per-wired-type)
explains. Choose this shape knowing that limit, not by inheriting it.

## Take the target as a parameter

**Take the data as a parameter when the operation needs the application beside the data, or when
applications treat one type differently.** Each reason is enough by itself. Without either, the
shapes above are simpler and sufficient.

The first reason also holds for your own types. The area of a shape on a map depends on the scale of
the map, which belongs to the application and not to each `Rectangle`. With the shape as a
parameter, `Self` is the application, and the provider reads the factor from it:

```rust
#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea<Shape> {
    fn area(&self, shape: &Shape) -> f64;
}

#[cgp_impl(new ScaledRectangleArea)]
impl AreaCalculator<Rectangle> {
    fn area(&self, #[implicit] scale_factor: f64, shape: &Rectangle) -> f64 {
        shape.width * shape.height * scale_factor * scale_factor
    }
}

#[derive(HasField)]
pub struct MapView {
    pub scale_factor: f64,
}

delegate_components! {
    MapView {
        open AreaCalculatorComponent;
        @AreaCalculatorComponent.Rectangle: ScaledRectangleArea,
    }
}
```

An abstract type of the application, such as its error type, and its other components are within
reach in the same way. Serialization has the second reason: two services need the same `Vec<u8>`
sent as hexadecimal by one and as base64 by the other. Such a component is **parameter-targeted**
too:

```rust
#[cgp_component(Encoder)]
pub trait CanEncodeValue<Value> {
    fn encode(&self, value: &Value) -> Vec<u8>;
}
```

The cost is threefold and worth weighing rather than accepting silently. The trait must be designed
this way from the start, since adding the parameter later breaks every caller. Every value type a
context touches needs a wiring entry, which grows tedious and is what
[namespaces](namespaces-and-prefixes.md) exist to shorten. And providers become slightly harder to
read, because the value arrives as an argument rather than as `self`.

## A worked refactoring

Promoting a self-targeted component to a parameter-targeted one is mechanical once the decision is
made, and seeing it done shows exactly what changes. Start from the self-targeted form, wired on the
values themselves:

```rust
use core::fmt::Display;

#[cgp_component(Encoder)]
pub trait CanEncode {
    fn encode(&self) -> Vec<u8>;
}

#[cgp_impl(new EncodeAsText)]
#[uses(Display)]
impl Encoder {
    fn encode(&self) -> Vec<u8> { self.to_string().into_bytes() }
}

delegate_components! { String { EncoderComponent: EncodeAsText } }
```

Four things change together, and none of them can be done alone. The **trait gains the parameter**
and its method takes the value as an argument. The **provider's bound moves off `Self`** and onto
that parameter, which means it stops being an [`#[uses]`](../reference/attributes/uses.md) import,
since `#[uses]` adds `Self:` predicates and the constraint is now on `Value`, so it returns to an
explicit `where` clause. The **body reads `value` instead of `self`**. And the **wiring moves to a
context you define**, keyed per value type with the
[`open` statement](../reference/macros/delegate_components.md):

```rust
#[cgp_component(Encoder)]
pub trait CanEncodeValue<Value> {
    fn encode(&self, value: &Value) -> Vec<u8>;
}

#[cgp_impl(new EncodeAsText)]
impl<Value> Encoder<Value>
where
    Value: Display,
{
    fn encode(&self, value: &Value) -> Vec<u8> { value.to_string().into_bytes() }
}

#[cgp_impl(new EncodeAsBytes)]
impl<Value> Encoder<Value>
where
    Value: AsRef<[u8]>,
{
    fn encode(&self, value: &Value) -> Vec<u8> { value.as_ref().to_vec() }
}

pub struct ApiServer;
pub struct Firmware;

delegate_components! {
    ApiServer {
        open EncoderComponent;
        @EncoderComponent.String: EncodeAsText,
    }
}

delegate_components! {
    Firmware {
        open EncoderComponent;
        @EncoderComponent.String: EncodeAsBytes,
    }
}
```

The payoff is the last two blocks: `ApiServer` and `Firmware` encode the same `String` differently,
which the self-targeted version could not express at any price. What did *not* change is worth
noting too: `EncodeAsText` keeps its bound and its logic, so the refactoring moves the choice rather
than rewriting the provider.

## Two traps

**A type parameter does not make a component parameter-targeted.** The target is the type the
operation *acts on*; a parameter may instead be a **selector** the wiring dispatches on. In
[`CanCompute<Code, Input>`](../reference/components/computer.md) the target is `Input` while `Code`
selects which computation runs, and
[`CanRaiseError<SourceError>`](../reference/components/can_raise_error.md) dispatches on the source
error. A component may carry both kinds at once, so count the roles rather than the parameters.

**An operation about the application needs no parameter to vary by application.** The self-targeted
shape on an environmental context already has that choice. Ask whether the provider's body uses the
context beside the data, or whether two applications treat the data differently. If neither holds, a
parameter only adds wiring entries and a provider that is harder to read.

## Related guides

- [Sizing a component](sizing-a-component.md): the companion decision of how many methods the
  component carries, once you know what it is about.
- [Writing providers](writing-providers.md): the `#[cgp_impl]` header each shape uses, once the
  shape is chosen.
- [Declaring a provider's dependencies](declaring-dependencies.md): why a `Self` bound is an
  `#[uses]` import while a bound on the target parameter stays an explicit `where` clause.
- [Organizing wiring with namespaces and prefixes](namespaces-and-prefixes.md): how to keep a
  parameter-targeted component's per-type entries from overwhelming a context's table.
- [Modularity hierarchy](../concepts/modularity-hierarchy.md): the concept behind this decision,
  with the three shapes, the five tiers, and a table from each case to its form.
- [Guides summary](README.md#summary): the cheat-sheet across all the guides.
