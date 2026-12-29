# `#[cgp_component]`

`#[cgp_component]` turns a trait into a component: the trait that callers use, a provider trait
that any number of providers can implement, a key for the wiring, and the impls that connect them.

## Purpose

A plain Rust trait has at most one implementation for a type, and the type that callers use is the
one that carries it. `#[cgp_component]` separates the two. Callers use the **consumer trait**,
which is the trait as written. A provider implements the **provider trait**, where `Self` has
become a parameter for the context. Each provider is a type of its own, so many of them can serve
the same context. A context chooses one in its wiring, with
[`delegate_components!`](delegate_components.md).
[Consumer and provider traits](../../concepts/consumer-and-provider-traits.md) explains the idea.

The choice costs nothing at runtime, since the compiler resolves it and calls the provider
directly. The exception is a component with [`#[derive_dyn]`](../attributes/derive_dyn.md) that a
context wires to `UseDyn`: the provider then comes from a field, and the call goes through a
vtable.

Write a component when a trait needs more than one implementation and the context should choose.
For a single implementation, [`#[cgp_fn]`](cgp_fn.md) is shorter, and it can become a component
later without a change at its callers. [Sizing a component](../../guides/sizing-a-component.md)
says which methods belong together, and the
[modularity hierarchy](../../concepts/modularity-hierarchy.md) whether the operation should act on
the context or on a parameter.

## Syntax

The attribute stands on a trait, and names the provider trait:

```rust
#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}
```

By convention, the consumer trait has a verb in its name, as `CanCalculateArea`, and the provider
trait a noun, as `AreaCalculator`, or the suffix `Provider` where no noun fits. The attribute on
anything but a trait fails with ``expected `trait` ``.

### Names

The long form sets each name by a key:

```rust
#[cgp_component {
    name: AreaCalculatorComponent,
    provider: AreaCalculator,
    context: Context,
}]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}
```

- **`provider`** is the provider trait's name, and the only key that is required. The short form
  sets it alone.
- **`name`** is the component's key, the type that names the component in a wiring table. The
  default is the provider trait's name with `Component` behind it.
- **`context`** is the name of the context parameter in the provider trait. The default,
  `__Context__`, is chosen so that it does not clash with a parameter of the trait.

