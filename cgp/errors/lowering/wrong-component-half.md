# Wrong component half

A definition names one half of a component where the other half belongs, or applies `#[cgp_impl]`
to a trait that is no component. A component has
[two halves](../../concepts/consumer-and-provider-traits.md): the consumer trait
`CanCalculateArea`, and the provider trait `AreaCalculator<Context>`, with the context as its
first argument. The macros write that argument by the position, so the wrong half gets one too
many or one too few, and the compiler reports an `E0107`.

**An `E0107` on a trait's name in a `#[cgp_impl]` header or in a CGP attribute is the sign of this
class.** The caret is on the word to change, and the message only counts arguments. Its `help:`
does not work, as it removes an argument that the macro wrote, or adds `__Context__`.

| Position | Needs |
| --- | --- |
| the header of `#[cgp_impl]` | the provider trait |
| [`#[use_provider]`](../../reference/attributes/use_provider.md) | the provider trait |
| [`#[uses]`](../../reference/attributes/uses.md), [`#[extend]`](../../reference/attributes/extend.md), and `where Self: …` | the consumer trait |

## A consumer trait in a `#[cgp_impl]` header

```rust
#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new RectangleArea)]
impl CanCalculateArea { // should be `impl AreaCalculator`
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}
```

The macro writes `impl<__Context__> CanCalculateArea<__Context__> for RectangleArea`, and derives
the key `CanCalculateAreaComponent`, which nothing declares. Stable prints several errors on this
impl:

1. `E0425`, "cannot find type `CanCalculateAreaComponent`", with a `help:` that writes
   `AreaCalculatorComponent` into the header
2. `E0107`, "trait takes 0 generic arguments but 1 generic argument was supplied"
3. for a component without parameters, `E0186` on the method's `&self`, and an
   [`E0207`](../rust-codes.md#parameters-of-an-impl) on `__Context__`

A check or a call of the component fails after them, since `RectangleArea` is no provider. For a
component with one parameter whose header leaves it out, as `impl CanCalculateArea` for
`CanCalculateArea<Shape>`, the count is right by accident. An `E0119` beside the `E0425` takes the
place of the `E0107`.

`cargo-cgp` gives one error for all of them:

```text
error[E0107]: [CGP-E032] `CanCalculateArea` is a consumer trait, but a `#[cgp_impl]` provider must implement its provider trait `AreaCalculator`
  = help: change the impl header to target the provider trait: `impl AreaCalculator` (not `impl CanCalculateArea`)
```

Errors of their own stay beside it, such as a misspelled name in the body, a field that the
context lacks, or a check at other parameters than the header's.

**Name the provider trait,** with the arguments of the consumer trait, as
`impl AreaCalculator<Rectangle>` for `impl CanCalculateArea<Rectangle>`.

## A trait that is no component

```rust
pub trait Greet {
    fn greet(&self);
}

#[cgp_impl(new GreetHello)]
impl Greet { // `Greet` is an ordinary trait
    fn greet(&self) {
        println!("hello");
    }
}
```

The errors are the same, with the `E0425` on `GreetComponent`. `cargo-cgp` gives a `[CGP-E033]`,
`` `#[cgp_impl]` can only implement a CGP component's provider trait, but `Greet` is not a CGP component ``.

**Make the trait a component,** as `#[cgp_component(GreetProvider)]`, and write
`impl GreetProvider` in the header. Without that second change, the header has a consumer trait.
For an ordinary trait, write a plain `impl Greet for GreetHello`, and declare the struct.

## A consumer trait for an inner provider

```rust
#[cgp_impl(new ScaledArea<InnerCalculator>)]
#[use_provider(InnerCalculator: CanCalculateArea)] // should be `AreaCalculator`
impl<InnerCalculator> AreaCalculator {
    fn area(&self, #[implicit] scale_factor: f64) -> f64 {
        InnerCalculator::area(self) * scale_factor * scale_factor
    }
}
```

The `E0107` is on the trait in the attribute. An `E0308` in the body follows it, "expected
`&InnerCalculator`, found `&__Context__`", since the call now means the consumer trait's method.
`cargo-cgp` gives a `[CGP-E034]` for both,
`` `CanCalculateArea` is a consumer trait and cannot bound an inner provider ``.

**Name the provider trait,** as `#[use_provider(InnerCalculator: AreaCalculator)]`.

## A provider trait as a dependency

```rust
#[cgp_fn]
#[uses(AreaCalculator)] // should be `CanCalculateArea`
pub fn double_area(&self) -> f64 {
    self.area() * 2.0
}
```

The `E0107` reads "missing generics for trait `AreaCalculator`", and its `help:` writes
`#[uses(AreaCalculator<__Context__>)]`. The provider trait in `#[extend]` on a component, and in a
`where Self: …`, gives the same.

`cargo-cgp` gives a `[CGP-E037]`,
`` `AreaCalculator` is a provider trait and cannot be a `#[uses]` dependency ``, with the consumer
trait to write. It speaks of `#[uses]` for the other two forms as well.

**Name the consumer trait where the provider trait stands:** `#[uses(CanCalculateArea)]`,
`#[extend(CanCalculateArea)]`, or `where Self: CanCalculateArea`. The arguments stay, as
`#[uses(CanCalculateArea<Rectangle>)]`. In `#[extend]` the `help` of the tool does not fit, since
a component rejects `#[uses]`.

## Mistakes that keep rustc's errors

`cargo-cgp` leaves these as rustc words them, since each mistake is
[inside one definition](../../../cargo-cgp/issues/usability.md#left-to-rustc). The fixes above are
the same:

- **A header that names its context,** as `impl<Context> CanGreet for Context`. The tool knows a
  `#[cgp_impl]` by the parameter that the macro inserts.
- **A provider that is an alias or is not declared,** and a header that a `macro_rules!` macro
  writes
  ([`consumer_trait_in_provider_impl_shapes`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_shapes.rs)).
- **A consumer trait for the inner provider of a `#[cgp_fn]`.**
- **A header that leaves out the one argument of its component.**
- **A wrong count of arguments,** as `where Inner: AreaCalculator` without the context, or
  `#[uses(CanCalculateArea)]` for a component with a parameter. The half is right there.

A dependency that is not declared at all is an [undeclared dependency](undeclared-dependency.md).
