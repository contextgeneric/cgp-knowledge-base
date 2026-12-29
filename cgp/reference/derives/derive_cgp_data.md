# `#[derive(CgpData)]`

`#[derive(CgpData)]` turns a struct or an enum into **extensible data**: generic code can list its
fields or variants, build a value field by field, and take one apart variant by variant.

## Purpose

A provider that is generic over a type cannot name the fields of that type. The derive describes
them in types, and gives generic code two views of a value:

- **The shape:** all fields as one [product](../macros/product.md), or all variants as one
  [sum](../macros/sum.md). [`HasFields`](../traits/has_fields.md) has it, with the conversions.
- **The partial value:** a struct with some of its fields, or an enum with some of its variants
  ruled out. The compiler knows the state of each field from the type. The
  [builder](../traits/has_builder.md) and the [extractor](../traits/extract_field.md) work on it.

Builders that merge several structs, matchers that send each variant to its own provider, and
[casts](../traits/cast.md) between related types all rest on these views. A type that no generic
code takes apart does not need the derive.

## Syntax

The derive takes no arguments, and goes on a struct or an enum. A union is refused with
`expect body to be either a struct or enum`:

```rust
use cgp::prelude::*;

#[derive(CgpData)]
pub struct Person {
    pub first_name: String,
    pub last_name: String,
}

#[derive(CgpData)]
pub enum Shape {
    Circle(Circle),
    Rectangle(Rectangle),
}
```

**A type-level tag names each field.** A named field or a variant has the
[`Symbol!`](../macros/symbol.md) of its name, without the `r#` of a raw name. A field of a tuple
struct has its position, as [`Index<0>`](../types/index.md).

**A variant holds one unnamed field or none.** `Closed`, `Closed()`, and `Closed {}` all have the
payload [`Nil`](../macros/product.md). Any other variant is refused with a message that names the
fix:

```text
the variant `Rect` holds named fields, but a variant holds one unnamed field or none; move the fields into a payload struct, as `Rect(Rect)`
```

The same rule holds for `CgpVariant`, `ExtractField`, and `FromVariant`.
[`#[derive(HasFields)]`](../traits/has_fields.md) takes every variant.

The type may have generic parameters and a `where` clause, and every field needs a `Sized` type. A
struct without fields and an enum without variants are accepted.

## The derives of the parts

`CgpData` includes the other data derives. Take a narrower one for a type that needs only its
part:

