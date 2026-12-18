# `#[cgp_auto_dispatch]`

`#[cgp_auto_dispatch]` takes a trait implemented separately for each payload type and generates an
implementation of it for any extensible enum of those types, which matches the current variant and
calls the trait method on its payload.

## Purpose

`#[cgp_auto_dispatch]` handles the common case of a trait with one impl per type that should also
work on an enum of those types. Without it, a programmer writes a `match` arm per variant, or wires
the [dispatch combinators](../providers/dispatch_combinators.md) by hand: a matcher, a per-variant
computer, and the field-handler machinery. The macro generates both the per-variant computer each
method needs and the enum-level blanket impl that runs the matcher. The programmer writes only the
trait, its per-payload impls, and the derive that makes the enum extensible.

The macro is the highest-level entry point to the [dispatching](../../concepts/dispatching.md)
pattern, and it fits when the per-variant behavior is exactly "call the same method on the payload".
It generates the same matcher wiring that
[`dispatch_combinators`](../providers/dispatch_combinators.md) describes, so the result behaves like
a hand-written dispatch. When the per-variant behavior is more elaborate, or the dispatch must be
wired into a context's components rather than implemented on the enum, use the combinators directly.
The generated impl calls its matcher with a unit context and code, so no context can override how
one variant is handled. The macro is for retrofitting an existing per-type trait onto an enum; an
operation designed from the start to be configured per context is a
[`#[cgp_component]`](cgp_component.md) wired with the combinators.

## Syntax

`#[cgp_auto_dispatch]` is written above a trait definition. It takes no arguments, and an argument
fails with `` `#[cgp_auto_dispatch]` takes no arguments ``:

```rust
#[cgp_auto_dispatch]
pub trait HasArea {
    fn area(&self) -> f64;
}
```

The trait may carry generic parameters, lifetimes included, and supertraits. Each method may take
`self` by value, by shared reference, or by mutable reference, may take further arguments by value
or by reference, may name lifetimes or elide them anywhere in its signature, may have a default
body, and may be `async`.

The macro rejects four shapes at expansion time, each with its own message:

- **A trait item other than a method**: an associated type or constant fails with
  `Only function items are allowed in a dispatch trait`.
- **A method without a `self` receiver**: the receiver is the enum value being matched, so its
  absence fails with `Dispatcher method must have a self argument`.
- **A typed receiver** such as `self: Box<Self>`: the receiver must be the enum or a borrow of it
  for a matcher to take it, so it fails with
  ``Dispatcher method receiver must be `self`, `&self`, or `&mut self` ``.
- **A method with a type or const generic parameter**: the generated impl would need a quantified
  bound Rust lacks, so it fails with
  `Dispatch trait methods cannot contain non-lifetime generic parameters …`. Lifetime parameters are
  allowed.

## Expansion

The macro keeps the trait unchanged and appends two kinds of item: one blanket impl of the trait for
a fresh type parameter named `__Variants__`, and, for each method, one private free function that
it turns into a per-variant computer exactly as [`#[cgp_computer]`](cgp_computer.md) would. The
macro runs that function through `#[cgp_computer]`'s own pipeline rather than emitting the
attribute, so the expansion holds the computer's final code, with every CGP name fully qualified;
the forms below show the function as `#[cgp_computer]` input, which is the readable view.

### The per-variant computer

Each method becomes a function that calls the method on the payload. For the `HasArea` trait above,
the macro generates the per-variant computer of:

```rust
#[cgp_computer(ComputeArea)]
fn __compute_area__<'__a__, __Variants__: HasArea>(__Variants__: &'__a__ __Variants__) -> f64 {
    __Variants__.area()
}
```

The function takes a reserved name, `__compute_` plus the method name plus `__`, so it does not
collide with the module's own items: a free function called `area` beside the trait compiles. The
computer is named `Compute` followed by the method name in PascalCase, so `area` yields
`ComputeArea`. Both names use the method name without its raw-identifier prefix, so a method named
`r#type` yields `__compute_type__` and `ComputeType`. The one clash the names still allow, between
two dispatch traits in one module, is in Known issues.

The computer is generic over any `__Variants__: HasArea`, so it applies to every payload type that
implements the trait. It borrows the payload for the receiver's lifetime, `'__a__` when the receiver
elides it, as `&self` does.

**Every elided lifetime in the signature is named the way the compiler's elision rules read it**,
because the signature is copied into the computer and into the matcher bound below, where an elided
lifetime is either rejected or means something else. Each elided lifetime in an argument, at any
depth (`&str`, `Option<&str>`, `Foo<'_>`), gets its own fresh name, `'__a1__`, `'__a2__`, and so on,
as elided inputs are distinct; an elided lifetime in the return type takes the receiver's, or, for a
by-value `self`, the one lifetime the arguments use. A `fn(&T)` type or an `Fn(&T)` bound keeps the
lifetimes it binds itself. So `fn label(&self, suffix: &str) -> &str` generates:

