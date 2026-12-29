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

`cargo-cgp` keeps the `E0277` code and leads with the cause, `` [CGP-E001] missing field `name` on `Person` ``,
replacing the `required for …` scaffolding with one `root cause:` note over a dependency tree:
`[CGP-E101]` consumer-trait hop, `[CGP-E102]` provider-trait hop, then the leaf. The leaf is
`[CGP-E110]` for an absent field, `[CGP-E111]` for the
[missing derive](#when-the-derive-is-missing-entirely), which merges every underived field of the
struct into one cause, and `[CGP-E113]` for the `#[use_type]` foreign import whose type has no wiring.
A `help` names the fix: `` add the field `name: String` to `Person` `` when the struct derives
`HasField` for its other fields, or `` add `#[derive(HasField)]` to `Person` ``. The
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md) defines each code.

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

## Backing fixtures

- [`checks/check-trait-failure/fields/missing_dependency.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/missing_dependency.rs):
  the surfaced case for `GreetHello`'s unmet `Self: HasName`. Its use-site counterpart,
  [`hidden/unsatisfied-dependency/missing_dependency_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/hidden/unsatisfied-dependency/missing_dependency_call.rs),
  reaches the same headline from the raw `E0599`.
- [`checks/check-trait-failure/use-type/use_type_foreign_unsatisfied.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-type/use_type_foreign_unsatisfied.rs):
  a `#[use_type]` foreign import whose `Types` lacks `HasScalarType`, surfacing `E0277` without a check.
- [`checks/check-trait-failure/use-type/use_type_nested_unsatisfied.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-type/use_type_nested_unsatisfied.rs):
  the same through a nested two-hop import, so the grounded bound is the one enforced.
- [`checks/check-trait-failure/field-types/abstract_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/abstract_field_type_mismatch.rs):
  the wiring-derived field type: `Db` wired to `Postgres` over a `Pool<Sqlite>` field. Its concrete
  sibling is
  [`field_type_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/field_type_mismatch.rs).
- [`checks/check-trait-failure/types/abstract_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/abstract_type_mismatch.rs):
  the equality-pinned abstract type: `HasScalarType` wired to `UseType<u32>` under a provider pinning `f64`.
- [`checks/check-trait-failure/types/abstract_type_mismatch_beside_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/abstract_type_mismatch_beside_missing_field.rs):
  a provider that pins `Error` to another type than the context wires, and reads a field that the
  context lacks; the note lists both causes, and each has its help.
- [`checks/check-trait-failure/types/assoc_type_of_failing_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/assoc_type_of_failing_provider.rs):
  a provider that compares its `Goal` with the output of a component whose provider lacks a field;
  the missing field is the one cause, since that output stands for no type.
- [`checks/check-trait-failure/fields/missing_has_field_derive.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/missing_has_field_derive.rs):
  the missing derive, with no "but trait `HasField<…>` is implemented" line. Related fixtures
  ([`base_area_2`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_2.rs),
  [`empty_field_struct`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/empty_field_struct.rs),
  [`underived_and_missing_field`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/underived_and_missing_field.rs))
  pin the merging and the mixed case.
- [`checks/check-trait-failure/checks/generic_component_unit_params.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/generic_component_unit_params.rs):
  a check naming no parameters in `delegate_and_check_components!`;
  [`qualified_delegate_and_check_unit_params`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/qualified_delegate_and_check_unit_params.rs)
  calls the table by its full path, and
  [`unit_params_with_unwired_provider`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/unit_params_with_unwired_provider.rs)
  names only `Rectangle` when an unwired provider serves `Circle`.
- [`checks/check-trait-failure/checks/check_unit_params_renamed_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_unit_params_renamed_macro.rs):
  a check naming no parameters under each check macro imported by another name; each help has the
  form that its macro takes.
- [`checks/check-trait-failure/checks/check_unit_params_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_unit_params_by_one_macro.rs):
  the same in the tables that one macro writes for several contexts, a `[CGP-E060]` for each context
  whose check fails.
- [`checks/check-trait-failure/checks/check_by_hand_without_parameters.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_by_hand_without_parameters.rs):
  checks at `()` that the program writes by hand, which end on the `[CGP-E127]` leaf and not on a
  `[CGP-E060]`.
- [`checks/check-trait-failure/providers/generic_check_without_params.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/generic_check_without_params.rs):
  the same in `check_components!`, whose help names `AreaCalculatorComponent: Square`.
- [`checks/check-trait-failure/checks/check_at_several_parameters.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_at_several_parameters.rs):
  a provider that serves several types; the help lists those the context passes the check at,
  `ShowerComponent: [String, u8]`.
- [`checks/check-trait-failure/checks/check_at_a_lifetime_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_at_a_lifetime_parameter.rs):
  a component whose one parameter is a lifetime, with a provider for `'static` alone; the help names
  `ReaderComponent: Life<'static>`.
- [`checks/check-trait-failure/checks/check_without_a_parameter_to_offer.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_without_a_parameter_to_offer.rs)
  and
  [`checks/check-trait-failure/checks/check_at_an_unserved_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_at_an_unserved_parameter.rs):
  a check at `()` whose provider serves `Vec<T>` for every `T`, and a check that names `u8` where
  the provider serves `String`; both end on the `[CGP-E127]` leaf and not on a `[CGP-E060]`.
- [`checks/check-trait-failure/checks/check_of_non_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_of_non_component.rs):
  a check entry for a type that keys no component, reworded as `[CGP-E062]`.
- [`checks/check-trait-failure/checks/check_of_non_component_forms.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_of_non_component_forms.rs):
  the same with a list of parameters, under a renamed macro, wired and checked in one table, and
  with a provider in place of the key.
- [`checks/check-trait-failure/checks/check_of_non_component_by_one_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_of_non_component_by_one_macro.rs):
  the same in the tables that one macro writes for two contexts, a `[CGP-E062]` for each.
- [`checks/check-trait-failure/checks/check_of_non_component_beside_others.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_of_non_component_beside_others.rs):
  such a type beside a component in one entry, in a check trait that the program writes, and in a
  table that checks a provider; rustc's `E0277`s on it stay (`usability`).
- [`checks/check-trait-failure/checks/check_of_associated_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_of_associated_type.rs):
  keys that are associated types: one for a component that fails, a `[CGP-E002]` over rustc's notes;
  one for a type that keys no component, a `[CGP-E062]`; and one that nothing settles, whose
  `E0277` stays (`usability`).
- [`checks/check-trait-failure/checks/check_providers_without_parameters.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_providers_without_parameters.rs):
  a `#[check_providers]` entry without parameters, which is no `[CGP-E060]`: the `[CGP-E127]` leaf
  states the type that the provider serves.
- [`checks/check-trait-failure/providers/provider_for_other_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/provider_for_other_context.rs):
  a provider written for `Person` and wired on `Robot`. The component-argument forms are
  [`pipe_handlers_stage_mismatch`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/pipe_handlers_stage_mismatch.rs)
  (a stage taking `u64` after one returning `String`),
  [`pipe_monadic_non_result`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/pipe_monadic_non_result.rs)
  (`AndThen` given a `u64` where it takes a `Result`), and
  [`promote_ref_owned_input`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/promote_ref_owned_input.rs)
  (`PromoteRef` passing a reference to a provider that takes its input by value, an `E0271`).
- [`checks/check-trait-failure/checks/check_trait_named_as_wrapper.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/check_trait_named_as_wrapper.rs):
  a generic key, `<I> FooKeyComponent<I>: AnyFoo`, checked at unit parameters, whose raw `help:` splices
  a `where` clause into the entry.
- [`checks/check-trait-failure/checks/aggregate_delegate_and_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/checks/aggregate_delegate_and_check.rs):
  `delegate_and_check_components!` on a `new` provider bundle.
- [`checks/check-trait-failure/constrained-key/constrained_delegate_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/constrained-key/constrained_delegate_key.rs):
  a component delegation that fails because the `DelegateComponent` impl carries a **constrained key** whose `where`-clause is unsatisfied, the shape `PipeHandlers<Providers>` produces.
- [`checks/check-trait-failure/constrained-key/constrained_delegate_key_empty_sum.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/constrained-key/constrained_delegate_key_empty_sum.rs):
  a delegation whose constrained key fails on CGP's empty sum, `Sum![]`.
- [`checks/check-trait-failure/constrained-key/pipe_handlers_empty.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/constrained-key/pipe_handlers_empty.rs):
  the constrained-key delegation failure in its canonical core-CGP form: wiring a component to `PipeHandlers<Product![]>`, an *empty* pipeline.
- [`checks/check-trait-failure/duplication/coalesced_underived_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/duplication/coalesced_underived_field.rs):
  one underived field named once, however many coalesced consumers reach it.
- [`checks/check-trait-failure/duplication/cross_site_dedup.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/duplication/cross_site_dedup.rs):
  one wiring mistake reported once.
- [`checks/check-trait-failure/duplication/overlapping_cause_sets.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/duplication/overlapping_cause_sets.rs):
  failures whose root-cause *sets* overlap without being equal, coalesced into one block.
- [`checks/check-trait-failure/duplication/traced_send_wrapper.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/duplication/traced_send_wrapper.rs):
  a raw error that never names a CGP construct, traced back to the one CGP cause.
- [`checks/check-trait-failure/duplication/wrapper_chain_on_context_two_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/duplication/wrapper_chain_on_context_two_causes.rs):
  an impl on a context whose bounds lead back to it through a plain trait, with two causes; the
  `[CGP-E003]` headline calls it a context.
- [`checks/check-trait-failure/errors/coalesced_open_route_qualified_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/coalesced_open_route_qualified_error.rs):
  two providers that raise the same unrouted `std::io::Error`, coalesced into one block that keeps
  its qualifier.
- [`checks/check-trait-failure/errors/glob_imported_error_route.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/glob_imported_error_route.rs):
  an `open` error table missing the route for `std::io::Error`, in a crate that glob-imports its own `Error`.
- [`checks/check-trait-failure/errors/glob_imported_error_under_crate_named_module.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/glob_imported_error_under_crate_named_module.rs):
  an `open` error table missing the route for a dependency's error, in a crate that glob-imports an error of the same name from a module named after that dependency.
- [`checks/check-trait-failure/errors/open_route_stripped_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/open_route_stripped_path.rs):
  an `open` error table missing the route for `std::io::Error`, in a crate with its own `Error`.
- [`checks/check-trait-failure/errors/raiser_without_error_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/raiser_without_error_type.rs):
  an error raiser wired on a context with no error type, checked for `io::Error`.
- [`checks/check-trait-failure/errors/string_routed_to_raise_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/string_routed_to_raise_provider.rs):
  a `String` routed to `cgp-error-std`'s raise provider and checked, whose `[CGP-E001]` leads with
  the `[CGP-E132]` cause that `String` has no error kind, which the provider reads through the
  [kind trait](../../reference/traits/impl_kind.md); its help replaces the bare key with `open` and
  an entry that formats `String` through `Display`, as the
  [backend debugging guide](../../../projects/error/guides/debugging.md#a-plain-message-routed-to-the-raise-provider)
  does.
- [`checks/check-trait-failure/errors/user_error_routed_to_raise_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/user_error_routed_to_raise_provider.rs):
  a user's error type that derives only `Debug`, routed to the same raise provider and checked;
  `[CGP-E001]` leads with the `[CGP-E132]` cause, with a help to implement `core::error::Error` for
  the type, then one to route it through `Debug` under `open` in place of the bare key.
- [`checks/check-trait-failure/errors/user_error_routed_through_open_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/user_error_routed_through_open_entry.rs):
  the same type with its own entry under `open`; the route help names that entry.
- [`checks/check-trait-failure/errors/user_error_routed_through_redirect_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/user_error_routed_through_redirect_path.rs):
  the same type under a raiser key redirected to `@app.errors`; the route help names
  `@app.errors.ConfigError`.
- [`checks/check-trait-failure/errors/raise_provider_in_several_contexts.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/raise_provider_in_several_contexts.rs):
  the same type on contexts that wire the raiser by a bare key and under `open`; each route help
  follows its context's own entry, also for two instances of `Service`.
- [`checks/check-trait-failure/errors/user_error_raised_under_default_namespace.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/user_error_raised_under_default_namespace.rs):
  the same type raised through `UseBoxedStdError` in `DefaultNamespace`; the impl help alone.
- [`checks/check-trait-failure/errors/error_kind_bound_outside_raiser.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/error_kind_bound_outside_raiser.rs):
  an `ErrorImplKind` bound that a program's own provider writes; the headline names
  `std::error::Error`, which it needs, and `[CGP-E117]` the bound, without the error-kind helps.
- [`checks/check-trait-failure/errors/error_kind_mismatch_in_raiser.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/error_kind_mismatch_in_raiser.rs):
  a source error whose kind is `IsImplemented`, below a raiser that takes only `IsUnimplemented`;
  `[CGP-E116]` names the mismatch of `Kind`, without the error-kind helps.
- [`checks/check-trait-failure/errors/stripped_error_path.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/stripped_error_path.rs):
  an error raiser that pins the abstract error to a concrete type named `Error` from another module.
- [`checks/check-trait-failure/field-types/field_type_mismatch_1.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/field_type_mismatch_1.rs):
  a field whose name matches but whose type does not, read by value through `CopyField`, the
  shorter-chain counterpart of `field_type_mismatch`; `[CGP-E004]` over `[CGP-E112]`.
- [`checks/check-trait-failure/field-types/mistyped_field_beside_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/mistyped_field_beside_missing_field.rs):
  a provider that lacks one field and reads another as the wrong type; `[CGP-E004]` states the
  second, and the note lists both.
- [`checks/check-trait-failure/field-types/getter_trait_mistyped_beside_missing.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/getter_trait_mistyped_beside_missing.rs):
  the same for a getter trait of two fields, below the one step of the trait.
- [`checks/check-trait-failure/field-types/two_mistyped_fields.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/two_mistyped_fields.rs):
  a provider that reads two fields as the wrong type; `[CGP-E004]` names the first alone, and the
  other shows once that one is right (`usability`).
- [`checks/check-trait-failure/field-types/implicit_clone_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/implicit_clone_field_type_mismatch.rs):
  the same through `#[implicit(CloneField)]`; `[CGP-E004]` names the `label` field.
- [`checks/check-trait-failure/field-types/implicit_source_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/implicit_source_field_type_mismatch.rs):
  a field of the wrong type on another argument, read through `#[implicit(in request)]`; the
  headline names the request's type.
- [`checks/check-trait-failure/field-types/implicit_copy_field_through_use_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/implicit_copy_field_through_use_field_type_mismatch.rs):
  `CopyField` over `UseField` reading a field of another type; `[CGP-E005]` names the getter's
  `Value`, and a field named like the argument stays out of the message.
- [`checks/check-trait-failure/field-types/field_type_mismatch_two_consumers.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/field_type_mismatch_two_consumers.rs):
  one field of the wrong type read by two components' providers; each check keeps a block of its
  own.
- [`checks/check-trait-failure/field-types/field_type_mismatch_modules.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/field_type_mismatch_modules.rs):
  two `Rectangle` contexts in different modules, whose `height` fields have different wrong types, each reported against its own struct.
- [`checks/check-trait-failure/field-types/field_type_named_like_an_encoding.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/field_type_named_like_an_encoding.rs):
  two fields of the wrong type, where the required types are the program's own `MyPathCons` and
  `MySymbol`; each `[CGP-E004]` prints the struct as it is.
- [`checks/check-trait-failure/field-types/field_type_list_of_functions.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/field_type_list_of_functions.rs):
  two fields of the wrong type, where the required types are lists that hold a function type; each
  `[CGP-E004]` prints the list as a `Product![…]`.
- [`checks/check-trait-failure/field-types/tuple_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/tuple_field_type_mismatch.rs):
  a tuple field, read by `Index<0>`, of another type than the provider requires; `[CGP-E004]` names
  the field by its position, with both types.
- [`checks/check-trait-failure/field-types/tuple_field_getter_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/tuple_field_getter_type_mismatch.rs):
  the same through a getter that the context wires to `UseField<Index<0>>`.
- [`checks/check-trait-failure/field-types/deref_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/deref_field_type_mismatch.rs):
  two fields of another type that the context gives by `Deref`; `[CGP-E004]` names each on the
  `Deref` target.
- [`checks/check-trait-failure/field-types/generic_deref_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/generic_deref_field_type_mismatch.rs):
  a named and a tuple field behind a generic impl of `Deref`; `[CGP-E004]` names each on the
  wrapper, with the type that it gives.
- [`checks/check-trait-failure/field-types/hand_written_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/hand_written_field_type_mismatch.rs):
  the same for an impl of `HasField` by hand; `[CGP-E004]` names the field on the context, with the
  type that the impl gives.
- [`checks/check-trait-failure/field-types/own_tag_field_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/own_tag_field_type_mismatch.rs):
  a field of another type under a tag of the program's own; `[CGP-E005]` names the tag and both
  types.
- [`checks/check-trait-failure/fields/abstract_field_type_missing.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/abstract_field_type_missing.rs):
  a provider reads a field whose required type goes through an abstract type, on a context that lacks the field.
- [`checks/check-trait-failure/fields/base_area_1.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1.rs):
  a missing field whose name rustc encodes as a nested `Symbol`, in the two-line "similar impl" hint.
- [`checks/check-trait-failure/fields/base_area_1_1.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/base_area_1_1.rs):
  a missing field read *directly* by a provider, the shorter-chain counterpart of `base_area_1`.
- [`checks/check-trait-failure/fields/field_tag_typo_derive_hint.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/field_tag_typo_derive_hint.rs):
  a `HasField` bound whose tag misspells a field the struct derives.
- [`checks/check-trait-failure/fields/field_via_deref.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/field_via_deref.rs):
  a field the context reaches through `Deref`, whose `Deref` target does not derive `HasField`.
- [`checks/check-trait-failure/fields/enum_context_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/enum_context_field.rs):
  a getter's field on a context that is an enum, which cannot have it.
- [`checks/check-trait-failure/fields/getter_use_field_typo.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/getter_use_field_typo.rs):
  `UseField<Symbol!("frist_name")>` for a field named `first_name`.
- [`checks/check-trait-failure/fields/many_missing_fields.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/many_missing_fields.rs):
  a provider reading six fields the context lacks, through `#[implicit]` arguments.
- [`checks/check-trait-failure/fields/parallel_branches.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/parallel_branches.rs):
  a provider with two independent unmet field dependencies, rendered as two parallel branches of the dependency tree.
- [`checks/check-trait-failure/fields/same_named_getters_two_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/same_named_getters_two_types.rs):
  a missing field that one provider requires through two getters of one name, from two modules,
  which give the field two types: one chain, and a help that names no type.
- [`checks/check-trait-failure/fields/symbol_tag_not_a_tuple_position.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/symbol_tag_not_a_tuple_position.rs):
  `Symbol!` tags on tuple structs that spell no position of the struct.
- [`checks/check-trait-failure/fields/symbol_tag_on_tuple_struct.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct.rs):
  reading a tuple-struct field with `Symbol!("0")` where `Index<0>` belongs.
- [`checks/check-trait-failure/fields/symbol_tag_on_tuple_struct_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/symbol_tag_on_tuple_struct_check.rs):
  a provider that requires a tuple field by `Symbol!("0")`, checked on a tuple struct.
- [`checks/check-trait-failure/fields/tuple_struct_named_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/tuple_struct_named_field.rs):
  a tuple-struct context reached through an implicit argument that reads a named field.
- [`checks/check-trait-failure/fields/implicit_copy_field_string.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_string.rs):
  a bare owned `#[implicit]` `String` argument; `[CGP-E131]` at `CopyField`'s `ValueGetter`, with a
  help to borrow it as `&str` or clone it with `CloneField`.
- [`checks/check-trait-failure/fields/implicit_copy_field_option_string.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_option_string.rs):
  a bare owned `#[implicit]` `Option<String>` argument; `[CGP-E131]` names `Option<String>`, with a
  help to borrow it as `Option<&str>`.
- [`checks/check-trait-failure/fields/implicit_copy_field_not_clone.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_not_clone.rs):
  a bare owned argument of a type that is neither `Copy` nor `Clone`; `[CGP-E131]`, with a help that
  borrows it and leaves `CloneField` out.
- [`checks/check-trait-failure/fields/implicit_source_field_not_copy.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_source_field_not_copy.rs):
  a `String` field of another argument, read by value through `#[implicit(in request)]`;
  `[CGP-E131]` on the request's type, with a help whose clone keeps the `in`.
- [`checks/check-trait-failure/fields/implicit_source_field_missing.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_source_field_missing.rs):
  a missing field at the second link of a chain of sources; `[CGP-E110]` on the type of that link.
- [`checks/check-trait-failure/fields/implicit_clone_field_not_clone.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_clone_field_not_clone.rs):
  the same type read through `#[implicit(CloneField)]`; the `Handle: Clone` bound is the
  `[CGP-E117]` leaf below `CloneField`'s `ValueGetter`.
- [`checks/check-trait-failure/fields/implicit_copy_field_through_use_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/implicit_copy_field_through_use_field.rs):
  `CopyField` over `UseField`, which copies a field the argument does not name; the `String: Copy`
  bound stays the `[CGP-E117]` leaf.
- [`checks/check-trait-failure/generic/generic_area.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/generic_area.rs):
  the wiring-note and header rewrites over a component that carries a generic parameter, so `CanUseComponent`/`IsProviderFor` gain an extra type argument.
- [`checks/check-trait-failure/generic/generic_area_multi.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/generic_area_multi.rs):
  the wiring-note and header rewrites over a component with *three* generic parameters, so the parameters reach `CanUseComponent`/`IsProviderFor` grouped in a tuple.
- [`checks/check-trait-failure/generic/generic_check_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/generic_check_context.rs):
  a check that carries a generic parameter, which the resolver declines.
- [`checks/check-trait-failure/generic/same_named_component_generic_provider_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/same_named_component_generic_provider_check.rs):
  a provider check of a generic context, for a component that shares its name with another one; the
  note names the provider trait with its module.
- [`checks/check-trait-failure/generic/generic_context_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/generic_context_call.rs):
  a consumer called on one instantiation of a generic context.
- [`checks/check-trait-failure/generic/generic_wrapper_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/generic_wrapper_impl.rs):
  a wrapper impl generic over the context's parameter, which the resolver declines.
- [`checks/check-trait-failure/generic/lifetime_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/lifetime_component.rs):
  a component carrying a *lifetime* parameter, failing its check on a missing field.
- [`checks/check-trait-failure/generic/tuple_param_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/generic/tuple_param_component.rs):
  a component whose single generic parameter is instantiated with a *tuple* type.
- [`checks/check-trait-failure/handlers/cgp_computer_no_error_type_call.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/cgp_computer_no_error_type_call.rs):
  `try_compute` on a context wiring a `#[cgp_computer]` provider and no error type.
- [`checks/check-trait-failure/handlers/matcher_wired_to_handler.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/matcher_wired_to_handler.rs):
  a value matcher, `MatchWithValueHandlers`, wired as the context's `Handler`.
- [`checks/check-trait-failure/handlers/promote_async_handwritten_computer.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/promote_async_handwritten_computer.rs):
  `PromoteAsync<Double>` wired as a handler for a hand-written `Computer` provider, without the step
  to a `TryComputer`.
- [`checks/check-trait-failure/handlers/question_mark_after_failed_handle.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/question_mark_after_failed_handle.rs):
  a `BuildAndMergeOutputs` builder whose second output carries a field the target lacks, called with `?` and no check.
- [`checks/check-trait-failure/handlers/value_matcher_on_struct.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/handlers/value_matcher_on_struct.rs):
  `MatchWithValueHandlers` applied to a struct.
- [`checks/check-trait-failure/missing-wiring/basic_missing_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/basic_missing_wiring.rs):
  a *transitive* missing wiring.
- [`checks/check-trait-failure/missing-wiring/direct_delegation_missing_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/direct_delegation_missing_key.rs):
  a `->` delegation to a table that lacks the key.
- [`checks/check-trait-failure/missing-wiring/direct_delegation_missing_key_unchecked.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/direct_delegation_missing_key_unchecked.rs):
  a `->` delegation to a table that lacks the key, with no check or call that uses it.
- [`checks/check-trait-failure/missing-wiring/direct_missing_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/direct_missing_wiring.rs):
  the simplest missing wiring: a `check_components!` asserting a component the context does not wire at all.
- [`checks/check-trait-failure/missing-wiring/entry_bound_without_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/entry_bound_without_parameter.rs):
  a hand-written entry of a table without parameters, whose bound asks for an entry that the table
  lacks; the `[CGP-E113]` on the impl names the missing entry.
- [`checks/check-trait-failure/missing-wiring/entry_needs_entry_of_its_table.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/entry_needs_entry_of_its_table.rs):
  a hand-written entry that asks for another entry of its table, which the table lacks, reached by a
  call; `[CGP-E114]`.
- [`checks/check-trait-failure/missing-wiring/enum_variant_chain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/enum_variant_chain.rs):
  a missing wiring reached through a sum spine of *named* variants, whose dependency-tree entries resugar `Either<Field<…>, …, Void>` all the way to the `Enum! { … }` surface form.
- [`checks/check-trait-failure/missing-wiring/enum_variant_shapes_chain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/enum_variant_shapes_chain.rs):
  a missing wiring reached through a sum of named variants that uses every variant shape, whose dependency-tree entries render each variant in its shortest `Enum!` spelling.
- [`checks/check-trait-failure/missing-wiring/forwarding_to_empty_table.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/forwarding_to_empty_table.rs):
  an aggregate provider that forwards a component to a table without any entry; `[CGP-E114]` on that
  table.
- [`checks/check-trait-failure/missing-wiring/generic_component_forwarding_missing_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/generic_component_forwarding_missing_key.rs):
  a forwarding entry for a component with a type parameter, into a table that lacks the key.
- [`checks/check-trait-failure/missing-wiring/missing_normal_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/missing_normal_bound.rs):
  a checked dependency chain that ends in an ordinary trait bound the context lacks.
- [`checks/check-trait-failure/missing-wiring/near_miss_component_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/near_miss_component_key.rs):
  a missing `HttpClientComponent` on a context that wires `HTTPClientComponent`, which a help names.
- [`checks/check-trait-failure/missing-wiring/open_aggregate_missing_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/open_aggregate_missing_entry.rs):
  a missing entry in an aggregate provider's own `open` table.
- [`checks/check-trait-failure/missing-wiring/parallel_missing_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/parallel_missing_wiring.rs):
  two independent missing wirings surface as two separate root causes.
- [`checks/check-trait-failure/missing-wiring/provider_asks_for_its_own_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/provider_asks_for_its_own_component.rs):
  a provider that asks for the entry of its own component in its own table; rustc's `E0277` stays
  (`usability`).
- [`checks/check-trait-failure/missing-wiring/provider_table_missing_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/provider_table_missing_entry.rs):
  providers that ask for an entry of their own table by a bound, by a component and by a path, where
  the table lacks it; `[CGP-E114]`, in a check and under `#[check_providers]`.
- [`checks/check-trait-failure/missing-wiring/record_field_chain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/record_field_chain.rs):
  a missing wiring reached only *through* the extensible-data record machinery, a record provider that builds each field through the context, over a recursive `Cons`/`Nil` field-list handler.
- [`checks/check-trait-failure/missing-wiring/component_key_with_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/component_key_with_parameter.rs):
  a component whose key takes a parameter, needed for two types and not wired; `[CGP-E113]` names
  each key with its argument.
- [`checks/check-trait-failure/missing-wiring/component_key_with_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/component_key_with_lifetime.rs):
  the same for a key that takes a lifetime; `[CGP-E113]` has no help, since the lifetime is erased.
- [`checks/check-trait-failure/missing-wiring/same_named_component_wired_instead.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/same_named_component_wired_instead.rs):
  a context that wires `imperial::MeasurerComponent` where the check needs
  `metric::MeasurerComponent`; `[CGP-E113]` names the missing one with its module.
- [`checks/check-trait-failure/missing-wiring/same_named_components_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/same_named_components_unwired.rs):
  two unwired components of one name from two modules, needed by one provider; the message names
  both keys with their modules.
- [`checks/check-trait-failure/missing-wiring/redirect_distinct_keys.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/redirect_distinct_keys.rs):
  two dependencies dispatched along the same `open` route for distinct, unwired value types, the shape that pins two redirect hops staying distinct nodes across branches.
- [`checks/check-trait-failure/missing-wiring/sum_variant_chain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/sum_variant_chain.rs):
  a missing wiring reached *through* a type-level sum spine, whose dependency-tree entries resugar `Either<…, Void>` back to `Sum![…]`.
- [`checks/check-trait-failure/missing-wiring/table_behind_blanket_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/table_behind_blanket_trait.rs):
  a table without an entry that a provider asks about through a blanket trait, which looks the key
  up; `[CGP-E114]` on the table.
- [`checks/check-trait-failure/missing-wiring/transitive_missing_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/transitive_missing_wiring.rs):
  a component wired to an aggregate provider that lacks one of the entries it is wired for.
- [`checks/check-trait-failure/missing-wiring/unrelated_error_beside_forwarding_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/unrelated_error_beside_forwarding_entry.rs):
  a plain Rust error beside a forwarding entry whose table lacks the key.
- [`checks/check-trait-failure/providers/field_getter_wired_bare.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/field_getter_wired_bare.rs):
  a hand-written `FieldGetter` wired directly as a component's provider.
- [`checks/check-trait-failure/providers/getter_multi_method_use_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/getter_multi_method_use_field.rs):
  a multi-method `#[cgp_getter]` trait wired to `UseField`.
- [`checks/check-trait-failure/providers/non_provider_wired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/non_provider_wired.rs):
  a `check_components!` failure whose root cause is a plain type wired where a *provider* was expected: a higher-order provider's inner slot is filled with a struct that does not implement the provider trait at all.
- [`checks/check-trait-failure/providers/non_provider_wired_lifetime_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/non_provider_wired_lifetime_component.rs):
  a plain type wired as the provider of a component with a lifetime parameter, reached by a call;
  `[CGP-E001]` with a `[CGP-E115]` cause.
- [`checks/check-trait-failure/providers/provider_for_another_instance.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/provider_for_another_instance.rs):
  a generic provider wired as an instance without an impl, whose `[CGP-E002]` keeps the compiler's
  notes, and a table wired as an instance without entries, which gets its `[CGP-E114]`
  (`usability`).
- [`checks/check-trait-failure/providers/provider_for_associated_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/provider_for_associated_type.rs):
  providers whose header takes an associated type, wired where another type is asked for;
  `[CGP-E127]` names the type that it stands for, and keeps the header's form for a type of the
  impl's own parameter.
- [`checks/check-trait-failure/providers/provider_for_associated_type_of_parameter.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/provider_for_associated_type_of_parameter.rs):
  the same for an associated type of the impl's own parameter, whose `[CGP-E002]` keeps the
  compiler's notes (`usability`).
- [`checks/check-trait-failure/providers/provider_for_other_context_and_input.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/provider_for_other_context_and_input.rs):
  a provider written for another context and another input, wired and checked.
- [`checks/check-trait-failure/providers/own_trait_over_component_marker.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/own_trait_over_component_marker.rs):
  the same two mismatches, beside a trait of the program's own over the component's marker; the
  `[CGP-E002]` names the provider trait, and never the other one (`usability`).
- [`checks/check-trait-failure/providers/table_from_associated_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/table_from_associated_type.rs):
  a provider that looks a key up in a table which its context names by an associated type, where the
  table has no entry; `[CGP-E114]` names the entry and the table.
- [`checks/check-trait-failure/providers/provider_of_same_named_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/provider_of_same_named_component.rs):
  a provider of `imperial::Measurer` wired under `metric::MeasurerComponent`; `[CGP-E115]` and its
  help tell the two provider traits apart by their modules.
- [`checks/check-trait-failure/providers/same_named_component_provider_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/same_named_component_provider_check.rs):
  a provider check of a component that shares its name with another one, with two causes; the
  `[CGP-E002]` headline names the provider trait with its module.
- [`checks/check-trait-failure/providers/same_named_component_other_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/same_named_component_other_argument.rs):
  a provider for another argument of a component that shares its name with a second one;
  `[CGP-E127]` names the provider trait with its module.
- [`checks/check-trait-failure/providers/use_dyn_on_same_named_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_dyn_on_same_named_component.rs):
  `UseDyn` wired for a component without `#[derive_dyn]`, beside another one of its name; the help
  names the consumer trait with its module.
- [`checks/check-trait-failure/providers/use_delegate_parameterless_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_delegate_parameterless_component.rs):
  `UseDelegate` wired to a component that takes no parameters.
- [`checks/check-trait-failure/providers/use_delegate_without_derive.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_delegate_without_derive.rs):
  `UseDelegate` wired for a component that lacks `#[derive_delegate]`.
- [`checks/check-trait-failure/providers/use_delegate_without_derive_lifetime_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_delegate_without_derive_lifetime_component.rs):
  the same for a component with a lifetime parameter, whose `open` help names the type parameter
  alone.
- [`checks/check-trait-failure/providers/use_field_multi_method_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_field_multi_method_missing_field.rs):
  a getter with two methods wired to `UseField` on a context that lacks one of the getter's fields.
- [`checks/check-trait-failure/providers/use_field_on_cgp_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_field_on_cgp_type.rs):
  `UseField` wired to a `#[cgp_type]` component.
- [`checks/check-trait-failure/providers/wrong_component_provider_check.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/wrong_component_provider_check.rs):
  a provider of another component wired under the wrong key.
- [`checks/check-trait-failure/resolution/cross_context_node_key.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/cross_context_node_key.rs):
  a cross-context dependency, one context's wiring depending on a *concrete* other context, the shape that needs the resolution cache's per-context node key.
- [`checks/check-trait-failure/resolution/diamond_shared_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/diamond_shared_trait.rs):
  one shared trait reached from two independent branches of a single dependency tree.
- [`checks/check-trait-failure/resolution/every_lifetime_context_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/every_lifetime_context_missing_field.rs):
  a provider that requires another context as `for<'a> View<'a>: CanGreet`, where that context
  lacks a field.
- [`checks/check-trait-failure/resolution/missing_field_of_borrowed_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/missing_field_of_borrowed_type.rs):
  a context with a lifetime that lacks a field borrowing for it; `[CGP-E110]` without the help to
  add the field.
- [`checks/check-trait-failure/resolution/every_lifetime_context_missing_borrowed_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/every_lifetime_context_missing_borrowed_field.rs):
  the same for a provider that requires its inner provider for every lifetime of that context.
- [`checks/check-trait-failure/resolution/every_lifetime_context_of_inner_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/every_lifetime_context_of_inner_provider.rs):
  a provider that requires its inner provider as `Inner: for<'a> Greeter<View<'a>>`, where `View`
  lacks a field that the inner provider reads.
- [`checks/check-trait-failure/resolution/every_lifetime_context_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/every_lifetime_context_unwired.rs):
  a provider that requires another context as `for<'a> View<'a>: CanGreet`, where that context has
  no wiring for the component.
- [`checks/check-trait-failure/resolution/fallback_shape_resugar.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/fallback_shape_resugar.rs):
  a diagnostic the resolver *declines* still gets its field lists resugared to CGP's `Struct!`/`Enum!` shapes by the fallback post-processing chain.
- [`checks/check-trait-failure/resolution/fallback_spine_resugar.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/fallback_spine_resugar.rs):
  a diagnostic the resolver *declines* still gets its type-level spines resugared by the fallback post-processing chain.
- [`checks/check-trait-failure/resolution/foreign_getter_missing_wiring.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/foreign_getter_missing_wiring.rs):
  a getter on a *request* type resolves to the context's missing wiring, not the opaque getter bound.
- [`checks/check-trait-failure/resolution/higher_ranked_descent.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/higher_ranked_descent.rs):
  a wiring failure through a higher-ranked (`for<'a>`) CGP obligation, which the walk descends without a compiler panic.
- [`checks/check-trait-failure/resolution/mixed_rust_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/mixed_rust_error.rs):
  a CGP check failure and an ordinary Rust error in the same crate, to confirm the typed resolver replaces only the CGP wiring diagnostic and leaves the plain error untouched.
- [`checks/check-trait-failure/resolution/nested_higher_ranked_descent.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/nested_higher_ranked_descent.rs):
  a wiring failure threading the record field-list machinery through *nested* higher-ranked (`for<'a>`) hops, resolved to its root cause.
- [`checks/check-trait-failure/resolution/projected_impl_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/projected_impl_argument.rs):
  two blanket impls of one trait that differ only in a projected argument, and the walk choosing between them.
- [`checks/check-trait-failure/resolution/same_field_two_contexts.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/same_field_two_contexts.rs):
  two genuinely distinct root causes that happen to *name* the same thing, kept apart.
- [`checks/check-trait-failure/resolution/same_name_components.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/same_name_components.rs):
  two components in different modules that share the marker name `MeasurerComponent` and differ in their consumer and provider traits, told apart by their full paths.
- [`checks/check-trait-failure/resolution/same_name_marker_rename.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/same_name_marker_rename.rs):
  a `#[check_providers]` check whose component shares its marker name with another component.
- [`checks/check-trait-failure/resolution/same_named_traits_mixed_causes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/same_named_traits_mixed_causes.rs):
  two checked components of one name, from two modules, that share a cause; the headline and the
  chain name each consumer trait with its module.
- [`checks/check-trait-failure/resolution/same_named_traits_glob_imported.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/resolution/same_named_traits_glob_imported.rs):
  two traits of one name, each imported by a glob in a module of its own; the two `[CGP-E117]`
  causes keep their modules.
- [`checks/check-trait-failure/types/abstract_type_mismatch_projected.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/abstract_type_mismatch_projected.rs):
  an abstract type a provider pins to a *projection* through another abstract type, which the context binds to something else.
- [`checks/check-trait-failure/types/assoc_type_mismatch_every_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/assoc_type_mismatch_every_lifetime.rs):
  a provider that requires an associated type over every lifetime, where it is another type; the
  `[CGP-E005]` names both types.
- [`checks/check-trait-failure/types/computer_result_error_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/computer_result_error_mismatch.rs):
  a `#[cgp_computer]` function returning `Result<u64, String>`, called through `try_compute` on a context whose abstract error type is `()` rather than `String`.
- [`checks/check-trait-failure/types/delegate_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/delegate_type_mismatch.rs):
  a provider that pins what a table maps a key to. `[CGP-E116]` names the mismatch on the context,
  and the one on the provider's own table.
- [`checks/check-trait-failure/types/provider_table_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/provider_table_type_mismatch.rs):
  a provider that pins an entry of its own table, used as an inner provider, checked by
  `#[check_providers]`, and called, and one whose table takes the entry from a namespace;
  `[CGP-E116]` names both providers for each.
- [`checks/check-trait-failure/types/namespace_delegate_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/namespace_delegate_type_mismatch.rs):
  a provider that pins what a namespace maps a path to; `[CGP-E116]` names the mismatch, and no
  entry reads as missing.
- [`checks/check-trait-failure/types/has_fields_shape_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/has_fields_shape_mismatch.rs):
  a provider bound on the context's whole shape, wired on a context whose field type differs.
- [`checks/check-trait-failure/types/plain_assoc_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/plain_assoc_type_mismatch.rs):
  the negative counterpart of `abstract_type_mismatch`: the same projection failure on a trait that is **not** a CGP abstract-type component.
- [`checks/check-trait-failure/types/same_named_abstract_types.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/same_named_abstract_types.rs):
  two abstract-type traits of one name, of which one gives another type; `[CGP-E116]` names the
  trait, and its help the key, with the module.
- [`checks/check-trait-failure/types/use_dyn_field_of_same_named_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/types/use_dyn_field_of_same_named_component.rs):
  a `UseDyn` field that holds the dyn trait of another component of the same name; the cause and its
  help tell the traits apart by their modules.
- [`checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-site/generic_consumer_unwritten_arg.rs):
  a generic consumer failing at a call whose arguments write no types: the resolver declines, and the fallback strips rustc's misleading method advice.
- [`checks/check-trait-failure/use-site/pipeline_unhandled_code.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-site/pipeline_unhandled_code.rs):
  a pipeline stage that routes back to the context for a `Code` nothing is wired for.
- [`checks/check-trait-failure/verbosity/deep_dispatch_chain.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/verbosity/deep_dispatch_chain.rs):
  a resolved dispatch chain over a DSL-sized program, every construct named in full.
- [`checks/check-trait-failure/missing-wiring/open_key_qualified_argument.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/open_key_qualified_argument.rs):
  an `open` dispatch key whose value type takes a type two modules share a name for.
- [`checks/check-trait-failure/fields/use_dyn_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/fields/use_dyn_missing_field.rs):
  a `UseDyn` entry on a context without the field its tag names; `[CGP-E110]` names the field.
- [`checks/check-trait-failure/field-types/use_dyn_field_of_another_dyn_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/use_dyn_field_of_another_dyn_trait.rs):
  a `UseDyn` field holding another component's dyn value; `[CGP-E117]` names the unmet
  `dyn DynGreeter<App>: DynNotifier<App>`, with a help that the field must hold
  `dyn DynNotifier<App>`.
- [`checks/check-trait-failure/field-types/use_dyn_field_of_consumer_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/use_dyn_field_of_consumer_trait.rs):
  a `UseDyn` field that holds the consumer trait, `Arc<dyn CanGreet>`; the `[CGP-E117]` leaf names
  `dyn CanGreet: DynGreeter<App>`, with a help that the field must hold `dyn DynGreeter<App>`.
- [`checks/check-trait-failure/field-types/use_dyn_tuple_field_of_consumer_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/use_dyn_tuple_field_of_consumer_trait.rs):
  the same through `UseDyn<Index<0>>`, on a tuple field; `[CGP-E117]` has no help, since the tag
  spells no name.
- [`checks/check-trait-failure/field-types/use_dyn_field_without_deref.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/field-types/use_dyn_field_without_deref.rs):
  a `UseDyn` field that holds a `u32`; rustc's headline states `u32: Deref`, over the tree, without
  a help, since the bound's trait is not the generated dyn trait.
- [`checks/check-trait-failure/providers/check_providers_module_components.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/check_providers_module_components.rs):
  `#[check_providers]` over two components whose markers rustc names by their module, since another
  module declares types of the same names.
- [`checks/check-trait-failure/providers/check_providers_unsatisfied_dyn_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/check_providers_unsatisfied_dyn_provider.rs):
  `#[check_providers]` over the providers a `UseDyn` field may hold, one of which reads a field the
  context lacks; `[CGP-E002]` with the field as its root cause.
- [`checks/check-trait-failure/providers/use_dyn_without_derive_dyn.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/providers/use_dyn_without_derive_dyn.rs):
  `UseDyn` wired for a component without `#[derive_dyn]`; `[CGP-E115]` says it is not a provider of
  `Greeter`, with a help to add `#[derive_dyn]` to `CanGreet`.
- [`checks/check-trait-failure/use-site/as_dyn_conversion_unsatisfied_provider.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/use-site/as_dyn_conversion_unsatisfied_provider.rs):
  the same provider without the check, failing where `AsDyn::<P>::new()` converts to the field's dyn
  type; the tool keeps rustc's `E0277` on `P: Notifier<App>` without a `[CGP-Exxx]` code, rewriting
  only its symbols, and the missing field appears only in a `help:` note (`usability`).
- [`checks/check-trait-failure/dispatch/dispatch_variant_provider_missing.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_variant_provider_missing.rs):
  an enum wired to `UseDispatch` on a context that wires `Foo` but not `Bar`; `[CGP-E113]` names the
  missing entry.
- [`checks/check-trait-failure/dispatch/dispatch_computer_first_variant_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_computer_first_variant_unwired.rs):
  a computer's enum input wired to `UseDispatch` on a context that wires `Square` but not the first
  variant, `Circle`; the `Output` helper's branch and the walk's both end at `[CGP-E113]`.
- [`checks/check-trait-failure/dispatch/dispatch_receiver_payload_impl_missing.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_payload_impl_missing.rs):
  an enum context whose payload `Square` lacks `HasArea`; the tree descends through the walk's step
  for `Square` to `[CGP-E113]` on `Square`.
- [`checks/check-trait-failure/dispatch/dispatch_payload_context_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_payload_context_missing_field.rs):
  an enum context whose payload `Square` is wired to a provider that reads a field `Square` lacks;
  the tree descends through `Square`'s wiring to `[CGP-E110]` for `height`.
- [`checks/check-trait-failure/dispatch/dispatch_payload_enum_missing_payload_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_payload_enum_missing_payload_impl.rs):
  a payload's provider that requires a `#[cgp_auto_dispatch]` trait of the payload, an enum with a
  payload without it; the tree goes through both dispatches to that `[CGP-E130]` payload.
- [`checks/check-trait-failure/dispatch/dispatch_nested_enum_associated_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_nested_enum_associated_type_mismatch.rs):
  a payload that is wired to `UseDispatch` like the enum that holds it, and gives another type; the
  `[CGP-E116]` leaf names `UseDispatch`, and not the inner variant's provider (`usability`).
- [`checks/check-trait-failure/dispatch/dispatch_associated_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_associated_type_mismatch.rs)
  and
  [`dispatch_receiver_imported_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_imported_type_mismatch.rs):
  a variant's provider that gives `u32` for `Summary`, and a payload whose `Error` is `u8` under an
  enum whose `Error` is `String`; each `E0271` takes `[CGP-E005]` over a `[CGP-E116]` leaf behind
  the variant's `[CGP-E105]` step. The first leaf names `SummarizePen`, with the help that dispatch
  takes `Summary` from the first variant; the second keeps its wiring help alone.
- [`checks/check-trait-failure/dispatch/dispatch_associated_type_mismatch_beside_unwired_variant.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_associated_type_mismatch_beside_unwired_variant.rs):
  a variant's provider that gives another type, beside a variant without a provider; the note lists
  both, each behind its variant's `[CGP-E105]` step.
- [`checks/check-trait-failure/dispatch/dispatch_inner_provider_associated_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_inner_provider_associated_type_mismatch.rs):
  `UseDispatch<SummarizeItems>`, whose impls give `Summary` differently for two variants; the leaf
  names `SummarizeItems`, with the same help.
- [`checks/check-trait-failure/dispatch/dispatch_aggregate_provider_associated_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_aggregate_provider_associated_type_mismatch.rs):
  a payload wired to an aggregate provider whose own entry gives `u32`; the leaf names that entry's
  `SummarizePen` rather than the aggregate.
- [`checks/check-trait-failure/dispatch/dispatch_receiver_associated_type_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_receiver_associated_type_mismatch.rs):
  an enum context whose payloads' own impls give `Summary` differently; the leaf names `Pen`'s
  impl of `CanSummarize`, with the first-variant help.
- [`checks/check-trait-failure/dispatch/dispatch_empty_enum_associated_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_empty_enum_associated_type.rs):
  an empty enum wired to `UseDispatch` for a trait with an associated type; the tree ends at the
  helper's bound on `Sum![]` (`usability`).
- [`checks/check-trait-failure/dispatch/use_dispatch_without_derive_dispatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/use_dispatch_without_derive_dispatch.rs):
  `UseDispatch` wired for a component without `#[derive_dispatch]`; `[CGP-E115]` says it is not a
  provider of `Encoder`, with a help to add `#[derive_dispatch]` to `CanEncode`.
- [`checks/check-trait-failure/dispatch/dispatch_fieldless_variant_unwired.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_fieldless_variant_unwired.rs):
  a fieldless variant whose `Nil` payload the context does not wire; `[CGP-E113]` names
  `@EncoderComponent.Nil` behind the variant's `[CGP-E105]` step, whose hops write the payload as
  `Nil`. A help names the variant and `Nil`'s import.
- [`checks/check-trait-failure/dispatch/dispatch_fieldless_variant_provider_missing_entry.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_fieldless_variant_provider_missing_entry.rs):
  a fieldless variant whose `Nil` provider needs `@TaggerComponent.u8`, which the context lacks; the
  hops below the step write `Nil`, and the help names only the missing entry.
- [`checks/check-trait-failure/dispatch/dispatch_entries_without_open.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/dispatch_entries_without_open.rs):
  encoder entries and a `UseDispatch` entry without `open EncoderComponent;`; `[CGP-E113]` reports
  the component as unwired, with a help to add the `open` statement before its entries.
- [`checks/check-trait-failure/dispatch/entries_without_open_in_another_context.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/entries_without_open_in_another_context.rs):
  two contexts without wiring, where another context and another instance wire per-type entries
  without `open`; neither gives a help to add the statement.
- [`checks/check-trait-failure/dispatch/short_key_beside_concrete_key_elsewhere.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/dispatch/short_key_beside_concrete_key_elsewhere.rs):
  an entry without the segment for `Style`, where another table keys the shape under a concrete
  `Style`; the help writes the generic key for `App`, and for `Canvas<u8>`, where `Canvas<u16>`
  holds the concrete key.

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
