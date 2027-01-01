# `#[cgp_type]`

`#[cgp_type]` turns a trait with one associated type into a component, so that each context chooses
the type in its wiring table. Such a type is an [abstract type](../../concepts/abstract-types.md).

## Purpose

The macro lets a wiring table name the type directly, as `type Scalar = f64;`, so you do not write a
provider for each type. It extends [`#[cgp_component]`](cgp_component.md) with a [short name for the
key](#the-key-and-its-short-name) and an impl of the provider trait for
[`UseType`](../providers/use_type.md).

Two other macros fit a trait that is more than a type. A trait with a method beside the type takes
[`#[cgp_component]`](cgp_component.md), and a getter can declare its return type in a
[`#[cgp_auto_getter]`](cgp_auto_getter.md) trait. [Naming a type
dependency](../../guides/naming-a-type-dependency.md) says when a type should be abstract.

## Examples

A context binds the type and checks it, and generic code names it:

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

#[cgp_fn]
#[use_type(HasScalarType.Scalar)]
pub fn same(&self, scalar: Scalar) -> (Scalar, Scalar) {
    (scalar, scalar)
}
```

The table names the key through its module, because it stands beside the trait. In another module,
import the short name and write [`type Scalar = f64;`](#the-key-and-its-short-name).

**The statement does not check the bound of the type.** A use of the type or a check does. With
`String` in place of `f64`, the `check_components!` block reports that `String: Copy` is not
satisfied. Without the block, the table compiles until something requires `App: HasScalarType`.

A context can also implement the trait directly, which suits a reader who is new to CGP:

```rust
impl HasScalarType for App {
    type Scalar = f64;
}
```

## Syntax

The macro takes a trait with exactly one associated type and no other item. The type can have
[bounds](#bounds), but [no parameters, no `where` clause, and no `?Sized`](#known-limitations).

**The names come from the associated type, and not from the trait:**

| Item | Name for `trait HasScalarType { type Scalar; }` |
| --- | --- |
| Provider trait | `ScalarTypeProvider` |
| Key | `ScalarTypeProviderComponent` |
| Module of the short name | `scalar_type_provider`, the provider trait in snake case |
| Short name of the key | `scalar_type_provider::Scalar` |

A key guessed from the trait, as `HasScalarTypeComponent`, does not exist (`E0425`).

The attribute takes the [arguments of `#[cgp_component]`](cgp_component.md#syntax-grammar), and the
provider's name can be left out. `#[cgp_type(ProvideScalar)]` renames the provider trait, and with
it the key and the module, `provide_scalar`. The argument `name:` renames the key alone. In a
module's name, a run of capitals counts as one word, so `HTTPClientTypeProvider` gives
`http_client_type_provider`.

The companion attributes of `#[cgp_component]` apply, such as [`#[prefix]`](../attributes/prefix.md)
and [`#[use_type]`](../attributes/use_type.md). [`#[derive_dyn]`](../attributes/derive_dyn.md) and
[`#[derive_dispatch]`](../attributes/derive_dispatch.md) are refused, since the trait has no method.

### The key and its short name

**The key has a short name, which is the name of the associated type.** A
[`type` statement](delegate_components.md#binding-an-abstract-type-with-type) names the key by it:

```rust
use crate::types::scalar_type_provider::Scalar;

delegate_components! {
    App {
        type Scalar = f64;
    }
}
```

Both names stand for one type, and a table takes either one wherever it takes a key. The macro
exports the full key beside the trait, and the short name only from its module.

**Import the short name only in the module that wires the context.** In other code, a bare `Scalar`
should mean the abstract type, which `#[use_type]` imports. Without the attribute, a short name in
scope makes `Scalar` the key, and the signature still compiles. A later error then says "expected
`ScalarTypeProviderComponent`".

**Do not accept the import of the short name in other code.** For an unknown `Scalar`, rust-analyzer
proposes it, and rustc does so for a key of the same crate. The path in the proposal,
`scalar_type_provider::Scalar`, has the module's name, which identifies the key.

A module that lists its exports has to list the short name's module too, as
`pub use types::{HasScalarType, ScalarTypeProviderComponent, scalar_type_provider};`.

### Names that clash

The names of the two modules that the macro writes beside the trait can clash with other items. The
public module is `scalar_type_provider`, and [the private one](#the-modules-of-the-key) is
`__has_scalar_type`. These cases fail, or need another import:

- **Another item called `scalar_type_provider`** beside the trait (`E0255`, or `E0252` for an
  import). Two provider traits such as `FooBar` and `Foo_Bar` give one module name as well. Rename
  the provider trait.
- **Two traits that differ in capitals alone,** as `HasHTTPType` and `HasHttpType` (`E0428`). Rename
  one trait.
- **A glob import of an outer module with a `#[cgp_type]` trait of the same name,** as
  `use super::*;` beside a second `HasScalarType` (`E0659`, "`__has_scalar_type` is ambiguous").
  Rename the trait, or import names one by one. Another provider name does not help, and you cannot
  apply the proposal of rustc to write `self::__has_scalar_type`. A glob of any other module or of
  another crate compiles.
- **A glob import that brings in another `scalar_type_provider`.** The trait compiles, and so does a
  statement with the path, `type scalar_type_provider::Scalar = f64;`. An import of the short name
  in the same module has to begin with `self::` (`E0659` without it).
- **A provider trait named after a keyword,** as `Move`. The macro refuses it with
  `` `Move` gives no module name; give the provider trait another name ``. For `Gen` in the 2024
  edition, rustc reports the keyword, and its proposal `r#Gen` does not work.

### Generic parameters

**A trait with type parameters has a type for each argument.** `open` lets a table choose them one
by one, and a plain statement binds one type for every argument:

```rust
#[cgp_type]
pub trait HasLabelType<Kind> {
    type Label;
}

delegate_components! {
    App {
        open label_type_provider::Label;

        type @label_type_provider::Label.u32 = String;
        type @label_type_provider::Label.u64 = u8;
    }
}
```

A `?Sized` parameter is accepted, and `open` then takes a type such as `str`. Lifetime parameters
are accepted too.

### Bounds

Every type that a context binds has to meet the bounds of the abstract type. A bound can name these
things, as for any associated type:

- **The type itself,** as `type Scalar: Mul<Output = Self::Scalar> + Clone;`.
- **The context,** as `type Runner: From<Self>;` on a trait with the supertrait `Sized`.
- **A supertrait's type,** as `type Price: Into<Self::Amount>;`.
- **An imported type,** as `type Price: Into<Amount>;` under `#[use_type(HasAmountType.Amount)]`.

The type can have the name of a trait in its bound, as `type Error: Error;`.

**Put a bound such as `Send` on the type, and not on the trait.** With `trait HasScalarType: Send`,
a context that wires the type [cannot name it in its own
fields](../../guides/abstract-types-in-fields.md).

## Expansion

The macro writes the items of [`#[cgp_component]`](cgp_component.md#expansion), puts the key into
modules, and adds two provider impls. The blanket impls forward the associated type. Each provider
impl comes with its [`IsProviderFor`](../traits/is_provider_for.md) impl.

### The modules of the key

These items stand in place of the key's struct:

```rust
mod __has_scalar_type {
    pub struct ScalarTypeProviderComponent;

    pub mod scalar_type_provider {
        pub type Scalar = super::ScalarTypeProviderComponent;
    }
}
pub use __has_scalar_type::ScalarTypeProviderComponent;
pub use __has_scalar_type::scalar_type_provider;

impl IsTypeComponent for scalar_type_provider::Scalar {}
```

Programs do not name the private module, but rustc can print it in the path of a key.
[`IsTypeComponent`](../traits/is_type_component.md) marks the key for the `type` statement. A key
with parameters gives them to the alias and to the marker, as
`pub type Value<Tag> = super::ValueTypeAtProviderComponent<Tag>;`.

The re-exports are `pub` whatever the visibility of the trait.

### The provider impls

**`UseType<T>` provides `T`.** A statement `type Scalar = f64;` wires the key to `UseType<f64>`:

```rust
impl<__Type__, __Context__> ScalarTypeProvider<__Context__> for UseType<__Type__>
where
    __Type__: Copy, // the bound of the associated type
{
    type Scalar = __Type__;
}
```

**`WithProvider<P>` provides the type that `P` has for the key,** so one
[`TypeProvider`](../components/has_type.md) serves many abstract types.
[`UseDelegatedType`](../providers/use_delegated_type.md) is such a provider:

```rust
impl<__Provider__, __Type__, __Context__> ScalarTypeProvider<__Context__>
    for WithProvider<__Provider__>
where
    __Type__: Copy,
    __Provider__: TypeProvider<__Context__, ScalarTypeProviderComponent, Type = __Type__>,
{
    type Scalar = __Type__;
}
```

## Known limitations

These types need [`#[cgp_component]`](cgp_component.md), with a provider written by hand in place of
`UseType`:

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
