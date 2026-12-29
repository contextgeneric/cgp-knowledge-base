# `#[cgp_producer]`

`#[cgp_producer]` turns a function with no parameters into a [`Producer`](../components/producer.md)
provider: it generates the provider struct, the provider impl, and the wiring that returns the
produced value from every handler shape.

## Purpose

`#[cgp_producer]` defines a handler that takes no input, such as one returning a constant. It is the
input-less sibling of [`#[cgp_computer]`](cgp_computer.md): the author writes a plain function, and
the macro builds the provider struct and impl around it. Where `#[cgp_computer]` implements a
[`Computer`](../components/computer.md), `#[cgp_producer]` implements a
[`Producer`](../components/producer.md), whose method takes only the context and the `Code` tag.

A single producer serves all nine members of the [handler family](../../concepts/handlers.md),
because a handler that ignores its input behaves like a producer. Each member accepts any input, a
borrow included, and returns the produced value. Its usual place is
[the first step of a pipeline](../providers/handler_combinators.md#the-members-that-a-pipeline-lacks),
as in `PipeHandlers<Product![MagicNumber, Double]>`, where it gives the value that the later steps
transform.

**The function cannot reach its context**, since it has no parameters at all, so a producer that
reads a field, names an abstract type, or calls another trait is a `Producer` provider written with
[`#[cgp_impl]`](cgp_impl.md). That covers most real producers, which leaves this macro for
constants and pure seeds. A step that should pass its input through unchanged is
[`ReturnInput`](../providers/handler_combinators.md) rather than a producer.

## Syntax

`#[cgp_producer]` is applied to a free function and takes an optional provider name:

```rust
#[cgp_producer]
fn magic_number() -> u64 {
    42
}

#[cgp_producer(TheAnswer)]
fn magic_number() -> u64 {
    42
}
```

The provider's name defaults to the function name in PascalCase, so `magic_number` produces
`MagicNumber`, and an explicit argument is used verbatim. A raw identifier loses its `r#` prefix
first, so `r#loop` produces `Loop`. The return type becomes the producer's
output, and an omitted return type is `()`.

A return type written as the bare `Result<T, E>` makes the producer fallible, as it does for
[`#[cgp_computer]`](cgp_computer.md): `produce`, `compute`, and `compute_async` give the whole
`Result`, and `try_compute` and `handle` fail with its `Err`, so a pipeline of fallible steps that
such a producer starts stops there. `E` must then be
[the context's error type](cgp_computer.md#known-limitations). Any other type is a plain value, a
qualified `core::result::Result<T, E>` included, so its error
[is returned as a success](cgp_computer.md#known-limitations).

The provider is `pub` whatever the function is, so [each type in the output has to be
`pub`](cgp_computer.md#syntax) too. As there, a function whose name gives that of a type needs a
provider name (`E0428`), and an `unsafe` function fails with an `E0133`.

The function must have the shape a producer can take, and the macro rejects each departure with an
error pointing at the offending part of the signature:

- **Parameters**: a producer takes no input and no receiver, so any parameter fails with
  `Producer functions cannot have parameters`.
- **`async`**: the `Producer` trait is synchronous, so an `async` function fails with
  `Producer functions cannot be async`.
- **Generic parameters**: the generated impl has no place for them, so they fail with
  `Producer functions must have empty generic parameters`.
- **`impl Trait` in the return type**: the generated impl's `Output` type cannot hold it, so it
  fails with ``Producer functions cannot return `impl Trait` ``.
- **A `Result` in another form than `Result<T, E>`**: an alias with one argument, such as
  `io::Result<T>` imported as `Result<T>`, whose error the macro cannot tell, and the spellings
  that [`#[cgp_computer]`](cgp_computer.md#syntax) rejects too. It fails with
  ``A `Result` return type must be written as `Result<T, E>`, naming its error type``.

## Syntax Grammar

The attribute argument is a single optional provider name:

```ebnf
CgpProducerArgs -> ProviderName?

ProviderName    -> IDENTIFIER
```

An omitted name defaults to the function name in PascalCase. The annotated function is plain Rust,
constrained to a producer's shape as Syntax describes.

## Expansion

The macro's expansion is three items: the original function unchanged, a `#[cgp_new_provider]` impl
of [`Producer`](../components/producer.md) that calls the function, and a `delegate_components!`
block that wires the rest of the handler family to the
[`PromoteProducer`](../providers/handler_combinators.md) bundle. The macro builds those two macros'
input itself and lowers it in place, so what it emits is their expansion with every CGP name fully
qualified, and the generated code needs no `use cgp::prelude::*` in scope. The form below shows that
input, which is the readable view. Given:

```rust
#[cgp_producer]
pub fn magic_number() -> u64 {
    42
}
```

the macro emits the function followed by the expansion of:

```rust
#[cgp_new_provider]
impl<__Context__, __Code__> Producer<__Context__, __Code__> for MagicNumber {
    type Output = u64;

    fn produce(_context: &__Context__, _code: PhantomData<__Code__>) -> Self::Output {
        magic_number()
    }
}

delegate_components! {
    MagicNumber {
        [
            ComputerComponent,
            ComputerRefComponent,
            TryComputerComponent,
            TryComputerRefComponent,
            AsyncComputerComponent,
            AsyncComputerRefComponent,
            HandlerComponent,
            HandlerRefComponent,
        ]:
            PromoteProducer<Self>,
    }
}
```

The [`#[cgp_new_provider]`](cgp_provider.md#cgp_new_provider) attribute declares the `MagicNumber`
struct and derives its `IsProviderFor` impl. The context and code parameters use the reserved
names `__Context__` and `__Code__`, and `produce` ignores both and calls the function.

The table gives all eight other members to the bundle
[`PromoteProducer<Self>`](../providers/handler_combinators.md#promotion-bundles). A function that
returns `Result<T, E>` gets `PromoteTryProducer<Self>` instead, and nothing else in the expansion
differs.

The fallible members need the context to wire `ErrorTypeProviderComponent`, imported from
`cgp::core::error`, while `produce` and `compute` do not.

## Examples

This example defines a producer and a context that supplies the error type the fallible shapes need,
then reads the value through each handler shape:

```rust
use cgp::prelude::*;
use cgp::core::error::ErrorTypeProviderComponent;
use cgp::extra::handler::{Computer, Handler, Producer, TryComputer};

#[cgp_producer]
pub fn magic_number() -> u64 {
    42
}

pub struct App;

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
    }
}

fn main() {
    assert_eq!(MagicNumber::produce(&App, PhantomData::<()>), 42);
    assert_eq!(MagicNumber::compute(&App, PhantomData::<()>, ()), 42);
    assert_eq!(MagicNumber::try_compute(&App, PhantomData::<()>, "ignored"), Ok(42));

    // The future resolves to Ok(42).
    let _future = MagicNumber::handle(&App, PhantomData::<()>, ());
}
```

`App` wires an error type for `try_compute` and `handle`, which return `Ok`, since the function
returns no `Result`.

## Known issues

- **The names of the generated parameters can clash.** Severity: low. Confidence: confirmed. The
  impl calls them `_context` and `_code`. A function with one of these names fails with an
  `E0618`, also with a provider name in the attribute, a static with an `E0530`, and a constant
  with an `E0308`. Rename the item. [`#[cgp_computer]`](cgp_computer.md#known-issues) has the same
  issue, with the fix.
