# `#[cgp_auto_dispatch]`

`#[cgp_auto_dispatch]` takes a trait implemented separately for each payload type and implements it
for every extensible enum of those types, by walking the enum's variants and calling the trait's
method on the current variant's payload.

## Purpose

`#[cgp_auto_dispatch]` handles the common case of a plain trait with one impl per type that should
also work on an enum of those types. Without it, a programmer writes a `match` arm per variant for
each method of each enum. With it, the programmer writes only the trait, its per-payload impls,
and the derive that makes the enum extensible,
[`#[derive(CgpData)]`](../derives/derive_cgp_data.md) or
[`#[derive(CgpVariant)]`](../derives/derive_cgp_variant.md), and every such enum gains the trait.

The trait stays a plain Rust trait, with no component, provider, or wiring, so the macro suits
code that does not otherwise use CGP's components: the enum's derive is the only part of CGP its
user meets. Each variant's behavior is its payload's own impl, so a context cannot change how one
variant is handled. An operation that a context should configure per variant, or whose payloads
are foreign types or `Nil`, is a [`#[cgp_component]`](cgp_component.md) with
[`#[derive_dispatch]`](../attributes/derive_dispatch.md), which generates its dispatch through the
same [walk](../../implementation/asts/dispatch.md) and reaches each variant's provider through
[`UseDispatch`](../providers/use_dispatch.md). [Choosing how to
dispatch](../../concepts/dispatching.md#choosing-how-to-dispatch) compares the two with the other
ways.

## Syntax

`#[cgp_auto_dispatch]` is written above a trait definition. It takes no arguments, and an argument
fails with `` `#[cgp_auto_dispatch]` takes no arguments ``:

```rust
#[cgp_auto_dispatch]
pub trait HasArea {
    fn area(&self) -> f64;
}
```

The trait declares at least one method, and may carry these items and shapes:

- **Generics and bounds:** generic parameters, lifetimes and consts included, with or without
  defaults (a bound on a lifetime of the trait goes into the [`where` clause](#known-issues)),
  supertraits, and a `where` clause that bounds `Self`, such as `where Self: Clone`, or a
  supertrait's type, such as `where Self::Error: Debug`.
- **Receivers:** each method takes `self` by value, by shared reference, or by mutable reference.
- **Method shapes:** each method may take further arguments by value or by reference, name or elide
  lifetimes in its signature, have its own type and const parameters, have a default body, carry
  `#[track_caller]`, and be `async`. [Known issues](#known-issues) has the return types that need a
  written lifetime or lose a bound.
- **Associated types:** without parameters or a `where` clause, with bounds, `?Sized` among them,
  named in a method as `Self::Unit` or `<Self as HasUnit>::Unit`. Every payload must give each the
  same type.
- **`Self` in a method:** only in the receiver, in the trait's own associated types, and in a
  method's `where Self: Sized`.

The macro rejects these shapes at expansion time, each with its own message. [Known
limitations](#known-limitations) has others, which fail in the generated code:

| Shape | Message |
| --- | --- |
| An associated const | `` `#[cgp_auto_dispatch]` cannot serve a trait with an associated const, since nothing makes the variants agree on its value `` |
| An associated type with generic parameters or a `where` clause | `` `#[cgp_auto_dispatch]` cannot serve an associated type with generic parameters or a `where` clause `` |
| A trait `where` clause that names one of the trait's own associated types, as `where Self::Unit: Copy` | `` `#[cgp_auto_dispatch]` cannot serve a trait `where` clause that names the trait's own associated type `Unit`; bound the associated type itself, as `type Unit: …` `` |
| A trait item other than a method or an associated type, such as a macro invocation | `Only methods and associated types are allowed in a dispatch trait` |
| A trait without methods, such as a marker trait or one with associated types alone | `` `#[cgp_auto_dispatch]` needs at least one method, since only a method makes it require the trait of each variant's payload `` |
| A method without a `self` receiver, also one with a default body and `where Self: Sized` | `Dispatcher method must have a self argument` |
| A typed receiver, such as `self: Box<Self>` or `self: &Self` | ``Dispatcher method receiver must be `self`, `&self`, or `&mut self` `` |
| `Self` in an argument, in a return type, or in a method's bounds other than `Self: Sized`, as `other: &Self` or `-> Self` | `` the method `same_kind`'s signature names the dispatched type `Self` outside the receiver, which a variant's payload could not satisfy ``, or `` the method `name`'s bounds `` |
| A supertrait's type projected on `Self`, as `Self::Error` or `<Self as HasErrorKind>::Error`, or `<Self as Other>::Unit` beside the trait's own `Unit` | `` the method `check`'s signature projects a supertrait's associated type on `Self`, which `#[cgp_auto_dispatch]` cannot require each payload to share `` |

A trait `where` clause on an own associated type would make the enum's impl bound its own type,
which overflows the trait solver (`E0275`), so the bound belongs on the type, as `type Unit: Copy`.
A method without a receiver has no value whose variant could choose a payload. Declare it on a
trait of its own, which the payloads implement.

Each bound on a payload comes from a method's walk. Without a method, the blanket impl would cover
an enum whose payloads do not implement the trait. Implement a marker trait for the enum by hand
instead.

## Expansion

The macro keeps the trait unchanged and appends, for each associated type, a hidden helper trait;
for each method, a hidden walk trait with two impls; and one blanket impl of the trait for a fresh
type parameter named `__Variants__`. For the `HasArea` trait above, the expansion reads:

```rust
#[doc(hidden)]
#[allow(non_camel_case_types)]
pub trait __CgpDispatchWalk__HasArea__area<'__a__, __Extractor__> {
    fn dispatch(__arg_0__: __Extractor__) -> f64;
}

impl<'__a__, __Extractor__, __Tag__, __Value__, __Rest__>
    __CgpDispatchWalk__HasArea__area<'__a__, __Extractor__>
    for Either<Field<__Tag__, __Value__>, __Rest__>
where
    __Value__: '__a__,
    __Extractor__: ExtractField<__Tag__, Value = &'__a__ __Value__>,
    __Value__: HasArea,
    __Rest__: __CgpDispatchWalk__HasArea__area<
        '__a__,
        <__Extractor__ as ExtractField<__Tag__>>::Remainder,
    >,
{
    fn dispatch(__arg_0__: __Extractor__) -> f64 {
        match ExtractField::extract_field(__arg_0__, ::core::marker::PhantomData::<__Tag__>) {
            ::core::result::Result::Ok(__value__) => <__Value__ as HasArea>::area(__value__),
            ::core::result::Result::Err(__remainder__) => {
                <__Rest__ as __CgpDispatchWalk__HasArea__area<
                    '__a__,
                    <__Extractor__ as ExtractField<__Tag__>>::Remainder,
                >>::dispatch(__remainder__)
            }
        }
    }
}

impl<'__a__, __Extractor__> __CgpDispatchWalk__HasArea__area<'__a__, __Extractor__> for Void
where
    __Extractor__: FinalizeExtract,
{
    fn dispatch(__arg_0__: __Extractor__) -> f64 {
        FinalizeExtract::finalize_extract(__arg_0__)
    }
}

impl<__Variants__> HasArea for __Variants__
where
    __Variants__: HasFields + HasExtractorRef,
    for<'__a__> <__Variants__ as HasFields>::Fields: __CgpDispatchWalk__HasArea__area<
        '__a__,
        <__Variants__ as HasExtractorRef>::ExtractorRef<'__a__>,
    >,
{
    fn area(&self) -> f64 {
        <<__Variants__ as HasFields>::Fields as __CgpDispatchWalk__HasArea__area<'_, _>>::dispatch(
            HasExtractorRef::extractor_ref(self),
        )
    }
}
```

The walk runs over the enum's variant list, a sum list of [`Either`](sum.md) cells over
[`Field`](../types/field.md)s ending in `Void`, which [`HasFields`](../traits/has_fields.md) gives.
Its `Either` impl tries one variant: it extracts the variant's field by its tag, calls the payload's
own `HasArea::area` on a match, and passes the remainder to the rest of the list on a miss. The
`Void` impl ends the list with `finalize_extract`, which compiles only once every variant is ruled
out, so the match is exhaustive without a fallback arm. The blanket impl bounds the enum with
`HasFields` and the extractor trait of each method's receiver, and its variant list with each walk.

The receiver decides the extractor and the walk's lifetime:

| Receiver | Extractor trait and call | Payload bound | Walk lifetime |
| --- | --- | --- | --- |
| `self` | `HasExtractor`, `to_extractor()` | `Value = __Value__` | none |
| `&self` | `HasExtractorRef`, `extractor_ref()` | `Value = &'__a__ __Value__` | `for<'__a__>` |
| `&mut self` | `HasExtractorMut`, `extractor_mut()` | `Value = &'__a__ mut __Value__` | `for<'__a__>` |

A receiver borrowed for a lifetime the trait declares, as `&'a self` in `CanPrefix<'a>`, keeps that
lifetime in the walk, and the blanket impl bounds the walk at `'a` with `__Variants__: 'a` instead
of `for<'__a__>`. A method's own lifetime on the receiver becomes the walk's `'__a__`.

The rest of each method's signature passes to the walk:

- **Arguments:** each argument after the receiver keeps its type and its place, renamed by position
  as `__arg_1__`, `__arg_2__`, and so on, so the payload receives the arguments in their order.
- **Elided lifetimes:** the walk keeps each method a method, so the compiler reads its elision as it
  reads the trait's. Each elided argument lifetime stays elided and distinct, and under a borrowed
  receiver an elided return lifetime, the receiver's by elision, is named `'__a__`. A borrow
  returned from `fn label(&self, suffix: &str) -> &str` therefore outlives a shorter-lived `suffix`.
- **Method generics:** the walk's method keeps the method's type and const parameters, and each
  variant's bound, `__Value__: HasArea`, names none of them. Every call through the walk names them
  explicitly, as `::<T, N>`, so a parameter that no input names still reaches the payload.
- **`async`:** an `async fn`, or a method that returns `impl Future`, gets a walk that returns
  `impl Future` with an `async move` body. A walk over a borrowed receiver whose signature names the
  borrow only in the receiver takes no `'__a__` parameter, so the dispatched future is `Send` when
  each variant's future is.
- **`#[track_caller]`:** the walk's method takes the attribute, so a payload's impl that reads
  `Location::caller()` sees the dispatched call's location.

An associated type adds a helper trait. For `HasUnit { type Unit; fn unit(&self) -> Self::Unit; }`,
the helper `__CgpDispatchType__HasUnit__Unit` reads `Unit` from the first variant's payload, each
walk step requires `__Value__: HasUnit<Unit = __Unit__>`, and the blanket impl sets
`type Unit = __Unit__;` with `<__Variants__ as HasFields>::Fields: __CgpDispatchType__HasUnit__Unit<Unit = __Unit__>`.
A bound on the type, as `type Unit: Copy`, bounds `__Unit__`, and the parameter's name avoids the
walk's own, so `type Value` takes `__Value1__`.

The blanket impl also requires the trait's supertraits of the enum, so a dispatch trait declared as
`trait CanGreet: HasName` adds `__Variants__: HasName`, and the enum has to provide each
supertrait, for instance by dispatching it as well. A trait `where` clause takes `__Variants__` in
place of `Self`, so it bounds the enum, and, since the walk copies it, each payload.

The walk serves each payload that implements the trait. Two variants may have the same payload
type, since a step matches its variant by the tag. A payload may be an extensible enum itself,
which gets the trait from the same blanket impl. An enum may also hold itself through a `Box`, with
an impl of the trait for `Box<Expr>` that calls it on the `Expr` inside.

Each hidden trait is named after the trait and the method or the type, with the `__Cgp` prefix, as
`__CgpDispatchWalk__{Trait}__{method}` and `__CgpDispatchType__{Trait}__{Type}`, from the method's
name without its raw-identifier prefix, so `r#type` gives `__CgpDispatchWalk__HasKind__type`. Two
dispatch traits in one module may therefore share a method name, and a free function named after a
method does not collide with the expansion. The hidden traits take the trait's visibility, carry
`#[doc(hidden)]` and `#[allow(non_camel_case_types)]`, and are emitted beside the trait, so the
blanket impl can name them wherever the trait is used. Every CGP name in the expansion is fully
qualified through `::cgp::macro_prelude`, so the macro works without `cgp::prelude::*` in scope.

## Examples

This example makes an enum extensible with `CgpData`, marks two traits with `#[cgp_auto_dispatch]`,
and implements each trait on the payload types alone:

```rust
use cgp::prelude::*;

#[derive(CgpData)]
pub enum Shape {
    Circle(Circle),
    Rectangle(Rectangle),
}

pub struct Circle { pub radius: f64 }
pub struct Rectangle { pub width: f64, pub height: f64 }

#[cgp_auto_dispatch]
pub trait HasArea {
    fn area(&self) -> f64;
}

impl HasArea for Circle {
    fn area(&self) -> f64 { core::f64::consts::PI * self.radius * self.radius }
}

impl HasArea for Rectangle {
    fn area(&self) -> f64 { self.width * self.height }
}

#[cgp_auto_dispatch]
pub trait CanScale {
    fn scale(&mut self, factor: f64);
}

impl CanScale for Circle {
    fn scale(&mut self, factor: f64) { self.radius *= factor; }
}

impl CanScale for Rectangle {
    fn scale(&mut self, factor: f64) { self.width *= factor; self.height *= factor; }
}

fn main() {
    let mut shape = Shape::Rectangle(Rectangle { width: 2.0, height: 2.0 });
    assert_eq!(shape.area(), 4.0);
    shape.scale(2.0);
    assert_eq!(shape.area(), 16.0);
}
```

`Shape` gains both traits without an impl of its own. The generated bound requires every variant's
payload to implement the trait, so a forgotten impl is [an error where the enum is
used](#errors-at-a-call). The [extensible shapes](../../../examples/extensible-shapes.md) example
also applies this macro to a method that changes the shape, and continues with an application that
chooses a provider for each shape.

A method may have its own type parameters, and a trait may declare an associated type, on which
every payload agrees:

```rust
#[cgp_auto_dispatch]
pub trait CanDescribe {
    type Unit: core::fmt::Display;

    fn unit(&self) -> Self::Unit;

    fn describe<T: core::fmt::Display>(&self, label: T) -> String;
}
```

## Errors at a call

The macro sees neither the enum nor the impls, so a mistake in them appears where the enum is
used. For a method call, stable Rust gives one error to all of them,
``E0599: the method `area` exists for enum `Shape`, but its trait bounds were not satisfied``. The
notes, or `cargo cgp check`, tell them apart:

- **A payload lacks the trait.** `cargo cgp check` gives the root cause,
  ``[CGP-E130] the payload `Rectangle` of the variant `Rectangle` does not implement `HasArea` ``.
  The notes of stable Rust show only the walk's bound on the whole variant list. A call by path,
  as `HasArea::area(&shape)`, or a bound `T: HasArea` gives an `E0277` instead. On stable Rust,
  that one says that `Rectangle: HasFields` is not satisfied. The solver tries the blanket impl
  for the payload, and names the first bound of it. Implement `HasArea` for `Rectangle`, and not
  `HasFields`.
- **A payload has another associated type** than the first variant's. `cargo cgp check` gives the
  root cause,
  ``[CGP-E116] associated type `Unit` of `HasUnit` on `Square` is `u32`, but `&str` is required ``.
  By path, stable Rust gives an `E0271` that names both types.
- **The enum lacks the derive.** The notes say that `HasExtractorRef` and `HasFields` must be
  implemented.

**An impl by hand beside the blanket impl** fails where it stands, with an `E0119`. The blanket
impl covers each extensible enum whose payloads all implement the trait, so an impl for `Shape`
conflicts with it. While one payload lacks the trait, the blanket impl does not cover `Shape`, and
an impl by hand compiles. `cargo cgp check` reports the conflict as
[`[CGP-E023]`](../../../cargo-cgp/error-code.md#cgp-e023-an-impl-beside-a-cgp_auto_dispatch-blanket-impl),
with a fix for the impl's type.

## Known issues

- **A bound on a lifetime is lost where a parameter list has it.** Severity: medium. Confidence:
  confirmed. `trait CanJoin<'a, 'b: 'a>` fails with an `E0478`, and
  `fn pick<'a: 'b, 'b>(&'a self, other: &'b str) -> &'b str` with "lifetime may not live long
  enough". Write the bound in a `where` clause of the trait or the method.
  [`#[derive_dispatch]`](../attributes/derive_dispatch.md#known-issues) has the same issue, with
  the place of a fix.
- **A returned future loses its further bounds.** Severity: medium. Confidence: confirmed.
  `-> impl Future<Output = T> + Send` fails with an `E0277`, "cannot be sent between threads
  safely", and `+ 'static` with "lifetime may not live long enough", since the walk returns the
  future without the bound. Leave the bound out: the future of a concrete enum is `Send` when each
  payload's is. `#[derive_dispatch]` has this issue too.
- **An async method cannot return a borrow of an own associated type.** Severity: medium.
  Confidence: confirmed. An `async fn` with the return type `&Self::Out` fails with an `E0309` on
  the generated walk. Return an owned value, or a concrete type such as `&str`.
  `#[derive_dispatch]` has this issue too.

## Known limitations

The first three limits come from Rust itself, and the fourth from the walk:

- **Only a type of your own crate can be a payload.** `impl HasArea for u64` fails with an
  `E0119`, since an upstream crate may later make `u64` extensible, which would bring it under the
  blanket impl. The note says so: "upstream crates may add a new impl of trait `HasFields` for
  type `u64` in future versions". The same holds for `Nil`, the payload of a variant without
  fields. Give such a variant a struct of your own, as `Empty(Empty)` or `Named(Named)` with
  `pub struct Named(pub String);`. Or make the trait a component with
  [`#[derive_dispatch]`](../attributes/derive_dispatch.md), which takes foreign payloads and
  `Nil`. An impl for each enum in place of the blanket impl would lift the limit.
- **An enum that borrows works by reference only as `'static`.** Under `&self` or `&mut self`, the
  blanket impl needs [the borrowed extractor for every
  lifetime](../../implementation/asts/dispatch.md#behavior-and-corner-cases), which Rust proves
  only for an enum that outlives all of them. A call on an enum with a shorter borrow, in a
  lifetime parameter or in a type argument such as `&'a str`, fails with an `E0597` or an `E0521`
  whose note says "this implies a `'static` lifetime", as [the error
  class](../../errors/checks/enum-dispatch.md#an-enum-that-borrows) shows. Take `self` by value,
  or borrow it for a lifetime of the trait, as `&'a self` in `CanPrefix<'a>`.
- **The future of an async method that returns a borrow of its payload is not provably `Send`,**
  [as under `#[derive_dispatch]`](../attributes/derive_dispatch.md#known-limitations). Return an
  owned value.
- **An enum without variants gets no impl of a trait with an associated type,** since the type
  comes from the first variant. Implement the trait for the enum by hand.

For the other shapes, the macro has no check, because it [validates only what its desugaring
needs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple).
Rust reports each one on the generated code:

- **A return type that hides its lifetime.** `fn name(&self) -> Cow<str>` fails with an `E0106`,
  "missing lifetime specifier", whose help names the macro's own `'__a__`. A macro cannot see that
  `Cow` has a lifetime. Write `Cow<'_, str>`. As the type of an argument, `Cow<str>` works.
- **A method that returns `impl Trait`.** Each payload returns a type of its own, and the match
  needs one type for all variants. For `-> impl Iterator<Item = u32>`, rustc reports an `E0308`,
  "`match` arms have incompatible types". Return a boxed value, as
  `Box<dyn Iterator<Item = u32> + '_>`. A returned `impl Future<Output = T>` works, because the
  walk awaits each payload's future.
- **A supertrait that names one of the trait's own associated types,** as
  `trait CanConvert: Into<<Self as CanConvert>::Out>`. The enum's impl would then need its own
  type to prove its bound, which overflows the trait solver (`E0275`), as for the trait's `where`
  clause. Require the supertrait where the trait is used, as in `T: CanConvert + Into<T::Out>`.
- **`#[cfg]` on a method or an argument.** The generated impl keeps what the condition removes,
  and fails with an `E0407` or an `E0425`. CGP's macros leave `#[cfg]` out. Put the method into a
  trait of its own, and the condition on that trait.
