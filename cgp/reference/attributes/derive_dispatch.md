# `#[derive_dispatch]` and `#[dispatch]`

`#[derive_dispatch]` is an attribute on a `#[cgp_component]` trait that implements the component's
provider trait for [`UseDispatch<Inner>`](../providers/use_dispatch.md). That provider matches the
value each method marks with `#[dispatch]` on its enum variant, and calls `Inner` with the variant's
payload. The marked value is one argument of each method, or the receiver. A component therefore
dispatches either a value it is given or the context itself.

## Purpose

`#[derive_dispatch]` serves a component whose argument, or whose context, is an
[extensible enum](../derives/derive_cgp_data.md). Each variant's payload has its own provider, and
the enum should reach the provider of its current variant. Without the attribute, a context that
encodes a `FooBar` enum needs a hand-written provider for it. That provider matches the enum's
variants and calls each payload's provider, and each component and enum needs one.

With the attribute, the component's own provider trait gains an impl for `UseDispatch`, and a
context wires the enum to it beside its payloads:

```rust
delegate_components! {
    App {
        open EncoderComponent;

        @EncoderComponent.Foo: EncodeFoo,
        @EncoderComponent.Bar: EncodeBar,
        @EncoderComponent.FooBar: UseDispatch,
    }
}
```

A call with `FooBar::Bar(bar)` then returns what the call with `bar` returns, through
`@EncoderComponent.Bar`. The default `Inner`, [`UseContext`](../providers/use_context.md), sends
each payload back through the context's own wiring. `UseDispatch<EncodeDebug>` instead names one
provider for every variant.

When every method marks its receiver, the enum is the context. Wiring it once makes the enum
implement the consumer trait by calling each payload's own implementation:

```rust
delegate_components! {
    Shape {
        AreaCalculatorComponent: UseDispatch,
    }
}
```

The match is resolved at compile time by a hidden **walk**: one trait per method, implemented for
the enum's variant list, which tries the variants one at a time. A missing provider for a variant
therefore fails at the context's [`check_components!`](../macros/check_components.md), with an error
that names the payload. For a context `Partial` that leaves `Bar` unwired, the error is an
unsatisfied `UseContext: Encoder<Partial, Bar>`.

## Syntax

`#[derive_dispatch]` is applied as an outer attribute on a `#[cgp_component]` trait, beside the
other companion attributes, and takes no arguments. Each method marks the value it dispatches on
with `#[dispatch]`, on one argument at any position or on the receiver:

```rust
#[cgp_component(Encoder)]
#[derive_dispatch]
#[use_type(HasErrorType.Error)]
pub trait CanEncode<T> {
    fn encode(&self, #[dispatch] value: &T) -> Result<String, Error>;
}

#[cgp_component(AreaCalculator)]
#[derive_dispatch]
pub trait HasArea {
    fn area(#[dispatch] &self) -> f64;
}
```

`#[dispatch]` is the first CGP attribute on an argument of a trait declaration. The macro removes
every marker before it emits the consumer trait, the provider trait, and any other item, so the
compiler never sees one. A component's other generated items are the same as without the attribute.
A context imports `UseDispatch` from `cgp::core::component`, since it is not in the prelude.

