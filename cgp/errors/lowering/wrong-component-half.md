# Wrong component half

A CGP definition names one half of a component where the other half belongs, or applies
`#[cgp_impl]` to a trait with no provider half, so the macro gives a trait the wrong number of
arguments and the compiler reports an `E0107` arity error about the generated code.

## What triggers it

This class is a *lowering* failure in how a definition refers to a component. A component has two
halves, described in [consumer and provider traits](../../concepts/consumer-and-provider-traits.md):
the consumer trait `CanCalculateArea` that callers use and a context implements, and the provider
trait `AreaCalculator<Context>` that providers implement, with the context moved to a leading
parameter. Each attribute expects one half and writes the context argument for that half:

- **`#[cgp_impl]`** implements a provider trait, so it inserts the context as the leading argument
  of the trait in its header.
- **[`#[use_provider]`](../../reference/attributes/use_provider.md)** bounds an inner provider by a
  provider trait, so it inserts the context in the bound.
- **[`#[uses]`](../../reference/attributes/uses.md)** declares a trait the context implements, a
  consumer trait, so it writes the bound without a context argument.

Naming the other half gives the trait one argument too many (a consumer trait where a provider trait
belongs) or one too few (a provider trait where a consumer trait belongs). The macros cannot catch
it, because they do not resolve the trait names they are given, so the mistake reaches the compiler
as an
[acceptable failure](../../implementation/writing-guide.md#documenting-failure-modes).
The shapes follow, one per position. A provider's attribute on a component trait, `#[uses]` where
[`#[extend]`](../../reference/attributes/extend.md) belongs, is not among them: `#[cgp_component]`
reads its own attributes, so it rejects `#[uses]` with a message naming the `#[extend]` form.

### A consumer trait in a `#[cgp_impl]` header

The header of a provider names the provider trait; naming the consumer trait is the most common form
of the mistake:

```rust
#[cgp_component(AreaCalculator)]
pub trait CanCalculateArea {
    fn area(&self) -> f64;
}

#[cgp_impl(new RectangleArea)]
impl CanCalculateArea { // should be `impl AreaCalculator`
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}
```

The macro turns the header inside out into
`impl<__Context__> CanCalculateArea<__Context__> for RectangleArea` and derives the component marker
from the trait name, `CanCalculateAreaComponent`, which nothing declares. A component with type
parameters fails the same way, since the context is always one argument more than the consumer trait
takes.

### `#[cgp_impl]` on a non-component trait

A trait without [`#[cgp_component]`](../../reference/macros/cgp_component.md) has no provider half
at all:

```rust
pub trait Greet {
    fn greet(&self);
}

#[cgp_impl(new GreetHello)]
impl Greet { // `Greet` is an ordinary trait
    fn greet(&self) {
        println!("hello");
    }
}
```

The expansion is the same inside-out impl, of a trait that takes no context parameter, and the
marker it names, `GreetComponent`, does not exist.

### A consumer trait in an inner-provider bound

A [higher-order provider](../../concepts/higher-order-providers.md) imports its inner provider by
the provider trait:

```rust
#[cgp_impl(new ScaledArea<InnerCalculator>)]
#[use_provider(InnerCalculator: CanCalculateArea)] // should be `AreaCalculator`
impl<InnerCalculator> AreaCalculator {
    fn area(&self, #[implicit] scale_factor: f64) -> f64 {
        InnerCalculator::area(self) * scale_factor * scale_factor
    }
}
```

`#[use_provider]` writes the bound `InnerCalculator: CanCalculateArea<Self>`, giving the consumer
trait a context argument it does not take. For a component with a lifetime, the context follows the
lifetime, as in `Inner: CanRead<'a, Self, Source>`.

### A provider trait in `#[uses]`

`#[uses]` declares a dependency of the context, which is a consumer trait:

```rust
#[cgp_fn]
#[uses(AreaCalculator)] // should be `CanCalculateArea`
pub fn double_area(&self) -> f64 {
    self.area() * 2.0
}
```

`#[uses]` writes `Self: AreaCalculator`, which lacks the context argument the provider trait takes
first. The same holds for `#[uses]` on a `#[cgp_impl]` provider.

## The raw diagnostic

This section describes what plain `cargo check` prints on stable `rustc`, the fallback when
`cargo-cgp` is not on hand; [How cargo-cgp presents it](#how-cargo-cgp-presents-it) below covers
the readable form. This is a **surfaced** class whose cause is named but misread: the headline is an
[`E0107`](../error_codes/e0107.md) arity error on the trait the user wrote, framed as a count of
generic arguments rather than as the wrong half. Each shape adds its own companions:

- **A consumer trait in a `#[cgp_impl]` header:** a burst of lowering errors. An
  [`E0425`](../error_codes/e0425.md) "cannot find type `CanCalculateAreaComponent` in this scope"
  comes first, on the trait's name in the header, with a `help:` that replaces that name with
  `AreaCalculatorComponent`. The `E0107` follows, "trait takes 0 generic arguments but 1 generic
  argument was supplied", on the header trait, with a `help:` to "remove the unnecessary generics"
  the user never wrote. For a component without type parameters, an `E0186` ("method `area` has a
  `&self` declaration in the trait, but not in the impl") and an [`E0207`](../error_codes/e0207.md)
  on the unconstrained `__Context__` follow, the latter suggesting `RectangleArea<__Context__>`. A
  call of the component then fails too, with an `E0599`, since the provider implements no provider
  trait.
- **`#[cgp_impl]` on a non-component trait:** the same burst, with the `E0425` on
  `GreetComponent`.
- **A consumer trait in an inner-provider bound:** the `E0107` on the trait in the `#[use_provider]`
  attribute, and an `E0308` "mismatched types" in the body, "expected `&InnerCalculator`, found
  `&__Context__`", because the inner call now resolves to the consumer trait's method.
- **A provider trait in `#[uses]`:** an `E0107` "missing generics for trait `AreaCalculator`" on the
  name in the attribute, whose `help:` adds the generated parameter,
  `#[uses(AreaCalculator<__Context__>)]`, writing a name the user never declared into their source.

## Where the root cause is

The root cause is **present but misread**. The `E0107` caret sits on the trait name the user wrote,
the exact token to change, but it does not say that the trait is the wrong half of its component or
which half belongs there. The surrounding helps point at wrong fixes: deleting generics the macro
inserted, adding the generated `__Context__`, renaming the trait in the header to
`AreaCalculatorComponent`, or parameterizing the provider struct by `__Context__`. In the header
shapes the `E0107` is not first: the `E0425` arrives before it, since name resolution runs before
the compiler lowers the impl's types, and the `E0186` and `E0207` after it repeat the mistake.

The landmark is an `E0107` whose caret sits on a trait name inside a `#[cgp_impl]` header or a CGP
attribute. Read the trait it names and compare it with the half the position expects: a provider
trait in a `#[cgp_impl]` header or a `#[use_provider]` bound, a consumer trait in `#[uses]`.

## How cargo-cgp presents it

`cargo-cgp` reshapes four of the shapes into one error each, on the `E0107`, naming both halves and
carrying the fix in a `help`; it keeps `rustc`'s `E0107` code. The codes are defined in the
[cargo-cgp error-code catalog](../../../cargo-cgp/error-code.md) (summarized in
[cargo-cgp-codes.md](../error_codes/cargo-cgp-codes.md)):

- **`[CGP-E032]`** for a consumer trait in the header:
  `` `CanCalculateArea` is a consumer trait, but a `#[cgp_impl]` provider must implement its provider trait `AreaCalculator` ``,
  and
  ``help: change the impl header to target the provider trait: `impl AreaCalculator` (not `impl CanCalculateArea`)``.
  For a component with parameters, each trait the help names carries the arguments the header
  wrote, without the context the macro inserts: `impl AreaCalculator<Rectangle>` for
  `impl CanCalculateArea<Rectangle>`, and `impl Reader<'a, Text>` for `impl<'a> CanRead<'a, Text>`.
  The `E0425` on the trait's name, the `E0207` at the attribute, each `E0186`, and the downstream
  check report are dropped. So is an `E0308` in the impl that names the generated `__Context__`.
  Every other error in the impl stays, such as one on a misspelled name. A requirement of the impl
  that fails on its own, such as a field the context lacks, is a second mistake, so it is reported
  beside the `[CGP-E032]` as the error the program gives once the header is fixed: `[CGP-E001]` for
  a missing field, `[CGP-E004]` for a field of the wrong type. An impl for `GreetWith<u8>` does not
  explain the failure of `GreetWith<u16>`, which stays, and a header of `CanShow<u8>` does not
  explain that of a check for `u16`.
- **`[CGP-E033]`** for a trait that is not a component:
  `` `#[cgp_impl]` can only implement a CGP component's provider trait, but `Greet` is not a CGP component ``,
  with a `help` to make `Greet` a component, as in `#[cgp_component(GreetProvider)]`, and implement
  its provider trait in the header (`impl GreetProvider`), or to drop `#[cgp_impl]` and write a
  plain `impl`.
- **`[CGP-E034]`** for a consumer trait in an inner-provider bound:
  `` `CanCalculateArea` is a consumer trait and cannot bound an inner provider; a higher-order provider imports its provider trait `AreaCalculator` ``,
  with a `help` naming `#[use_provider(… : AreaCalculator)]`, or `AreaCalculator<Shape>` when the
  bound wrote `CanCalculateArea<Shape>`. The `E0308` body cascade is dropped.
- **`[CGP-E037]`** for a provider trait in `#[uses]`:
  `` `AreaCalculator` is a provider trait and cannot be a `#[uses]` dependency; a dependency names its consumer trait `CanCalculateArea` ``,
  and
  ``help: name the consumer trait instead: `#[uses(CanCalculateArea)]` (not the provider trait `AreaCalculator`)``.
  A generic component's provider trait written with its own arguments,
  `#[uses(AreaCalculator<Rectangle>)]`, reads the same, with the consumer trait's arguments in the
  help, `#[uses(CanCalculateArea<Rectangle>)]`, and the body's call of the consumer trait, which
  then fails too, is dropped.

Each message writes the two traits by the names that the module imports them by.

A provider trait bounding an inner provider without its context argument keeps `rustc`'s `E0107`,
without the `help:` that adds the generated `__Context__`. A consumer trait given the wrong number
of arguments in `#[uses]` keeps it too, since that bound is on the context, not on an inner
provider.

These impls keep `rustc`'s errors as well, because the tool does not know them as the program's own
`#[cgp_impl]`:

- **A header that names its context,** as `impl<Context> CanGreet for Context` does. The tool knows
  a `#[cgp_impl]` by the context parameter that the macro inserts, for a bound as for a header.
- **A provider that is an alias or is not declared.** Only a struct, an enum, or a union of the
  program counts
  ([`consumer_trait_in_provider_impl_shapes`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_shapes.rs)).
- **A header that a `macro_rules!` macro writes**
  ([`consumer_trait_in_provider_impl_from_macro`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_from_macro.rs)).

## Resolving it

Name the half the position expects:

- **A `#[cgp_impl]` header:** name the provider trait, `impl AreaCalculator`, with the arguments
  the consumer trait had, as in `impl AreaCalculator<Rectangle>`.
- **A trait that is not a component:** make it one and implement its provider trait,
  `#[cgp_component(GreetProvider)]` on `Greet` and `impl GreetProvider` in the header, or write a
  plain `impl Greet for GreetHello` with the struct declared, if it is an ordinary trait. Making
  `Greet` a component alone leaves its consumer trait in the header, the first shape.
- **A `#[use_provider]` bound:** name the provider trait,
  `#[use_provider(InnerCalculator: AreaCalculator)]`.
- **A `#[uses]` dependency:** name the consumer trait, `#[uses(CanCalculateArea)]`, with the
  arguments the provider trait had, as in `#[uses(CanCalculateArea<Rectangle>)]`.

## Backing fixtures

These fixtures pin the class, one group per shape:

- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_called.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_called.rs):
  a consumer trait in the header, the only mistake, checked and called; one `[CGP-E032]`.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl.rs):
  the same beside a field the context lacks, reported as a `[CGP-E001]` block beside the
  `[CGP-E032]`.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_borrowed_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_borrowed_field.rs):
  the same beside a missing field that the provider borrows; the `[CGP-E001]` block's help names the
  field's type as well.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_call_missing_field.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_call_missing_field.rs):
  the same reached by a call on the context rather than a check.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_field_type.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_field_type.rs):
  the same beside a field of the wrong type, reported as `[CGP-E004]`.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_two_needs.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_two_needs.rs):
  the same beside both, a missing field and one of the wrong type, which one `[CGP-E004]` block
  lists.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_every_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_every_lifetime.rs):
  the same beside an associated type of another type, on a provider that is required for a context
  over every lifetime.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_body_typo.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_body_typo.rs):
  a misspelled name in the impl's body, which stays beside the `[CGP-E032]`.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_wrap_error.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_wrap_error.rs):
  a wrong `.wrap_error()` in the impl's body, whose `E0308` names `__Context__`; it is dropped too,
  and shows as `[CGP-E082]` once the header is fixed.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_body_mismatch.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_body_mismatch.rs):
  a type error in the impl's body that names no generated type; `rustc`'s `E0308` stays beside the
  `[CGP-E032]`.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_generic.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_generic.rs):
  a generic component's consumer trait in the header; `[CGP-E032]`, whose help writes
  `impl AreaCalculator<Rectangle>`.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_lifetime.rs):
  the same for a component with a lifetime, whose inserted context follows the lifetime; the help
  writes `impl Reader<'a, Text>`.