| Derive | On | Gives |
| --- | --- | --- |
| [`HasField`](../traits/has_field.md) | a struct | access to one field by its tag |
| [`HasFields`](../traits/has_fields.md) | either | the shape and its conversions |
| [`BuildField`](derive_build_field.md) | a struct | the builder |
| [`ExtractField`](derive_extract_field.md) | an enum | the extractors |
| [`FromVariant`](derive_from_variant.md) | an enum | a constructor for each variant by its tag |
| [`CgpRecord`](derive_cgp_record.md) | a struct | `HasField`, `HasFields`, `BuildField`, and the [wiring](#wiring-of-partial-types) of the partial record |
| [`CgpVariant`](derive_cgp_variant.md) | an enum | `HasFields`, `FromVariant`, `ExtractField`, and the wiring of the extractors |
| `CgpData` | either | what `CgpRecord` or `CgpVariant` gives |

A wide derive beside one of its parts, as `#[derive(CgpData, HasField)]`, gives each impl twice
(`E0119`).

## Wiring of partial types

Every partial type the derive generates uses the type's own wiring: the record's
`__Partial{Name}`, and both of an enum's extractors, `__Partial{Name}` and `__PartialRef{Name}`.
The derive emits two impls per partial type, which forward every component to the type itself:

```rust
impl<__F0__: MapType, __F1__: MapType, __Component__> DelegateComponent<__Component__>
    for __PartialPerson<__F0__, __F1__>
{
    type Delegate = Person;
}

impl<__F0__: MapType, __F1__: MapType, __Component__, __Context__, __Params__: ?Sized>
    IsProviderFor<__Component__, __Context__, __Params__> for __PartialPerson<__F0__, __F1__>
where
    Person: IsProviderFor<__Component__, __Context__, __Params__>,
{
}
```

With `type Delegate = Person`, `Person` serves as an aggregate provider for its own partial types.
A lookup on `__PartialPerson<IsPresent, IsNothing>` reaches `Person`'s table, and the wired
provider runs with the partial type as its context. The `IsProviderFor` impl is needed beside it,
since the provider blanket impl requires both traits on the type that delegates. The impls keep
the type's own generics and `where` clause. A variantless enum's borrowed extractor lacks `'__a__`
and `__R__`, so its impls lack them too.

The forwarding lets a builder step from [`#[builder]`](../attributes/builder.md) run on a partial
record. The step raises errors, logs, or calls other components through the record's wiring while
some of the record's fields are still absent. It covers wiring alone, which sets these limits:

- **Fields:** a partial type implements `HasField` only for the fields it holds, so a provider
  that reads a field works only once the field is built.
- **Direct impls:** a consumer trait that the type implements directly, such as
  `impl CanGreet for Person` or `#[cgp_impl(Self)]`, and a provider written for the type alone,
  such as `impl Greeter<Person> for GreetPerson`, do not reach the partial type. Providers written
  with `#[cgp_impl]` are generic over the context and serve both.
- **Types that name the context:** a partial type is a different context, so a field whose type
  names the type, such as a [`UseDyn`](../providers/use_dyn.md) component's
  `Arc<dyn DynGreeter<Service>>`, does not serve the partial type, which needs
  `DynGreeter<__PartialService<…>>`.
- **Conflicts:** a hand-written `DelegateComponent` impl on a partial type overlaps the generated
  one (`E0119`).

[`#[derive(BuildField)]`](derive_build_field.md) and
[`#[derive(ExtractField)]`](derive_extract_field.md) alone leave the forwarding out, so their
partial types do not use the type's wiring.

## Examples

A builder takes all fields of one struct, and the rest one by one:

```rust
use cgp::core::field::impls::CanBuildFrom;
use cgp::core::field::traits::{BuildField, FinalizeBuild, HasBuilder};
use cgp::prelude::*;

#[derive(CgpData)]
pub struct Person {
    pub first_name: String,
    pub last_name: String,
}

#[derive(CgpData)]
pub struct Employee {
    pub employee_id: u64,
    pub first_name: String,
    pub last_name: String,
}

fn make_employee(person: Person) -> Employee {
    Employee::builder()
        .build_from(person)
        .build_field(PhantomData::<Symbol!("employee_id")>, 1)
        .finalize_build()
}
```

An extractor tries one variant after the other. The remainder of the last one cannot hold a value,
so the match needs no wildcard:

```rust
use cgp::core::field::traits::{ExtractField, FinalizeExtractResult, HasExtractor};
use cgp::prelude::*;

pub struct Circle {
    pub radius: f64,
}

pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

#[derive(CgpData)]
pub enum Shape {
    Circle(Circle),
    Rectangle(Rectangle),
}

fn area(shape: Shape) -> f64 {
    match shape.to_extractor().extract_field(PhantomData::<Symbol!("Circle")>) {
        Ok(circle) => core::f64::consts::PI * circle.radius * circle.radius,
        Err(remainder) => {
            let rect = remainder
                .extract_field(PhantomData::<Symbol!("Rectangle")>)
                .finalize_extract_result();
            rect.width * rect.height
        }
    }
}
```

## The cost of wide types

The derive makes a wide type slow to compile, since the generated code grows faster than the type.
These are the times of one `cargo check` of a crate with one such type, on one machine:

| Fields or variants | Struct | Enum |
| --- | --- | --- |
| 25 | | 0.7 s |
| 60 | 1.0 s | 5.7 s |
| 100 | | 23 s |
| 120 | 3.4 s | |

- **On an enum,** the extractors take the larger part. For 100 variants, `HasFields` alone takes
  7.5 s, and `FromVariant` alone 0.1 s.
- **A type with more than about 120 fields or variants does not compile.** The nested list of
  `HasFields` [passes rustc's `recursion_limit`](../traits/has_fields.md#known-limitations). The
  crate can raise the limit. `BuildField` alone does not meet it, and takes 8.5 s for 200 fields.

Group the fields of a wide type in structs of their own, and the variants in enums of their own.

## Known issues

These inputs are rejected although the type is correct. The partial types are copies of the type
with more parameters, and a part of the copy then means something else. They fail with
`BuildField`, `ExtractField`, and the three wide derives. `HasField`, `HasFields`, and
`FromVariant` accept them:

- **A default on a generic parameter.** Severity: medium. Confidence: confirmed.
  `struct Page<T = u32>` fails with "generic parameters with a default must be trailing". Leave
  out the default. A fix would drop it from the partial type.
- **`Self` in the type of a field, in a payload, or in the `where` clause.** Severity: medium.
  Confidence: confirmed. `next: Option<Box<Self>>` fails with an `E0308` that names
  `__PartialNode`. Write the type's name. A fix would replace `Self` in the partial type.
- **An explicit discriminant.** Severity: medium. Confidence: confirmed.
  `enum Code { A = 1, B = 2 }` fails with `E0732`, which asks for a `#[repr]`, and adding one does
  not help. A fix would drop the discriminants from the extractors.
- **An enum `Shape` beside a type `RefShape` with a partial type of its own.** Severity: low.
  Confidence: confirmed. Both ask for the name `__PartialRefShape` (`E0428`). Put one of them into
  another module.
- **A lint that the author has allowed on the type.** Severity: low. Confidence: confirmed. The
  partial type does not get the `#[allow]`, so a crate that denies `non_snake_case`,
  `non_camel_case_types`, `missing_docs`, or `missing_debug_implementations` fails on it. Allow
  the lint on the module around the type.

A constant beside the type can break a derive too:

- **A constant called `_tag` or `tag`.** Severity: low. Confidence: confirmed. `_tag` breaks
  `BuildField`, `ExtractField`, and `FromVariant`, and `tag` breaks `BuildField` (`E0308`). The
  generated methods have parameters of these names, as [`HasField` has
  `key`](../traits/has_field.md#known-issues). Rename the constant. A fix would reserve the names.

One more issue concerns every type:

- **A partial type cannot be printed, cloned, or compared.** Severity: low. Confidence: confirmed.
  It has none of the type's own derives, so `assert_eq!` on the result of `extract_field` fails
  (`E0369`). Compare its `ok()` instead. An impl of `Debug` could be generated, with a bound on
  what each marker stores.

## Known limitations

- **A type that implements `Drop`.** `CgpData`, `HasFields`, `BuildField`, and `ExtractField` fail
  with `E0509` when a field is not `Copy`. Rust does not let anyone move a field out of such a
  type. Give the resource a type of its own with the `Drop` impl, and hold that in a field. A
  redesign would have to read the fields with `unsafe` code.
- **A variant with several fields or with named ones.** The extractor and the constructor each
  name one type for the payload. Move the fields into a struct. A redesign could use the product
  that `HasFields` gives for such a variant.
- **A variant without fields in a `no_std` crate without `Box`.** The mutable extractor needs a
  `&mut Nil`, and builds it with `Box::leak(Box::new(Nil))`. `cgp` links no `alloc`, so the name
  `Box` comes from the author's module. Without it, the error is an
  [out-of-scope generated name](../../errors/lowering/out-of-scope-generated-name.md) on the
  variant. Write `extern crate alloc; use alloc::boxed::Box;`. A redesign would need another type
  for that payload.
