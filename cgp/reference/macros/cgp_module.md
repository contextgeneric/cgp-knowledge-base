# `#[cgp_module]`

`#[cgp_module]` turns an inline module into one trait with a blanket implementation. The module's
public functions become the trait's methods, and its public types become associated types that can
hold the abstract types of the context.

## Purpose

A module groups the types that an operation needs with the functions that build and read them. An
`Amount` with a currency and a quantity then serves every context, whatever types the context
chooses for the two. With one [`#[cgp_fn]`](cgp_fn.md) for each function, the struct would need
the abstract types as parameters, and every signature would repeat them.

This module imports two abstract types, and any context that chooses them and has the field
`max_quantity` gets its functions:

```rust
#[cgp_type]
pub trait HasCurrencyType {
    type Currency;
}

#[cgp_type]
pub trait HasQuantityType {
    type Quantity: PartialOrd;
}

#[cgp_module]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity)]
pub mod transfers {
    use super::{HasCurrencyType, HasQuantityType};

    /// An amount of money in one currency.
    #[derive(Debug, PartialEq)]
    pub struct Amount {
        pub currency: Currency,
        pub quantity: Quantity,
    }

    /// Builds an amount of money.
    pub fn new_amount(currency: Currency, quantity: Quantity) -> Amount {
        Amount { currency, quantity }
    }

    /// Checks an amount against the context's limit.
    pub fn within_limit(&self, #[implicit] max_quantity: &Quantity, amount: &Amount) -> bool {
        amount.quantity <= *max_quantity
    }
}
```

The environmental context `App` chooses the types and has the field. The functions are then
methods and associated functions of `App`, through the self-targeted trait `Transfers`:

```rust
#[derive(HasField)]
pub struct App {
    pub max_quantity: u64,
}

delegate_components! {
    App {
        CurrencyTypeProviderComponent: UseType<String>,
        QuantityTypeProviderComponent: UseType<u64>,
    }
}

let app = App { max_quantity: 10 };
let amount = App::new_amount("EUR".to_owned(), 5);
assert!(app.within_limit(&amount));
```

A module gives one implementation, as `#[cgp_fn]` does. Operations that a context should be able
to replace belong in a [component](cgp_component.md).

**A module is no component,** so it has no key to wire, and
[`check_components!`](check_components.md) cannot name it. A field or an entry that a context
lacks is reported at the first call, which may be in the tests alone. A library that never calls
the module on its context builds without an error. To find the gap earlier, require the trait in a
function, as `fn check<C: Transfers>() {}` with a call `check::<App>()`.

The [payment import](../../../examples/payment-import.md) is a program with such a module, which
also raises errors and logs.

## Syntax

