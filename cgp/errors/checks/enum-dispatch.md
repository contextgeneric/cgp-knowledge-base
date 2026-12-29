# A variant that dispatch cannot serve

An enum is dispatched on its variants, and the payload of one variant lacks the provider or the
trait that the dispatch calls. The error is found at the step of that variant, inside a hidden
walk over the enum's variants. The class covers
[`UseDispatch`](../../reference/providers/use_dispatch.md), which
[`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md) implements, and
[`#[cgp_auto_dispatch]`](../../reference/macros/cgp_auto_dispatch.md).

An enum that borrows fails for a lifetime instead, as
[extensible data](../data/extensible-data.md#a-view-of-every-lifetime-on-a-borrowed-enum)
describes.

## Under `UseDispatch`

`UseDispatch` sends each payload to its own provider. By default that is the one that the context
wires for it:

```rust
#[cgp_component(Encoder)]
#[derive_dispatch]
pub trait CanEncode<T> {
    fn encode(&self, #[dispatch] value: &T) -> String;
}

#[derive(CgpData)]
pub enum FooBar {
    Foo(Foo),
    Bar(Bar),
}

pub struct App;

delegate_components! {
    App {
        open EncoderComponent;

        @EncoderComponent.Foo: EncodeFoo, // `Bar` has no entry
        @EncoderComponent.FooBar: UseDispatch,
    }
}

check_components! {
    App {
        EncoderComponent: FooBar,
    }
}
```

The variant fails for one of these reasons:

- **A payload without a provider,** as `Bar` here. Where the enum is the context, the payload
  lacks the consumer trait.
- **Another associated type.** `UseDispatch` takes an associated type from the first variant's
  provider, and every other variant has to give the same one.
- **Another imported type.** Where the enum is the context, a
  [`#[use_type]`](../../reference/attributes/use_type.md) type such as `Error` belongs to the
  enum, and each payload has to have the same.
- **No variant at all.** An empty enum has no first variant, so `UseDispatch` implements no trait
  with an associated type for it.

### The raw diagnostic

The error that names the variant's payload has the cause. Its `required for …` notes pass through
the walk's trait, as `__CgpDispatchWalk__Encoder__encode`, once for each variant that the walk
tried. An error on `UseDispatch` itself, as
`` the trait bound `UseDispatch: Encoder<App, FooBar>` is not satisfied ``, can stand before it
and says nothing about the variant:

| Reason | Error that has the cause |
| --- | --- |
| no provider for an argument | `E0277`, `UseContext: Encoder<App, Bar>` |
| no consumer trait on a payload that is a context | `E0277`, `UseContext: AreaCalculator<Square>`, which is the only error |
| another associated type | `E0271`, `<UseContext as Summarizer<App, Pen>>::Summary == String` |
| another imported type | `E0271`, `<Loud as HasErrorType>::Error == String`, which is the only error |
| no variant | `E0277`, `Void: __CgpDispatchType__Summarizer__Summary<App, UseContext>` |

### How cargo-cgp presents it

The tree goes through the walk to the variant that fails, by a step such as
``[CGP-E105] the dispatch of `encode` to the variant `Bar` ``, and on to the cause:

- **No provider:** the missing entry,
  ``[CGP-E001] missing wiring for `@EncoderComponent.Bar` on `App` ``. For a payload that is a
  context, it is the entry in the payload's own wiring, or what its provider lacks, such as a
  field.
- **Another type:** a `[CGP-E005]` that names what gives the type, as
  ``associated type `Summary` of `Summarizer` on `SummarizePen` is `u32`, but `String` is required``.
  For a pipeline, it names the composition, whose last stage gives the type.
- **A variant without fields** has the payload `Nil`, and the entry is one for `Nil`.
- **No variant:** rustc's error stays, on `Sum![]`, with a tree and without a code of its own.

### Resolving it

- **No provider:** wire the payload, or implement the consumer trait for it.
- **Another type:** make every variant's provider give the type of the first variant. For an
  imported type, wire each payload's to that of the enum.
- **No variant:** implement the provider trait for the empty enum by hand, in place of
  `UseDispatch`.

## Under `#[cgp_auto_dispatch]`

The macro implements a plain trait for every extensible enum whose payloads all implement it. So a
payload without the trait leaves the enum without it, and the error appears where the enum is
used:

```rust
#[cgp_auto_dispatch]
pub trait HasArea {
    fn area(&self) -> f64;
}

impl HasArea for Circle {
    fn area(&self) -> f64 {
        core::f64::consts::PI * self.radius * self.radius
    }
}

#[derive(CgpData)]
pub enum Shape {
    Circle(Circle),
    Square(Square), // `Square` has no impl of `HasArea`
}
```

The raw error depends on the use, and none names the missing impl:

- **A method call,** as `shape.area()`, is an `E0599`: the method "exists for enum `Shape`, but
  its trait bounds were not satisfied". The notes have the walk's bound on the whole variant list.
- **A call by path or a bound,** as `T: HasArea`, is an `E0277` on `Square: HasFields`, and
  another on `Square: HasExtractorRef`. These are bounds of the macro's impl, which could also
  apply to `Square`. The derive that they seem to ask for is not the fix.
- **A payload with another associated type** is an `E0271` by path,
  `<Square as HasUnit>::Unit == String`, and the same `E0599` for a method call.

`cargo-cgp` names the variant,
``[CGP-E003] the payload `Square` of the variant `Square` does not implement `HasArea` ``, for all
three uses. The `E0271` of a call by path keeps rustc's text.

**Implement the trait for the payload.** Two payloads cannot take an impl, because it
[would overlap the macro's own](../wiring/dispatch-overlap.md): a foreign type such as `String`,
and the `Nil` of a variant without fields. Give the variant a struct of your own, as `Text(Text)`
with `pub struct Text(pub String);`, or `Empty(Empty)`.
