# `#[cgp_fn]`

`#[cgp_fn]` turns a function into a trait with one blanket implementation. Every context that
meets the function's dependencies then has the function as a method, without any wiring.

## Purpose

The macro writes the trait and the generic impl of an operation that has one definition. The
function names the fields and the traits that it needs, and the macro turns them into bounds of
the impl, where callers do not see them.

```rust
use cgp::prelude::*;

#[cgp_fn]
pub fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}

#[cgp_fn]
#[uses(RectangleArea)]
pub fn scaled_rectangle_area(&self, #[implicit] scale_factor: f64) -> f64 {
    self.rectangle_area() * scale_factor * scale_factor
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
    pub scale_factor: f64,
}

fn report(rectangle: &Rectangle) {
    println!("area = {}", rectangle.rectangle_area());
    println!("scaled area = {}", rectangle.scaled_rectangle_area());
}
```

The first function reads two fields of the context through
[`#[implicit]`](../attributes/implicit.md) arguments. The second builds on the first, whose trait
it names in [`#[uses]`](../attributes/uses.md). `Rectangle` is a value context that has the
fields, so it has both methods.

A function is the right start for an operation, and these constructs take over where it ends:

| Need | Construct |
| --- | --- |
| several implementations, one of which each context chooses | [`#[cgp_component]`](cgp_component.md), whose consumer trait can keep the name and the method, so that no call changes |
| a trait whose bounds its callers may use too, or an alias for several traits | [`#[blanket_trait]`](blanket_trait.md) |
| functions that share concrete types, or a method with parameters of its own | [`#[cgp_module]`](cgp_module.md) |
| a function whose value goes into a field of a record that is being built | [`#[builder]`](../attributes/builder.md) on the function |

## Syntax

The attribute stands on a free function. The function's name becomes the method's name, and gives
the trait its name in PascalCase. An argument of the attribute names the trait instead:

```rust
#[cgp_fn(CanCalculateRectangleArea)]
pub fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}
```

- **Visibility:** the trait takes the function's. A private `fn` gives a trait that only its own
  module can name.