- [`lowering/wrong-component-half/cgp_impl_on_non_cgp_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/cgp_impl_on_non_cgp_trait.rs):
  `#[cgp_impl]` on an ordinary trait; `[CGP-E033]`.
- [`lowering/wrong-component-half/higher_order_use_provider_consumer_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/higher_order_use_provider_consumer_trait.rs):
  a consumer trait in `#[use_provider]`; `[CGP-E034]`, with the `E0308` cascade dropped.
- [`lowering/wrong-component-half/use_provider_generic_consumer_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/use_provider_generic_consumer_trait.rs):
  the same for a generic component's consumer trait; `[CGP-E034]`, whose help writes
  `AreaCalculator<Shape>`.
- [`lowering/wrong-component-half/use_provider_lifetime_consumer_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/use_provider_lifetime_consumer_trait.rs):
  the same for a component with a lifetime, where the attribute writes the lifetime before the
  context; `[CGP-E034]`, whose help writes `Reader<'a, Source>`.
- [`lowering/wrong-component-half/uses_provider_trait.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/uses_provider_trait.rs):
  a provider trait in a `#[cgp_fn]`'s `#[uses]`; `[CGP-E037]`.
- [`lowering/wrong-component-half/uses_provider_trait_in_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/uses_provider_trait_in_impl.rs):
  the same on a `#[cgp_impl]` provider; `[CGP-E037]`.
- [`lowering/wrong-component-half/uses_provider_trait_before_component.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/uses_provider_trait_before_component.rs):
  a `#[cgp_fn]` naming a provider trait declared after it, so the search for its consumer meets the
  impl's own trait first; `[CGP-E037]`.
- [`lowering/wrong-component-half/uses_provider_trait_generic.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/uses_provider_trait_generic.rs):
  a generic component's provider trait written with its own argument; `[CGP-E037]`, whose help
  writes `#[uses(CanCalculateArea<Rectangle>)]`, with the body's call dropped.
- [`lowering/wrong-component-half/uses_provider_trait_lifetime.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/uses_provider_trait_lifetime.rs):
  the same for a component with a lifetime, the lifetime not counted; the help writes
  `#[uses(CanRead<'static, Text>)]`.
- [`lowering/wrong-component-half/uses_provider_trait_generic_bare.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/uses_provider_trait_generic_bare.rs):
  a generic component's provider trait with no arguments; `[CGP-E037]`, whose help names the consumer
  trait bare, since the program wrote no argument for it (`usability`).
- [`lowering/wrong-component-half/provider_trait_in_inner_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/provider_trait_in_inner_bound.rs):
  a provider trait bounding an inner provider without its context argument; `rustc`'s `E0107`
  stays, without its help, which adds the generated `__Context__` (`local`).
- [`lowering/wrong-component-half/consumer_trait_in_inner_provider_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_inner_provider_impl.rs):
  an inner provider written with the consumer trait in its `#[cgp_impl]` header, under an outer provider that needs a field the context lacks.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_shapes.rs):
  a consumer trait in the header for an enum, an alias, and an undeclared provider, and in a header
  that names its context; `[CGP-E032]` for the enum alone, with rustc's burst left on the others
  (`local`).
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_from_macro.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_from_macro.rs):
  the header written by a `macro_rules!` macro; rustc's burst is left (`local`).
- [`lowering/wrong-component-half/consumer_trait_in_header_and_bound.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_header_and_bound.rs):
  a consumer trait in the header and in the `#[use_provider]` bound of one impl; `[CGP-E032]` beside
  `[CGP-E034]`.
- [`lowering/wrong-component-half/consumer_trait_in_inner_bound_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_inner_bound_shapes.rs):
  a consumer trait as the second trait of an inner bound, and in a `where` clause with the context;
  `[CGP-E034]`, with the `E0107` of three bounds of another shape left (`local`).
- [`lowering/wrong-component-half/uses_provider_trait_shapes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/uses_provider_trait_shapes.rs):
  a provider trait second in `#[uses]`, on a `#[cgp_module]`, and in a bound on `Self`;
  `[CGP-E037]`, with the `E0107` left for a wrong count and for a header that names its context
  (`local`).
- [`lowering/wrong-component-half/consumer_trait_in_generic_provider_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_generic_provider_impl.rs):
  a consumer trait in the header of a provider with a parameter, wired and called; one
  `[CGP-E032]`.
- [`lowering/wrong-component-half/consumer_trait_in_generic_provider_impl_instances.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_generic_provider_impl_instances.rs):
  the same for a provider with a lifetime and two types, also inside another provider on a context
  that lacks a field; `[CGP-E032]`, and a `[CGP-E001]` for the field.
- [`lowering/wrong-component-half/consumer_trait_in_generic_provider_impl_with_other_mistakes.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_generic_provider_impl_with_other_mistakes.rs):
  the same for providers with every kind of parameter that need a field or a bound which the context
  does not meet; one report for each need beside the `[CGP-E032]`s.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_beside_near_failures.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_beside_near_failures.rs):
  the same beside a check of another instance, and of a provider of the same name in another module;
  each check keeps a `[CGP-E001]`.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_for_other_arguments.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_for_other_arguments.rs):
  the same for a component with a parameter; a check for a type that no header takes keeps a
  `[CGP-E001]`, and a provider with two such impls gets a report for the need of each.
- [`lowering/wrong-component-half/consumer_trait_in_provider_impl_for_other_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/consumer_trait_in_provider_impl_for_other_names.rs):
  the same for headers of a name, an index, and an alias; a check for another name, index, or type
  keeps a `[CGP-E001]`.
- [`lowering/wrong-component-half/misused_traits_under_imported_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/wrong-component-half/misused_traits_under_imported_names.rs):
  the three positions in modules that import both traits under other names, and a header that writes
  the trait by its path; `[CGP-E032]`, `[CGP-E034]`, and `[CGP-E037]`, with the module's names.

## Related

- [Consumer and provider traits](../../concepts/consumer-and-provider-traits.md): the two halves of
  a component and why each position names one of them.
- [`#[cgp_impl]`](../../reference/macros/cgp_impl.md),
  [`#[use_provider]`](../../reference/attributes/use_provider.md),
  [`#[uses]`](../../reference/attributes/uses.md), and
  [`#[extend]`](../../reference/attributes/extend.md): the positions and the half each expects.
- [Undeclared dependency](undeclared-dependency.md): the sibling class, where a dependency is used
  but not declared at all.
- [`E0107`](../error_codes/e0107.md), [`E0425`](../error_codes/e0425.md), and
  [`E0207`](../error_codes/e0207.md): the Rust error codes this class is reported under.
- [Debugging CGP compile errors](../../guides/debugging.md#grep-for-the-suspected-line):
  the grep that recognizes the class by its `E0107`.
