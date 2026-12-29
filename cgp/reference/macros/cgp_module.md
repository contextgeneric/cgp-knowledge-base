# `#[cgp_module]`

`#[cgp_module]` turns an inline module into one CGP trait with a single blanket implementation: the
module's public functions become the trait's methods, its public structs, enums, and type aliases
become the trait's associated types, and every context that meets the module's dependencies gains
them, with no wiring step.

## Purpose

`#[cgp_module]` groups the concrete types an operation needs with the functions that build and read
them. A [`#[cgp_fn]`](cgp_fn.md) gives one function a trait; a module gives a family of functions
one trait, and lets the types they share hold the context's abstract types. An `Amount` that holds a
`Currency` and a `Quantity` serves every context, whatever its currency and quantity types, because
the macro emits the struct over those abstract types rather than over one concrete pair.

The module stays a real Rust module, so its body carries its own `use` declarations, as any inner
module does. The macro emits the module private, under its own name, and re-exports its contents
with the module's visibility, so code outside reaches the trait, the types' aliases, and the plain
types through the parent.

**The trade-off against [`#[cgp_component]`](cgp_component.md) is one implementation versus many, as
for `#[cgp_fn]`.** Every function of a module shares one blanket impl, so a context gets the
module's implementation or none. A module whose functions need a second implementation that a
context chooses by wiring belongs in components instead.

## Syntax

`#[cgp_module]` is applied as an attribute on an inline module. The attribute's optional argument
names the trait; without it, the trait takes the module's name in PascalCase, so `transfers` gives
`Transfers`, by the [rules of `#[cgp_fn]`](cgp_fn.md#syntax). The environmental context `App` below
fixes the abstract types the self-targeted trait `Transfers` imports:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity)]
#[handle_error]
pub mod transfers {
    use super::{HasCurrencyType, HasQuantityType};

    /// An amount of money in one currency.
    #[bounds(Clone)]
    #[derive(Clone, Debug, PartialEq)]
    pub struct Amount {
        pub currency: Currency,
        pub quantity: Quantity,
    }

    /// Builds an amount of money.
    pub fn new_amount(currency: Currency, quantity: Quantity) -> Amount {
        Amount { currency, quantity }
    }

    /// Checks an amount against the context's limit.
    pub fn check_limit(
        &self,
        #[implicit] max_quantity: &Quantity,
        amount: &Amount,
    ) -> Result<(), Error> {
        if amount.quantity > *max_quantity {
            return Err(raise_error!("{} exceeds the limit", amount.quantity));
        }
        Ok(())
    }
}
```

The module accepts these items, and rejects every other kind with a message that names the accepted
ones:

- **Structs, enums, and type aliases:** the module types. A `pub` one also becomes an associated
  type of the trait.
- **Functions:** a `pub` function becomes a method of the trait, and a function without a visibility
  a method of a private trait. A function with `self` becomes a method, and one without becomes an
  associated function, called as `Self::name(...)` inside the module.
- **`use` declarations:** kept as written, `pub use` included, which the re-export passes on to the
  parent.

### Names that reach the parent

The macro re-exports the module's `pub` items into the parent with a glob import, and a name from a
glob takes the place of Rust's prelude there. So the names of the trait and of each `pub` type are
names of the parent too:

- **The trait's default name:** `mod send` gives the parent a trait `Send`, and a bound `T: Send`
  there means that trait. Name the trait in the attribute, as `#[cgp_module(CanSend)]`.
- **A `pub` type such as `Result`:** `Result<u8, String>` in the parent then names the module's
  type. A private type or alias stays inside the module.

### Module-level attributes

The module takes the companion attributes [`#[cgp_fn]`](cgp_fn.md) takes, with the same meaning, and
each applies to every item: [`#[use_type]`](../attributes/use_type.md),
[`#[uses]`](../attributes/uses.md), [`#[extend]`](../attributes/extend.md),
[`#[extend_where]`](../attributes/extend_where.md),
[`#[impl_generics]`](../attributes/impl_generics.md),
[`#[use_provider]`](../attributes/use_provider.md),
[`#[handle_error]`](../attributes/handle_error.md), and
[`#[handle_log]`](../attributes/handle_log.md). It also takes
[`#[generics]`](../attributes/generics.md), which gives both traits lifetime, type, and const
parameters of their own.