```rust
#[cgp_computer(ComputeLabel)]
fn __compute_label__<'__a__, '__a1__, __Variants__: CanLabel>(
    __Variants__: &'__a__ __Variants__,
    (arg_0): (&'__a1__ str),
) -> &'__a__ str {
    __Variants__.label(arg_0)
}
```

and the returned borrow outlives a shorter-lived `suffix`, exactly as the trait's own signature
promises.

### The enum-level blanket impl

The blanket impl implements the trait for every `__Variants__` by running a matcher over the
per-variant computer:

```rust
impl<__Variants__> HasArea for __Variants__
where
    MatchWithValueHandlersRef<ComputeArea>:
        for<'__a__> Computer<(), (), &'__a__ __Variants__, Output = f64>,
    __Variants__: HasExtractor,
{
    fn area(&self) -> f64 {
        <MatchWithValueHandlersRef<ComputeArea> as Computer<_, _, _>>::compute(
            &(),
            ::core::marker::PhantomData::<()>,
            self,
        )
    }
}
```

The impl always requires `__Variants__: HasExtractor`, because matching needs an extensible enum,
and it requires the trait's supertraits of the enum too, so a dispatch trait declared as
`trait CanGreet: HasName` adds `__Variants__: HasName`; the enum then has to provide each
supertrait, for instance by dispatching it as well. It calls the matcher with a unit context `&()`
and a unit code `PhantomData::<()>`, since the per-variant logic depends only on the payload. The call names the provider trait with inferred
arguments, `Computer<_, _, _>`, so it stays unambiguous in a module that also imports the consumer
trait `CanCompute`.

The matcher comes from the value-handler family, so the per-variant computer receives the bare
payload. The method's receiver and whether it takes further arguments decide which one:

| Receiver | No further arguments | Further arguments |
|---|---|---|
| `&self` | `MatchWithValueHandlersRef` | `MatchFirstWithValueHandlersRef` |
| `&mut self` | `MatchWithValueHandlersMut` | `MatchFirstWithValueHandlersMut` |
| `self` | `MatchWithValueHandlers` | `MatchFirstWithValueHandlers` |

A method with further arguments passes the matcher a pair of the receiver and a tuple of the
arguments. For `contains(&self, x: f64, y: f64) -> bool`, the impl selects
`MatchFirstWithValueHandlersRef`:

```rust
// where MatchFirstWithValueHandlersRef<ComputeContains>:
//     for<'__a__> Computer<(), (), (&'__a__ __Variants__, (f64, f64)), Output = bool>
fn contains(&self, arg_0: f64, arg_1: f64) -> bool {
    <MatchFirstWithValueHandlersRef<ComputeContains> as Computer<_, _, _>>::compute(
        &(),
        ::core::marker::PhantomData::<()>,
        (self, (arg_0, arg_1)),
    )
}
```

The bound is quantified, in a single `for<…>`, over the method's own lifetime parameters and the
lifetimes the macro named; the trait's own lifetime parameters are declared by the impl and are not
quantified. An `async` method uses `AsyncComputer` in both the bound and the call, and `.await`s the
result. A by-value `self` method with no borrowed argument or return needs no lifetime, so its bound
has no `for<…>` quantifier.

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
    assert_eq!(shape.area(), 4.0); // MatchWithValueHandlersRef
    shape.scale(2.0);              // MatchFirstWithValueHandlersMut
    assert_eq!(shape.area(), 16.0);
}
```

`Shape` gains both traits without an impl of its own. The generated bound requires every variant's
payload to implement the trait, so forgetting an impl for one variant is a compile error where the
enum's method is used. The [extensible shapes](../../../examples/extensible-shapes.md) example
develops this macro further, with argument-taking methods, and compares the generated wiring with
the combinators used directly.

## Related constructs

These constructs are the ones `#[cgp_auto_dispatch]` builds on:

- [Dispatch combinators](../providers/dispatch_combinators.md): the value-handler matchers it wires,
  `MatchWithValueHandlers` with its `Ref`/`Mut` and `First` variants; use them directly for richer
  per-variant behavior or context-wired dispatch.
- [`#[cgp_computer]`](cgp_computer.md): emits each per-variant function as a
  [`Computer`](../components/computer.md) provider.
- [`#[derive(CgpData)]`](../derives/derive_cgp_data.md): makes the enum extensible, supplying
  [`HasExtractor`](../traits/extract_field.md) and [`HasFields`](../traits/has_fields.md).
