# `#[cgp_computer]`

`#[cgp_computer]` turns a plain function into a [`Computer`](../components/computer.md) provider: it
generates the provider struct, the provider impl, and the wiring that fills in the rest of the
handler family by promotion.

## Purpose

`#[cgp_computer]` lets a handler be written as an ordinary Rust function. A handler is normally a
provider struct with impls across [`Computer`](../components/computer.md),
[`TryComputer`](../components/try_computer.md), `AsyncComputer`, and
[`Handler`](../components/handler.md), each carrying the same `context`, `code`, and `input`
plumbing. For a computation as small as adding two numbers, that plumbing outweighs the computation.
The macro plays the role for handlers that [`#[cgp_fn]`](cgp_fn.md) plays for blanket-impl traits:
the author writes only the function, and the macro builds the provider around it.

One function definition yields a provider for several members of the
[handler family](../../concepts/handlers.md). The macro reads from the signature whether the
function is `async`, and whether it returns a `Result`. From those it picks a base trait to
implement and a [promotion bundle](../providers/handler_combinators.md#promotion-bundles) that
derives the others.

**The function cannot reach its context.** It has no receiver and no context parameter, so
`#[implicit]` arguments and `#[uses]` have nothing to attach to, and it can only transform its
inputs. A computation that needs a field, an abstract type, or another trait of the context is a
`Computer` or `Handler` provider written with [`#[cgp_impl]`](cgp_impl.md). A computation with no
input is a [`#[cgp_producer]`](cgp_producer.md), and an operation called as a method on the context
rather than composed as a pipeline step is a [`#[cgp_fn]`](cgp_fn.md).

### The members that a function answers

A context can wire the provider to each member that this table names, by whether the function is
`async` and by what its parameters are:

| Function | `Computer`, `TryComputer` | `AsyncComputer`, `Handler` | `ComputerRef`, `TryComputerRef` | `AsyncComputerRef`, `HandlerRef` |
| --- | --- | --- | --- | --- |
| one parameter by reference, as `&T`, `&str`, or `&[T]` | yes | yes | yes | yes |
| one parameter of a type parameter, as `value: T`, whose bounds a borrow meets, with an output that does not name `T` | yes | yes | yes | yes |
| any other parameters, as `u64`, none, or several | yes | yes | no | no |
| `async` | no | as above | no | as above |

A borrowed member gives the function a borrow of its input, for any lifetime. So
`fn double(value: &u64) -> u64` answers `compute_ref` for the input `u64`, and
`fn add(a: u64, b: u64) -> u64` does not. Nor does a function over `&'static str`, or
`fn add(a: &u64, b: &u64) -> u64`, whose input is a tuple of borrows and not a borrow of a tuple.
A function [whose output borrows from its input](../components/computer.md#known-limitations)
answers the owned members alone.

**The borrow has to meet the bounds of a type parameter,** since it takes the place of `T`. So
`fn show<T: Display>(value: T) -> String` answers `compute_ref` for `u64`, as `&u64` is `Display`
too. One over `T: Into<u64>`, `T: Default`, or `T: 'static` answers only the owned members there.
Take the parameter by reference, as `value: &T`, and the bounds hold for `u64` itself.

**The fallible members need an error type on the context.** Without an entry for
`ErrorTypeProviderComponent`, imported from `cgp::core::error`, `TryComputer` and `Handler` fail
on `HasErrorType` while `compute` works.

## Syntax

`#[cgp_computer]` is applied to a free function and takes an optional provider name:

```rust
#[cgp_computer]
fn add(a: u64, b: u64) -> u64 {
    a + b
}

#[cgp_computer(MyAdder)]
fn add(a: u64, b: u64) -> u64 {
    a + b
}
```

The provider's name defaults to the function name in PascalCase, so `add` produces `Add`, and an
explicit argument is used verbatim. A raw identifier loses its `r#` prefix first, so `r#type`
produces `Type`. The rest of the function maps onto the handler in these ways:

- **Parameters** become the handler's input. Only their types are read, since each input is
  rebound as `arg_i`, so a destructuring pattern such as `(a, b): (u64, u64)` is accepted.
- **The return type** becomes the handler's output, and decides between the value and `Result`
  bundles. An omitted return type is `()`.
- **Generic parameters and the `where` clause** carry over to the generated impl.
- **`async`** selects the asynchronous base trait.

**Each type in the output has to be `pub`,** the error of a `Result` included. The provider is `pub`
whatever the function is, because a `pub` context can be wired to a `pub` provider alone. A private
or `pub(crate)` type in the output fails with ``E0446: private type `Point` in public interface`` on
the attribute, although nobody wrote that interface:

```rust
struct Point;

#[cgp_computer]
fn origin(_input: u8) -> Point {
    Point
}
```

Write `pub struct Point;`. The type may stand in a private module, which it does not leave by this.
A private type among the inputs is accepted.

**A borrow in the output needs a named lifetime,** as `fn first<'a>(text: &'a str) -> &'a str`.
The lifetime that Rust lets a function leave out [is not filled in](#known-issues).

**A function and a type of one name clash.** `fn circle(radius: f64) -> Circle` declares a second
`Circle`, the provider, and fails with ``E0428: the name `Circle` is defined multiple times``.
Name the provider, as `#[cgp_computer(MakeCircle)]`.

**Only the bare two-argument `Result<T, E>` counts as fallible.** The macro reads the return type's
tokens, not its meaning, so a return type whose first token is `Result` must be written exactly as
`Result<T, E>`. Any other form that starts with `Result` is rejected with
`` A `Result` return type must be written as `Result<T, E>`, naming its error type ``. Examples are
a one-argument alias such as `anyhow::Result`'s `Result<u64>`, whose error the macro cannot tell, a
trailing comma, as `Result<T, E,>`, the form `Result::<T, E>`, and a type of your own called
`Result`. A return type that starts with anything else is a plain value, also when it names a
`Result` by a path or by another name. [Known limitations](#known-limitations) says what happens to
its error.

The function must have a shape a provider can take, and the macro rejects these departures with an
error pointing at the offending part of the signature:

- **A `self` receiver** fails with `Computer functions cannot have a receiver`. A handler provider
  has no receiver of its own, because the handler machinery passes the context in as a separate
  argument.
- **`impl Trait`**, which a provider impl's trait arguments and `Output` type cannot hold, fails
  with
  ``Computer function parameters cannot use `impl Trait`; declare a generic parameter instead`` in
  a parameter, and with ``Computer functions cannot return `impl Trait` `` in the return type.
- **A type or const parameter that no argument type names**, as in
  `fn parse<T: FromStr>(value: String) -> Option<T>`, fails with
  ``the parameter `T` appears in no argument type, so the generated `Computer` impl cannot determine it``,
  since the generated impl's trait arguments carry only the input types. A parameter another bound
  names is accepted, since a bound such as `I: IntoIterator<Item = T>` on an input `I` determines
  `T`, and so is one named inside a type macro, as in `pair: Product![T, T]`. A bound that names
  the parameter without determining it, as `I: Into<T>`, is accepted too, and the compiler then
  rejects the impl with [`E0207`](../../errors/rust-codes.md#parameters-of-an-impl). So does a
  parameter that only a projection names, as in `items: Vec<T::Item>`, and a lifetime that only
  the output names. [Known limitations](#known-limitations) has the ways around.

The macro has no message of its own for two more forms. An `unsafe` function fails with `E0133` in
the generated call. A `#[cfg]` on a parameter fails with `E0061`, because CGP's macros do not
support `#[cfg]` and the call passes the argument in any case.

## Syntax Grammar

The attribute argument is a single optional provider name:

```ebnf
CgpComputerArgs -> ProviderName?

ProviderName    -> IDENTIFIER
```

An omitted name defaults to the function name in PascalCase. The annotated function itself is plain
Rust; the macro reads its shape to choose the base trait and bundle, as Expansion describes.

## Expansion

The macro's expansion is three items: the original function unchanged, a `#[cgp_new_provider]` impl
of a base handler trait that calls the function, and a `delegate_components!` block that wires the
other handler components to a promotion bundle. The macro builds those two macros' input itself and
lowers it in place, so what it emits is their expansion (the provider struct, the impl, its
`IsProviderFor` impl, and one `DelegateComponent` impl per wired component) with every CGP name
fully qualified, which is why the generated code needs no `use cgp::prelude::*` in scope. The forms
below show that input, which is the readable view. Two independent choices decide the base trait and
the bundle, as this table shows:

| Function | Base trait | Bundle for the other components |
|---|---|---|
| synchronous, returns a value | `Computer` | `PromoteComputer<Self>` |
| synchronous, returns `Result<T, E>` | `Computer` | `PromoteTryComputer<Self>` |
| `async`, returns a value | `AsyncComputer` | `PromoteAsyncComputer<Self>` |
| `async`, returns `Result<T, E>` | `AsyncComputer` | `PromoteHandler<Self>` |

### Returning a plain value

A synchronous function returning a plain value implements [`Computer`](../components/computer.md).
Given:

```rust
#[cgp_computer]
fn add(a: u64, b: u64) -> u64 {
    a + b
}
```

the macro emits the function followed by the expansion of:

```rust
#[cgp_new_provider]
impl<__Context__, __Code__> Computer<__Context__, __Code__, (u64, u64)> for Add {
    type Output = u64;

    fn compute(
        _context: &__Context__,
        _code: PhantomData<__Code__>,
        (arg_0, arg_1): (u64, u64),
    ) -> Self::Output {
        add(arg_0, arg_1)
    }
}

delegate_components! {
    Add {
        [
            ComputerRefComponent,
            TryComputerComponent,
            TryComputerRefComponent,
            AsyncComputerComponent,
            AsyncComputerRefComponent,
            HandlerComponent,
            HandlerRefComponent,
        ] ->
            PromoteComputer<Self>,
    }
}
```

The input type is the function's parameter types written inside parentheses, and the body
destructures it back into arguments. Two parameters give the tuple `(u64, u64)`. A single parameter
gives `(u64)`, which is the type `u64` itself rather than a one-element tuple, so a one-argument
computer is called with the bare value. No parameters give `()`.

The [`#[cgp_new_provider]`](cgp_provider.md#cgp_new_provider) attribute declares the `Add` struct
and derives its `IsProviderFor` impl, as it does for any provider, with the params tuple
`(__Code__, (u64, u64))`. The wiring uses the `->` operator of
[`delegate_components!`](delegate_components.md) rather than `:`, so each listed key resolves to
`PromoteComputer<Self>`'s own entry for that key rather than to the bundle itself, and
`ComputerComponent` is absent from the list because `Add` implements it directly. The context and
code parameters use the reserved names `__Context__` and `__Code__`. The table lists every other
member, also those that `Add` [cannot answer](#the-members-that-a-function-answers). An entry for
`ComputerRef` is therefore no promise: a context that wires `ComputerRefComponent: Add` fails at
its check.

### Returning a `Result`

A synchronous function returning `Result` keeps `Computer` as its base, with the `Result` as its
`Output`, and takes the bundle `PromoteTryComputer<Self>`. So `compute` gives the whole `Result`,
and `try_compute` and `handle` fail with its `Err`. Given:

```rust
#[cgp_computer]
fn add_with_error(a: u64, b: u64) -> Result<u64, String> {
    a.checked_add(b).ok_or_else(|| "Overflow".to_string())
}
```

the `Computer` impl has `Output = Result<u64, String>`. The fallible members work in a context
[whose error type is `String`](#known-limitations).

### Asynchronous functions

An `async` function implements `AsyncComputer` instead: the generated method is `compute_async`,
and it `.await`s the function call. Its table has `AsyncComputerRefComponent`, `HandlerComponent`,
and `HandlerRefComponent` alone, because no synchronous member can be made from an async one.

### Generics and references

The function's generic parameters and bounds move onto the generated impl, ahead of `__Context__`
and `__Code__`. For example:

```rust
#[cgp_computer]
pub fn add_generic<T: core::ops::Add<Output = T>>(a: T, b: T) -> T {
    a + b
}
```

produces an impl over `<T: Add<Output = T>, __Context__, __Code__>`, so the provider `AddGeneric`
is itself generic over `T`. A reference parameter is preserved in the input type:
`fn to_string_ref<Value: Display>(value: &Value) -> String` becomes a `Computer` whose input is
`&Value`. So it serves the `…Ref` members too.

## Examples

This example defines a computer and a context that supplies the error type the fallible shapes
need, then calls the four owned members on the one provider:

```rust
use cgp::prelude::*;
use cgp::core::error::ErrorTypeProviderComponent;
use cgp::extra::handler::{AsyncComputer, Computer, Handler, TryComputer};

#[cgp_computer]
fn add(a: u64, b: u64) -> u64 {
    a + b
}

pub struct App;

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
    }
}

fn main() {
    assert_eq!(Add::compute(&App, PhantomData::<()>, (1, 2)), 3);
    assert_eq!(Add::try_compute(&App, PhantomData::<()>, (1, 2)), Ok(3));

    // Both futures resolve to the same result: 3 and Ok(3).
    let _future = Add::compute_async(&App, PhantomData::<()>, (1, 2));
    let _future = Add::handle(&App, PhantomData::<()>, (1, 2));
}
```

Because `add` returns a plain `u64`, `try_compute` and `handle` always succeed. With
`add_with_error` in its place, `compute` returns the `Result`, and the fallible calls fail with
`Err("Overflow")` when the addition overflows.

## Known issues

- **A lifetime that the signature leaves out is not filled in.** Severity: medium. Confidence:
  confirmed. `fn first(text: &str) -> &str` fails with "missing lifetime in associated type", on
  the `&` of the output, and `Cow<'_, str>` as the output fails with `E0637`. Rust accepts both on
  a plain function. Name the lifetime, as `fn first<'a>(text: &'a str) -> &'a str`. An input such
  as `Cow<str>` fails with `E0726`, and needs `Cow<'_, str>`. A fix would name each left-out
  lifetime of a parameter, and give the output the one that Rust's rules select.
- **The names of the generated parameters can clash.** Severity: low. Confidence: confirmed. The
  impl calls them `arg_0`, `arg_1`, `_context`, and `_code`. A function with one of these names is
  hidden by the parameter (`E0618`), also with a provider name in the attribute. A constant called
  `arg_0` gives an `E0005`, and a static called `_context` an `E0530`. Rename the item. A fix
  would write reserved names, as `__arg_0__`. [`#[cgp_producer]`](cgp_producer.md#known-issues)
  has the issue too.

## Known limitations

- **An error behind any other spelling of `Result` is returned as a success.** A macro sees the
  tokens of a type and not what they name, so no rule could find every alias. One spelling counts,
  and the others are plain values: `core::result::Result<u64, String>`, `io::Result<u64>`,
  `anyhow::Result<u64>`, an alias such as `Res<u64>`, and a `Result<T, E>` in parentheses. Such a
  function is wired to `PromoteComputer`, or to `PromoteAsyncComputer` when it is `async`. Its
  `try_compute` and `handle` then give `Ok(Err(…))`, which only the output type shows: a function
  that returns `io::Result<()>` reports a full disk as a success. Write the type out in the
  signature of a fallible function, as `Result<(), std::io::Error>`. A rule by the last name of
  the path would accept the qualified forms and refuse `io::Result<u64>`, which compiles today.
- **The error of a function must be the context's own.** The bundles pass the `Err` on as it is. A
  function returning `Result<u64, ParseIntError>` fails its fallible members with [an
  `E0271`](../../errors/checks/check-trait-failure.md#when-a-function-returns-another-error-type)
  on a context whose error type is `String`. Raising the error would ask every context for a
  raiser of that type, also those that have the same error. Convert the error inside the function,
  or write a [`TryComputer`](../components/try_computer.md#examples) provider that raises it. A
  bundle that raises could be added beside the present ones.
- **A parameter that only the output names is refused.** The input types are all that a caller
  gives to a provider without parameters, so nothing would choose the `T` of
  `fn parse<T: FromStr>(text: String) -> Option<T>`. Take an argument whose type names it, as
  `_target: PhantomData<T>`, or write a provider with the parameter by hand, as `ParseAs<T>`.
  Supporting it would make the generated struct generic, which changes how it is named and wired.