- **Paths resolve inside the module.** The code the attributes generate, such as the trait's
  supertraits and `<Self as HasCurrencyType>::Currency`, lives inside the module, so the body
  imports the traits the attributes name, as `use super::{HasCurrencyType, HasQuantityType};`, and
  `super::CanCheck` in an attribute names the module's parent. CGP's own names need no import.
- **One `where` clause:** the impls carry every module-level bound, the implicit-argument bounds of
  every function, on the context or on the type of a source, and the bounds `#[handle_error]` and
  `#[handle_log]` collect from every body, each once. Every function therefore requires what any
  function needs, and the functions call each other in any direction.
- **Other attributes** stay on the module, except `#[async_trait]`, which is copied onto both traits
  and both impls. The copies sit inside the module, so an `#[async_trait]` module imports it in its
  body, as `use cgp::prelude::async_trait;`. An inner attribute, such as a `//!` comment or
  `#![allow(...)]`, stays inside the module.

On an item inside the module, the companion attributes are rejected with a message that names the
module-level form, since every function shares one impl. `#[implicit]` on an argument, doc comments,
`#[derive]`, `#[cfg]`, and other ordinary attributes stay where they are, and
[`#[bounds]`](../attributes/bounds.md) goes on a `pub` module type.

### Module types

A module type **captures** when its body mentions an abstract type the module imports, a
`#[generics]` parameter, or `Self`, directly or through another module type; in a module with
`#[generics]`, every module type captures. Each capturing struct and enum moves into an **inner
module**, which has the module's name with `_types`, and takes parameters over the abstract types it
mentions and every module generic there, as `transfers_types::Amount<Currency, Quantity>`. Every
capturing module type, type aliases included, also gets an alias with its own name over the
context's projections, `Amount<Context>`, which takes the context and every module generic, whether
or not its fields use them:

- **Derives:** the inner item keeps its name and the user's derives, which then bound the abstract
  types rather than the context, so `#[derive(Clone, Debug)]` works for any context whose currency
  and quantity implement them. A derived `Debug` prints `Amount`.
- **Parameters:** the module's `#[generics]` lifetimes come first, then the type's own lifetimes;
  then `__Context__` when the body reaches `Self`, the abstract types in the order of the
  `#[use_type]` imports, and every type and const `#[generics]` parameter, a const keeping its type,
  all before the type's own type and const parameters, as
  `tags_types::Tag<'a, Currency, T, const N: usize>`.
  They are computed as a fixed point, so a recursive type and two types that mention each other get
  finite lists.
- **Aliases:** the alias's parameters are the module's lifetimes, then the type's own lifetimes,
  then `Context`, then every type and const module generic in declaration order, then its own type
  and const parameters, as `Tag<'a, Context, T, const N: usize>`. A module generic keeps its
  `#[generics]` default on the alias when the type has no type or const parameters of its own, as
  `Tag<Context, T, U = u8>`, since Rust rejects a defaulted parameter before one without a default.
- **`Self`:** in a module type's body, `Self` stands for the context. An inner item whose body
  reaches `Self` takes the context as its first parameter, `__Context__`, which no module type,
  `#[generics]` parameter, or imported alias may be named, and its alias passes `Context` for it.
- **Unused parameters:** the macro adds no field. A capturing type that leaves a module generic
  unused fails on its inner item with `E0392`, "type parameter `U` is never used", pointing at the
  `#[generics]` parameter, and one that leaves the context unused fails on its alias with `E0091`,
  "type parameter `Context` is never used", pointing at the type's name. Hold each in a
  `PhantomData` field, as `PhantomData<U>` or `PhantomData<Self>`, and a module lifetime it does not
  borrow for as `PhantomData<&'a ()>` ("lifetime parameter `'a` is never used", `E0392`); a module
  const needs no field. A type that holds another module's type opened by the module's lifetime
  still holds `PhantomData<&'a ()>`, since its inner item takes the opened type as a parameter. A
  type without abstract types names the context as
  `pub struct Wrapper { pub inner: T, pub context: PhantomData<(Self, U)> }`, and so does a type
  whose abstract types are all imported `in` another context; a unit struct in a generic module
  becomes `pub struct Marker(pub PhantomData<(Self, T)>);`. A type alias cannot hold a field, so a
  capturing alias names the context and every module generic in its body, or moves to a module of
  its own. A type that should not take every module generic belongs in a module without them.
