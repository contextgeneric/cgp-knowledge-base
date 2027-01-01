# `#[use_type]`

`#[use_type]` imports an abstract type into a CGP definition: the definition writes the bare name,
such as `Scalar`, and the macro puts the qualified `<Self as HasScalarType>::Scalar` in its place
and adds the trait as a supertrait or bound.

## Purpose

An abstract type lives on a trait of its own, and Rust wants each use of it written as
`<Self as HasScalarType>::Scalar`. The attribute declares the type once, as
`#[use_type(HasScalarType.Scalar)]`, and the rest of the definition reads as if `Scalar` were an
ordinary type. It is the recommended way to use an abstract type, as
[importing abstract types](../../guides/importing-abstract-types.md) shows. The trait itself usually
comes from [`#[cgp_type]`](../macros/cgp_type.md), and a context sets the type with a [`type`
statement](../macros/delegate_components.md#binding-an-abstract-type-with-type).

Two other attributes fit better in these cases:

- **[`#[extend]`](extend.md)** adds a supertrait whose methods the definition uses, without a type
  to import.
- **[`#[impl_generics]`](impl_generics.md)** gives a `#[cgp_fn]` a type that only flows through the
  fields that it reads. Nothing is declared or wired then. Import an abstract type once a signature
  names the type, or once two traits have to agree on it, as
  [naming a type dependency](../../guides/naming-a-type-dependency.md) explains.

## Syntax

The argument names a trait, then a `.`, then one or more of the trait's associated types:

```rust
#[use_type(HasScalarType.Scalar)]
```

The separator is `.` and not `::`, so the trait can be a path or have generic arguments. One import
can combine these features:

- **A trait by its path, or with arguments.** `errors::HasErrorType.Error` imports without bringing
  the trait into scope, and `HasFooType<X>.Foo` imports from one instance of a generic trait. An
  argument may be the name of another import, as [Grounding and order](#grounding-and-order)
  describes.
- **A list with renames.** `HasFooType.{Foo, Bar as Baz}` imports `Foo` under its own name and `Bar`
  as `Baz`. A rename also imports one type from two instances:
  `HasFooType<X>.{Foo as FooX}, HasFooType<Y>.{Foo as FooY}`.
- **An equality pin.** `HasScalarType.{Scalar = f64}` imports `Scalar` and fixes it, as
  [Equality pins](#equality-pins) describes.
- **A foreign context.** `HasScalarType.Scalar in Types` takes the type from `Types`, usually a
  generic parameter, and not from `Self`. The clause covers the whole list before it, as in
  `HasFooType.{Foo, Bar} in Types`.
- **An open import.** `Transfers.{open Amount}` imports a type of a
  [`#[cgp_module]`](../macros/cgp_module.md), whose struct the definition can then build and read.
  [Open imports](use_type_open.md) have a document of their own.

Write the imports from several traits in one attribute, separated by commas, as in
`#[use_type(HasUserIdType.UserId, HasErrorType.Error)]`. Several attributes mean the same as one
with all their imports.

### Hosts

The attribute stands beside the macro of the definition. A trait definition has no impl to carry a
pin, so the macros on traits take a plain import alone:

| Host | Plain | Pin | Open |
| --- | --- | --- | --- |
| [`#[cgp_fn]`](../macros/cgp_fn.md), [`#[cgp_impl]`](../macros/cgp_impl.md) | yes | yes | yes |
| [`#[cgp_module]`](../macros/cgp_module.md), for every item of the module | yes | yes | yes |
| [`#[cgp_builder]`](../macros/cgp_builder.md) | yes | yes | yes |
| [`#[cgp_component]`](../macros/cgp_component.md), [`#[cgp_type]`](../macros/cgp_type.md) | yes | no | no |
| [`#[cgp_getter]`](../macros/cgp_getter.md), [`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md) | yes | no | no |

The last two rows reject a pin with
`Type equality constraints cannot be used in component trait definition`, and an open import with
`Open imports cannot be used in component trait definition`.

### Names

Each name may be imported once, whether in one list or in several attributes. A second import of it
fails with `Multiple abstract types cannot share the same identifier or alias`. Rename one of them
with `as`.

Do not import a name that the definition also declares, as [Known limitations](#known-limitations)
describes.

## Syntax Grammar

The grammar covers the tokens inside `#[use_type(...)]`, a comma-separated list of imports:

```ebnf
UseTypeArgs  -> UseTypeSpec ( `,` UseTypeSpec )* `,`?

UseTypeSpec  -> TraitPath `.` TypeItems ( `in` ContextPath )?

ContextPath  -> TypePath
TraitPath    -> TypePath

TypeItems    -> UseTypeIdent
              | `{` ( UseTypeIdent ( `,` UseTypeIdent )* `,`? )? `}`

UseTypeIdent -> `open` IDENTIFIER GenericArgs? ( `as` IDENTIFIER )?
              | IDENTIFIER ( `as` IDENTIFIER )? ( `=` Type )?
```

The last segment of `ContextPath` and `TraitPath` may have generic arguments. Without
`in ContextPath`, the context is `Self`. `open` is a keyword only when another identifier follows
it, so a type named `open` stays a plain import. `GenericArgs` holds lifetimes, types, and consts,
and no binding or bound. An empty list imports no name, and still adds the trait's bound.

## Expansion

The macro resolves the imports that name one another, replaces every bare name, and adds the bounds.
Given this function:

```rust
pub trait HasScalarType {
    type Scalar: Copy + Mul<Output = Self::Scalar>;
}

#[cgp_fn]
#[use_type(HasScalarType.Scalar)]
pub fn rectangle_area(
    &self,
    #[implicit] width: Scalar,
    #[implicit] height: Scalar,
) -> Scalar {
    width * height
}
```

the trait gains a supertrait, the impl gains a bound, and each `Scalar` is qualified:

```rust
pub trait RectangleArea: HasScalarType {
    fn rectangle_area(&self) -> <Self as HasScalarType>::Scalar;
}

impl<__Context__> RectangleArea for __Context__
where
    CopyField: ValueGetter<Self, Symbol!("width"), Value = <Self as HasScalarType>::Scalar>,
    CopyField: ValueGetter<Self, Symbol!("height"), Value = <Self as HasScalarType>::Scalar>,
    Self: HasScalarType,
{
    fn rectangle_area(&self) -> <Self as HasScalarType>::Scalar {
        let width: <Self as HasScalarType>::Scalar =
            <CopyField as ValueGetter<Self, Symbol!("width")>>::get_value(
                self,
                PhantomData,
            );
        let height: <Self as HasScalarType>::Scalar =
            <CopyField as ValueGetter<Self, Symbol!("height")>>::get_value(
                self,
                PhantomData,
            );
        width * height
    }
}
```

On `#[cgp_component]`, the trait gains the supertrait in the same way before the component is
generated. On `#[cgp_impl]`, the impl gains the bound.

The import reaches the companion attributes too, whatever their order: `#[uses(Into<Scalar>)]`, the
bounds of implicit arguments, and `#[use_provider]` bounds may all name `Scalar`.
[`#[handle_error]`](handle_error.md) and [`#[handle_log]`](handle_log.md) rewrite the body first,
and the calls that they generate may name an import as well.

### What is rewritten

The position of the name decides whether it means the abstract type:

| Position | Example | Rewritten |
| --- | --- | --- |
| a type, at any depth | `Vec<Scalar>`, `let x: Scalar`, `where Scalar: Copy` | yes |
| an argument of the provider trait in a header | `impl FooProvider<Error>` | yes |
| the qualifier of an expression | `Scalar::default()`, `Scalar::MAX` | yes |
| the qualifier of a type | `Pool::Conn` | no: write `<Pool as IsPool>::Conn` |
| alone as an expression | `let x = Scalar;` | no: it names a value, such as a unit struct |
| the name of a trait | `Foo.Bar` beside an imported `Foo` | no: an abstract type is no trait |
| the body of a macro call | `vec![Scalar::default()]`, `Product![Scalar]` | no: write `<Self as HasScalarType>::Scalar` |

[Known limitations](#known-limitations) has the reasons for the forms that have to be written
another way.

**A definition's own associated type is not imported.** A trait or provider with its own
`type Output` writes `Self::Output`. A signature such as `Result<Self::Output, Error>` is therefore
right: `Error` is imported, and `Output` is not.

### A foreign context

With `in Types`, the bound is on `Types`, and not on `Self`. It goes on the generated trait as well
as on the impl, since the signatures of the trait name `<Types as HasScalarType>::Scalar`:

```rust
#[cgp_fn]
#[use_type(HasScalarType.Scalar in Types)]
pub fn rectangle_area<Types>(
    &self,
    #[implicit] width: Scalar,
    #[implicit] height: Scalar,
) -> Scalar {
    width * height
}
```

The author writes `<Types>` without a bound, and the trait becomes:

```rust
pub trait RectangleArea<Types>
where
    Types: HasScalarType,
{
    fn rectangle_area(&self) -> <Types as HasScalarType>::Scalar;
}
```

**A generic caller has to repeat the bound,** as
`fn total<Context: RectangleArea<Types>, Types: HasScalarType>(…)`. Rust implies only the
supertraits of a trait. Without the bound, the caller fails with an `E0277`, "the trait bound
`Types: HasScalarType` is not satisfied".

### Equality pins

A pin joins the bound on the impl: `HasScalarType.{Scalar = f64}` gives
`Self: HasScalarType<Scalar = f64>`. The generated trait of a `#[cgp_fn]` keeps the plain
supertrait. On a generic trait, the pin joins the arguments, so `HasFooType<u8>.{Foo = u32}` gives
`Self: HasFooType<u8, Foo = u32>`.

The right side is rewritten as well, so a pin can relate two abstract types:

- **It names another import:** `HasBarType.{Bar as Baz = Foo}, HasFooType.Foo` gives
  `Self: HasBarType<Bar = <Self as HasFooType>::Foo>`.
- **It mentions another import:** `HasDbType.Db, HasTransactionType.{Transaction = Tx<Db>}` gives
  `Self: HasTransactionType<Transaction = Tx<<Self as HasDbType>::Db>>`.

The pinned name itself is not rewritten there. `{Foo = Foo}` therefore pins the type to an item
named `Foo` in scope, such as a struct, and fails with an `E0425` without one.

### Grounding and order

An import may use another one in its context, in the arguments of its trait, and in its pin. The
macro resolves each import against those that it depends on:

- `HasDbType.Db, HasPoolType<Db>.Pool` takes `Pool` from `HasPoolType<<Self as HasDbType>::Db>`.
- `HasTypes.Types, HasScalarType.Scalar in Types` takes `Scalar` from `<Self as HasTypes>::Types`.

**The order in which the imports are written does not matter,** also across a chain and across
several attributes. It decides only the order of the generated bounds.

Contexts and arguments that depend on each other in a cycle have no order, as in
`HasA.A in B, HasB.B in A`. The macro rejects them, with the caret on the name that closes the
cycle:
``cannot ground `#[use_type]` imports: they resolve through one another in a cycle `B` -> `A` -> `B` ``.

## Examples

One abstract `Scalar` serves a component and its provider, and neither writes `Self::`:

```rust
use cgp::prelude::*;
use core::ops::Mul;

#[cgp_type]
pub trait HasScalarType {
    type Scalar: Copy + Mul<Output = Self::Scalar>;
}

#[cgp_component(AreaCalculator)]
#[use_type(HasScalarType.Scalar)]
pub trait CanCalculateArea {
    fn area(&self) -> Scalar;
}

#[cgp_impl(new RectangleAreaCalculator)]
#[use_type(HasScalarType.Scalar)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: Scalar, #[implicit] height: Scalar) -> Scalar {
        width * height
    }
}
```

A context supplies the type and the fields:

```rust
#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

delegate_components! {
    Rectangle {
        type scalar_type_provider::Scalar = f64;

        AreaCalculatorComponent: RectangleAreaCalculator,
    }
}
```

## Known limitations

- **A name inside a macro call is not rewritten.** `vec![Scalar::default()]` and
  `format!("{}", Scalar::default())` fail with an `E0433`, and `Product![Scalar]`, `Sum![…]`,
  [`Struct! { … }`](../macros/struct.md), and [`Enum! { … }`](../macros/enum.md) with an `E0425`,
  "cannot find type". The body of a macro is only tokens, which do not show whether a name is a
  type: in `Enum! { Error(Error) }`, the first `Error` is a variant. A rewrite would need a rule for
  each macro. Compute the value outside the call, or write `<Self as HasScalarType>::Scalar` in it.
- **An import cannot qualify another associated type.** `Pool::Conn` as a type fails with an
  `E0433`, although `Pool` is imported. Rust takes the short form only on `Self` and on a type
  parameter, and the macro does not know which trait has `Conn`. Write `<Pool as IsPool>::Conn`, or
  import that type too, as `HasPoolType.Pool, IsPool.Conn in Pool`.
- **Two pins cannot name each other.** `HasFooType.{Foo = Bar}, HasBarType.{Bar = Foo}` fails with
  an `E0275`, "overflow evaluating the requirement". The macro emits both bounds, since only the
  compiler knows whether it can use them. One pin says the same, as in
  `HasFooType.{Foo = Bar}, HasBarType.Bar`.
- **An import replaces a generic parameter or a local type of the same name.** The substitution goes
  by the name alone, so the declared name is never used. The attribute
  [`#[handle_error]`](handle_error.md) imports `Error` in the same way. In a trait, this gives no
  error:

  ```rust
  #[cgp_component(Reporter)]
  #[use_type(HasErrorType.Error)]
  pub trait CanReport<Error> {
      fn report(&self, error: Error); // takes the context's error, and not the parameter
  }
  ```

  On a `#[cgp_fn]`, the unused parameter fails with `E0207`. A parameter of a provider's method
  fails with `E0053`, and a type that the body declares with a mismatch (`E0308`). Give the
  parameter or the type another name, or import the abstract type under one, as
  `#[use_type(HasErrorType.{Error as ContextError})]`. The macro does not compare the names, since
  the check would have to read every parameter list and every type that a body declares.