- **Receiver:** the function takes `&self`, `&mut self`, another form of `self`, or none. Without
  a receiver it becomes an associated function, called as `App::function()`, which uses the types
  and traits of the context. A read from the context needs
  [a reference to it](../attributes/implicit.md#rules).
- **Arguments:** each `#[implicit]` argument leaves the signature. The others may have any
  pattern, as `mut steps: u32` or `(base, extra): (u32, u32)`. The trait declares the method
  without the pattern, since Rust allows none there.
- **Qualifiers:** `async` and `unsafe` go on the method. An `async fn` in a `pub` trait gets
  Rust's lint `async_fn_in_trait`, which [`#[async_trait]`](async_trait.md) below `#[cgp_fn]`
  allows. A `const fn` fails, since a trait cannot have one (`E0379`).

### The trait's name

The macro does not look for a name that the module already uses, so name the trait yourself in
these cases:

- **A trait of Rust's prelude:** `fn send`, `fn clone`, or `fn drop` declares a trait `Send`,
  `Clone`, or `Drop`, which hides Rust's in that module. A bound `T: Send` below it then means the
  new trait, often without an error. Write `#[cgp_fn(CanSend)]`.
- **A type or a trait of the same name,** which fails with an `E0428`, or with an `E0255` when the
  module imports it.
- **A generic parameter of the function:** `fn scalar<Scalar>` fails with an `E0404` on the
  function's name, since the parameter hides the trait inside the impl.

### Generics and bounds

The place of a parameter or a bound decides who sees it:

| Written | Goes on |
| --- | --- |
| a parameter of the function, with its inline bounds, as `<T: Display>` | the trait and the impl |
| the function's `where` clause | the impl alone |
| [`#[extend_where(...)]`](../attributes/extend_where.md) | the trait and the impl |
| [`#[impl_generics(...)]`](../attributes/impl_generics.md) | the impl alone |

So this function gives a trait `RectangleArea<Scalar>`, and the bound on `Scalar` stays hidden
from everyone who names it:

```rust
#[cgp_fn]
pub fn rectangle_area<Scalar>(
    &self,
    #[implicit] width: Scalar,
    #[implicit] height: Scalar,
) -> Scalar
where
    Scalar: Mul<Output = Scalar>,
{
    width * height
}
```

A parameter on the trait has to be repeated by every caller that is generic over the context. For
a type that the body needs and no caller chooses, `#[impl_generics]` or an abstract type is
better, as [naming a type dependency](../../guides/naming-a-type-dependency.md) explains.

### Companion attributes

These attributes stand below `#[cgp_fn]`, in any order:

| Attribute | Effect |
| --- | --- |
| [`#[uses(...)]`](../attributes/uses.md) | a hidden bound on the context |
| [`#[extend(...)]`](../attributes/extend.md) | a supertrait, which callers may use |
| [`#[extend_where(...)]`](../attributes/extend_where.md) | a `where` predicate on the trait |
| [`#[impl_generics(...)]`](../attributes/impl_generics.md) | a parameter of the impl alone |
| [`#[use_type(...)]`](../attributes/use_type.md) | an abstract type under a short name |
| [`#[use_provider(...)]`](../attributes/use_provider.md) | a bound on an inner provider |
| [`#[handle_error]`](../attributes/handle_error.md) | the abstract `Error`, and the magic methods that raise and wrap one |
| [`#[handle_log]`](../attributes/handle_log.md) | the magic macros that log |
| [`#[builder(...)]`](../attributes/builder.md) | a builder step beside the trait |

The last three may each appear once. The others take a list, and may be repeated. `#[use_builder]`
and `#[finalize]` are refused, since they belong to [`#[cgp_builder]`](cgp_builder.md).

A doc comment goes on the trait's method. Every other attribute is copied onto the trait and the
impl, as `#[allow(...)]` and `#[async_trait]` need it. For some attributes of a function, that is
[the wrong place](#known-issues).

## Syntax Grammar

The argument of `#[cgp_fn]` is an optional name for the trait:

```ebnf
CgpFnArgs -> TraitName?

TraitName -> IDENTIFIER
```

Without it, the trait has the function's name in PascalCase. A raw name loses its `r#` first, so
`r#type` gives `Type`. A name that gives none, such as `_2d`, fails with
`` `_2d` gives no name in PascalCase; name the trait in the attribute, as `#[cgp_fn(Name)]` ``.

## Expansion

The macro emits the trait and a blanket impl, and with `#[builder]` also the trait and the impl of
the step. The function `scaled_rectangle_area` becomes:

```rust
/// The trait for the `scaled_rectangle_area` operation.
pub trait ScaledRectangleArea {
    /// The `scaled_rectangle_area` operation.
    fn scaled_rectangle_area(&self) -> f64;
}

impl<__Context__> ScaledRectangleArea for __Context__
where
    Self: RectangleArea,
    CopyField: ValueGetter<Self, Symbol!("scale_factor"), Value = f64>,
{
    fn scaled_rectangle_area(&self) -> f64 {
        let scale_factor: f64 =
            <CopyField as ValueGetter<Self, Symbol!("scale_factor")>>::get_value(
                self,
                PhantomData,
            );

        self.rectangle_area() * scale_factor * scale_factor
    }
}
```

The parameter for the context is `__Context__`, as in the other macros, and the bounds name it as
`Self`. The parameters of the function follow it, and then those of `#[impl_generics]`.

The impl's `where` clause has this order, which helps when reading an expansion:

1. the function's own `where` clause
2. one `Self` predicate with the bounds of `#[extend]` and then of `#[uses]`
3. the predicates of `#[extend_where]`
4. one `Self` predicate for `#[handle_error]`, and one for `#[handle_log]`, with the bounds that
   the calls in the body need
5. the bounds of the implicit arguments: those on the context, and then those on the type of each
   [source](../attributes/implicit.md#sources)
6. the predicates of `#[use_type]`, and then those of `#[use_provider]`

## Known issues

- **Some attributes of a function do not reach its method.** Severity: medium. Confidence:
  confirmed. The macro copies them onto the trait and the impl. `#[inline]` and `#[track_caller]`
  then fail with "attribute cannot be used on traits". `#[must_use]` and `#[cold]` have no effect
  and give a warning. `#[deprecated]` marks the trait, which warns at the generated impl too, and
  `#[expect(...)]` is reported as unfulfilled. Each should go on the method, or on the impl for a
  lint. `#[inline]`, `#[cold]`, and `#[track_caller]` work on a plain function that the body
  calls, and on a function of a [`#[cgp_module]`](cgp_module.md).
  `PreprocessedItemCgpFn::to_builder` places the attributes.

## Known limitations

- **A function's parameter belongs to the trait, and not to the method.** A caller with the bound
  `C: Show<u8>` can call `show` with a `u8` alone, and `context.show::<u8>(1)` fails with an
  `E0107`. A lifetime of the function is a parameter of the trait too, so a bound on `fn pick<'a>`
  is `C: for<'a> Pick<'a>`. The macro leaves parameters of the method out as an advanced case. For
  a type that each call chooses, write the argument as `value: impl Display`, or put the function
  into a [`#[cgp_module]`](cgp_module.md), which keeps the parameters of a function on its method.
