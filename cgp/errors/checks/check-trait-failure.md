# Check-trait failure (surfaced)

A check forces an unsatisfied impl-side dependency through `IsProviderFor`, so the compiler names
the real missing bound (`E0277`) at the wiring site, the surfaced counterpart of the
[hidden unsatisfied dependency](../hidden/unsatisfied-dependency.md), produced from the very same
mistake.

## What triggers it

This class arises from the mistake behind the [hidden class](../hidden/unsatisfied-dependency.md): a
provider wired onto a context that cannot meet its impl-side dependency. Here the wiring is exercised
through a [`check_components!`](../../reference/macros/check_components.md) assertion, or the fused
`delegate_and_check_components!`, instead of a method call. The check asserts `CanUseComponent` for
each listed component, which requires `IsProviderFor` as a *direct* bound, so the compiler must
evaluate the provider's `where` clause.

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

#[cgp_auto_getter]
pub trait HasName {
    fn name(&self) -> &str;
}

#[cgp_impl(new GreetHello)]
impl Greeter
where
    Self: HasName, // impl-side dependency
{
    fn greet(&self) {
        let _ = self.name();
    }
}

#[derive(HasField)]
pub struct Person {
    pub age: u8, // no `name` field
}

delegate_components! {
    Person {
        GreeterComponent: GreetHello,
    }
}

// Forces the failure here, at the wiring, instead of at a later call site.
check_components! {
    Person {
        GreeterComponent,
    }
}
```

Any other direct obligation produces the same shape. A
[`#[use_type]`](../../reference/attributes/use_type.md) foreign import
(`HasScalarType.Scalar in Types`) puts `Types: HasScalarType` onto the generated trait itself, grounded
to `<Self as HasTypes>::Types: HasScalarType` for a nested import. Asserting that trait for a context
whose type lacks the bound surfaces the same `E0277`, with the `required for …` chain running through
the trait's own `where` bound rather than through `CanUseComponent`.

## The raw diagnostic

This section describes plain `cargo check`, the fallback when `cargo-cgp` is not on hand. This is a
**surfaced** class: the compiler prints an `E0277` whose notes name the concrete missing bound.

The primary error reports that `Person: CanUseComponent<GreeterComponent>` is not satisfied, with its
caret on the `GreeterComponent` entry inside the `check_components!` block, since the check re-spans
the context token onto each entry. A `help:` below it gives the leaf, with the field name encoded as a
type-level list:

```text
help: the trait `HasField<Symbol<4, Chars<'n', Chars<'a', Chars<'m', …>>>>>` is not implemented for `Person`
      but trait `HasField<Symbol<3, Chars<'a', Chars<'g', …>>>>` is implemented for it
```

The second line is rustc's "a similar impl exists" hint: the context has a field, but not the one the
provider expects. A `required for …` chain follows, outward from the leaf: `Person` to implement
`HasName`, `GreetHello` to implement `IsProviderFor<GreeterComponent, Person>`, `Person` to implement
`CanUseComponent<GreeterComponent>`, and the bound in the generated `__CheckPerson` trait.

The direct obligation explains why the leaf appears. The solver must prove the bound outright, so it
discharges the whole `where`-clause chain, and [`IsProviderFor`](../../reference/traits/is_provider_for.md)
carries the provider's clause into that chain. A method call instead lets the solver abandon an
inapplicable blanket impl at the top, which is the [hidden class](../hidden/unsatisfied-dependency.md).

## Where the root cause is

The root cause is **present** near the top, in the `help:` note, and the `required for …` notes build
outward from it toward the check. The caret sits on the wiring entry, so the error points at the fix
site. When many providers depend on one leaf, the output multiplies into a
[verbose cascade](verbose-cascade.md).

## When the derive is missing entirely

A context with the field but no `#[derive(HasField)]` fails with the same
`CanUseComponent` / `IsProviderFor` / `HasField` shape, and its tell is an absence. The `help:` names
the missing `HasField<…>` and points at the `struct`, without the "but trait `HasField<…>` is
implemented for it" line, because the context implements the trait for no field. The fix is the
derive, not fields one at a time.

## When the dependency is an equality-pinned abstract type