The attribute goes on a module with a body, and takes the name of the trait as an optional
argument. Without it, the trait has the module's name in PascalCase, by the
[rules of `#[cgp_fn]`](cgp_fn.md#syntax). The module can hold these items:

| Item | With `pub` | Without a visibility |
| --- | --- | --- |
| a function with `self` | a method of the trait | a method of a private trait |
| a function without `self` | an associated function, called as `Self::new_amount(..)` in the module | the same in the private trait |
| a struct, an enum, or a type alias | an associated type of the trait | a type for the module's own use |
| a `use` declaration | reaches the parent module too | stays in the module |

Functions call each other in any direction, always through `Self::` or `self`. A bare call such as
`new_amount(..)` fails with an `E0425`. An `async fn` that calls itself needs a `Box::pin` around
the call, as in plain Rust (`E0733`).

Doc comments, `#[derive]`, `#[cfg]`, `#[inline]`, and other ordinary attributes stay on their
item. [`#[implicit]`](../attributes/implicit.md) goes on an argument,
[`#[bounds]`](../attributes/bounds.md) on a `pub` type, and [`#[builder]`](#builder-steps) on a
`pub` function.

### Attributes of the module

The module takes the companion attributes of `#[cgp_fn]`:
[`#[use_type]`](../attributes/use_type.md), [`#[uses]`](../attributes/uses.md),
[`#[extend]`](../attributes/extend.md), [`#[extend_where]`](../attributes/extend_where.md),
[`#[impl_generics]`](../attributes/impl_generics.md),
[`#[use_provider]`](../attributes/use_provider.md),
[`#[handle_error]`](../attributes/handle_error.md), and
[`#[handle_log]`](../attributes/handle_log.md). [`#[generics]`](../attributes/generics.md) adds
parameters to the trait. Each of them holds for the whole module, and is refused on a single item.

- **One `where` clause serves all functions.** It has the bounds of the attributes, of every
  implicit argument, of every raised error and log call, and of every `#[bounds]`. So a context
  needs what any function needs, even to call another one. Divide a module whose functions have
  different needs.
- **The body imports the traits that the attributes name,** as `use super::HasCurrencyType;`. The
  generated code stands inside the module, so a missing import fails with an `E0405` on the
  attribute, "cannot find trait". `#[async_trait]`, which the macro copies to the traits and
  impls, needs its import in the body too. A path in an attribute starts inside the module too, as
  `#[uses(super::CanCheck)]`.
- **Other attributes** stay on the module, and so do inner ones, as `#![allow(..)]`.

### Names that reach the parent

The macro makes the module private, and exports its `pub` items to the parent with the module's
visibility. The trait, the public types, and the inner module that the
[next section](#module-types) describes are therefore names of the parent. An export like this
takes precedence over Rust's prelude there:

- **`mod send`** gives the parent a trait `Send`, and a bound `T: Send` below it means that trait.
  Name the trait in the attribute, as `#[cgp_module(CanSend)]`.
- **`pub type Result<T>`** makes `Result<u8, String>` in the parent mean the module's type. A
  private type stays inside.
- **Two modules of one parent** may both have a type `Amount`. Code that names it there fails with
  an `E0659`. Choose one with `pub use transfers::Amount;` in the parent.

## Syntax Grammar

The grammar covers the argument of the attribute:

```ebnf
CgpModuleArgs -> TraitName?

TraitName     -> IDENTIFIER
```

## Module types

A type of the module names the abstract types bare, as `Currency`, and `Self` in it stands for the
context. The macro turns each struct and enum of this kind into two items:

- **The inner item** has the type's name and the author's derives, and takes the abstract types as
  parameters. It stands in an **inner module**, which has the module's name with `_types`.
- **The alias** has the type's name too, stands in the author's module, and takes the context.
  `Amount<App>` is the amount of `App`.

A type alias becomes an alias over the context alone. Types may name each other and themselves, as
a recursive enum does. A type that mentions neither an abstract type nor `Self` stays as it is,
except in a module with [`#[generics]`](../attributes/generics.md), where every type takes
parameters.

### Expansion

A module with one type of each kind shows the items:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity)]
pub mod money {
    use super::{HasCurrencyType, HasQuantityType};

    pub struct Amount {
        pub currency: Currency,
        pub quantity: Quantity,
    }

    pub struct Marker;

    pub type Limit = (Currency, Quantity);
}
```

The macro writes the following, without the doc comments that it adds to the trait and its items:

```rust
mod money {
    use super::{HasCurrencyType, HasQuantityType};

    #[doc(hidden)]
    pub mod money_types {
        #[allow(unused_imports)]
        use super::*;

        pub struct Amount<Currency, Quantity> {
            pub currency: Currency,
            pub quantity: Quantity,
        }
    }

    pub type Amount<Context> = money_types::Amount<
        <Context as HasCurrencyType>::Currency,
        <Context as HasQuantityType>::Quantity,
    >;

    pub struct Marker;

    pub type Limit<Context> = (
        <Context as HasCurrencyType>::Currency,
        <Context as HasQuantityType>::Quantity,
    );

    pub trait Money: HasCurrencyType + HasQuantityType {
        type Amount;
        type Marker;
        type Limit;
    }

    impl<__Context__> Money for __Context__
    where
        Self: HasCurrencyType,
        Self: HasQuantityType,
    {
        type Amount = Amount<Self>;
        type Marker = Marker;
        type Limit = Limit<Self>;
    }
}

pub use money::*;
```

A function adds its method to the trait and its body to the impl, as
[`#[cgp_fn]`](cgp_fn.md#expansion) writes them. In a signature, `Amount` becomes `Self::Amount`,
and in an expression or a pattern `money_types::Amount`. Private functions go into a second trait,
`__MoneyPrivate`. A private field or type becomes `pub(super)` in the inner module, so its reach
stays the same.

The derives stand on the inner item, so they ask the abstract types for their bounds, and not the
context. `#[derive(Debug)]` works for each context whose currency and quantity have `Debug`, and
prints the name `Amount`.

### What the author adds to a type

The macro adds no field and no bound to a type. The author writes these where a type needs them:

- **A field for what a type does not use.** This concerns `Self` and the parameters of
  `#[generics]`, which
  [every type of such a module takes](../attributes/generics.md#types-of-the-module).
- **An outlives bound for a borrowed abstract type,** as `&'a Currency`, which
  [`#[generics]`](../attributes/generics.md#outlives-bounds) describes.
- **`where Self: Sized`** on a function whose signature names a private type that has `Self` in
  it. Without the bound, the function fails with an `E0277`, "the size for values of type `Self`
  cannot be known". A body that builds or reads the type needs no bound.
- **A derived trait on the context itself,** when the type holds a `PhantomData<Self>`. A derive
  asks every parameter for the trait, and the context is one there, so `#[derive(Clone)]` clones
  the type only for a context that has `Clone`.

### The name of a type in the module

A bare name is enough in signatures, bodies, patterns, and other types of the module. In the
places of the table, the macro does not see the name, and the compiler reads it as the alias
without its context. The errors are an `E0284`, "cannot infer type for type parameter `Context`",
an `E0423`, or an `E0432`:

| Place | Fails | Write |
| --- | --- | --- |
| a macro's call, as `matches!`, `vec!`, or `raise_error!` | `Outcome::Held(_)` | `Outcome::<Self>::Held(_)`, or `transfers_types::Outcome::Held(_)` |
| a tuple struct in a macro's call | `Fee(c)` | `transfers_types::Fee(c)` |
| a type in a macro's call | `Vec::<Amount>::new()` | `Vec::<Amount<Self>>::new()` |
| a `use` of an enum's variants | `use Outcome::*;` | `use transfers_types::Outcome::*;` |
| an alias in an expression | `Items::new()`, for `type Items = Vec<Currency>` | `Items::<Self>::new()` |

In a module with `#[generics]`, the parameters follow the context, as
`Outcome::<Self, T>::Held(_)`.

### The type outside the module

Code that is generic over the context imports the type with `#[use_type]`, and code that knows the
context names the alias:

- **A plain import,** as `#[use_type(Transfers.Amount)]`, leaves the type opaque. The definition
  passes it to the module's functions, and can use the [`#[bounds]`](../attributes/bounds.md) that
  the type declares. Reading a field fails with an `E0609` on
  `<__Context__ as Transfers>::Amount`.
- **An [open import](../attributes/use_type_open.md),** as `#[use_type(Transfers.{open Amount})]`,
  also lets the definition build the struct and read its fields.
- **A field of a context** has the alias as its type, as `pub balance: Amount<App>`. When an
  abstract type of the module has `Send` as a supertrait of its trait, the field needs
  [another form](../../concepts/abstract-types.md#abstract-types-in-a-contexts-fields).
- **An impl by hand** stands beside the module, since the module holds no impl blocks. It names
  the inner item with its parameters:

```rust
impl<C: Display, Q: Display> Display for transfers_types::Amount<C, Q> {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        write!(f, "{} {}", self.quantity, self.currency)
    }
}
```

A type with parameters of its own, as `pub struct Tagged<V>`, becomes a generic associated type.
An open import gives it arguments, as `Tags.{open Tagged<u8>}`. A plain import takes only a bare
name. Without an open import, a definition writes `<Self as Tags>::Tagged<u8>`, and has the trait
in `#[extend(Tags)]` when the type stands in its signature.

### The order of the parameters

An impl by hand and a reader of an error need the order in which the parameters stand. Each item
takes only the groups that it has:

| Item | Order | Example |
| --- | --- | --- |
| the inner item | the lifetimes of `#[generics]`, the type's own lifetimes, the context, the abstract types, the types and consts of `#[generics]`, the type's own types and consts | `tags_types::Tag<'a, Currency, T, N>` |
| the alias | the lifetimes in the same order, the context, the types and consts of `#[generics]`, the type's own types and consts | `Tag<'a, App, T, N>` |

The abstract types stand in the order of the `#[use_type]` imports. The inner item takes the
context only when the type mentions `Self`, itself or through another type of the module. The
alias always takes it.

## Builder steps

[`#[builder]`](../attributes/builder.md) on a `pub` function also makes the function a builder
step. The step's trait stands beside the module's trait and reaches the parent with it:

```rust
#[cgp_module]
pub mod cache_setup {
    use super::{Cache, Config};

    #[builder(cache => build_cache)]
    pub fn open_cache(&self, #[implicit] config: &Config) -> Cache {
        Cache { capacity: config.size * 2 }
    }
}
```

The step calls `open_cache` through the module's trait on the partial record, so two limits follow
from the one `where` clause:

- **A step needs the fields of every function in its module.** When the second function reads the
  field that the first one's step builds, the first step cannot run. Put such steps into modules
  of their own, or into `#[cgp_fn]`s.
- **A step on `&self` cannot insert a type that mentions `Self`.** The type would hold the partial
  record in place of the finished context, and the call fails with an `E0599`. An initializer,
  whose function takes no `self`, runs on the finished context and can insert it. A type over
  abstract types and parameters of `#[generics]` always works, as `pub report: Report<Ledger>`,
  since the partial record has the abstract types of its target.

`#[extend_where]` on the module makes a step fail unless its predicate is on `Self`, which is [an
issue of the step](../attributes/builder.md#known-issues).

## Rejected modules

The macro refuses these with a message on the item:

- **A visibility such as `pub(crate)`** on a function or a type. Only `pub` and none have a
  meaning here.
- **A lifetime parameter on a `pub` type.** Make the type private, or give the lifetime to the
  module with `#[generics]`.
- **Every other kind of item,** such as a constant, a trait, or an impl block.
- **An implicit argument whose type, getter, or [source](../attributes/implicit.md#sources) names
  a parameter of its function,** since the shared `where` clause does not see it. Declare the
  parameter in `#[generics]`.
- **`#[builder]` on the module or on a private function,** and `#[use_builder]` and `#[finalize]`
  anywhere in it. A builder trait is public, and the other two belong to
  [`#[cgp_builder]`](cgp_builder.md).
- **One field that two functions read as two types,** as `&String` and `&std::string::String`. The
  types are compared as they are written.

It also refuses a name that would have two meanings, and the message says which of the two to
rename:

- two types or two functions of one name, also under two `#[cfg]`s that exclude each other
- a type with the name of the trait, of an imported type, or of a parameter of `#[generics]`
- a parameter of a type with one of these names or that of another type, and a parameter of a
  function with the name of a type
- `Context` as a type, a parameter of a type, or a parameter of `#[generics]`, and `__Context__`
  as a type, an import, or a parameter of `#[generics]`

## Known issues

- **A type of the module is unknown to some attributes.** Severity: medium. Confidence: confirmed.
  `#[handle_error(TransferError)]`, a pin as `HasErrorType.{Error = TransferError}`, an argument
  as `HasOut<Amount>.Out`, `#[use_provider(Inner: Calc<Amount>)]`, `#[impl_generics]`,
  `#[generics]`, and `#[bounds(PartialEq<Other>)]` fail with an `E0107`, "missing generics for
  type alias". Write the context there, as `TransferError<Self>`. `#[uses]`, `#[extend]`, and
  `#[extend_where]` take the bare name. A bound on a type's own parameter, as
  `struct Tagged<V: Into<Amount>>`, fails with both forms, so state it on the functions.
  `trait_attributes` and `impl_attributes` in the macro's `item.rs` rewrite three attributes
  alone.
- **An unsized abstract type or parameter cannot stand in a type of the module.** Severity:
  medium. Confidence: confirmed. `pub struct Page { pub text: Box<Text> }` fails with an `E0277`
  for `type Text: ?Sized`, and so does `Box<T>` under `#[generics(T: ?Sized)]`, since the inner
  item drops the `?Sized`. For an abstract type, give the struct a parameter, as
  `pub struct Page<B: ?Sized> { pub text: Box<B> }`, and write `Page<Text>` in the functions.
- **`#[deprecated]` on a function fails,** and `#[must_use]` gives a warning. Severity: low.
  Confidence: confirmed. The macro copies both to the method in the impl, where Rust does not
  allow them.
- **rustdoc shows neither the comment of the module nor the fields of its types.** Severity:
  medium. Confidence: confirmed. The module is private, and the inner module hidden. The comments
  of the types and functions are shown. Describe the module and its fields in the comment of a
  type.
- **An error on a parameter of a type does not name the cause.** Severity: low. Confidence:
  confirmed. `#[bounds(Clone)]` on `pub struct Tagged<V>` fails with an `E0277` for `V: Clone` on
  the whole macro, until the parameter has the bound itself. A default on a parameter of a `pub`
  type, as `Tagged<V = u8>`, fails with "defaults for generic parameters are not allowed here".

## Known limitations

These follow from the way the macro reads names. It takes the bare name of a type and rewrites it,
and looks neither into other macros nor behind a path, so that its expansion stays easy to
predict:

- **A name in a macro's call, in a `use`, or of an alias in an expression** is not rewritten.
  [The name of a type in the module](#the-name-of-a-type-in-the-module) has the form to write for
  each.
- **A path to a type of the module,** as `self::Amount` or `super::transfers::Amount`, fails with
  an `E0107`. Write the bare name.
- **An abstract type in a type of the module is written bare.** `Self::Currency` fails there with
  an `E0223`, and `<Self as HasCurrencyType>::Currency` with an `E0277`, since the inner item has
  a parameter in the place of the import. A macro in a type, as `Struct! { a: Currency }`, does
  not see the import (`E0425`).
- **An item inside a function cannot name a type of the module that takes parameters.** A nested
  `fn` or `struct` cannot use the `Self` of the function around it. The name fails with an `E0107`
  in a signature, and with an `E0423` as a constructor. Write a private function of the module.
- **A turbofish on a type with parameters.** For a `pub struct Tagged<V>` with a `Currency` field,
  `Tagged::<u8> { .. }` in the module fails with an `E0107`, "struct takes 2 generic arguments but
  1 generic argument was supplied". The path names the inner item, whose parameter for the
  currency stands before `V`. Leave the turbofish out, and annotate a type where nothing else
  fixes it, as `let tagged: Tagged<u8> = Tagged { .. };`.
- **The arguments of an alias in another type are not counted.** The alias's body takes the place
  of its name there. A surplus argument is dropped without an error, as in `One<u8, u16>` for
  `type One<X> = (Currency, X);`. A missing one fails with an `E0425` on the parameter, and so
  does a default that names an earlier parameter. Write every argument.

The inner module stands one level deeper than the author's, which has these effects:

- **A relative path in a type.** A field `pub rate: super::Rate` looks in the author's module, and
  fails with an `E0425` unless that module imports the name too. An attribute such as
  `#[derive(super::MyDerive)]` fails with an `E0433`, and a link to `super::Rate` in a doc comment
  does not resolve. Write `use super::Rate;` in the module and then `Rate`, or start the path at
  `crate::`.
- **A derive that replaces one of Rust's own.** After `use derive_more::Debug;` in the module,
  `#[derive(Debug)]` is ambiguous (`E0659`), since the inner module gets the name from
  `use super::*`. Write `#[derive(derive_more::Debug)]`.
- **A CGP module named like an inner module.** `mod transfers` exports `transfers_types`, and a
  CGP module of that name beside it fails with an `E0659`. Rename one of them. A module by hand of
  that name takes precedence in the parent, so an impl there writes
  `transfers::transfers_types::Amount`.

These follow from Rust's rules, or were left to the author of a module:

- **`#[cfg]` does not reach the shared `where` clause.** When it switches off a function with
  implicit arguments, a context still needs their fields. When it switches off a type with
  `#[bounds]`, the predicate names a type that is gone, and the module fails with an `E0425`. Rust
  has no stable attribute on a predicate. A `#[cfg]` on the only field that names an abstract type
  leaves an unused parameter behind (`E0392`). Write two modules of one name, each under its
  `#[cfg]`.
- **A context cannot name the projection in its own field.**
  `pub balance: <App as Transfers>::Amount` overflows with an `E0275`, since the impl of
  `Transfers` for `App` needs the field's type first. Use the alias, `Amount<App>`.
- **A supertrait with a type of the same name.** `#[extend(HasAmount)]`, where that trait has a
  type `Amount` too, makes `Self::Amount` ambiguous (`E0221`), and the macro cannot see into the
  trait. Rename the type of the module.
- **Unused parameters are not filled in.** A type that leaves one out fails with an `E0392` or an
  `E0091`. The macro leaves the `PhantomData` to the author, as Rust does for a plain struct.
- **The compiler's errors name the inner items,** as `transfers_types::Amount<String, u64>` for
  `Amount<App>`.

[Module type parameter mismatch](../../errors/lowering/module-type-parameters.md) shows the errors
that a wrong use of these parameters gives, and [Module type
use](../../errors/lowering/module-type-uses.md) those of code that names the types.
