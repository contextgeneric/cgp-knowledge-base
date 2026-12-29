# Extensible shapes

This example computes properties of geometric shapes (area, scaling) modeled as the variants of an
enum, dispatching each operation to a per-variant implementation without a hand-written `match`. It
progresses from a per-type operation that is lifted onto an enum automatically, through mutating and
argument-taking operations, to converting between related shape enums and finally wiring the
dispatch into a context. It is a template for any use case where one operation has a separate
implementation per case of a sum type, and the set of cases should stay open to extension: the
*extensible visitor* counterpart to the per-context dispatch in
[area calculation](area-calculation.md).

The context here is an **environmental context** (`App` carries the wiring and nothing else) and the
components are **parameter-targeted**, with the shape arriving as the handler's input. Contrast this
with the [area calculation](area-calculation.md) example, which computes areas with the shape itself
as a **value context**; the two arrangements solve the same-sounding problem differently, and the
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md) explains when each is right.

The concepts each step demonstrates are documented in full in the reference; this example only notes
which one is in play and links to it:

- shapes as the variants of an enum: [extensible variants](../cgp/concepts/extensible-variants.md)
  via [`#[derive(CgpData)]`](../cgp/reference/derives/derive_cgp_data.md)
- dispatching an operation to per-variant implementations:
  [`#[cgp_auto_dispatch]`](../cgp/reference/macros/cgp_auto_dispatch.md)
- per-variant handlers as computers for the combinators:
  [`#[cgp_computer]`](../cgp/reference/macros/cgp_computer.md) producing
  [`Computer`](../cgp/reference/components/computer.md) providers
- widening and narrowing the variant set:
  [upcasting and downcasting](../cgp/reference/traits/cast.md)
- the dispatch machinery underneath: the
  [dispatch combinators](../cgp/reference/providers/dispatch_combinators.md) and
  [dispatching](../cgp/concepts/dispatching.md)
- wiring dispatch into a context: the `open` statement of
  [`delegate_components!`](../cgp/reference/macros/delegate_components.md), keyed on the input per
  [dispatching per type](../cgp/guides/dispatching-per-type.md), and a
  [`check_components!`](../cgp/reference/macros/check_components.md) assertion

All snippets assume `use cgp::prelude::*;`, with `Computer` and `ComputerComponent` from
`cgp::extra::handler`. The dispatch combinators, `MatchWithValueHandlers` included, come from
`cgp::extra::dispatch`, and the cast helpers are the `cgp::core::field::impls` traits `CanUpcast`,
`CanDowncast`, and `CanDowncastFields`, which the prelude does not re-export. Each shape is its own payload struct:

```rust
#[derive(Debug, PartialEq)]
pub struct Circle {
    pub radius: f64,
}

#[derive(Debug, PartialEq)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

#[derive(Debug, PartialEq)]
pub struct Triangle {
    pub base: f64,
    pub height: f64,
}
```

## Lifting a per-type operation onto enums

The smallest unit is an ordinary trait with one implementation per shape type. Marking the trait
with [`#[cgp_auto_dispatch]`](../cgp/reference/macros/cgp_auto_dispatch.md) is what later lets any
*enum* of these shapes gain the operation for free, dispatched to the matching variant; but the
per-type impls themselves are plain Rust:

```rust
#[cgp_auto_dispatch]
pub trait HasArea {
    fn area(self) -> f64;
}

impl HasArea for Circle {
    fn area(self) -> f64 {
        core::f64::consts::PI * self.radius * self.radius
    }
}

impl HasArea for Rectangle {
    fn area(self) -> f64 {
        self.width * self.height
    }
}

impl HasArea for Triangle {
    fn area(self) -> f64 {
        self.base * self.height / 2.0
    }
}
```

`#[cgp_auto_dispatch]` leaves the trait and these impls untouched and generates, behind the scenes,
a hidden walk over an enum's variants and an implementation of `HasArea` for every extensible enum
that runs it. The operation reads like a normal method; the dispatch is what the macro supplies.

## An enum of shapes

A concrete shape is one enum over the payload types, made
[extensible](../cgp/concepts/extensible-variants.md) with
[`#[derive(CgpData)]`](../cgp/reference/derives/derive_cgp_data.md) so it can be taken apart by the
variant name generically. Each variant here holds one payload in the single-field tuple form:

```rust
#[derive(Debug, PartialEq, CgpData)]
pub enum Shape {
    Circle(Circle),
    Rectangle(Rectangle),
}
```