An impl-side dependency can pin an [abstract type](../../concepts/abstract-types.md) to a concrete
one (`#[use_type(HasErrorType.{Error = AppError})]`, which emits
`Self: HasErrorType<Error = AppError>`) while the context binds it elsewhere, by wiring
`UseType<T>` or implementing the trait. When the two disagree, the trait half of the bound holds
and only the projection fails, so the code is
[`E0271`](../rust-codes.md#associated-types-that-differ).

The tell is the headline: `` type mismatch resolving `<Rectangle as HasScalarType>::Scalar == f64` ``,
over an `expected this to be …` note whose caret lands on the `#[cgp_type]` attribute that defined the
abstract type. The type the context supplies appears nowhere in the message, so the reader must find
the wiring. One abstract type is shared by everything that touches it, so one wrong binding surfaces
at every consumer that raises through it. The fix is to bind the component to the required type, or
to relax the provider.

## When the field's required type comes from the wiring

A provider can read a field whose type goes through an
[abstract type](../../concepts/abstract-types.md) it imports (`#[implicit] database: &Pool<Db>` under
`#[use_type(HasDbType.Db)]`), so the bound is `HasField<…, Value = Pool<Self::Db>>`. A context that
wires `Db` to one type and declares a field of another contradicts itself, and the failure is an
`E0271` on the `HasField` projection.

The raw diagnostic hides where the requirement came from, because rustc normalizes the required type:
`` type mismatch resolving `<App as HasField<Symbol<8, Chars<'d', _>>>>::Value == Pool<Postgres>` ``.
The provider never mentions `Postgres`, and the field name is an encoded list. The
`expected this to be …` note's caret lands on the field declaration, one of the two places to change.

An `#[impl_generics]` parameter inferred from the field could not disagree, since there would be one
type, so this diagnostic exists because the pairing became a stated claim a check can verify. The fix
is to wire `Db` to the engine the field holds, or to change the field.

## When a function returns another error type

A [`#[cgp_computer]`](../../reference/macros/cgp_computer.md) function that returns `Result<T, E>`
serves `try_compute` and `handle` only for a context whose error type is `E`. The macro passes the
function's `Err` through as it is:

```rust
#[cgp_computer]
fn checked_add(a: u64, b: u64) -> Result<u64, String> {
    a.checked_add(b).ok_or_else(|| "overflow".to_owned())
}

pub struct App;

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<()>, // the function's error is a `String`
    }
}

// CheckedAdd::try_compute(&App, PhantomData::<()>, (1, 2)) does not compile.
```

Stable rustc reports the call three times. The first is an `E0271`,
``type mismatch resolving `<App as HasErrorType>::Error == String` ``, with "expected `String`,
found `()`". The last names the output,
``<CheckedAdd as Computer<App, (), (u64, u64)>>::Output == Result<u64, ()>``, and its note points at
the return type of the function. Return the error type that the context wires, or wire the one that
the function returns.

## When a check names no parameters

This sub-case fails although nothing is missing: the check asks the wrong question. A component
whose consumer trait takes type parameters (`CanCalculateArea<Shape>`) is checked at the parameters
its entry names, and an entry that names none, in
[`check_components!`](../../reference/macros/check_components.md) or
[`delegate_and_check_components!`](../../reference/macros/delegate_and_check_components.md), is
checked at the **unit parameters** `()`. A provider written for particular parameters does not
serve `()`, so the check fails even though the context uses the component correctly at the
parameters it actually needs. For a component with two parameters or with a lifetime, a provider
that is generic over all of them fails too, since `()` is neither a pair nor a `Life`. With one
type parameter, such a provider passes, and the check shows nothing about the parameters in use.
The first case looks like this:

```rust
#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea<Shape> {
    fn area(&self, shape: &Shape) -> f64;
}

pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator<Rectangle> {
    fn area(&self, shape: &Rectangle) -> f64 {
        shape.width * shape.height
    }
}

pub struct App;

delegate_and_check_components! {
    App {
        AreaCalculatorComponent: RectangleArea, // checked at `()`, not at `Rectangle`
    }
}
```

The raw output reads like a broken provider: an `E0277`
`` the trait bound `RectangleArea: IsProviderFor<AreaCalculatorComponent, App>` is not satisfied ``,
its caret on the entry. The only clue is the near-impl hint, which says the trait is implemented for
`IsProviderFor<AreaCalculatorComponent, App, Rectangle>` but not for `()` ("expected `Rectangle`,
found `()`"). A key whose marker carries the trait's own parameter
(`<I> FooKeyComponent<I>: AnyFoo`) fails the same way, with no near-impl hint at all and a `help:`
that splices a `where` clause into the entry, which does not compile. The fix is to name the
parameters: `#[check_params(Rectangle)]` on a `delegate_and_check_components!` entry,
`AreaCalculatorComponent: Rectangle` in `check_components!`, and `#[check_params(I)]` for the
generic key.

## When a check names no component

An entry can also name a type that is no component's key, such as the provider in place of the key
that it is wired under, or a type that a dispatch table is keyed by:

```rust
pub struct NotAKey;

pub struct App;

check_components! {
    App {
        NotAKey, // no `#[cgp_component]` defines this key
    }
}
```

The raw output is an `E0277` on the entry,
`` the trait bound `App: CanUseComponent<NotAKey>` is not satisfied ``, with a `help:` that the
context does not implement `DelegateComponent<NotAKey>`, as for a component without wiring. The
nightly that `cargo-cgp` pins names `CanUseComponent<NotAKey>` there. Where
`delegate_and_check_components!` wires the type as well, the bound is
`GreetHello: IsProviderFor<NotAKey, App>`. Neither says that the key itself is wrong. The fix is to
name the `…Component` key that `#[cgp_component]` defines.