- [Dispatching](../../concepts/dispatching.md): the concept this macro automates.
- [`#[derive_dispatch]`](../attributes/derive_dispatch.md): a `#[cgp_component]` trait whose methods
  mark their receiver with `#[dispatch]` dispatches an enum on its variant as this macro does, with
  the enum wired to [`UseDispatch`](../providers/use_dispatch.md) instead of a blanket impl. It
  accepts the foreign payload types, fieldless variants, and method type parameters that this macro
  rejects, and its errors name the payload. This macro stays unchanged beside it.

## Known issues

**Two dispatch traits in one module cannot share a method name.** The helper and the computer are
named after the method alone, so a second `#[cgp_auto_dispatch]` trait with an `area` method emits a
second `__compute_area__` and a second `ComputeArea`, and the module fails with
``E0428: the name `__compute_area__` is defined multiple times``, the same for `ComputeArea`, and
`E0119` conflicts between the two computers' `Computer`, `IsProviderFor`, and `DelegateComponent`
impls, followed by errors on the second trait's blanket impl. Declaring the traits in separate
modules avoids it. The error catalog records the clash under
[conflicting wiring](../../errors/wiring/conflicting-wiring.md), and `cargo-cgp` reports the two
`E0428`s as one error naming the method. Naming the generated items after the trait as well as the
method would remove the clash, at the cost of renaming the `Compute{Method}` provider, which code
outside the macro can wire by name.

**The blanket impl covers every type implementing `HasExtractor`.** A hand-written impl of the
trait for a type outside that set, such as each payload struct, coexists with it, but one for any
extensible enum, the dispatched `Shape` included, fails with
``E0119: conflicting implementations of trait `HasArea` ``.

**Every payload type must be local to the crate writing the trait impls.** A crate can implement the
dispatched trait for its own payload structs, but an impl for a foreign type, such as `u64`, fails
with ``E0119: conflicting implementations of trait `HasArea` ``: the blanket impl applies to any type
implementing `HasExtractor`, and Rust assumes the foreign type's crate may yet implement it. This
rules out an enum with a variant that has no fields, whose payload is CGP's own `Nil`. Such an enum
is dispatched with the [dispatch combinators](../providers/dispatch_combinators.md) and a provider
instead, which a crate can implement for `Nil` because the provider is its own.

**A missing variant impl or derive is reported at the call, not at its cause.** Omitting the impl
for one payload fails where the enum's method is called, with
``E0599: the method `area` exists for reference `&Shape`, but its trait bounds were not satisfied``,
whose notes list the matcher's unsatisfied `Computer` bounds without naming the variant. Omitting
`#[derive(CgpData)]` gives the same headline, with a note that `HasExtractor` must be implemented.
[`cargo-cgp`](../cargo-cgp.md) names the payload instead:
``[CGP-E003] the trait bound `Square: HasArea` is not satisfied``.

Type and const generic parameters on a method are rejected by design. The blanket impl would need a
bound quantified over the method's type parameter, guaranteeing that every payload satisfies it for
every instantiation, and Rust has no such bound. A generic method must be dispatched with the
combinators directly.

**A lifetime hidden in a path is not named.** A type that carries a lifetime parameter without
writing it, such as `Cow<str>` for `Cow<'_, str>`, gives the macro no token to rename, so the
expansion fails with `E0726` (implicit elided lifetime not allowed here) for such an argument, beside
an `E0106` (missing lifetime specifier) whose help names the macro's own `'__a__` lifetime (which
`cargo-cgp` drops), and with `E0106` for such a return type. Whether a path hides a lifetime depends
on the type's definition, which the macro cannot see. Writing the lifetime out as `Cow<'_, str>`
avoids it.

## Source

- Entry point: `cgp_auto_dispatch` in
  [crates/macros/cgp-macro-extra-lib/src/cgp_auto_dispatch.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-extra-lib/src/cgp_auto_dispatch.rs),
  forwarded from the proc-macro shim in
  [crates/macros/cgp-macro-extra/src/lib.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-extra/src/lib.rs)
  and re-exported through
  [crates/main/cgp-extra/src/prelude.rs](https://github.com/contextgeneric/cgp/blob/main/crates/main/cgp-extra/src/prelude.rs).
- The parsing and codegen, including the lifetime naming:
  [crates/macros/cgp-macro-extra-core/src/types/cgp_auto_dispatch/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-extra-core/src/types/cgp_auto_dispatch/).
- Matchers it generates:
  [crates/extra/cgp-dispatch/src/providers/matchers/](https://github.com/contextgeneric/cgp/tree/main/crates/extra/cgp-dispatch/src/providers/matchers/).
- Internal walkthrough (the blanket-impl and per-variant-computer helpers, the matcher selection,
  the lifetime elaboration, and the index of behavioral tests):
  [implementation/entrypoints/cgp_auto_dispatch.md](../../implementation/entrypoints/cgp_auto_dispatch.md).
