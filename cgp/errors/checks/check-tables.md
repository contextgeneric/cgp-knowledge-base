# Mistakes in a check table

A `check_components!` or `delegate_and_check_components!` table asks the wrong question, or asks
the same one twice. The check fails although the wiring that it checks can be right. A check that
fails for a dependency of the provider is a [check-trait failure](check-trait-failure.md).

| Error on stable Rust | Mistake |
| --- | --- |
| `E0277` on `RectangleArea: IsProviderFor<…>`, with "found `()`" | [an entry without parameters](#an-entry-without-parameters) |
| `E0277` on `App: CanUseComponent<NotAKey>`, for a type that is no key | [an entry that is no component](#an-entry-that-is-no-component) |
| `E0277` on a field or a type that the table's own struct lacks | [a table that is no context](#a-table-that-is-no-context) |
| `E0119` on `__CheckApp<…>` or `__CanUseApp<…>` | [checks that conflict](#checks-that-conflict) |
| `E0428` on `__CheckApp` or `__CanUseApp` | [two tables of one name](#two-tables-of-one-name) |

## An entry without parameters

A component whose consumer trait takes type parameters is checked at the parameters that its entry
names. An entry that names none is checked at the **unit parameters** `()`:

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

What such a check shows depends on the provider and on the component:

- **A provider for particular parameters,** as `RectangleArea`, does not serve `()`, so the check
  fails.
- **A provider that is generic over all parameters** fails too when the component has two of them
  or a lifetime, since `()` is neither a pair nor a `Life`.
- **The same with one type parameter** passes, and says nothing about the parameters in use.

The raw output reads like a broken provider: an `E0277`,
`` the trait bound `RectangleArea: IsProviderFor<AreaCalculatorComponent, App>` is not satisfied ``,
with its caret on the entry. The clue is in the lines below. The trait is implemented for
`IsProviderFor<AreaCalculatorComponent, App, Rectangle>`, and rustc "expected `Rectangle`, found
`()`". A key with a parameter of its own, as `<I> FooKeyComponent<I>: AnyFoo`, fails without this
clue. Its `help:` puts a `where` clause into the entry, which does not compile.

`cargo-cgp` names the mistake,
``[CGP-E060] the check of `AreaCalculatorComponent` on `App` names no parameters, so it checks the component at the unit parameters `()` ``.
Its `help` has the parameters that the wired provider serves on this context. A provider that
serves all parameters has none to offer, so a check of a component with two parameters or a
lifetime has the message without a `help`. Two mistakes read differently. A provider such as
`impl<T> Shower<Vec<T>>` does not serve `()`, and its message says what it serves. A component that
the context does not wire lacks its entry. With one type parameter, the message says so. With two
parameters or a lifetime, rustc's text stays, as
`` the trait bound `Unwired: CanUseComponent<JoinerComponent>` is not satisfied ``. An `open`
statement counts as wiring, so a check of `JoinerComponent` beside `open JoinerComponent;` alone
shows the missing entry only once it names parameters.

**Name the parameters that the context uses:** `AreaCalculatorComponent: Rectangle` in
`check_components!`, and `#[check_params(Rectangle)]` on an entry of
`delegate_and_check_components!`. For the key with a parameter, write `#[check_params(I)]`. The
attribute stands before a `type` statement too, as `#[check_params((u8, u16))] type Pair = u8;`.

## An entry that is no component

An entry can name a type that is no component's key, such as the provider in place of the key that
it is wired under, or a type that a dispatch table is keyed by:

```rust
pub struct NotAKey;

pub struct App;

check_components! {
    App {
        NotAKey, // no `#[cgp_component]` defines this key
    }
}
```

The raw output is that of a component without wiring: an `E0277`,
`` the trait bound `App: CanUseComponent<NotAKey>` is not satisfied ``, with a `help:` that `App`
does not implement `DelegateComponent<NotAKey>`. Where `delegate_and_check_components!` wires the
type as well, the bound is `GreetHello: IsProviderFor<NotAKey, App>`, and rustc "expected
`GreeterComponent`, found `NotAKey`". Neither says that the key itself is wrong.

`cargo-cgp` says it, `` [CGP-E062] the check of `NotAKey` on `App` names no component ``. rustc's
error stays for a key such as `T::Key`, an associated type that the program does not settle. An
entry that lists another key and more parameters than keys, as
`[NotAKey, ShowerComponent]: [u8, u16, u32]`, gets the message only in an incremental build, which
is cargo's default for `dev`.

**Name the `…Component` key** that `#[cgp_component]` defines.

## A table that is no context

`delegate_and_check_components!` on an aggregate provider checks the bundle as if it were the
context. For `new GreetBundle { GreeterComponent: GreetName }`, the error is a missing field
`name` on `GreetBundle`, in the form of a [check-trait failure](check-trait-failure.md). The
bundle needs no such field, since the context that delegates to it has the fields. Neither rustc
nor `cargo-cgp` can say so, because a `new` table can declare a context too.

**Wire the bundle with `delegate_components!`,** and check a context that uses it, as
[aggregate providers](../../concepts/aggregate-providers.md) describes.

## Checks that conflict

A table writes one impl of its check trait for each check, so two checks of the same types are an
`E0119`. Its trait is `__CheckApp` for `check_components!`, `__CanUseApp` for
`delegate_and_check_components!`, or the name in `#[check_trait(...)]`:

```rust
check_components! {
    App {
        GreeterComponent,
        GreeterComponent, // conflicting implementations of trait `__CheckApp<GreeterComponent, ()>`
    }
}
```

`cargo-cgp` gives each form a `[CGP-E015]`, which says what the check conflicts with:

| What stands twice | The message says that | Fix |
| --- | --- | --- |
| an entry | the table "checks `GreeterComponent` twice for `App`", or "3 times" | remove the repeat |
| two entries for some of the same types, as `ShowerComponent: T` and `ShowerComponent: u8` | the check "overlaps another one" | remove either one |
| a check and an impl of the check trait by hand | the check "conflicts with an impl that the program writes" | remove the impl, since the table writes them all |
| a parameter in `#[check_params(...)]` | the table checks `AreaCalculatorComponent: Rectangle` twice | name each parameter once |
| a provider in `#[check_providers(...)]` | the table checks the provider "more than once" | name each provider once |

- **An entry of `delegate_and_check_components!` that is listed twice** is also wired twice.
  Stable prints three `E0119`, and `cargo-cgp` one error, the `[CGP-E010]` of
  [conflicting wiring](../wiring/conflicting-wiring.md).
- **rustc's error stays** for two providers of `#[check_providers(...)]` that only overlap, as
  `GreetWith<T>` and `GreetWith<u8>`, for a check trait of the program's own that is implemented
  twice, and where the caret is on an impl by hand that a macro of the program writes.

## Two tables of one name

Each table defines its check trait, and a module cannot hold two of one name. So two
`check_components!` tables for `App` in one module are an `E0428`,
`` the name `__CheckApp` is defined multiple times ``, with carets on both tables. An entry that
both list adds an `E0119` on stable.

`cargo-cgp` names the macros and the context, as
`` [CGP-E016] two `check_components!` tables in one module check `App` ``, or the name that both
take from `#[check_trait(...)]`. When a table's check trait has the name of a trait that the
program declares, rustc's `E0428` stays. So it does for two tables in one macro call.

Tables for `a::Ctx` and `b::Ctx` clash too, since both derive the name `__CheckCtx`. The message
then says that both check `Ctx`. They cannot be merged, so name one of them.

**Merge the two tables, or name one** with `#[check_trait(Name)]`. A `check_components!` table and
a `delegate_and_check_components!` table for one context do not clash by default, since their
traits differ in name.
