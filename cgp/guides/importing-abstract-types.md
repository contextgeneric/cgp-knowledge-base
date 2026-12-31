# Importing abstract types

CGP abstracts over types with associated types on components, and this guide is about bringing such
a type into a definition as a plain alias rather than a supertrait plus a fully-qualified
`Self::Type` at every use.

It applies inside [`#[cgp_component]`](../reference/macros/cgp_component.md) definitions,
[`#[cgp_impl]`](../reference/macros/cgp_impl.md)/[`#[cgp_fn]`](../reference/macros/cgp_fn.md)
providers, and [`#[cgp_module]`](../reference/macros/cgp_module.md) modules alike, and is the
recommended form for the built-in error type as much as for a domain type.

## Import abstract types with `#[use_type]`

Bring an abstract type into a definition with [`#[use_type]`](../reference/attributes/use_type.md)
and write it as a bare alias, rather than declaring the owning trait as a supertrait and qualifying
every use as `Self::Type`. The attribute does both jobs at once: `#[use_type(HasScalarType.Scalar)]`
adds the trait as a supertrait (on a `#[cgp_component]`) or a `where` bound (on a
`#[cgp_impl]`/`#[cgp_fn]`), and rewrites each bare `Scalar` to `<Self as HasScalarType>::Scalar`.
This is the preferred form even for the built-in error type: the legacy component definition

```rust
#[cgp_component(Loader)]
pub trait CanLoad: HasErrorType {
    fn load(&self, path: &str) -> Result<String, Self::Error>;
}
```

becomes

```rust
#[cgp_component(Loader)]
#[use_type(HasErrorType.Error)]
pub trait CanLoad {
    fn load(&self, path: &str) -> Result<String, Error>;
}
```

One rule bounds the rewrite: it fires only on the bare identifier of an *imported* type. A
construct's own **local associated type always stays qualified as `Self::Assoc`**: a handler that
declares `type Output` writes `Self::Output`, never a bare `Output`, because `Output` is the trait's
own type rather than one imported from another trait. A mixed signature such as
`Result<Self::Output, Error>` is therefore exactly right: the local `Self::Output` stays qualified
while the imported foreign `Error` is written bare.

When a definition imports types from several traits, combine them into one `#[use_type]` attribute
by separating the trait paths with commas, as in
`#[use_type(HasUserIdType.UserId, HasCurrencyType.Currency, HasErrorType.Error)]`, rather than
stacking one attribute per trait; the combined form reads as a single import list. Several types
from one trait use a braced list (`#[use_type(HasFooType.{Foo, Bar})]`).

## Leave the short name of a key to the wiring