## When the provider takes other arguments

A provider can fail a check although it is a provider of the component: it implements the provider
trait, but not for the arguments the wiring gives it. A provider written for one context and wired
on another is the plain case, since `#[cgp_impl(new GreetPerson)] impl Greeter for Person`
implements `Greeter` for the context `Person` alone:

```rust
#[cgp_component(Greeter)]
pub trait CanGreet {
    fn greet(&self);
}

pub struct Person;
pub struct Robot;

#[cgp_impl(new GreetPerson)]
impl Greeter for Person {
    fn greet(&self) {}
}

delegate_components! {
    Robot {
        GreeterComponent: GreetPerson, // a provider for `Person`, not `Robot`
    }
}

check_components! {
    Robot {
        GreeterComponent,
    }
}
```

A component argument can differ the same way. A
[handler pipeline](../../reference/providers/handler_combinators.md) feeds each stage the output of
the stage before it, so a stage that takes `u64` after one that returns `String` is asked for
`Computer` with the input `String`, which its impl does not provide.

The raw output is an `E0277` on the provider's `IsProviderFor` bound,
`` the trait bound `GreetPerson: IsProviderFor<GreeterComponent, Robot>` is not satisfied ``, its
caret on the entry. The cause sits in the near-impl hint below it, which names the
`IsProviderFor<GreeterComponent, Person, ()>` the provider does implement and adds
"for that trait implementation, expected `Person`, found `Robot`"; for a pipeline stage the hint
reads "expected `u64`, found `String`". The fix is a provider for these arguments, or other
arguments for this provider: wire a provider written for `Robot`, or make the stage before it
return what the stage takes.

## When an enum dispatches through `UseDispatch`

A check of an enum wired to [`UseDispatch`](../../reference/providers/use_dispatch.md) fails at a
variant that the walk cannot serve, or at an empty enum for a trait with an associated type.
`UseDispatch`, which [`#[derive_dispatch]`](../../reference/attributes/derive_dispatch.md)
implements, sends each variant's payload to its own provider through a hidden walk, one trait per
method. The failure takes one of these shapes:

- **A payload without a provider:** under argument dispatch, the default `UseContext` sends the
  payload back through the context's wiring. A context that wires `Foo` but not `Bar` therefore
  fails at `Bar`'s step. Under receiver dispatch, a payload that lacks the consumer trait fails the
  same way.
- **A type the variants disagree on:** `UseDispatch` takes an associated type from the first
  variant's provider and requires every other variant's provider to give the same one. Under
  receiver dispatch, an imported [`#[use_type]`](../../reference/attributes/use_type.md) type such as
  `Error` belongs to the enum, so each payload must give the enum's own type.
- **An enum without variants:** an empty enum has no first variant to take an associated type from,
  so `UseDispatch` does not implement a provider trait with associated types for it.

On stable rustc, argument dispatch prints two errors at the check entry. The first is an `E0277`
on `UseDispatch`'s own bound,
`` the trait bound `UseDispatch: Encoder<App, FooBar>` is not satisfied ``.
The second names the leaf:

- **A missing provider:** `` the trait bound `UseContext: Encoder<App, Bar>` is not satisfied ``.
- **A disagreeing associated type:** an `E0271`,
  `` type mismatch resolving `<UseContext as Summarizer<App, Pen>>::Summary == String` ``.
