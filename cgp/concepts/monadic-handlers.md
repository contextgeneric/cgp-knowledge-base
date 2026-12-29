# Monadic handlers

A monadic pipeline is a list of handlers in which each step's output decides whether the next step
runs. A marker type, the *monad*, says which half of an output goes on and which half ends the
pipeline.

## Purpose

Plain composition with [`PipeHandlers`](../reference/providers/handler_combinators.md) hands the
whole output of a step to the next one. For a [`Computer`](../reference/components/computer.md)
whose steps return a `Result`, that is seldom wanted: the second step takes a value, and the first
gives an `Ok` or an `Err`. In plain Rust, `Result::and_then` makes that connection. A monad makes it
for a list of providers, so that a context can wire the whole list as one handler.

The fallible handlers need a monad less often. `TryComputer` and `Handler` return the context's
error in a `Result` of their own, and `PipeHandlers` already stops at the first one. A monad there
branches on a second `Result` inside the success.

CGP ships three monads, two of them named after the combinator of `Result` that they match:

- **`AndThenMonadic`** goes on with the value of an `Ok`, and stops at the first `Err`.
- **`OrElseMonadic`** goes on with the error of an `Err`, and stops at the first `Ok`. It suits a
  list of attempts, where each one runs only after the one before it failed.
- **`IdentMonadic`** goes on with every output, as plain composition does.

Two monads can be stacked for a `Result` inside a `Result`, and a program can define a monad over
another type, such as `Option`.

## Behavior

A pipeline runs its handlers from left to right. The first one takes the pipeline's input. When its
output is the half that goes on, the value inside is the input of the second handler, and so on down
the list. The other half becomes the output of the pipeline, and the handlers after it do not run.

A step that stops the pipeline has to give the type that the whole pipeline returns. So under
`AndThenMonadic` every step has the same error type, and none converts an error, as a `?` would.

The pipeline exists in types alone. The monad is a marker, the list is a [type-level
list](../reference/macros/product.md), and the compiler builds one provider from both. A call
costs the branches that the same code in plain Rust would have.

## Example

`Increment` adds one to a `u8`, and reports an overflow as an error. Three of them under
`AndThenMonadic` stop at the first overflow:

```rust
use cgp::extra::handler::{CanCompute, ComputerComponent};
use cgp::extra::monad::monadic::and_then::AndThenMonadic;
use cgp::extra::monad::providers::PipeMonadic;
use cgp::prelude::*;

#[cgp_computer]
pub fn increment(value: u8) -> Result<u8, &'static str> {
    value.checked_add(1).ok_or("overflow")
}

pub struct App;

delegate_components! {
    App {
        ComputerComponent: PipeMonadic<AndThenMonadic, Product![Increment, Increment, Increment]>,
    }
}

assert_eq!(App.compute(PhantomData::<()>, 1), Ok(4));
assert_eq!(App.compute(PhantomData::<()>, 254), Err("overflow"));
```

For `254`, the first step gives `Ok(255)`, the second one gives the error, and the third does not
run. The same list under `IdentMonadic` does not serve `App`, because the second `Increment` would
get a `Result` and takes a `u8`.

The [monad providers](../reference/providers/monad_providers.md) have the pipeline to choose for
each handler component, the stacked monads, and how to write one. The matchers among the
[dispatch combinators](../reference/providers/dispatch_combinators.md) are pipelines under
`OrElseMonadic`: each step tries one variant of an enum, and passes the rest on.