Never import the abstract type from the module of its key. `#[cgp_type]` writes a module such as
`error_type_provider`, which holds [a short name for the
key](../reference/macros/cgp_type.md#the-key-and-its-short-name). That name exists for the `type`
statement of a wiring table, and a signature takes it for a type as well:

```rust
use cgp::core::error::error_type_provider::Error; // the key, and not the abstract type

#[cgp_component(Loader)]
pub trait CanLoad {
    fn load(&self, path: &str) -> Result<String, Error>;
}
```

This trait compiles. Its method returns `ErrorTypeProviderComponent` as the error, so a provider
with the right import then fails with an `E0053`, "expected `ErrorTypeProviderComponent`, found
associated type". rust-analyzer's Quick Fix offers this import for an unknown `Error`, beside the
types of the standard library, and rustc offers the short name of a key from the same crate. The
path shows the module's name, which identifies the key. Add `#[use_type(HasErrorType.Error)]`
instead, and import the short name only in the module that wires the context.

## Import a foreign abstract type with `in Context`

Prefer `#[use_type]` even when the abstract type lives on *another* type rather than on `Self`, such
as a type named by a generic parameter. Add a trailing `in Context` clause: it rewrites the bare
alias to `<Context as Trait>::Assoc` and adds `Context: Trait` as a bound, so you write neither the
bound nor the qualified path by hand. This is the recommended form for a getter or method that reads
a type off a parameter. The verbose form

```rust
#[cgp_auto_getter]
pub trait HasLoggedInUser<App>
where
    App: HasUserIdType,
{
    fn logged_in_user(&self) -> &Option<App::UserId>;
}
```

becomes

```rust
#[cgp_auto_getter]
#[use_type(HasUserIdType.UserId in App)]
pub trait HasLoggedInUser<App> {
    fn logged_in_user(&self) -> &Option<UserId>;
}
```

The `in App` clause supplies `App: HasUserIdType` on the generated trait, so the plain unbounded
`<App>` parameter is enough, and the signature names the bare `UserId` instead of `App::UserId`. The
same clause works on `#[cgp_fn]` and `#[cgp_impl]`, and it composes: an `in Context` may itself
point at another imported alias to chain through several hops. The written order of such chained
imports does not matter; only a cycle, where two contexts resolve through each other, has no valid
order, and the macro rejects it with an error that names the aliases in it.

A getter trait such as this one is needed only where an implicit argument cannot read the field, as
[reading context fields](reading-context-fields.md#keep-getter-traits-for-the-other-reads)
describes.

## Pinning an abstract type to a concrete one

On a `#[cgp_impl]` or `#[cgp_fn]`, `#[use_type]` also *pins* an abstract type to a concrete one with
the equality form `{Assoc = Type}`, which is the replacement for a hand-written
`where Self: HasXType<Assoc = Concrete>` clause. Writing
`#[use_type(HasErrorType.{Error = AppError})]` emits `Self: HasErrorType<Error = AppError>` (and
rewrites any bare `Error`), so a provider fixed to a concrete error type moves that pin out of its
`where` clause and into the import. The right-hand side is substituted too, so an imported alias is
grounded wherever it appears in it. Naming another alias outright *unifies* two abstract types
(`#[use_type(HasPasswordType.Password, HasHashedPasswordType.{HashedPassword = Password})]` emits
`Self: HasHashedPasswordType<HashedPassword = <Self as HasPasswordType>::Password>`), while an alias
*inside* the type is grounded in place, so
`#[use_type(HasDbType.Db, HasTransactionType.{Transaction = Tx<Db>})]` emits
`Self: HasTransactionType<Transaction = Tx<<Self as HasDbType>::Db>>`. That second form is how a pin
expresses "a transaction of *this* database" without naming a concrete engine. `#[cgp_component]`
rejects the equality form with
`Type equality constraints cannot be used in component trait definition`, since a trait definition
has no impl to carry it.

Two pins are still written by hand:

- **On a trait that you do not import from,** such as `Iterator`. Write
  `#[uses(Iterator<Item = u8>)]`, or the same bound in a `where` clause.
- **On a component's own trait,** when every provider and caller should see the concrete type. Write
  the supertrait, as `pub trait CanLoad: HasErrorType<Error = AppError>`.

## Re-import a type that arrives through a supertrait

Import an abstract type with `#[use_type]` even when it already reaches the implementation through
the supertrait of a trait you pulled in with [`#[uses]`](declaring-dependencies.md). `#[uses]`
bounds only the generated impl, so the type is reachable in the body but not in a signature the
generated trait declares. When `CanCreateFoo` carries `HasFooType` as a supertrait, write:

```rust
#[cgp_fn]
#[uses(CanCreateFoo)]
#[use_type(HasFooType.Foo)]
fn bar(&self) -> Foo {
    self.create_foo()
}
```

Leaning on the transitive supertrait instead does not compile. In this `#[cgp_fn]`, the generated
`Bar` trait has no `HasFooType` supertrait, so its signature cannot name the type:

```rust
#[cgp_fn]
#[uses(CanCreateFoo)]
fn bar(&self) -> Self::Foo {  // error[E0220]: associated type `Foo` not found for `Self`
    self.create_foo()
}
```

The `#[use_type(HasFooType.Foo)]` import adds `HasFooType` to the generated trait and rewrites the
bare `Foo` throughout. `#[uses]` then declares the *trait* dependency and `#[use_type]` the *type*
dependency, and naming both states each where a reader can see it.

When a supertrait has no associated type to import, as with a plain method trait like `HasName`, add
it with [`#[extend]`](method-supertraits.md) rather than `#[use_type]`. Use `#[use_type]` when the
signature names the trait's associated type; use `#[extend]` when it only calls the trait's methods.

## Import a module type, plain or open

A [`#[cgp_module]`](../reference/macros/cgp_module.md) exports its public types as associated types
of its trait, and `#[use_type]` imports them as it imports any abstract type. Choose the form by
what the consumer does with the type:

- **Plain, `#[use_type(Transfers.Amount)]`,** when the consumer only passes the type to the module's
  functions and reads it through them. The type stays opaque, so the consumer depends on the
  module's interface alone, and clones it only through a [`#[bounds]`](../reference/attributes/bounds.md)
  the module declares or a bound it writes itself.
- **Open, `#[use_type(Transfers.{open Amount})]`,** when the consumer builds the struct with a
  literal, matches it, or reads its fields. The import pins the type to the module's alias, so the
  struct is the consumer's to use, and the consumer imports the alias beside the trait.

Without an open import, a consumer that needs the struct writes the pin by hand and turbofishes
every literal:

```rust
#[cgp_fn]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity, Transfers.{Amount = Amount<Self>})]
pub fn new_amount(&self, currency: Currency, quantity: Quantity) -> Amount {
    Amount::<Self> { currency, quantity }
}
```

The open import says the same in one word, and the literal reads as the struct it builds:

```rust
#[cgp_fn]
#[use_type(HasCurrencyType.Currency, HasQuantityType.Quantity, Transfers.{open Amount})]
pub fn new_amount(&self, currency: Currency, quantity: Quantity) -> Amount {
    Amount { currency, quantity }
}
```

A module with [`#[generics]`](../reference/attributes/generics.md) is opened through the trait's
instantiation, as `Tags<u8>.{open Tag}`, which pins `Tag<Self, u8>`, and a module type with type
parameters of its own through one instance, as `Tags<u8>.{open Tagged<V>}`; the [reference on open
imports](../reference/attributes/use_type_open.md) lists the forms that are rewritten and the ones
that are not.

## Related guides

- [Method supertraits](method-supertraits.md): the companion for a supertrait that contributes
  methods rather than a type.
- [Declaring dependencies](declaring-dependencies.md): where an abstract-type pin moves *from* (a
  `#[uses]` or hand-written `where`).
- [Guides summary](README.md#summary): the cheat-sheet across all the guides, with the
  local-associated-type exception restated among the other still-explicit cases.