- **An empty enum:** `Void: __CgpDispatchType__Summarizer__Summary<App, UseContext>`, the hidden
  helper's bound on the empty variant list.

Receiver dispatch prints the leaf alone: an `E0277` on `UseContext: AreaCalculator<Square>`, or an
`E0271` on `<Loud as HasErrorType>::Error == String` with "expected `String`, found `u8`". The
`required for …` notes pass through the walk's trait, such as `__CgpDispatchWalk__Encoder__encode`,
once for each variant the walk tried.

The fix follows the leaf. Wire the missing payload, or implement the consumer trait for it. Give
every variant's provider the same associated type, and wire each payload's abstract type to the
enum's. An empty enum stays out of `UseDispatch` for a trait with associated types.

## When a field is read by value

A bare owned [`#[implicit]`](../../reference/attributes/implicit.md) argument copies its field, so
the field's type must be `Copy`. The argument reads the field through `CopyField`, whose
`ValueGetter` impl requires that bound of the context's field type. A `String` field read as
`#[implicit] name: String` therefore fails the check, although the field exists:

```rust
#[cgp_impl(new GreetOwned)]
impl Greeter {
    fn greet(&self, #[implicit] name: String) -> String {
        format!("Hello, {name}!")
    }
}

#[derive(HasField)]
pub struct App {
    pub name: String, // `String` is not `Copy`
}
```

The raw output is an `E0277`, `` the trait bound `String: Copy` is not satisfied ``, with its caret
on the check entry. Its first note says that the bound is required for `CopyField` to implement
`ValueGetter<App, Symbol<4, …>>`. The `required for …` chain then runs through `IsProviderFor` to
`CanUseComponent`. The message names neither the argument nor a fix. The fix is to borrow the
field, as `name: &str`, or to clone it with `#[implicit(CloneField)]`. The clone requires `Clone`
and an import of `CloneField` from `cgp::core::field::impls`.

## How cargo-cgp presents it

`cargo-cgp` keeps the `E0277` code and leads with the cause,
`` [CGP-E001] missing field `name` on `Person` ``, replacing the `required for …` scaffolding with
one `root cause:` note over a dependency tree: `[CGP-E101]` consumer-trait hop, `[CGP-E102]`
provider-trait hop, then the leaf. The leaf is `[CGP-E110]` for an absent field, `[CGP-E111]` for
the [missing derive](#when-the-derive-is-missing-entirely), which merges every underived field of
the struct into one cause, and `[CGP-E113]` for the `#[use_type]` foreign import whose type has no
wiring. A `help` names the fix: `` add the field `name: String` to `Person` `` when the struct
derives `HasField` for its other fields, or `` add `#[derive(HasField)]` to `Person` ``. The
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md) defines each code.

A mistake in the wiring ends at one of these leaves instead:

- **`[CGP-E113]`:** the context has no entry for the component, or for the path of one type of an
  opened component
  ([`direct_missing_wiring`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/direct_missing_wiring.rs)).
- **`[CGP-E114]`:** an [aggregate provider](../../concepts/aggregate-providers.md) or another table
  lacks the entry, as `` missing entry for `GreeterComponent` in provider `Bundle` ``. A `->` entry
  into such a table fails without a check
  ([`direct_delegation_missing_key_unchecked`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/direct_delegation_missing_key_unchecked.rs)).
- **`[CGP-E115]`:** the type that is wired is no provider of the component, as
  `` `SayBye` is not a provider of `Greeter` ``. A `help` names the component that it does provide,
  or the adapter that makes it a provider
  ([`wrong_component_provider_check`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/wrong_component_provider_check.rs)).