- **Outlives bounds:** a type that borrows an abstract type for a module lifetime, as
  `&'a Currency`, needs `<Self as HasCurrencyType>::Currency: 'a` on the impl, which the macro does
  not add; the module writes `#[uses(HasCurrencyType<Currency: 'a>)]` or
  `#[extend_where(Currency: 'a)]`, and without either the impl fails with `E0309`, as
  [`#[generics]`](../attributes/generics.md#outlives-bounds) describes.
- **Derives with `Self`:** an inner item that takes `__Context__` bounds it in its derives, so
  `#[derive(Clone)]` on a type with `PhantomData<Self>` requires the context to be `Clone`; a type
  that captures the context only through abstract types keeps it out of the inner item.
- **Plain types:** in a module without `#[generics]`, a struct, enum, or alias that mentions no
  abstract type and no `Self`, such as `pub struct Marker;`, stays as written in the author's
  module, without an alias.
- **Visibility:** the alias takes the item's visibility, and each part of the inner item is seen
  from where it would be in the author's module: a private type or field is `pub(super)` there, and
  a `pub(super)` field `pub(in super::super)`. The inner module is `#[doc(hidden)]`, and a private
  alias carries `#[allow(dead_code)]`. A doc comment and `#[cfg]` reach every item generated from
  the type.

Inside the module, a module type is named by where it appears: a `pub` type as `Self::Amount` in a
signature, a `where` clause, an implicit argument's type, and every type position of a body; a
private type as its alias over `Self`, with the module's lifetimes before `Self` and every other
module generic after it, as `Mismatch<Self>`, `Mismatch<Self, T>`, or `Mismatch<'a, Self, T, N>`; a
struct or enum in an expression or a pattern as its inner item, `transfers_types::Amount { .. }`,
whose parameters the compiler infers when the author writes none, as [Known
limitations](#known-limitations) describes; and a module type in the impls' predicates as its alias
over `Self`, since `Self::Amount` there makes the impl depend on itself (`E0275`).

### Types in the trait

Each `pub` module type becomes an associated type of the trait, set on the impl to its alias over
`Self`, or to the type itself for a plain type. Code outside imports it with
[`#[use_type]`](../attributes/use_type.md):

- **A plain import,** `#[use_type(Transfers.Amount)]`, keeps the type opaque: the consumer calls the
  module's functions, and clones the type only through the trait's
  [`#[bounds]`](../attributes/bounds.md) or a bound of its own.
- **An open import,** `#[use_type(Transfers.{open Amount})]`, pins the type to its alias, so the
  consumer builds the struct with a literal and reads its fields, as [open
  imports](../attributes/use_type_open.md) describes.
- **A context's field** of a module type is declared through the alias, as
  `pub balance: Amount<App>`. When an abstract type of the module has `Send` as a supertrait of its
  trait, the field needs [another
  form](../../concepts/abstract-types.md#abstract-types-in-a-contexts-fields).

A module type with its own type parameters becomes a generic associated type, `type Tagged<V>;`,
which an open import names with its own arguments, as `Tags<u8>.{open Tagged<V>}`, and a consumer
otherwise names by hand, as `<Self as Tags<u8>>::Tagged<V>`, since a plain import takes only a bare
name. An open import of a generic module's type takes the trait's arguments, as
`Tags<u8>.{open Tag}` or `Tags<'a, u8, 3>.{open Tag}`, by [the order of the alias's
arguments](../attributes/use_type_open.md#the-arguments-of-the-alias).

### Builder steps

[`#[builder(...)]`](../attributes/builder.md) on a `pub` function of the module also generates a
builder step, whose trait calls the function through the module trait:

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

The macro takes the attribute off the function, and emits the step's trait and impl inside the
module, after the module's traits, so they leave through its re-export. The step's impl requires the
module trait, `__Context__: CacheSetup`, and calls `<__Context__ as CacheSetup>::open_cache`. The
step takes the module's `#[use_type]` imports, its `#[generics]` without their defaults, the
attributes the module copies onto its traits, such as `#[async_trait]`, and the function's own
`#[cfg]`. A function without a receiver makes an initializer, as outside a module.

A module type in the step's signature names the module trait, since the step's trait lacks the
module's associated types. A value of `Report` is inserted as `<Self as Reports>::Report`. An
argument of a module type reads `<Self as Reports>::Report` too, and the step's trait then takes the
module trait as a supertrait. So does a record step whose record is a module type, since its marker
names the record, as `IsRecordBuilderStep<<Self as Reports>::Report>`. Two limits follow from the
module's one blanket impl:

- **Shared requirements:** a context gets the module trait only when it meets the requirements of
  every function in the module. A step therefore runs only on a partial record that holds every
  field that a function of the module reads. A module whose second function reads the field its
  first function's step builds cannot run that step on a record without the field. Steps that read
  each other's fields go in separate modules or in `#[cgp_fn]`s.
- **Module types:** a partial record shares the target's abstract types. A module type over them is
  therefore one type over the partial record and over the target, and a step can insert it into
  the target's field, as `pub report: Report<Ledger>`. A type that takes the context itself, such as
  every type of a generic module or a type that mentions `Self`, differs between the two, and
  `BuildField`'s `Value` bound fails for it.

`#[builder]` on the module itself, or on a private function, is rejected, since a builder trait is
public; so are `#[use_builder]` and `#[finalize]`, on the module and on its functions.

### Rejections

The module rejects at expansion, each with a spanned message:

- a module without an inline body, and every item kind other than the accepted ones;
- a restricted visibility, such as `pub(crate)`, on a function or a module type;
- a companion attribute on an item, `#[bounds]` on a function, and `#[bounds]` on a private type;
- a `pub` module type with a lifetime parameter of its own;
- two implicit arguments that read one field of one type as different types;
- an implicit argument whose type or getter names its function's generic parameter, and a
  [source](../attributes/implicit.md#sources) whose type names such a parameter or a lifetime of the
  function. A const parameter in an array's length, as `[u8; N]`, and a lifetime in the argument's
  own type reach the compiler instead, which reports `E0425` and `E0261` at the argument;
- each name that would mean two things: two module types or two functions of one name, even under
  exclusive `#[cfg]`s; a module type named `Context`, like the trait, like an imported alias, like a
  `#[generics]` parameter, or like the own name of an imported associated type; a module type's type
  parameter named `Context` or like an alias, a `#[generics]` parameter, or a module type; a module
  type's own lifetime or const parameter named like a `#[generics]` one; a `#[generics]` parameter
  named `Context`, which the aliases declare beside it, or like an imported alias, which the
  module's items would read as the import; a module type, a `#[generics]` parameter, or an imported
  alias named `__Context__`, the inner items' context parameter; and a method generic named like a
  module type.

## Syntax Grammar

The attribute argument of `#[cgp_module]` is a single optional trait name:

```ebnf
CgpModuleArgs -> TraitName?

TraitName     -> IDENTIFIER
```

The item is an inline `mod`. The companion attributes, `#[generics]`, and `#[bounds]` have their own
grammars, documented on their own pages.

## Expansion

`#[cgp_module]` emits two items: the module, private and under its own name, and a glob re-export
with the module's visibility. A module of types expands as the `cgp_modules` target's snapshot pins
it:

```rust
#[cgp_module]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity)]
pub mod money {
    use super::{HasCurrencyType, HasQuantityType};

    /// An amount of money.
    pub struct Amount {
        pub currency: Currency,
        pub quantity: Quantity,
    }

    /// A marker without abstract types.
    pub struct Marker;

    /// A limit.
    pub type Limit = (Currency, Quantity);
}
```

```rust
mod money {
    use super::{HasCurrencyType, HasQuantityType};

    #[doc(hidden)]
    pub mod money_types {
        #[allow(unused_imports)]
        use super::*;

        /// An amount of money.
        pub struct Amount<Currency, Quantity> {
            pub currency: Currency,
            pub quantity: Quantity,
        }
    }

    /// An amount of money.
    pub type Amount<Context> = money_types::Amount<
        <Context as HasCurrencyType>::Currency,
        <Context as HasQuantityType>::Quantity,
    >;

    /// A marker without abstract types.
    pub struct Marker;

    /// A limit.
    pub type Limit<Context> = (
        <Context as HasCurrencyType>::Currency,
        <Context as HasQuantityType>::Quantity,
    );

    /// The trait for the `money` module.
    pub trait Money: HasCurrencyType + HasQuantityType {
        /// An amount of money.
        type Amount;
        /// A marker without abstract types.
        type Marker;
        /// A limit.
        type Limit;
    }

    impl<__Context__> Money for __Context__
    where
        Self: HasCurrencyType,
        Self: HasQuantityType,
    {
        /// An amount of money.
        type Amount = Amount<Self>;
        /// A marker without abstract types.
        type Marker = Marker;
        /// A limit.
        type Limit = Limit<Self>;
    }
}

pub use money::*;
```

Functions add methods to the trait and their bodies to the impl, each lowered as `#[cgp_fn]` lowers
its function, with the module types rewritten as [Module types](#module-types) describes. Private
functions go into a private trait, `__MoneyPrivate`, whose supertrait is the module trait and whose
impl repeats the module's `where` clause without `Self: Money`, which would make the module types
opaque there. The impls' `where` clause follows `#[cgp_fn]`'s order and ends with the `#[bounds]`
predicates. A re-export that is not `pub` carries `#[allow(unused_imports)]`, since rustc warns when
the parent uses none of the module's names.

## Examples

A context that fixes the abstract types and holds the field the module reads gets every method:

```rust
#[derive(HasField)]
pub struct App {
    pub max_quantity: u64,
}

delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        CurrencyTypeProviderComponent: UseType<String>,
        QuantityTypeProviderComponent: UseType<u64>,
    }
}

let app = App { max_quantity: 10 };
let amount = App::new_amount("EUR".into(), 5);
app.check_limit(&amount)?;
```

A consumer outside the module opens the type and builds it with a literal:

```rust
#[cgp_fn]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity, Transfers.{open Amount})]
pub fn amount_of(&self, currency: Currency, quantity: Quantity) -> Amount {
    Amount { currency, quantity }
}
```

An impl block cannot stand in the module. An impl by hand goes beside it, on the inner item with its
parameters:

```rust
impl<C: Display, Q: Display> Display for transfers_types::Amount<C, Q> {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        write!(f, "{} {}", self.quantity, self.currency)
    }
}
```

The [payment import](../../../examples/payment-import.md) is a program with a module of this kind,
which also raises errors and logs.

## Related constructs

`#[cgp_module]` extends [`#[cgp_fn]`](cgp_fn.md) from one function to a module, and relates to these
constructs:

- [`#[cgp_fn]`](cgp_fn.md) lowers each of the module's functions and shares its companion attributes
  and its blanket-trait builder.
- [`#[use_type]`](../attributes/use_type.md) imports the abstract types the module types hold, and
  imports the module's types into consumers, plain or
  [open](../attributes/use_type_open.md).
- [`#[generics]`](../attributes/generics.md) gives the module's traits parameters, and
  [`#[bounds]`](../attributes/bounds.md) declares what every consumer may use of a module type.
- [`#[blanket_trait]`](blanket_trait.md) emits the same kind of blanket impl from a trait with
  default methods.
- [`#[cgp_component]`](cgp_component.md) is the form for a trait with several implementations.
- [`#[builder]`](../attributes/builder.md) makes a `pub` function also a builder step, and
  [`#[cgp_builder]`](cgp_builder.md) chains such steps.

## Known issues

These cases are left to the compiler or unsupported, and each is worth recognizing:

- **A field read under a plain import** fails with `E0609` on `<Self as Transfers>::Amount`, without
  pointing at the open import, which is the form that reads fields.
- **A context field typed by the trait's projection,** `<App as Transfers>::Amount`, overflows
  (`E0275`), since working out its type needs `App: Transfers`, whose impl needs the wiring of
  `App`, and each entry of the wiring needs `App` to be sized, and so the type of the field; declare
  it through the alias, `Amount<App>`.
- **A body that lacks the import of an attribute's trait** fails with "cannot find trait" on the
  attribute, though the attribute sits outside the `mod`.
- **`#[cfg]` on an item that adds a predicate,** a module type with `#[bounds]` or a function with
  implicit arguments or `#[handle_error]` or `#[handle_log]` calls, is unsupported: the predicate
  stays on the shared `where` clause, since attributes on `where` predicates are unstable.
- **The rewrite sees only bare names,** so a module type written as `self::Amount` or inside a macro
  invocation such as `vec![…]` is not rewritten, and a nested `fn` or `struct` in a body cannot name
  a module type, since it cannot name `Self` (`E0401`).
- **A supertrait from `#[extend]` that declares a module type's name** makes `Self::Amount`
  ambiguous (`E0221`); rename the module type.
- **Two modules in one parent that declare the same name** compile, and the clash appears only where
  the parent names it (`E0659`).
- **`#[bounds]` restricts the whole module:** a context that fails one module type's bound loses
  every function, and the error names the context's type that fails the bound.
- **A module type in a `#[use_provider]` bound** stays as written: the macro does not rewrite it to
  the type's alias over `Self`, as it does in the other impl predicates. A generic module type's
  `#[bounds]` declare the associated type's bounds without an impl predicate, so its own parameters
  carry the bounds its derives need.
- **An unused parameter** fails with `E0392` on the inner item or `E0091` on the alias, naming a
  parameter the user did not write on the type, rather than with a message that names the missing
  `PhantomData`; see [Module types](#module-types).
- **A private module type that names `Self`,** directly or through another module type, needs
  `where Self: Sized` on each function whose signature names it, since the trait's methods do not
  assume `Self: Sized` and the inner item takes the context as a sized parameter (`E0277`, "the
  size for values of type `Self` cannot be known at compilation time"). A body that only builds or
  reads the type needs no bound, since it runs in the impl, where the context is sized. The
  catalog's [module type parameter mismatch](../../errors/lowering/module-type-parameters.md) shows
  the error.
- **Diagnostics name the inner items,** as `transfers_types::Amount<String, u64>`, where the
  author wrote `Amount<App>`.

## Known limitations

The first two follow from the inner module, which stands one level deeper than the author's:

- **A relative path in a type that captures.** A field `pub rate: super::Rate` looks in the author's
  module, and fails with `E0425` unless that module has an item of the name too. An attribute of the
  type, such as `#[derive(super::MyDerive)]`, fails with `E0433`, and a link to `super::Rate` in its
  doc comment does not resolve. The macro does not rewrite paths, which keeps its expansion easy to
  predict. Write `use super::Rate;` in the module, and then `Rate`, or start the path at
  `crate::`. A path in an attribute of the module, such as `#[uses(super::CanCheck)]`, is not
  affected.
- **A derive that replaces one of Rust's own.** After `use derive_more::Debug;` in the module,
  `#[derive(Debug)]` on a type that captures is ambiguous (`E0659`). The inner module gets the name
  from `use super::*`, and Rust does not let a macro from such an import hide one of its prelude.
  Write `#[derive(derive_more::Debug)]`. A derive with a name of its own, such as `Serialize`,
  works.
- **A CGP module named like an inner module.** `mod transfers` with a type that captures exports
  `transfers_types`, and a CGP module `transfers_types` beside it then fails with `E0659`. Rename
  one of them. A module by hand of that name compiles, and the parent's own name wins there, so an
  impl on a type of the first writes `transfers::transfers_types::Amount`.
- **A turbofish on a type that captures.** For a `pub struct Tagged<V>` with a `Currency` field,
  `Tagged::<u8> { .. }` in a function of the module fails with `E0107`,
  "struct takes 2 generic arguments but 1 generic argument was supplied". The path names the inner
  item, whose parameters over the abstract types stand before `V`, and rustc's help to write
  `Tagged::<u8, V>` does not apply. The macro does not fill these parameters in, since that would be
  a special case with a short way around it. Leave the turbofish out. Where nothing else fixes the
  argument, annotate the type, as `let tagged: Tagged<u8> = Tagged { .. };`.
- **Arguments of an alias that captures, in the body of another module type.** The alias's body
  takes the place of its name there, and the macro does not compare the arguments with the alias's
  parameters, which keeps it simple. A surplus argument is therefore dropped without an error, as in
  `One<u8, u16>` for `type One<X> = (Currency, X);`. A missing argument fails with `E0425` at the
  alias, on the parameter. So does a default that names an earlier parameter, as in
  `type Pair<X, Y = X> = (Currency, X, Y);`, where `Pair<u8>` would be correct Rust. Write every
  argument, as `Pair<u8, u8>`.

## Source

- Entry point: `cgp_module` in
  [crates/macros/cgp-macro-lib/src/cgp_module.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_module.rs),
  which parses the optional trait name and the module, then runs `item.preprocess()?.to_items()?`.
- Logic:
  [crates/macros/cgp-macro-core/src/types/cgp_module/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_module/):
  `item.rs` parses and lowers, `checks.rs` holds the rejections, `params.rs` infers the module
  types' parameters, `types.rs` emits the inner items and the aliases, `rewrite.rs` rewrites the
  module types by position, and `preprocessed.rs` emits the module and its re-export.
- Trait and impls:
  [crates/macros/cgp-macro-core/src/types/blanket_trait/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/blanket_trait/builder.rs),
  the builder `#[cgp_fn]` shares.
- Internal walkthrough (the pipeline and the AST stack):
  [implementation/entrypoints/cgp_module.md](../../implementation/entrypoints/cgp_module.md).