Because `HasArea` carries `#[cgp_auto_dispatch]` and `Shape` is extensible, `Shape` now implements
`HasArea` too, matching its current variant and delegating to that payload's `area`:

```rust
let shape = Shape::Circle(Circle { radius: 5.0 });
assert_eq!(shape.area(), 25.0 * core::f64::consts::PI);
```

The derive also takes a variant without fields, whose payload is
[`Nil`](../cgp/reference/types/cons.md). `#[cgp_auto_dispatch]` cannot serve such a variant, since
an `impl HasArea for Nil` conflicts with the impl that the macro generates. A context serves it
[through its wiring](#wiring-dispatch-into-a-context), by an entry for `Nil`.

The dispatch is resolved at compile time, and forgetting an `impl HasArea` for one variant's payload
is a compile error at the point `Shape::area` is used, not a runtime fallthrough.

## Operations that mutate or take arguments

The same dispatch covers methods that mutate or take arguments, not just a by-value reader. A
`&mut self` method that also takes an argument (scaling a shape by a factor) dispatches identically;
`#[cgp_auto_dispatch]` reads the variant through the extractor that matches the receiver and passes
the extra argument on to each variant's implementation:

```rust
#[cgp_auto_dispatch]
pub trait CanScale {
    fn scale(&mut self, factor: f64);
}

impl CanScale for Circle {
    fn scale(&mut self, factor: f64) {
        self.radius *= factor;
    }
}

impl CanScale for Rectangle {
    fn scale(&mut self, factor: f64) {
        self.width *= factor;
        self.height *= factor;
    }
}

impl CanScale for Triangle {
    fn scale(&mut self, factor: f64) {
        self.base *= factor;
        self.height *= factor;
    }
}

let mut shape = Shape::Rectangle(Rectangle { width: 2.0, height: 2.0 });
shape.scale(2.0);
assert_eq!(shape.area(), 16.0);
```

A trait may mix reading and mutating methods, by-value and by-reference receivers, extra arguments,
methods with their own type parameters, associated types, and `async` methods, all dispatched the
same way; the [`#[cgp_auto_dispatch]`](../cgp/reference/macros/cgp_auto_dispatch.md) reference
covers how each shape expands, and what the macro refuses, such as `Self` outside the receiver and
an associated const.

## Widening and narrowing the shape set

Two enums that share variants interconvert with no hand-written conversion, through the
[casting traits](../cgp/reference/traits/cast.md). A wider `ShapePlus` adds a `Triangle` case
alongside the two `Shape` already has:

```rust
#[derive(Debug, PartialEq, CgpData)]
pub enum ShapePlus {
    Triangle(Triangle),
    Rectangle(Rectangle),
    Circle(Circle),
}
```

Upcasting a `Shape` into `ShapePlus` always succeeds, since every `Shape` variant has a home in the
wider enum; downcasting back may fail, returning the value untouched when its variant has no home in
the narrower target:

```rust
let shape = Shape::Circle(Circle { radius: 5.0 });
let wider: ShapePlus = shape.upcast(PhantomData::<ShapePlus>);
assert_eq!(wider, ShapePlus::Circle(Circle { radius: 5.0 }));

let narrowed = ShapePlus::Circle(Circle { radius: 5.0 }).downcast(PhantomData::<Shape>);
assert_eq!(narrowed.ok(), Some(Shape::Circle(Circle { radius: 5.0 })));
```

A `ShapePlus::Triangle` cannot narrow to `Shape`, so its `downcast` returns `Err(remainder)`. The
remainder is the partial enum with the already-tried variants ruled out, and it can be narrowed
again against another candidate with `downcast_fields`, narrowing a leftover `Triangle` into a
`TriangleOnly` enum, which here cannot fail:

```rust
#[derive(Debug, PartialEq, CgpData)]
pub enum TriangleOnly {
    Triangle(Triangle),
}
```

## The dispatch combinators

The same dispatch can be assembled by hand from the
[dispatch combinators](../cgp/reference/providers/dispatch_combinators.md), which serve a
[`Computer`](../cgp/reference/components/computer.md) input through a list of handlers. Each
variant's handler is a `Computer` provider, here one written with
[`#[cgp_computer]`](../cgp/reference/macros/cgp_computer.md) from a function that forwards to the
trait method, so the provider `ComputeArea` serves every payload that implements `HasArea`:

```rust
#[cgp_computer]
fn compute_area<T: HasArea>(shape: T) -> f64 {
    shape.area()
}
```

A *matcher* then runs the handlers over the enum's variants:

```rust
use cgp::extra::dispatch::{ExtractFieldAndHandle, HandleFieldValue, MatchWithHandlers};

let circle = Shape::Circle(Circle { radius: 5.0 });

let area = MatchWithHandlers::<Product![
    ExtractFieldAndHandle<Symbol!("Circle"), HandleFieldValue<ComputeArea>>,
    ExtractFieldAndHandle<Symbol!("Rectangle"), HandleFieldValue<ComputeArea>>,
]>::compute(&(), PhantomData::<()>, circle);
```

Each `ExtractFieldAndHandle` tries one variant by its [`Symbol!`](../cgp/reference/macros/symbol.md)
name and, on a match, hands the payload to `ComputeArea`; the list runs first-match-wins, and once
every variant has been tried the remainder is uninhabited, so the match is provably exhaustive with
no wildcard arm. `#[cgp_auto_dispatch]`'s walk follows the same steps: one step per variant, the
payload's own `area` on a match, and an uninhabited remainder at the end.

Spelling out one adapter per variant is mechanical, so `MatchWithValueHandlers` is the shorthand
that derives the same list from the enum's own variant list; naming the per-variant provider once
dispatches the whole enum:

```rust
let circle = Shape::Circle(Circle { radius: 5.0 });
let _area = MatchWithValueHandlers::<ComputeArea>::compute(&(), PhantomData::<()>, circle);
```

The matcher is a `Computer` provider invoked with a unit context `&()`, because the per-variant
logic depends only on the payload. The combinators earn their place over `#[cgp_auto_dispatch]` when
the dispatch should run through a context's wiring, as the next section shows.

## Wiring dispatch into a context

Rather than implement the operation directly on the enum, the dispatch can be wired into a context's
[`Computer`](../cgp/reference/components/computer.md) component, keyed on the *input* type. The
`open` statement of [`delegate_components!`](../cgp/reference/macros/delegate_components.md) stores
per-type entries on the context, and each path key names the component and then one segment per type
parameter of `CanCompute<Code, Input>`. A per-entry generic `<Code>` as the first segment matches
any code, so the second segment alone selects the provider. A bare payload type routes straight to
its computer, while an enum routes to the matcher, which dispatches each extracted payload back
through the context's own wiring:

```rust
pub struct App;

delegate_components! {
    App {
        open ComputerComponent;

        @ComputerComponent.<Code> Code.[Circle, Rectangle, Triangle]: ComputeArea,
        @ComputerComponent.<Code> Code.[Shape, ShapePlus]: MatchWithValueHandlers,
    }
}
```

The brackets group alternatives for one segment, so each line wires several input types to one
provider. Existing code often writes the same dispatch as a nested `UseInputDelegate` table,
`ComputerComponent: UseInputDelegate<new AreaComputers { … }>`, which the
[dispatching per type](../cgp/guides/dispatching-per-type.md) guide compares with this form.

A `Circle` input resolves to `ComputeArea` directly. A `Shape` or `ShapePlus` input resolves to
`MatchWithValueHandlers`, written here with no provider argument, so it defaults to
[`UseContext`](../cgp/reference/providers/use_context.md) and dispatches each extracted payload
*back through* `App`'s own `ComputerComponent` rather than to a fixed handler. That is why the
payload types share the table: the matcher routes a `Circle` payload to whatever `App` wires for
`Circle`, which here is `ComputeArea`.

Routing through the context is what makes individual variants overridable. Swapping the handler for
one shape (wiring `Circle` to an optimized provider, say) is a change to one entry of the table that
leaves the matcher and every other variant untouched, precisely because the matcher never names
`ComputeArea` itself. Pinning the matcher to a concrete provider as
`MatchWithValueHandlers<ComputeArea>` is the other option, used when the dispatch should bypass the
context entirely, as in the unit-context calls earlier.

Because shape handlers are leaves (`ComputeArea` never calls back into the dispatcher) the enums can
wire `MatchWithValueHandlers` directly. A *recursive* visitor cannot: the
[expression interpreter](expression-interpreter.md) routes its enum through a thin wrapper provider
instead, to break the trait-resolution cycle that its self-recursive handlers would otherwise
create. Because CGP wiring is [checked lazily](../cgp/concepts/check-traits.md), a
[`check_components!`](../cgp/reference/macros/check_components.md) block asserts at compile time
that both enums are fully dispatchable, listing each as a `(Code, Input)` pair for the generic
`Computer` component:

```rust
check_components! {
    App {
        ComputerComponent: [
            ((), Shape),
            ((), ShapePlus),
        ],
    }
}
```
