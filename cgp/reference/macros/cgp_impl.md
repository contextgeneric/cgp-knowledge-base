# `#[cgp_impl]`

`#[cgp_impl]` writes a provider for a component in the form of an ordinary trait impl, with `self`
and `Self` for the context. It is the usual way to write a provider.

## Purpose

A provider implements the [provider trait](../../concepts/consumer-and-provider-traits.md) of a
component, in which the context is a parameter. Written by hand, such an impl has the context in
the trait's arguments, the provider in the place of `Self`, and no `self` in its methods.
`#[cgp_impl]` takes the signatures of the consumer trait instead, and rewrites the block.

**In the block, `self` and `Self` are the context.** The provider is only a name for the
implementation, which the attribute gives. It has no value at runtime, and so no fields to read.

[Writing providers](../../guides/writing-providers.md) says when a component needs a provider at
all. For a trait with one implementation, [`#[cgp_fn]`](cgp_fn.md) is shorter. A trait that one
context alone implements takes a [direct impl](#implementing-the-consumer-trait).

## Syntax

The attribute names the provider, and the header the provider trait:

```rust
#[cgp_impl(new RectangleArea)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}
```

### The provider

With `new`, the macro also declares the provider's struct. Without it, the struct has to exist. A
provider that implements several components has `new` on one of its blocks, since a second one
declares the struct again (`E0428`).

Parameters of the provider stand in the attribute and on the impl, as for a
[higher-order provider](../../concepts/higher-order-providers.md):

```rust
#[cgp_impl(new ScaledArea<Inner>)]
#[use_provider(Inner: AreaCalculator)]
impl<Inner> AreaCalculator {
    fn area(&self, #[implicit] scale: f64) -> f64 {
        Inner::area(self) * scale * scale
    }
}
```

`new` declares `pub struct RectangleArea;`, and with parameters a struct that holds a
`PhantomData` of them. The parameters behind `new` are bare names of types and lifetimes. Declare
the struct yourself for anything else, and leave `new` out: a default such as
`Inner = UseContext`, a const or an unsized parameter, a private struct, or a derive. An
associated type of a provider that `new` declares cannot be a private type (`E0446`), since the
struct is `pub`.

### The header

The header has one of these forms:

| Header | Context |
| --- | --- |
| `impl AreaCalculator` | every context that meets the bounds; the usual form |
| `impl<Context> AreaCalculator for Context` | the same, with a name for the context |
| `impl AreaCalculator for Rectangle` | `Rectangle` alone. The provider is still a provider, and `Rectangle` has to wire it |
| `impl<T> AreaCalculator for Vec<T>` | each `Vec<T>` |
| `impl Runner for App`, with `Self` in the attribute | `App`, whose [consumer trait](#implementing-the-consumer-trait) the block implements |

The short form takes every bound on the context, in `#[uses]` or in a `where` clause with `Self`.
This includes a lifetime, as `Self: 'a`, and a bound for every lifetime, as
`for<'a> &'a Self: IntoIterator`. A name for the context is therefore a matter of taste, but for
an `unsafe` component trait: Rust refuses `unsafe impl Doer` without a `for`, so write
`unsafe impl<Context> Doer for Context`.

The provider trait's own parameters follow its name, as in `impl AreaCalculator<Circle>`. A const
among them is refused, as [on the trait](cgp_component.md#known-limitations).

### Importing the component key

**A provider in another module than its component imports the component's key beside the provider
trait.** The block does not show the key. The macro derives it from the trait's path in the
header, by adding `Component` to the last name:

```rust
mod providers {
    use cgp::prelude::*;

    use crate::components::{AreaCalculator, AreaCalculatorComponent};

    #[cgp_impl(new RectangleArea)]
    impl AreaCalculator {
        fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
            width * height
        }
    }
}
```

With a path in the header, as `impl crate::components::AreaCalculator`, the key is
`crate::components::AreaCalculatorComponent`, and nothing has to be imported. A module that
re-exports the trait has to re-export the key with it. This holds for the components of CGP too: a
provider for `Computer` imports `ComputerComponent` from `cgp::extra::handler`. The generated
documentation of a provider trait names its key.

A key that is not in scope fails at the trait's name in the header, with
``cannot find type `AreaCalculatorComponent` in this scope`` (`E0425`). `cargo cgp check` reports
it as [`[CGP-E041]`](../../errors/wiring/unresolved-wiring-name.md), with the import to write.

**Name the key in the attribute when the derived name is not the component's.** This is so for a
key that `name` [renames or gives parameters](cgp_component.md#syntax-grammar), and for a trait
that is imported under another name:

```rust
#[cgp_impl(new UnitArea: AreaComponent)]
impl AreaCalculator {
    fn area(&self) -> f64 {
        1.0
    }
}
```

Without it, `cargo cgp check` reports `[CGP-E070]` with the form to write. A key that is not the
trait's own fails with `E0277`, which names the right one, as in
``the trait bound `RectangleArea: IsProviderFor<AreaCalculatorComponent, __Context__>` is not satisfied``.

### Companion attributes

These attributes below `#[cgp_impl]` state what the provider needs, or change its body:

| Attribute | What it does | How often |
| --- | --- | --- |
| [`#[uses(...)]`](../attributes/uses.md) | requires traits of the context | any number, or a list |
| [`#[use_type(...)]`](../attributes/use_type.md) | imports abstract types | any number, or a list |
| [`#[use_provider(...)]`](../attributes/use_provider.md) | requires a provider trait of an inner provider | any number, or a list |
| [`#[implicit]`](../attributes/implicit.md), on a parameter | reads the argument from a field | any number |
| [`#[handle_error]`](../attributes/handle_error.md) | gives the body methods and macros for errors | once |
| [`#[handle_log]`](../attributes/handle_log.md) | gives the body macros for logging | once |
| [`#[default_impl(...)]`](../attributes/default_impl.md) | registers the provider in a namespace | any number, but [not with a name for the context](../attributes/default_impl.md#known-limitations) |

Any other attribute goes to the generated impl of the provider trait, as `#[allow(...)]` and a doc
comment do. The struct from `new` gets none of them. `#[extend]`, `#[extend_where]`, and
`#[impl_generics]` change a trait's definition, which a provider does not have, so the compiler
reports ``cannot find attribute `extend` in this scope``. A bound that the provider needs goes
into `#[uses]` or the `where` clause.

## Syntax Grammar

The argument is a provider, with an optional `new` in front and an optional key behind:

```ebnf
CgpImplArgs   -> `new`? ProviderType ( `:` ComponentType )?

ProviderType  -> Type
ComponentType -> Type
```

`ProviderType` is the provider's type, or the word `Self` for a
[direct impl](#implementing-the-consumer-trait). Behind `new`, it is a name with bare parameters.
A name such as `u32` there is read as a parameter, and not as the type.

## `self` and `Self`

In the block, both words mean the context, and an own associated type or const is the only
exception:

| Written | Means |
| --- | --- |
| `self` | the context |
| `self.method()` | the context's method, also for a method of the same component |
| `Self`, `Self::new()`, and `Self::Error` | the context, its function, and its type, for a context of any kind, such as `(u8, u8)` |
| `Self::Output`, for a type that the block sets | the provider's own type |
| `Self::LIMIT`, for a const that the block sets | the provider's own const |
| `<Self as HasLimit>::LIMIT` | the context's const, also when the block sets a `LIMIT` of its own |
| `<CountInPairs as Counter<Self>>::one(self)` | the method of the provider `CountInPairs` |
| `self` and `Self` in a closure | the same as outside |
| `self` and `Self` in an item inside a method, such as a local `impl` | the item's own |
| `self` and `Self` in the arguments of a macro, such as `vec![self.name()]` | the same as outside |

**A provider that means its own method has to name itself:**

```rust
#[cgp_impl(new CountInPairs)]
impl Counter {
    fn one(&self) -> u32 {
        1
    }

    fn two(&self) -> u32 {
        <CountInPairs as Counter<Self>>::one(self) * 2
    }
}
```

`self.one()` is a call on the context, which many providers rely on. One for `Vec<T>` calls
`self.show(item)` for each `T`, with `#[uses(CanShow<T>)]`. In `CountInPairs`, `self.one()` fails
with `E0599`, since nothing says that the context has the method. With `#[uses(CanCount)]`, the
provider would require what it provides, and no context could use it. `CountInPairs::one(self)` is
[ambiguous](cgp_component.md#calls-by-path) (`E0034`).

These forms do not work in a block:

| Written | Write instead |
| --- | --- |
| `format!("{self}")` | `format!("{}", self)`, as [Known limitations](#known-limitations) explains |
| a local item with `self` or `Self` inside the arguments of a macro | the item outside the macro |
| a receiver with a type, as `self: Rc<Self>` | `this: Rc<Self>`, [in the trait](cgp_component.md#known-issues) and in the provider |
| `<Self as CanMeasure>::Size`, for a type that the block sets | `Self::Size` |
| `fn find(&self, key: &str) -> &str` | `fn find<'a>(&'a self, key: &str) -> &'a str`, [in the trait](cgp_component.md#known-issues) and in the provider |
| `request: Self::Request` as the [source](../attributes/implicit.md#sources) of an implicit argument, for a type that the block sets | the type itself, as `request: Request`. The macro refuses the first form with a message |

## Expansion

The macro moves the context into the provider trait's first argument, puts the provider in the
place of `Self`, and rewrites `self` and `Self`. The result is the input of
[`#[cgp_provider]`](cgp_provider.md), which adds the impl of the marker. This provider:

```rust
#[cgp_impl(new RectangleArea)]
#[uses(HasDimensions)]
impl AreaCalculator {
    fn area(&self) -> f64 {
        self.width() * self.height()
    }
}
```

becomes:

```rust
impl<__Context__> AreaCalculator<__Context__> for RectangleArea
where
    __Context__: HasDimensions,
{
    fn area(__context__: &__Context__) -> f64 {
        __context__.width() * __context__.height()
    }
}

impl<__Context__> IsProviderFor<AreaCalculatorComponent, __Context__, ()> for RectangleArea
where
    __Context__: HasDimensions,
{}

/// Provider `RectangleArea` for [`AreaCalculator`].
pub struct RectangleArea;
```

- **The context's parameter** is `__Context__`, or the name that the header gives. The method's
  argument is always `__context__`.
- **[`IsProviderFor`](../traits/is_provider_for.md)** has the bounds of the provider, so that an
  error can name the one that a context lacks. Its third argument holds the other parameters of
  the provider trait, as `(Code, Input)` for `Computer<Context, Code, Input>`.
- **An `#[implicit]` argument** leaves the signature, and becomes a bound and a read at the start
  of the body, as [its reference](../attributes/implicit.md#expansion) shows.
- **An own const** is named through the provider trait, as
  `<AllowUnderLimit as RateLimiter<__Context__>>::LIMIT`. The provider also has the const of the
  consumer trait, so `Self::LIMIT` would be ambiguous.

## Implementing the consumer trait

With `Self` as the provider, the block implements the consumer trait on a context, and there is no
provider and no entry. The companion attributes still work, which a plain `impl` does not offer:

```rust
#[cgp_impl(Self)]
#[use_provider(RectangleArea: AreaCalculator)]
impl CanCalculateArea for Rectangle {
    fn area(&self) -> f64 {
        RectangleArea::area(self)
    }
}
```

The header names the consumer trait, and needs the `for`. Without it, the macro stops with
`Expected context type to be specified`. The context must not wire the component too, since the
entry gives a second impl of the trait (`E0119`). It also has no entry that a
[check](check_components.md) could look at.

`#[default_impl]` has no use here, as
[its reference](../attributes/default_impl.md#known-limitations) says.

## Known issues

- **`new` cannot declare a const or an unsized parameter.** Severity: low. Confidence: confirmed.
  `#[cgp_impl(new Fill<N>)] impl<const N: usize>` declares `N` as a type, and fails with `E0747`.
  For `impl<T: ?Sized>`, the struct lacks the `?Sized`, which gives `E0277`. Declare the struct by
  hand. A fix would take the kind of each parameter from the impl.
- **`Self` in the component key means the provider.** Severity: low. Confidence: confirmed. With a
  key that has parameters, `#[cgp_impl(new ShowItself: ShowerComponent<Self>)]` fails with
  `E0277`. Name the context in the header and in the key. A fix would rewrite the key as it does
  the block.
- **`new` and a key are ignored beside `Self`.** Severity: low. Confidence: confirmed.
  `#[cgp_impl(new Self: AnyName)]` compiles like `#[cgp_impl(Self)]`, although neither has a
  meaning there. A fix would refuse both in the parser, `types/cgp_impl/args.rs`.
- **A wrong parameter behind `new` gives a second error with internals.** Severity: low.
  Confidence: confirmed. A default, a bound, or a path is reported at its place, and once more as
  ``failed to parse internal tokens to type `cgp_macro_core::…` ``. Read the first error. A fix
  would parse the parameters with the attribute.

## Known limitations

- **A string cannot capture `self`.** `format!("{self}")` fails with `E0424`, since the macro
  renames `self` in the code and leaves literals alone. The message says that the method has no
  `self` parameter. Pass it as an argument, as `format!("{}", self)`. A rewrite would have to know
  which macros read a string as a format, and a program can have a macro of the same name.
- **An item inside a macro call is rewritten too.** In the arguments of a macro, CGP sees tokens
  without a structure, so it cannot tell that a local `impl` has a `self` of its own. A `&self`
  there does not compile, and a `Self` means the context. Write the item outside the call.
