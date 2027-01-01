# `#[cgp_type]`

`#[cgp_type]` defines an abstract-type component, a trait carrying a single associated type, by
extending [`#[cgp_component]`](cgp_component.md) and generating the extra constructs that let a
context choose the concrete type through wiring, most notably a [`UseType`](../providers/use_type.md)
blanket impl.

## Purpose

`#[cgp_type]` makes associated types swappable across contexts the same way `#[cgp_component]` makes
behavior swappable. An abstract type in CGP is just a trait with one associated type, such as
`trait HasScalarType { type Scalar; }`, that lets generic code refer to `Self::Scalar` without
committing to a concrete type. On its own such a trait is wired like any other component, but
choosing the concrete type would otherwise mean writing a provider impl by hand for every type you
want to plug in. `#[cgp_type]` removes that friction.

**The macro's value is the extra constructs it layers on top of the component expansion.** Every
abstract-type provider follows the same trivial shape ("the associated type *is* this concrete
type"), so `#[cgp_type]` can generate that shape once and for all as a
[`UseType`](../providers/use_type.md) blanket impl. A context then names the concrete type
directly in its wiring, as `type Scalar = f64;`, instead of defining a bespoke provider. This is
the same convenience relationship that `#[cgp_getter]` has to `UseField`: a general-purpose
provider parameterized by the thing the context wants to supply.

Direct implementation remains available and is often the clearest choice. An abstract type can
always be implemented straight on a concrete context through its consumer trait, which is barely
more verbose than wiring the type, and is the most transparent way to show that a CGP abstract
type is nothing more than a vanilla Rust trait with an associated type.

**Choose an abstract type deliberately.** A type that only flows through a field a provider reads
is better inferred with [`#[impl_generics]`](../attributes/impl_generics.md) on a `#[cgp_fn]`, which
declares and wires nothing; an abstract type is needed once the type must appear in a trait's own
signature, or once two traits must agree on it. A trait carrying a method beside the type it
produces is an ordinary [`#[cgp_component]`](cgp_component.md), and a type whose only job is to be a
getter's return type is shorter as an associated type on a
[`#[cgp_auto_getter]`](cgp_auto_getter.md) trait. [Naming a type
dependency](../../guides/naming-a-type-dependency.md) carries the full decision.

## Syntax

**The macro is applied to a trait that contains exactly one associated type and nothing else.** Any
other item count or kind fails with `type trait should contain exactly one associated type item`.
The associated type may carry bounds. It cannot be generic, have a `where` clause, or be `?Sized`,
as [Known limitations](#known-limitations) describes. The simplest form takes no argument:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar;
}
```

Like `#[cgp_component]`, the component needs a provider trait name, and **`#[cgp_type]` derives one
from the associated type's name**, not the trait's. The default provider name is the associated type
name with a `TypeProvider` suffix, so `Scalar` yields the provider `ScalarTypeProvider` and the
component name `ScalarTypeProviderComponent`. You can override it by passing a provider name, as
with `#[cgp_component]`:

```rust
#[cgp_type(ProvideScalar)]
pub trait HasScalarType {
    type Scalar;
}
```

**A wiring key guessed from the trait name does not exist.** `HasScalarType` yields
`ScalarTypeProviderComponent`, not `HasScalarTypeComponent`, so an entry naming the latter fails
with ``E0425: cannot find type `HasScalarTypeComponent` in this scope``.

### The key and its short name

**The key has a short name, which is the name of the associated type.** A wiring table binds the
type by it, in a
[`type` statement](delegate_components.md#binding-an-abstract-type-with-type):

```rust
use scalar_type_provider::Scalar;

delegate_components! {
    App {
        type Scalar = f64;
    }
}
```

The macro exports the full key, `ScalarTypeProviderComponent`, beside the trait. The short name is
not exported there. It stands in a public module beside the trait, which is called like the
provider trait in snake case:

| Provider trait | Module |
| --- | --- |
| `ScalarTypeProvider` | `scalar_type_provider` |
| `ProvideScalar`, from `#[cgp_type(ProvideScalar)]` | `provide_scalar` |
| `HTTPTypeProvider` | `http_type_provider` |
| `Http2TypeProvider` | `http2_type_provider` |

**Import the short name only in the module that wires the context.** Elsewhere, a bare `Scalar`
means the abstract type, which [`#[use_type]`](../attributes/use_type.md) imports. Where the short
name is in scope and the attribute is forgotten, `Scalar` is the key, and the signature compiles.
The error then comes where a value of the type is needed, as "expected
`ScalarTypeProviderComponent`". For an unknown `Scalar` in ordinary code, rust-analyzer's Quick
Fix offers to import the short name too, and rustc does for one of the same crate. The path that
they show has the module, as `scalar_type_provider::Scalar`.

A table in the trait's own module, or beside a type of the same name, needs no import. It names
the key through the module, as `type scalar_type_provider::Scalar = f64;`.

These names clash with the module, or give it no name:

| Input | Error |
| --- | --- |
| a module, a type, or an import beside the trait that is called like the module | `E0255`, or `E0252` for an import |
| two provider traits whose names give one module, as `FooBar` and `Foo_Bar` | `E0252` |
| two traits whose own names give one private module, as `HasHTTPType` and `HasHttpType` | `E0428` |
| a glob import of an outer module that has a `#[cgp_type]` trait of the same name | `E0659`, on the attribute |
| a provider trait whose module would be a keyword, as `Move` | `` `Move` gives no module name; give the provider trait another name `` |
| the provider trait `Gen`, since `gen` is a keyword of the 2024 edition | an error of rustc at the name. Its help, to write `r#Gen`, does not work |

Where the name of the public module clashes, rustc also proposes to write
`as other_scalar_type_provider` after the name of the type or of the provider. That is not valid
there: give one of the two items another name.

**A glob import clashes only where it brings in an outer module that has a trait of the same
name.** An example is `use super::*;` in a module that declares `HasScalarType` again, and a glob
of a module that re-exports the outer one clashes too. The error says that `__has_scalar_type` is
ambiguous, which is [the private module](#the-modules-of-the-key) of the key. Import the names
that you need one by one, or give the trait another name. Another provider name does not help.

The clash follows from a rule of Rust. An ordinary item hides a name that a glob brings in. An
item that a macro wrote does not hide it from an import, and the macro's re-exports are imports
through the private module. Only the module of the trait and those inside it see that module. A
glob of any other module, or of another crate, as `use cgp::core::error::*;`, therefore compiles.

**Name the key by its path where a glob brings in another public module of that name.** The
statement `type error_type_provider::Error = AppError;` compiles there, and so does an import from
`self::error_type_provider`. Without `self`, the import `use error_type_provider::Error;` is
ambiguous in the module of the trait (`E0659`).

**The trait may carry generic parameters**, handled exactly as `#[cgp_component]` handles them:
they follow the context in the provider trait, join the parameters of `IsProviderFor`, and extend
the `RedirectLookup` path, so a context chooses the type per parameter value through `open` or
[`#[derive_delegate]`](../attributes/derive_delegate.md).
`pub trait HasLabelType<Kind> { type Label; }` lets a context that declares `open Label;` bind
`type @Label.u32 = String;`. A `?Sized` parameter is accepted and threaded through every item, and
`open` takes an unsized type such as `str` as its key. The companion attributes of
`#[cgp_component]` apply unchanged, so [`#[prefix(...)]`](../attributes/prefix.md) registers the
abstract type into a namespace, as CGP's own [`HasErrorType`](../components/has_error_type.md)
does.

**A bound on the associated type is preserved everywhere the type appears in the expansion.** For
example, `type Scalar: Copy;` carries the `Copy` bound onto the generated provider trait and into the
`where` clauses of the generated provider impls. The bound may name what the bound of any associated
type may name:

- **the type itself,** as `type Scalar: Mul<Output = Self::Scalar> + Clone;`
- **the context,** as `type Runner: From<Self>;` on a trait with the supertrait `Sized`
- **a supertrait's type,** as `type Price: Into<Self::Amount>;` on a trait with the supertrait
  `HasAmountType`
- **an imported type,** as `type Price: Into<Amount>;` under
  [`#[use_type(HasAmountType.Amount)]`](../attributes/use_type.md)

The abstract type may also be named like the trait or a type in its bound, as `type Error: Error;`
with `std::error::Error` in scope.

**Put a bound such as `Send` on the type, and not on the trait.** With `trait HasScalarType: Send`,
a context that wires the type cannot name it in its own fields, as [the
concept](../../concepts/abstract-types.md#abstract-types-in-a-contexts-fields) shows.

## Syntax Grammar

The attribute argument of `#[cgp_type]` uses the same grammar as
[`#[cgp_component]`](cgp_component.md)'s `CgpComponentArgs`: a bare provider name or the keyed
`name`/`provider`/`context` form.

```ebnf
CgpTypeArgs -> CgpComponentArgs    // see #[cgp_component]
```

The only difference from `#[cgp_component]` is the default applied when `provider` is omitted:
instead of failing, the macro derives the provider name from the *associated type's* name with a
`TypeProvider` suffix (so `type Scalar;` yields `ScalarTypeProvider`). All other keys and their
defaults behave exactly as documented for `#[cgp_component]`.

## Expansion

`#[cgp_type]` expands to the full `#[cgp_component]` output for the trait, followed by two
abstract-type provider impls. The component part is exactly what `#[cgp_component(ScalarTypeProvider)]`
would produce for an associated-type trait:

- the consumer trait and the provider trait;
- the consumer and provider blanket impls;
- the `ScalarTypeProviderComponent` marker, in [modules of its own](#the-modules-of-the-key);
- the standard `UseContext` and `RedirectLookup` provider impls;
- one impl per [`#[derive_delegate]`](../attributes/derive_delegate.md) or
  [`#[prefix]`](../attributes/prefix.md) attribute, since the trait's companion attributes are
  collected exactly as `#[cgp_component]` collects them.

The one companion attribute the macro rejects is [`#[derive_dyn]`](../attributes/derive_dyn.md),
with
`` `#[derive_dyn]` does not apply to a `#[cgp_type]` trait, which declares an abstract type and no method to call through a dyn value ``.
[`#[derive_dispatch]`](../attributes/derive_dispatch.md) fails as well, through its own check of a
trait without methods:
`` `#[derive_dispatch]` needs at least one method, each with one `#[dispatch]` marker on its receiver or on one argument ``.

The difference from a behavioral component is that every blanket impl forwards the *associated type*
rather than a method; see [`#[cgp_component]`](cgp_component.md) for that core shape.

### The modules of the key

The key stands in a private module, and the short name in a public module inside it. The macro
exports the key and the public module beside the trait. For `HasScalarType`, it writes these items
in place of the marker struct:

```rust
mod __has_scalar_type {
    /// Component marker for [`HasScalarType`](super::HasScalarType).
    pub struct ScalarTypeProviderComponent;

    /// The short name of the key of [`HasScalarType`](super::HasScalarType), for a `type` statement.
    pub mod scalar_type_provider {
        /// The short name of [`ScalarTypeProviderComponent`](super::ScalarTypeProviderComponent), for a `type` statement.
        pub type Scalar = super::ScalarTypeProviderComponent;
    }
}
pub use __has_scalar_type::ScalarTypeProviderComponent;
pub use __has_scalar_type::scalar_type_provider;

impl IsTypeComponent for scalar_type_provider::Scalar {}
```

The private module is called like the trait, in snake case and after two underscores. Programs do
not name it. rustc can print it in the path of a key, such as where two keys have one name.

The short name is an alias, so both names are one type and serve in every place that takes a key.
[`IsTypeComponent`](../traits/is_type_component.md) marks the key as that of an abstract type,
which a `type` statement requires. A key with parameters gives them to the alias and to the
marker, as `pub type Value<Tag> = super::ValueTypeAtProviderComponent<Tag>;`.

The public module and the re-exports are public whatever the visibility of the trait. The modules
have the lint levels that the trait and its type set, such as `#[allow(non_camel_case_types)]`. A
module that lists its exports, as `pub use traits::{HasScalarType, ScalarTypeProviderComponent};`,
has to list `scalar_type_provider` too, so that users can import the short name.

### The provider impls

**The first extra construct is the [`UseType`](../providers/use_type.md) blanket impl, which is the
heart of `#[cgp_type]`.** It implements the provider trait for `UseType<__Type__>` by setting the
abstract associated type to the generic parameter `__Type__`. Starting from:

```rust
#[cgp_type]
pub trait HasScalarType {
    type Scalar;
}
```

the macro generates:

```rust
impl<__Type__, __Context__> ScalarTypeProvider<__Context__> for UseType<__Type__> {
    type Scalar = __Type__;
}
```

This says that `UseType<T>` is a provider that supplies `T` as the abstract type. The statement
`type Scalar = f64;` in a context's table wires the key to `UseType<f64>`. It therefore implements
`HasScalarType` for that context with `Scalar = f64`, with no bespoke provider needed. If the
associated type carries a bound, that bound is copied into the impl's `where` clause, so the
concrete type must satisfy it. There, `Self::Scalar` becomes `__Type__` and any other `Self` the
context, so `type Scalar: Mul<Output = Self::Scalar>` gives `__Type__: Mul<Output = __Type__>`.

**The second extra construct is a `WithProvider` impl**, which adapts the foundational
[`HasType`/`TypeProvider`](../components/has_type.md) machinery into this component. It implements the
provider trait for `WithProvider<__Provider__>` whenever `__Provider__` is a `TypeProvider` for the
component:

```rust
impl<__Provider__, __Type__, __Context__> ScalarTypeProvider<__Context__>
    for WithProvider<__Provider__>
where
    __Provider__: TypeProvider<__Context__, ScalarTypeProviderComponent, Type = __Type__>,
{
    type Scalar = __Type__;
}
```

The `HasType`/`TypeProvider` relationship this adapts is CGP's tag-indexed abstract-type component:
`HasType<Tag>` is the consumer trait, `TypeProvider` is its provider trait, and `UseType` is itself a
`TypeProvider`
(`impl<Context, Tag, Type> TypeProvider<Context, Tag> for UseType<Type> { type Type = Type; }`). The
`WithProvider` impl lets a `#[cgp_type]` component be backed by any `TypeProvider`, queried with the
component's own key as the tag, so a provider written once for `TypeProvider`, such as
`UseDelegatedType`, serves every named component through `WithProvider<P>`. `UseType<T>` satisfies a
named component through the generated `UseType` impl above, without the adapter.

As with the other macros, each generated provider impl is paired with a matching `IsProviderFor`
impl carrying the same bounds, and the desugarings above are the exact shape the macro emits.

## Examples

A complete use defines the abstract type, binds a concrete type with a `type` statement in
[`delegate_components!`](delegate_components.md), checks it with
[`check_components!`](check_components.md), and names the type in generic code. A CGP definition
imports it as a bare `Scalar` with [`#[use_type]`](../attributes/use_type.md) instead of a bound
by hand:

```rust
use cgp::prelude::*;

#[cgp_type]
pub trait HasScalarType {
    type Scalar: Copy;
}

pub struct App;

delegate_components! {
    App {
        type scalar_type_provider::Scalar = f64;
    }
}

check_components! {
    App {
        ScalarTypeProviderComponent,
    }
}

fn zero<Context>() -> Context::Scalar
where
    Context: HasScalarType,
    Context::Scalar: Default,
{
    Default::default()
}
```

`App` binds `Scalar` to `f64`. The table stands in the module of the trait here, so it names the
key through the key's own module. The statement means the same as the entry
`ScalarTypeProviderComponent: UseType<f64>`, and the generated `UseType` blanket impl makes `App`
implement `HasScalarType` with `Scalar = f64`. The `Copy` bound on the associated type sits in the
`UseType` impl's `where` clause, so it is enforced wherever `App: HasScalarType` is required, and
the `check_components!` block requires it at the wiring. Without the check,
`type scalar_type_provider::Scalar = String;` would compile until the first use, because wiring is
lazy; with it, the mistake is reported as `String: Copy` not being satisfied.

The abstract type can equally be implemented directly on a concrete context, bypassing both
`delegate_components!` and `UseType`:

```rust
impl HasScalarType for App {
    type Scalar = f64;
}
```

This direct form is only marginally longer than the wired form, and is the most approachable for
readers new to CGP, since it makes plain that an abstract-type component is an ordinary trait with
an associated type.

## Known limitations

The macro leaves these types out, and [`#[cgp_component]`](cgp_component.md) takes them, with a
provider written by hand in place of `UseType`:

- **An unsized type,** as `type Text: ?Sized`. The declaration fails with an `E0277`, "the size for
  values of type `__Type__` cannot be known at compilation time". `UseType<T>` and `TypeProvider`
  hold a sized type, and only a special case in the macro could leave out the impls that need one.
  An abstract type that a context sets to `String` or a box often serves as well.
- **A generic associated type, or one with a `where` clause,** as `type Ref<'a>;`. The macro rejects
  it with `generic associated type and where clause are not supported`. `UseType<T>` holds one type,
  and cannot give one for each argument.

```rust
#[cgp_component(TextTypeProvider)]
pub trait HasTextType {
    type Text: ?Sized;
}

#[cgp_impl(new UseStr)]
impl TextTypeProvider {
    type Text = str;
}
```