- **`[CGP-E132]`:** a source error reaches the raise provider of a backend, which takes it by its
  [error kind](../../reference/traits/impl_kind.md), and has none, as `String` or a type without
  `core::error::Error`. The [debugging guide of the error
  backends](../../../projects/error/guides/debugging.md#a-plain-message-routed-to-the-raise-provider)
  has the fix
  ([`string_routed_to_raise_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/string_routed_to_raise_provider.rs)).

A field or a key with a similar name gets a `help` that names it.

A [field read by value](#when-a-field-is-read-by-value) adds `CopyField`'s `ValueGetter` hop to the
tree. A missing field adds `UseContext`'s `FieldGetter` hop below it, above the `[CGP-E110]` leaf. A
field that exists but is not `Copy` ends at the `ValueGetter` hop, with the `[CGP-E131]` leaf
`` the field `name` of `App` is read by value, and `String` is not `Copy` ``. Its `help` borrows the
field in the form of its type: `&str` for a `String`, `Option<&str>` for an `Option<String>`, and
`&T` otherwise. It offers `#[implicit(CloneField)]` with its `use` only when the type is `Clone`,
and keeps the `in` of an argument that reads from [another
argument](../../reference/attributes/implicit.md#sources), as `#[implicit(CloneField in ...)]`. A
`CopyField` written over another getter, such as `UseField`, keeps the `Copy` bound as its
`[CGP-E117]` leaf, since the argument's name need not be the field's. A field read through
`#[implicit(CloneField)]` whose type is not `Clone` keeps the `Clone` bound as its `[CGP-E117]`
leaf.

A field of another type read by value, through `CopyField` or `CloneField`, reads as a `HasField`
projection's mismatch does: `[CGP-E004]` over `[CGP-E112]`, as
`` field `height` on `Rectangle` has type `i32`, but `f64` is required ``. A getter over another
getter keeps the `[CGP-E005]` mismatch on its `ValueGetter`'s `Value`, for the same reason.

A check on a generic context, `<T> App<T>`, is classified from the provider's trait rather than the
consumer's: the consumer-trait walk declines it, because the solver cannot prove a lookup that names
the check's own `T`, so the block leads with
`` [CGP-E002] the provider trait `Greeter` with context `App<T>` is not implemented for provider `GreetName` ``
over the renamed notes, and its `help` lists the unsatisfied requirements
([`generic_check_context`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/generic_check_context.rs)).
Checking or calling one instantiation resolves as usual.

The headline code follows the trait the failing entry or call names. A `#[check_providers(...)]` entry
asserts a provider's trait directly, so its block is `[CGP-E002]` and its tree starts at that provider
([`check_providers_unwired_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/check_providers_unwired_provider.rs)),
and one entry over several failing components gives one block per component
([`check_providers_two_components`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/check_providers_two_components.rs)).
A hand-written wrapper over a consumer trait or a `#[cgp_fn]` blanket trait fails under `[CGP-E003]`
([`cgp_fn_missing_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/cgp_fn_missing_field.rs),
[`foreign_wrapper_chain`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/duplication/foreign_wrapper_chain.rs)).

The [wiring-derived field type](#when-the-fields-required-type-comes-from-the-wiring) takes
`[CGP-E004]` over `[CGP-E112]`, with the name resugared and the required type in both forms:
`` field `database` on `App` has type `Pool<Sqlite>`, but `Pool<<App as HasDbType>::Db>` (`Pool<Postgres>`) is required ``.
The projection names the wiring the requirement flows from, and the reader compares the reduced
type with the field.

The [equality-pinned abstract type](#when-the-dependency-is-an-equality-pinned-abstract-type) takes
`[CGP-E005]` over `[CGP-E116]`, naming both sides:
`` abstract type `Scalar` of `HasScalarType` on `Rectangle` is `u32`, but `f64` is required ``. A `help`
names the wiring entry, and writes the reduced type since the reader types it:
`` wire `ScalarTypeProviderComponent` to `UseType<f64>` in the wiring for `Rectangle`, or change the provider to work with `u32` ``.
Every consumer that fails through one abstract type is listed in one block over one tree.

A [check that names no parameters](#when-a-check-names-no-parameters) has no tree:
``[CGP-E060] the check of `AreaCalculatorComponent` on `App` names no parameters, so it checks the component at the unit parameters `()` ``,
its caret on the entry and rustc's notes and `where` suggestion dropped. A `help` names the
parameters for the macro the entry is in:
``check it at the parameters its provider implements: `#[check_params(Rectangle)]` `` (or
`` `AreaCalculatorComponent: Rectangle` `` in `check_components!`). It offers only parameters the
context passes the check at, and with none the error keeps its ordinary reshaping. So a generic
provider of a component with two parameters or with a lifetime gets a `[CGP-E002]`, over rustc's
"expected `(_, _)`, found `()`" or "expected `Life<'_>`, found `()`".

A [check that names no component](#when-a-check-names-no-component) has no tree either:
`` [CGP-E062] the check of `NotAKey` on `App` names no component ``, its caret on the entry, with
the `help` `` name the key that `#[cgp_component]` defines, such as `GreeterComponent` ``. An entry
that lists another key at the same place keeps rustc's error, and so does a key such as `T::Key`,
an associated type that the program does not settle.

A [provider that takes other arguments](#when-the-provider-takes-other-arguments) ends on the
`[CGP-E127]` leaf: `` [CGP-E001] `GreetPerson` implements `Greeter` only for `Person`, not `Robot` ``
for the context, and `` [CGP-E001] `Double` implements `Computer` only with `Input = u64`, not `Input = String` ``
for a component parameter. It carries no `help`, since only the reader knows which side should change.

For an enum dispatched through `UseDispatch`, the tree descends through the walk to the variant
whose requirement fails, by a hop such as
``[CGP-E105] the dispatch of `encode` to the variant `Bar` ``. A missing argument provider then
resolves to the missing entry, ``[CGP-E001] missing wiring for `@EncoderComponent.Bar` on `App` ``.
A handler trait's associated `Output` comes from the first variant's provider, so an unwired first
variant fails through that helper as well. The tree then has two branches, the helper's and the
walk's, which end at the same missing entry.
Under receiver dispatch, the walk's step continues into the payload's own wiring. A payload without
the consumer trait ends at ``[CGP-E113] missing wiring for `AreaCalculatorComponent` on `Square` ``,
and a payload context whose provider lacks a field at
``[CGP-E110] missing field `height` on `Square` ``.

A variant's disagreeing type ends at a `[CGP-E116]` leaf headed `[CGP-E005]`, and the leaf names
what gives the type. Under argument dispatch, it names the provider the context wires for the
payload, in place of `UseDispatch`'s inner `UseContext`:
``associated type `Summary` of `Summarizer` on `SummarizePen` is `u32`, but `String` is required``.
Its `help` says that dispatch takes `Summary` from the first variant, so `SummarizePen` must give
`String`. For a payload wired to a combinator, such as `PipeHandlers`, the leaf names the
composition as a whole, as `ComposeHandlers<First, Second>`, whose last stage gives the type. Under
receiver dispatch, the leaf names the payload's own impl, as `Pen`'s impl of `CanSummarize`, with
the same `help`. An imported type such as `Error` belongs to the enum instead, as
``abstract type `Error` of `HasErrorType` on `Loud` is `u8`, but `String` is required``, so the
first-variant `help` does not apply to it.

A fieldless variant's payload is `Nil`, and the hops below its step write it so. Its missing
entry's `help` names the variant and `Nil`'s import, before the wiring `help`. The empty enum ends
at `` `Sum![]: __CgpDispatchType__Summarizer__Summary<App, UseContext>` ``, without a `[CGP-E001]`
headline.

A `UseDispatch` or `UseDyn` entry for a component without `#[derive_dispatch]` or `#[derive_dyn]`
ends at the `[CGP-E115]` leaf. Its `help` adds the attribute to the component's consumer trait. A
`UseDyn` field whose value lacks the trait `#[derive_dyn]` generates ends at a `[CGP-E117]` leaf.
For a field with a name, its `help` names the trait object the field must hold, as
``the field `greeter` must hold `dyn DynGreeter<App>`, the trait `#[derive_dyn]` generates for `CanGreet` ``.

## Resolving it

Satisfy the named leaf bound: add the `name` field to `Person`, or wire the getter component to an
existing field. The check surfaced both the bound and the wiring entry, so the standard remedy for a
[hidden](../hidden/unsatisfied-dependency.md) failure is to add a check and read this class.

## Related

- [Unsatisfied dependency (hidden)](../hidden/unsatisfied-dependency.md): the hidden counterpart;
  the two are the two halves of one phenomenon, and promoting the hidden one yields this class.
- [Unsatisfied ordinary trait bound (surfaced)](ordinary-trait-bound.md): the sibling surfaced class
  whose leaf is an ordinary Rust trait (`Eq`, `Clone`) on a concrete type rather than a CGP trait
  like `HasField`; the leaf's kind changes the `help:` note and the position of the cause.
- [Verbose dependency cascade](verbose-cascade.md): this diagnostic multiplied when many providers
  depend transitively on one leaf.
- [`check_components!`](../../reference/macros/check_components.md),
  [`CanUseComponent`](../../reference/traits/can_use_component.md), and
  [`IsProviderFor`](../../reference/traits/is_provider_for.md): the macro and traits this class is
  expressed through.
- [Debugging CGP compile errors](../../guides/debugging.md) and the
  [check-traits concept](../../concepts/check-traits.md): why the check moves the error here and how
  to read it.