**A trait takes the attribute when `UseDispatch` can implement every one of its methods.** The
macro checks the trait as the user wrote it, before [`#[use_type]`](use_type.md) rewrites it. It
rejects each shape below with a message on the item. [Known limitations](#known-limitations) has
the shapes that it does not check, which fail in the generated code:

| Shape | Verdict | Message, or why it is accepted |
| --- | --- | --- |
| A marked argument of type `P`, `&P`, or `&mut P`, for a type parameter `P` of the trait, at any position | Accepted | `UseDispatch` reads the value through the matching extractor, as [Expansion](#expansion) gives |
| A marked `self`, `&self`, or `&mut self` | Accepted | the trait dispatches on `Self`, the context |
| A marked argument of any other type, such as `u8`, `Vec<T>`, `&&T`, or `Box<T>`, or of a method's own type parameter | Rejected | `` a `#[dispatch]` argument must have the type `P`, `&P`, or `&mut P` for a type parameter `P` of the trait `` |
| A typed receiver, such as `self: Box<Self>` or `self: &Self` | Rejected | `` `#[derive_dispatch]` accepts only the receivers `self`, `&self`, and `&mut self`, not a typed receiver such as `self: Box<Self>` `` |
| A method without a marker, also one without a receiver that has a default body | Rejected | `` the method `size` of a `#[derive_dispatch]` trait needs one `#[dispatch]` marker on its receiver or on one argument `` |
| A method with two markers | Rejected | `` the method `encode` has more than one `#[dispatch]` marker; mark exactly one receiver or argument `` |
| Methods that mark the receiver and an argument, or arguments of two type parameters | Rejected | `` every method of a `#[derive_dispatch]` trait must dispatch on the same type: mark the receiver in every method, or an argument of the same type parameter in every method `` |
| The dispatched type elsewhere in a signature, as `-> T`, `-> Option<T::Item>`, or `other: &T` | Rejected | `` the method `encode`'s signature names the dispatched type `T` outside the `#[dispatch]` value, which a variant's payload could not satisfy `` |
| The dispatched type in a method's bounds, as `V: Into<T>` | Rejected | the same message with `` the method `encode`'s bounds `` |
| The dispatched type in an associated type's bounds, as `type Output: From<T>;` | Rejected | the same message with `an associated type's bounds` |
| `Self` elsewhere under receiver dispatch, as `other: &Self` or `-> Self` | Rejected | the same message, naming the dispatched type `` `Self` `` |
| A supertrait's type projected on `Self` by hand under receiver dispatch, as `Self::Error` or `<Self as HasErrorType>::Error` | Rejected | `` the method `area`'s signature projects a supertrait's associated type on `Self` by hand; import it with `#[use_type]`, so `#[derive_dispatch]` can require each payload to share it `` |
| An associated type without parameters | Accepted | every variant's provider must give the same type |
| An associated const | Rejected | `` `#[derive_dispatch]` cannot serve a trait with an associated const, since nothing makes the variants agree on its value `` |
| A trait without methods | Rejected | `` `#[derive_dispatch]` needs at least one method, each with one `#[dispatch]` marker on its receiver or on one argument `` |
| Arguments on the attribute, as `#[derive_dispatch(T)]` | Rejected | `` `#[derive_dispatch]` takes no arguments; mark the dispatched argument or receiver of each method with `#[dispatch]` `` |
| A second `#[derive_dispatch]` | Rejected | `` `#[derive_dispatch]` may appear once on a component `` |
| Arguments on a marker, as `#[dispatch(T)]` | Rejected | `` `#[dispatch]` takes no arguments `` |
| A marker on a trait without `#[derive_dispatch]` | Rejected | `` `#[dispatch]` marks the dispatched value of a `#[derive_dispatch]` component; add `#[derive_dispatch]` to the trait `` |

A bound on `P` in the trait's generics or `where` clause, such as `trait CanSummarize<T: Debug>`, is
copied into the walk with `P` replaced by each payload, so every payload must meet it. A `?Sized` on
`P` is left out of the copy, since a payload always has a size, so a component that also serves
`str` may take the attribute. The trait's other type parameters, such as a handler's `Code`, pass
through the walk unchanged, and a method's own type and lifetime parameters move to the walk's
method. The bounds move with them, apart from the [bound on the lifetime of a marked
borrow](#known-issues).

**`#[cgp_getter]` and `#[cgp_type]` reject the attribute.** `#[cgp_getter]` refuses it with
`` `#[derive_dispatch]` does not apply to a `#[cgp_getter]` trait, whose getters read the context's fields rather than a variant's payload ``,
and a `#[cgp_type]` trait, which has no method, fails with the message for a trait without methods.

## Expansion

The attribute adds three kinds of item to what [`#[cgp_component]`](../macros/cgp_component.md)
generates: one hidden walk trait per method, with its impls for the enum's variant list; one hidden
helper trait per associated type; and the `UseDispatch` impl of the provider trait. The walk items
follow the component marker, after any [`#[derive_dyn]`](derive_dyn.md) items. The `UseDispatch`
impl joins the provider impls after the `UseDyn` impl, with an
[`IsProviderFor`](../traits/is_provider_for.md) impl under the same bounds. A component without the
attribute expands as before. For `CanEncode<T>` above, the added items are:

```rust
#[doc(hidden)]
#[allow(non_camel_case_types)]
pub trait __CgpDispatchWalk__Encoder__encode<'__a__, __Context__, __Inner__, __Extractor__>
where
    __Context__: HasErrorType,
{
    fn dispatch(
        __arg_0__: &__Context__,
        __arg_1__: __Extractor__,
    ) -> Result<String, <__Context__ as HasErrorType>::Error>;
}

impl<'__a__, __Context__, __Inner__, __Extractor__, __Tag__, __Value__, __Rest__>
    __CgpDispatchWalk__Encoder__encode<'__a__, __Context__, __Inner__, __Extractor__>
    for Either<Field<__Tag__, __Value__>, __Rest__>
where
    __Context__: HasErrorType,
    __Value__: '__a__,
    __Extractor__: ExtractField<__Tag__, Value = &'__a__ __Value__>,
    __Inner__: Encoder<__Context__, __Value__>,
    __Rest__: __CgpDispatchWalk__Encoder__encode<
        '__a__,
        __Context__,
        __Inner__,
        <__Extractor__ as ExtractField<__Tag__>>::Remainder,
    >,
{
    fn dispatch(
        __arg_0__: &__Context__,
        __arg_1__: __Extractor__,
    ) -> Result<String, <__Context__ as HasErrorType>::Error> {
        match ExtractField::extract_field(__arg_1__, ::core::marker::PhantomData::<__Tag__>) {
            ::core::result::Result::Ok(__value__) => {
                <__Inner__ as Encoder<__Context__, __Value__>>::encode(__arg_0__, __value__)
            }
            ::core::result::Result::Err(__remainder__) => {
                <__Rest__ as __CgpDispatchWalk__Encoder__encode<
                    '__a__,
                    __Context__,
                    __Inner__,
                    <__Extractor__ as ExtractField<__Tag__>>::Remainder,
                >>::dispatch(__arg_0__, __remainder__)
            }
        }
    }
}

impl<'__a__, __Context__, __Inner__, __Extractor__>
    __CgpDispatchWalk__Encoder__encode<'__a__, __Context__, __Inner__, __Extractor__> for Void
where
    __Context__: HasErrorType,
    __Extractor__: FinalizeExtract,
{
    fn dispatch(
        _: &__Context__,
        __arg_1__: __Extractor__,
    ) -> Result<String, <__Context__ as HasErrorType>::Error> {
        FinalizeExtract::finalize_extract(__arg_1__)
    }
}

impl<__Context__, T, __Inner__> Encoder<__Context__, T> for UseDispatch<__Inner__>
where
    __Context__: HasErrorType,
    T: HasFields + HasExtractorRef,
    for<'__a__> <T as HasFields>::Fields: __CgpDispatchWalk__Encoder__encode<
        '__a__,
        __Context__,
        __Inner__,
        <T as HasExtractorRef>::ExtractorRef<'__a__>,
    >,
{
    fn encode(
        __arg_0__: &__Context__,
        __arg_1__: &T,
    ) -> Result<String, <__Context__ as HasErrorType>::Error> {
        <<T as HasFields>::Fields as __CgpDispatchWalk__Encoder__encode<
            '_,
            __Context__,
            __Inner__,
            _,
        >>::dispatch(__arg_0__, HasExtractorRef::extractor_ref(__arg_1__))
    }
}
```

The walk's `Either` impl tries one variant. On a match, it calls `Inner` with the payload and the
other arguments unchanged. On a miss, it passes the remainder and the same arguments to the rest of
the list. The `Void` impl ends the list with `finalize_extract`, which compiles only once every
variant is ruled out. The match is therefore exhaustive without a fallback arm. `UseDispatch`'s impl
rebinds every argument by position, as `__arg_0__`, `__arg_1__`, and so on, and calls the walk with
the marked value's extractor in its place.

The walk reads the enum's variant list, a sum list of [`Either`](../types/either.md) cells over
[`Field`](../types/field.md)s ending in `Void`, through the extractor traits of the
[`ExtractField`](../traits/extract_field.md) family. The marked form decides three parts of the walk:

| Marked value | Extractor trait and call | Payload bound | Walk lifetime |
| --- | --- | --- | --- |
| `value: P`, or `self` | `HasExtractor`, `to_extractor()` | `Value = __Value__` | none |
| `value: &P`, or `&self` | `HasExtractorRef`, `extractor_ref()` | `Value = &'__a__ __Value__` | `for<'__a__>` |
| `value: &mut P`, or `&mut self` | `HasExtractorMut`, `extractor_mut()` | `Value = &'__a__ mut __Value__` | `for<'__a__>` |

The walk's lifetime follows the marked borrow:

- **Elided:** the walk takes its own `'__a__`, and `UseDispatch`'s impl bounds the walk
  `for<'__a__>`, as above.
- **A method lifetime:** a marked borrow for a lifetime the method declares, as `value: &'a T` in
  `fn label<'a>`, takes `'__a__` in its place throughout the walk's signature. A return that borrows
  for that lifetime therefore still type-checks. Under a borrowed receiver, an elided return
  lifetime is named `'__a__` too.
- **A trait lifetime parameter:** a marked borrow for a lifetime the trait declares, as `&'a self`
  in `CanPrefix<'a>`, keeps that lifetime in the walk, and `UseDispatch`'s impl bounds the walk
  without `for<'__a__>`.

Under receiver dispatch, each payload becomes the context of its own call, so the walk has no
context argument. `UseDispatch`'s impl reads the extractor from the context:

```rust
impl<__Context__, __Inner__> AreaCalculator<__Context__> for UseDispatch<__Inner__>
where
    __Context__: HasFields + HasExtractorRef,
    for<'__a__> <__Context__ as HasFields>::Fields: __CgpDispatchWalk__AreaCalculator__area<
        '__a__,
        __Inner__,
        <__Context__ as HasExtractorRef>::ExtractorRef<'__a__>,
    >,
{
    fn area(__arg_0__: &__Context__) -> f64 {
        <<__Context__ as HasFields>::Fields as __CgpDispatchWalk__AreaCalculator__area<
            '_,
            __Inner__,
            _,
        >>::dispatch(HasExtractorRef::extractor_ref(__arg_0__))
    }
}
```

The walk's `Either` impl there calls `<__Inner__ as AreaCalculator<__Value__>>::area(__value__)`.

**Imported types under receiver dispatch.** A method's imported type, such as `Error` from
`#[use_type(HasErrorType.Error)]`, belongs to the enum, while each payload's call returns the
payload's own. The walk therefore takes the enum's type as a parameter named after the import's own
name, such as `__Error__`. Its `Either` impl requires `__Value__: HasErrorType<Error = __Error__>`,
and `UseDispatch`'s impl sets `__Error__` to `<__Context__ as HasErrorType>::Error`. Each payload
must then use the enum's error type. An import renamed with `as` binds the renamed type. The
parameter's name avoids every other parameter of the walk, so an import of `Value` takes
`__Value1__`, and two imports of one name differ by a number. A `#[use_type]` type that no method
names gets no bound. The parameter takes `?Sized` when the methods name the import only as the
target of a reference, as in `&Name`, so an import may then be `str`. Under argument dispatch, the
context is the same in every call, so no such bound is needed.

**Associated types.** Each associated type adds a helper trait,
`__CgpDispatchType__{Provider}__{Type}`, whose `Either` impl reads the type from the first variant's
provider. Every walk then takes the agreed type as a parameter and bounds each variant's provider
with it, as `__Inner__: Summarizer<__Context__, __Value__, Summary = __Summary__>`, and
`UseDispatch`'s impl sets `type Summary = __Summary__;`. A bound on the associated type, such as
`type Summary: Debug;`, is added to that parameter. With `type Summary: ?Sized;`, the variants may
agree on a type such as `str`.

**Names and visibility.** Each generated item has a reserved name,
`__CgpDispatchWalk__{Provider}__{method}` for a method's walk and
`__CgpDispatchType__{Provider}__{Type}` for an associated type's helper, so two components in one
module do not clash. The items carry `#[doc(hidden)]` and
`#[allow(non_camel_case_types)]`, and take the provider trait's visibility, since `UseDispatch`'s
impl names them in its bounds.

**`#[track_caller]` methods.** The walk's method takes the provider method's `#[track_caller]`. A
payload's provider that reads `Location::caller()` therefore sees the location of the dispatched
call.

**`async` methods.** The walk of an `async fn` returns `impl Future`, with an `async move` body
that awaits each call. So does the walk of a method that is written to return
`impl Future<Output = T>`.

An async method's walk over a marked borrow takes no `'__a__` parameter when its signature names the
borrow only in the marked value. Its `Either` impl then bounds the extractor's value by
`Borrow<__Value__>`, or `BorrowMut<__Value__>` for `&mut`, and passes the payload as
`Borrow::borrow(&__value__)`. `UseDispatch`'s impl keeps its `for<'__a__>` bound over the
extractor. For a concrete context, the dispatched future is then `Send` when each variant's future
is. An async method whose return borrows from the marked value keeps `'__a__`, as a synchronous
method does.

## Examples

A context encodes two payload types and an enum over them. The component dispatches on its borrowed
argument, and the context wires each payload to its own provider and the enum to `UseDispatch`:

```rust
use cgp::core::component::UseDispatch;
use cgp::core::error::ErrorTypeProviderComponent;
use cgp::prelude::*;

#[cgp_component(Encoder)]
#[derive_dispatch]
#[use_type(HasErrorType.Error)]
pub trait CanEncode<T> {
    fn encode(&self, #[dispatch] value: &T) -> Result<String, Error>;
}

#[derive(CgpData)]
pub enum FooBar {
    Foo(Foo),
    Bar(Bar),
}

pub struct Foo(pub u32);
pub struct Bar(pub String);

#[cgp_impl(new EncodeFoo)]
#[use_type(HasErrorType.Error)]
impl Encoder<Foo> {
    fn encode(&self, value: &Foo) -> Result<String, Error> {
        Ok(format!("foo:{}", value.0))
    }
}

#[cgp_impl(new EncodeBar)]
#[use_type(HasErrorType.Error)]
impl Encoder<Bar> {
    fn encode(&self, value: &Bar) -> Result<String, Error> {
        Ok(format!("bar:{}", value.0))
    }
}

pub struct App;

delegate_components! {
    App {
        open EncoderComponent;

        ErrorTypeProviderComponent: UseType<String>,

        @EncoderComponent.Foo: EncodeFoo,
        @EncoderComponent.Bar: EncodeBar,
        @EncoderComponent.FooBar: UseDispatch,
    }
}

check_components! {
    App {
        EncoderComponent: [Foo, Bar, FooBar],
    }
}
```

`App.encode(&FooBar::Bar(Bar("x".into())))` returns `Ok("bar:x")`, the result of
`App.encode(&Bar("x".into()))`. `App` is an **environmental context**, and the component is
**parameter-targeted**, on `T`.

An enum can also be the context. Each payload implements the consumer trait, directly or through its
own wiring, and the enum wires the component to `UseDispatch`:

```rust
#[cgp_component(AreaCalculator)]
#[derive_dispatch]
pub trait HasArea {
    fn area(#[dispatch] &self) -> f64;
}

pub struct Circle {
    pub radius: f64,
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

impl HasArea for Circle {
    fn area(&self) -> f64 {
        core::f64::consts::PI * self.radius * self.radius
    }
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}

delegate_components! {
    Rectangle {
        AreaCalculatorComponent: RectangleArea,
    }
}

#[derive(CgpData)]
pub enum Shape {
    Circle(Circle),
    Rectangle(Rectangle),
}

delegate_components! {
    Shape {
        AreaCalculatorComponent: UseDispatch,
    }
}
```

`Shape::Rectangle(Rectangle { width: 2.0, height: 3.0 }).area()` returns `6.0`. Here `Shape` is a
**value context**, and the component is **self-targeted**. A payload may be a foreign type, such as
`u64`, with a direct impl. A fieldless variant's payload is `Nil`, so one impl or entry for `Nil`
serves every fieldless variant.

The handler traits that take an input carry the attribute, with `#[dispatch] input`. A context
dispatches an enum input per code through its own wiring, as
[the handler components](../components/handler.md#dispatching-an-enum-input) describe:

```rust
delegate_components! {
    App {
        open HandlerComponent;

        @HandlerComponent.Show.Foo: HandleFoo,
        @HandlerComponent.Show.Bar: HandleBar,
        @HandlerComponent.Show.FooBar: UseDispatch,
    }
}
```

## Related constructs

`#[derive_dispatch]` works with these constructs:

- [`#[cgp_component]`](../macros/cgp_component.md): the macro it is an attribute of.
- [`UseDispatch`](../providers/use_dispatch.md): the provider whose impl it generates.
- [`#[derive(CgpData)]`](../derives/derive_cgp_data.md): derives the variant list and the extractors
  that the walk reads, through [`HasFields`](../traits/has_fields.md) and the
  [`ExtractField`](../traits/extract_field.md) extractor family.
- [`delegate_components!`](../macros/delegate_components.md): wires each payload's provider and the
  enum's `UseDispatch`, per type through `open`.
- [`#[cgp_auto_dispatch]`](../macros/cgp_auto_dispatch.md): implements a plain trait for every
  extensible enum through a blanket impl, with the same walk calling each payload's own impl of the
  trait, so it needs neither a component nor wiring; receiver dispatch covers its cases for a
  component.
- [Dispatch combinators](../providers/dispatch_combinators.md): the matchers that serve `Computer`
  and `AsyncComputer` through a list of handlers.
- [`#[derive_dyn]`](derive_dyn.md): the other companion attribute that adds a provider impl on a
  shared struct; a component may take both.

## Known issues

**A borrowing enum dispatches by reference only as `'static`.** Under `&self` or `&mut self`, or a
marked `&P`, with an elided or method lifetime, rustc proves the `for<'__a__>` bound over
`ExtractorRef<'__a__>` only for an enum that outlives every lifetime. An enum that borrows, through
a lifetime parameter or through a type argument such as `&'a str`, therefore dispatches through
such a borrow only when what it borrows is `'static`, as under `#[cgp_auto_dispatch]`, whose bound
has the same form. An owned receiver or argument takes any lifetime, and so does a borrow for a
trait lifetime parameter, such as `&'a self` in `CanPrefix<'a>`. The check fails with a bare
`E0477`, as the [extensible-data
class](../../errors/data/extensible-data.md#a-view-of-every-lifetime-on-a-borrowed-enum) describes.

**An async method that returns a borrow of its dispatched value gives a future that is not provably
`Send`.** Its walk keeps `'__a__` as a parameter, since the return names the borrow. Requiring the
future to be `Send` then fails with rustc's "not general enough" error on the walk's impl, under
rust-lang issue 100013. Each payload's own future is `Send`. Every other async method, over an
owned or a borrowed value, gives a `Send` future when each variant's future is.

**An async method cannot return a borrow of an abstract type.** Severity: medium. Confidence:
confirmed. An `async fn` that returns `&Text` for an imported `Text`, or `&Self::Out` for an own
type, fails with `E0309`, "the parameter type `__Text__` may not live long enough", on the generated
walk. The plain component compiles, with `type Out: 'static;` for the own type. The walk returns
`impl Future<Output = &'__a__ __Text__>`, from which Rust does not infer that `__Text__` outlives
`'__a__`, as it does from a synchronous method's `&'__a__ __Text__`. A concrete `&str` works, and so
does an owned `Text`. A fix would start from a bound `__Text__: '__a__` on the walk, which the
`UseDispatch` impl then has to prove for every `'__a__`.

**A bound on a lifetime is lost where a parameter list has it.** Severity: medium. Confidence:
confirmed. `trait CanJoin<'a, 'b: 'a>` fails with `E0478`, "lifetime bound not satisfied", and
`fn pick<'a: 'b, 'b>(#[dispatch] &'a self, other: &'b str) -> &'b str` with "lifetime may not live
long enough". The macro drops a lifetime's bound in the trait's parameter list, and that of the
lifetime on a marked borrow in the method's. Write the bound in a `where` clause of the trait or the
method, as `where 'b: 'a`, which the walk keeps. A fix would move both bounds as it moves those of
types.

**A returned future loses its further bounds.** Severity: medium. Confidence: confirmed. The walk of
a method that returns `impl Future<Output = T> + Send` returns `impl Future<Output = T>`, so the
generated impl fails with `E0277`, "cannot be sent between threads safely". `+ 'static` fails with
`E0310`. Leave the bound out. The future of a concrete enum is `Send` when each variant's future is,
but code that is generic over the context cannot rely on it. A fix would pass the bounds on to the
walk's output.

**An output cannot leave its lifetime out when the method has no receiver.** Severity: medium.
Confidence: confirmed. `fn encode(#[dispatch] value: &T) -> &str` fails with `E0106`, "missing
lifetime specifier", although the plain component compiles. Write the lifetime, as
`fn encode<'a>(#[dispatch] value: &'a T) -> &'a str`. A fix would name the walk's `'__a__` in the
output, as it does after a marked receiver.

**A self-containing enum overflows with a provider generic over the context.** Under argument
dispatch, an enum whose variant holds the enum through `Box` dispatches when the boxed payload's
provider is written for the concrete context. A provider generic over the context, which names the
component's consumer trait in `#[uses]`, makes `UseDispatch`'s bound depend on itself. Rustc then
reports `E0275`, an overflow on the check's requirement, whose notes pass through `UseDispatch` and
the walk. Under receiver dispatch, a payload's own impl without a `where` clause dispatches without
the overflow. The [wiring-cycle class](../../errors/wiring/wiring-cycle.md) describes the error.

**An enum without variants has no impl of a trait with associated types.** The helper reads each
associated type from the first variant's provider, so `UseDispatch` does not implement such a trait
for an empty enum. The check then fails on the helper's bound, as the
[check-trait failure class](../../errors/checks/check-trait-failure.md#when-an-enum-dispatches-through-usedispatch)
describes.

**A provider impl for `UseDispatch` by hand conflicts with the generated one.** The generated impl
covers every extensible type, and an upstream crate may yet make a foreign type such as `String`
extensible. So a `#[cgp_impl(UseDispatch)]` block for `Encoder<String>` fails with `E0119`, as one
for an extensible enum does. `cargo cgp check` keeps rustc's words for it
([`derive_dispatch_impl_beside_use_dispatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/derive_dispatch_impl_beside_use_dispatch.rs)).
Give the type a provider of its own, and wire it as `@EncoderComponent.String: EncodeText`.

**A return type that hides its lifetime cannot be dispatched.** A return type such as `Cow<str>` in
`fn name(#[dispatch] &self) -> Cow<str>` carries a lifetime parameter without writing it. The walk
then lacks a lifetime to name, and its method lacks a borrowed input for the lifetime to come from.
The expansion therefore fails with `E0106` (missing lifetime specifier), whose help names the walk's
own `'__a__`. Writing the lifetime, as `Cow<'_, str>`, compiles, since the walk names a written `'_`
after the receiver.

**The walk's name appears in errors.** A missing variant provider's error passes through the walk's
`required for` notes, which name the hidden trait, such as `__CgpDispatchWalk__Encoder__encode`.
`cargo-cgp` names that step ``[CGP-E105] the dispatch of `encode` to the variant `Bar` `` instead,
and descends through it to the variant's own cause, as its [walk
document](../../../cargo-cgp/implementation/typed-resolution/walk.md#descending-a-dispatch-walk)
describes.

## Known limitations

Each shape in this section compiles as a plain component and fails with the attribute. The macro
has no check for them, because it [validates only what its desugaring
needs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple).
So rustc reports each one on the generated code, and the message may name an item that the author
did not write.

- **A method that returns `impl Trait`.** Each provider returns a type of its own, and the match
  needs one type for all variants. For `-> impl Iterator<Item = u8>`, rustc reports `E0308`,
  "`match` arms have incompatible types". Return a boxed value, as `Box<dyn Iterator<Item = u8>>`.
  A returned `impl Future<Output = T>` works, because the walk awaits each provider's future.
- **An associated type with generic parameters or a `where` clause.** The helper trait that takes
  the type from the first variant has neither, so `type Out<'a> where Self: 'a;` and `type Out<X>;`
  fail with `E0107` on the trait's own declaration, and `type Out where Self: Clone;` fails with
  `E0277`. For a type that borrows, declare the target, as `type Out: ?Sized;`, and return
  `&'a Self::Out`.
- **An import that names the dispatched parameter,** as `#[use_type(HasOutType.Out in T)]` or
  `#[use_type(HasOutFor<T>.Out)]`, when a method names the type. The enum and its payloads would
  each have a type of their own there, as for `T::Out` written by hand, which the macro rejects.
  The check runs before the import is rewritten, so the error is `E0425`, "cannot find type `T` in
  this scope". Declare the type on the component, as `type Out;`, and let each provider set it, as
  `type Out = T::Out;`.
- **A supertrait's type projected by hand beside an own type of the same name.** Under receiver
  dispatch, the check for such a projection compares the type's name alone, so it takes the
  supertrait's `Unit` for the trait's own:

  ```rust
  pub trait HasOtherUnit {
      type Unit;
  }

  #[cgp_component(UnitProvider)]
  #[derive_dispatch]
  pub trait HasUnit: HasOtherUnit {
      type Unit;
      fn other(#[dispatch] &self) -> <Self as HasOtherUnit>::Unit;
  }
  // E0425: cannot find type `__Context__` in this scope
  ```

  Import the supertrait's type under another name, as
  `#[use_type(HasOtherUnit.{Unit as OtherUnit})]`, and return `OtherUnit`.
- **An import without a known size works only behind a reference.** Under receiver dispatch, a
  method that returns `Box<Name>` for an imported `Name`, which the trait declares as
  `type Name: ?Sized`, fails with `E0277`, though the plain component compiles. The walk has a
  parameter for the import, and the macro cannot see whether the import's own trait allows an
  unsized type. A parameter that always did would break `Result<(), Error>`, which needs a sized
  `Error`. Declare the type on the component instead, as `type Name: ?Sized;`. A redesign could pass
  the enum to the walk and project the import from it, which is untried.

## Source

- Parsing: `DeriveDispatchAttribute` and its parser in
  [crates/macros/cgp-macro-core/src/types/attributes/derive_dispatch/attribute.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/derive_dispatch/attribute.rs).
- The preprocessing step: `extract_dispatch` and `reject_stray_dispatch_markers` in
  [crates/macros/cgp-macro-core/src/types/attributes/derive_dispatch/markers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/derive_dispatch/markers.rs),
  run by `CgpComponentAttributes::preprocess` in
  [crates/macros/cgp-macro-core/src/types/attributes/cgp_component_attributes.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/cgp_component_attributes.rs).
- The shared checks and the walk: `validate_dispatch` and `to_component_dispatch_items` in
  [crates/macros/cgp-macro-core/src/types/dispatch/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/dispatch/).
- The `UseDispatch` impl in
  [crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_component/evaluated/to_dispatch_items.rs).
- The rejection on `#[cgp_getter]`: `ItemCgpGetter::to_items` in `types/cgp_getter/item.rs`.
- The provider: `UseDispatch` in
  [crates/core/cgp-component/src/providers/use_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-component/src/providers/use_dispatch.rs).
- Implementation document (the preprocessing step, the generator, and the index of tests and
  snapshots):
  [implementation/asts/attributes/derive_dispatch.md](../../implementation/asts/attributes/derive_dispatch.md).