The key is declared beside the traits. Code that wires the component imports the key, and so does
a provider in another module, whose header names it without showing it, as
[`#[cgp_impl]`](cgp_impl.md#importing-the-component-key) describes. A module that re-exports the
traits therefore re-exports the key with them:

```rust
pub use crate::components::{AreaCalculator, AreaCalculatorComponent, CanCalculateArea};
```

### What the trait may hold

A trait can have any number of methods, associated types, and consts, and a provider implements
all of them. The macro refuses the shapes marked *refused* with a message on the item. The others
fail in the generated code, where rustc reports them. [Known issues](#known-issues) and
[Known limitations](#known-limitations) have the way around for each:

| Part of the trait | Accepted | Not accepted |
| --- | --- | --- |
| Generic parameters | types and lifetimes with bounds, and `?Sized` on the last type parameter | a const parameter (refused), a default such as `T = u32`, and `?Sized` on another type parameter |
| Supertraits and the `where` clause | bounds on `Self`, on the parameters, and on a supertrait's types | a bound that names one of the trait's own associated types |
| Receivers | none, `self`, `&self`, `&mut self`, and a borrow with a written lifetime | a typed receiver, such as `self: Rc<Self>` |
| Generics of a method | lifetimes, types, and consts, also ones that no argument names, and `impl Trait` arguments | |
| Parameters of a method | a plain name | `_`, and a pattern (both refused) |
| Return types | a type of the program, `Self::Out` for an own type, `impl Trait`, and an `async fn` | `<Self as CanDo>::Out` for an own type, a borrow without its lifetime beside a second borrowed argument, and `&Self::Out` from an `async fn` |
| Default bodies | calls to supertraits, and own consts | a call to another method of the trait |
| Associated types and consts | bounds, `?Sized`, type parameters, lifetimes, and a const's default value | a macro invocation as an item (refused) |
| Attributes | doc comments, lint levels, `#[must_use]`, and `#[track_caller]` | `#[deprecated]` or `#[doc(alias = "…")]` on the trait, and `#[cfg]` on a method or a parameter |

An `unsafe` trait is accepted too, and each provider then needs the long header, as
`unsafe impl<Context> Doer for Context`.

### Companion attributes

These attributes below `#[cgp_component]` add to the component:

| Attribute | What it adds | How often |
| --- | --- | --- |
| [`#[extend(...)]`](../attributes/extend.md) | supertraits | any number, or a list |
| [`#[use_type(...)]`](../attributes/use_type.md) | the import of an abstract type, with its trait as a supertrait | any number, or a list |
| [`#[prefix(@path in Namespace)]`](../attributes/prefix.md) | a place for the component in a namespace | any number |
| [`#[derive_delegate(...)]`](../attributes/derive_delegate.md) | dispatch on a parameter through a table of its own, which `open` replaces in new code | once for each wrapper |
| [`#[derive_dyn]`](../attributes/derive_dyn.md) | the choice of a provider at runtime | once |
| [`#[derive_dispatch]`](../attributes/derive_dispatch.md) | dispatch on the variant of an enum, with `#[dispatch]` on an argument or the receiver | once |

**Name an abstract type with `#[use_type]`** in place of a supertrait written by hand. With
`#[use_type(HasErrorType.Error)]`, the signatures say `Error`, and `HasErrorType` becomes a
supertrait. For a supertrait that brings methods, use `#[extend]`. A type that the trait declares
itself stays `Self::Output`. A trait definition takes neither the equality form of `#[use_type]`,
as `HasScalarType.{Scalar = f64}`, nor an `open` import, since both decide something that belongs
to a provider.

The attributes that need a body or a provider do not belong here. The macro refuses `#[uses]`, and
names `#[extend]` in its place. It also refuses [`#[handle_error]`](../attributes/handle_error.md)
and [`#[handle_log]`](../attributes/handle_log.md), and names the macros that take them.
`#[extend_where]` and `#[use_provider]` reach the compiler, which reports
``cannot find attribute `use_provider` in this scope``, as it does for a misspelled name.

[`#[cgp_type]`](cgp_type.md) and [`#[cgp_getter]`](cgp_getter.md) build on this macro, for
abstract types and for getters.

## Syntax Grammar

The argument is a provider trait's name, or a list of keyed values:

```ebnf
CgpComponentArgs -> ProviderName
                  | KeyValueArg ( `,` KeyValueArg )* `,`?

ProviderName     -> IDENTIFIER

KeyValueArg      -> `name` `:` ComponentName
                  | `provider` `:` IDENTIFIER
                  | `context` `:` IDENTIFIER

ComponentName    -> IDENTIFIER ( `<` NameParam ( `,` NameParam )* `,`? `>` )?

NameParam        -> LIFETIME_OR_LABEL
                  | IDENTIFIER
                  | `const` IDENTIFIER `:` Type
```

Each key appears at most once, in any order. A second one fails with
`duplicate key is not allowed`, another word with `unknown key foo`, and a missing provider with
``the `provider` key must be given``. The attribute's own delimiter, `(...)` or `{...}`, makes no
difference.

**A key can have parameters,** as `name: ShapeComponent<Shape>`, and the marker struct then
declares them. Each `NameParam` is the bare name of a parameter of the trait:

- Another name is refused with
  ``the component name's parameter `T` is not a generic parameter of the trait `CanShape` ``. This
  includes a type such as `u32`, which is read as a name.
- A bound, a default, and a type such as `Vec<u8>` are errors as well.
- A const parameter parses and is always refused, since a component trait cannot have one.

A provider for such a component names the key in its attribute, as
`#[cgp_impl(new SquareArea: AreaCalculatorComponent<Square>)]`. Without it, the derived key lacks
its parameters, which gives `E0107`, and
[`[CGP-E070]`](../../errors/wiring/unresolved-wiring-name.md) under `cargo cgp check`. The same
holds for a key that `name` renames, as in `#[cgp_impl(new UnitArea: AreaComponent)]`.

## Expansion

The macro writes the two traits, the key, and the impls that connect them. `CanCalculateArea` from
[Syntax](#syntax) becomes the following code. It is shown with readable names, where the macro
writes `__Context__`, `__context__`, and `__Provider__`:

```rust
// the consumer trait, as written
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

// a context has the consumer trait when it is a provider for itself
impl<Context> CanCalculateArea for Context
where
    Context: AreaCalculator<Context>,
{
    fn area(&self) -> f64 {
        <Context as AreaCalculator<Context>>::area(self)
    }
}

/// Provider trait for [`CanCalculateArea`]. A provider imports this trait's component key,
/// [`AreaCalculatorComponent`], beside it.
pub trait AreaCalculator<Context>:
    IsProviderFor<AreaCalculatorComponent, Context, ()>
{
    fn area(context: &Context) -> f64;
}

// a type with an entry for the component is a provider, and calls the entry's value
impl<Context, Provider> AreaCalculator<Context> for Provider
where
    Provider: DelegateComponent<AreaCalculatorComponent>
        + IsProviderFor<AreaCalculatorComponent, Context, ()>,
    Provider::Delegate: AreaCalculator<Context>,
{
    fn area(context: &Context) -> f64 {
        <Provider::Delegate as AreaCalculator<Context>>::area(context)
    }
}

/// Component marker for [`CanCalculateArea`].
pub struct AreaCalculatorComponent;
```

So `rect.area()` takes two steps. The first impl asks for `Rectangle: AreaCalculator<Rectangle>`.
The second one gives it, from the entry in the table of `Rectangle`, which
[`DelegateComponent`](../traits/delegate_component.md) reads.
[`IsProviderFor`](../traits/is_provider_for.md) has no part in the call. It lets the compiler name
a dependency that a provider lacks.

Each generated call names its trait, and passes the method's own type and const parameters on. A
method can therefore be called `into` or `from`, share its name with a method of a supertrait, or
have a parameter that no argument mentions, as `fn size<T>(&self) -> usize`.

### The provider trait

The provider trait differs from the consumer trait in these points:

- **Parameters:** the context comes first, and the trait's own parameters follow. Lifetimes stand
  in front, as Rust requires, so `HasReference<'a, T>` gives `ReferenceGetter<'a, Context, T>`.
- **`self` and `Self`** become the context, in the signatures and in default bodies. The parameter
  is called `__context__`, whatever the `context` key says.
- **An own type or const** keeps its `Self`, which now means the provider. Each provider chooses
  its own `Self::Output`, and a default body that reads `Self::LIMIT` reads the provider's value.
- **Supertraits** become bounds on the context, and `IsProviderFor` is the only supertrait. The
  first argument of `IsProviderFor` is the key, the second the context, and the third the trait's
  own parameters, as [its reference](../traits/is_provider_for.md#definition) describes.

A component with a supertrait shows the last point:

```rust
#[cgp_component(Greeter)]
#[extend(HasName)]
pub trait CanGreet {
    fn greet(&self);
}

// gives
pub trait Greeter<Context>: IsProviderFor<GreeterComponent, Context, ()>
where
    Context: HasName,
{
    fn greet(context: &Context);
}
```

Every generated impl repeats the bound. A provider has to repeat it too, with `#[uses(HasName)]`,
or with `#[use_type]` for a trait that brings a type, even when its body does not use it. Rust
does not derive a trait's `where` clause for an impl, and reports
``the trait bound `__Context__: HasName` is not satisfied`` at the provider.

**A default body** stands in both traits. A provider that leaves the method out takes it from the
provider trait, so when each method has a default, an impl can be empty.
[`UseDefault`](../providers/use_default.md) is a ready provider for that.

### Provider impls

The macro also implements the provider trait for these types of CGP, which a context can then
wire:

| Provider | Written | What it calls |
| --- | --- | --- |
| [`UseContext`](../providers/use_context.md) | always | the context's own consumer trait |
| [`RedirectLookup<Table, Path>`](../providers/redirect_lookup.md) | always | the entry of `Table` at the path, which `open` and namespaces use |
| [`UseDelegate<Table>`](../providers/use_delegate.md), or another wrapper | for each `#[derive_delegate]` | the entry of `Table` at the parameter |
| [`UseDyn<Tag>`](../providers/use_dyn.md) | with `#[derive_dyn]` | the provider in the context's field `Tag` |
| [`UseDispatch<Inner>`](../providers/use_dispatch.md) | with `#[derive_dispatch]` | the provider of the current variant's payload |

Each comes with an `IsProviderFor` impl, so a missing dependency behind it is still named. For
`RedirectLookup` and `UseDelegate`, that impl asks the entry's value for `IsProviderFor` too, by
[the rule on the added bound](../traits/is_provider_for.md#behavior).

`RedirectLookup` appends the type parameters of the component to its path, in their order. So the
entry `@AreaCalculatorComponent.Rectangle` answers for the parameter `Rectangle`. Lifetimes are
left out of the path.

A `#[prefix]` adds one impl of the namespace's trait for the key, which is an entry and no
provider. `#[derive_dyn]` also adds the dyn-compatible trait with its impl for
[`AsDyn`](../providers/as_dyn.md), and `#[derive_dispatch]` a hidden trait for each method.

### Attributes on the trait

**An attribute that the macro does not know is copied.** From the trait, it goes to both traits,
to the dyn-compatible trait, and to every impl of them. The key, the impls of `IsProviderFor`, the
impls of a namespace, and the hidden traits of `#[derive_dispatch]` do not get it. So
`#[allow(...)]` holds for the generated code, and an attribute macro such as `#[async_trait]` sees
each trait and each impl.

**An attribute on a method goes to the declarations alone,** in both traits and in the
dyn-compatible one. The generated impls have none. For `#[track_caller]` that is enough, since
Rust applies it to every impl of the method. `Location::caller()` in a provider therefore gives
the line that called the consumer trait, through every kind of wiring.
[`CanRaiseError`](../components/can_raise_error.md) relies on it. An attribute on an associated
type or const goes to the declarations and the impls.

### Calls by path

**A wired context implements both traits, so a call by path can be ambiguous.** The impl that
reads the table gives `App` the provider trait too. In a module that imports both traits,
`App::make()` finds two functions, and fails with `E0034`, "multiple applicable items in scope".
The same holds for a provider, as in `MakeOne::act(&app)`. Name the trait:

```rust
#[cgp_component(Maker)]
pub trait CanMake {
    fn make() -> u32;

    fn act(&self) -> u32;
}

// with both traits in scope, for a context `App` that wires the provider `MakeOne`
fn call(app: &App) {
    <App as CanMake>::make();
    <MakeOne as Maker<App>>::act(app);
}
```

A method call such as `app.act()` is never ambiguous in this way, since the provider trait's
function has no receiver. Generic code with a bound on one of the traits is not either, and
neither is a module that imports one of them.

## Examples

A component, a provider, and a context that wires them:

```rust
use cgp::prelude::*;

#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new RectangleArea)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

delegate_components! {
    Rectangle {
        AreaCalculatorComponent: RectangleArea,
    }
}

check_components! {
    Rectangle {
        AreaCalculatorComponent,
    }
}

fn print_area(rect: &Rectangle) {
    println!("area = {}", rect.area());
}
```

`Rectangle` is a value context: the type that is wired is the shape whose area is computed. The
check makes a missing field an error at the wiring, and not at the call. The
[area calculation](../../../examples/area-calculation.md) example goes on from here.

## Known issues

- **An output cannot leave its lifetime out beside a second borrowed argument.** Severity: medium.
  Confidence: confirmed. Rust ties the output of `fn find(&self, key: &str) -> &str` to `&self`.
  In the provider trait, the receiver is an ordinary argument, so nothing sets it apart from
  `key`, and the definition fails with `E0106`, "missing lifetime specifier". A
  [`#[cgp_impl]`](cgp_impl.md) that leaves the lifetime out fails in the same way, also where the
  trait names it. An `#[implicit]` argument does not count, since it leaves the signature. Name
  the lifetime of the receiver in both, as `fn find<'a>(&'a self, key: &str) -> &'a str`. The
  compiler's `help` gives it to `key` as well, which asks more of the caller than needed.
  [`#[cgp_fn]`](cgp_fn.md), [`#[cgp_module]`](cgp_module.md), and
  [`#[cgp_auto_dispatch]`](cgp_auto_dispatch.md) keep the receiver and accept the short form. A
  fix would name the receiver's lifetime in the provider trait and in the provider's impl, as
  [`#[derive_dyn]`](../attributes/derive_dyn.md#expansion) does in the trait that it generates.
- **A default for a parameter of the trait is rejected.** Severity: medium. Confidence: confirmed.
  `trait CanConvert<T = u32>` and `trait CanAdd<Rhs = Self>` are valid Rust traits, but the macro
  copies the default onto its impls, which rustc refuses with "defaults for generic parameters are
  not allowed here" at the parameter. Leave the default out. A fix would keep it on the two traits
  alone.
- **A typed receiver loses its type.** Severity: medium. Confidence: confirmed. A method that
  takes `self: &Self`, `self: Rc<Self>`, or `self: Pin<&mut Self>` gets the parameter
  `context: Context` in the provider trait, so the definition fails with `E0308`, "mismatched
  types". Take the value as an ordinary argument, as `fn run(this: Rc<Self>)`, and call it as
  `<App as CanRun>::run(app)`. A fix would give the parameter the receiver's own type.
- **An own type written through the trait asks for wiring.** Severity: medium. Confidence:
  confirmed. In a trait `CanMeasure` with `type Size;`, the return type
  `<Self as CanMeasure>::Size` fails with `E0277`, which says that the context implements neither
  `DelegateComponent` nor `IsProviderFor`. Write `Self::Size`. A fix would read both forms alike.
- **An `async fn` cannot return a borrow of an own type.** Severity: medium. Confidence:
  confirmed. With `type Out;`, the method `async fn read(&self) -> &Self::Out` fails with `E0311`,
  "the associated type … may not live long enough", on the generated impls, although the plain
  trait compiles. Declare the type as `type Out: 'static;`, or return an owned value. A fix would
  start from the generated impls, which do not say that the provider's type outlives the borrow.
- **A component trait cannot carry `#[deprecated]` or `#[doc(alias = "…")]`.** Severity: medium.
  Confidence: confirmed. The macro copies the trait's attributes onto its impls, where rustc
  refuses these two. `#[deprecated]` on a method compiles, but warns at the definition, as the
  generated impls call the method. `#[expect(...)]` and `#[diagnostic::on_unimplemented]` on the
  trait warn as well. A fix would put each attribute only where Rust allows it.
- **A key cannot take an unsized parameter.** Severity: low. Confidence: confirmed. With
  `name: ShowerComponent<T>` on `trait CanShow<T: ?Sized>`, the definition fails with `E0277`,
  "the size for values of type `T` cannot be known", since the marker struct declares `T` without
  its `?Sized`. Leave the parameter off the key. A fix would take the parameters of the struct
  from the trait.
- **The message on a macro invocation in the trait shows internals.** Severity: low. Confidence:
  confirmed. It reads `unsupported trait item: TraitItem::Macro { attrs: [], …`. Write the items
  themselves, since the macro cannot see what the invocation expands to. A fix would say so.

## Known limitations

- **A default body cannot call another method of its own trait.** In
  `fn two(&self) -> u32 { self.one() * 2 }`, with `one` in the same trait, `self` becomes the
  context, which has no bound that gives it `one`. The definition fails with
  ``E0599: the method `one` exists for reference `&__Context__`, but its trait bounds were not satisfied``,
  and `Self::one()` fails alike. An own const, as `Self::LIMIT`, works. Move the other method into
  a component of its own and make it a supertrait:

  ```rust
  #[cgp_component(OneGetter)]
  pub trait CanGetOne {
      fn one(&self) -> u32;
  }

  #[cgp_component(Doubler)]
  #[extend(CanGetOne)]
  pub trait CanDouble {
      fn two(&self) -> u32 {
          self.one() * 2
      }
  }
  ```

  Otherwise, write the method in each provider. The macro has one rule for `self`, which means the
  context in every body. A call of the provider's own method would need a second rule, and a
  borrow written for each pair of receivers.
- **A bound of the trait cannot name one of its own associated types.** Neither
  `trait CanMeasure where Self::Size: Clone` nor a supertrait such as
  `Into<<Self as CanMeasure>::Size>` works. The generated impls would have to prove the bound
  before they define the type, and rustc reports `E0275`, "overflow evaluating the requirement".
  Bound the type itself, as `type Size: Clone;`, or require the supertrait where the trait is
  used. The macro has no check for this case, since it
  [validates only what its desugaring needs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple).
- **The trait cannot have a const parameter.** `trait CanFill<const N: usize>` is refused with
  `const generic parameters are not supported on CGP component traits`. `IsProviderFor` and the
  wiring hold a component's parameters as types, where a const value has no place. Take a type
  parameter with an associated const, or put the const parameter on the provider. An associated
  const of the trait is no parameter, and works. Support would need a type that wraps a const of
  each kind, as [`Index<N>`](../types/index.md) does for `usize`.
- **Only the last type parameter may be `?Sized`.** The provider trait hands the parameters to
  [`IsProviderFor`](../traits/is_provider_for.md) as a tuple, and only the last element of a tuple
  may be unsized. `trait CanConvert<From: ?Sized, To>` fails with `E0277`, "the size for values of
  type `From` cannot be known". Put that parameter last.
- **Every parameter of a method needs a name.** The impls forward each argument by its name, so
  `_`, `ref value`, `pair @ (a, b)`, and `(a, b): (u32, u32)` are refused with
  ``a component method parameter needs a plain name, since the generated impls forward each argument by name``.
  Write a name such as `_value`, and take the value apart in the body. A `mut value` works in a
  default body, since the impls leave the `mut` out.
- **`#[cfg]` on a method or a parameter is not supported.** The generated impls keep the item that
  the condition removes, and fail with `E0407` or `E0425`. A context chooses its providers by its
  wiring, so CGP's macros leave `#[cfg]` out. Put the method into a component of its own.
- **A provider has to import the key beside the provider trait,** or name the trait by its path.
  The key could come with the trait in two ways, and stable Rust allows neither. A macro exported
  beside the trait cannot name the module that holds the key. The provider trait itself, as
  `dyn Greeter<…>`, is no type that could serve as the key, since provider traits are not dyn
  compatible.
