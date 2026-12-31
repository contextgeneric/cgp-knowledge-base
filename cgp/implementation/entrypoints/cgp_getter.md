# `#[cgp_getter]` and `#[cgp_auto_getter]`: implementation

Both getter macros turn each method of a trait into the read of a field. `#[cgp_auto_getter]`
writes one blanket impl for it, and `#[cgp_getter]` a [component](cgp_component.md) with three
provider impls. The references of
[`#[cgp_auto_getter]`](../../reference/macros/cgp_auto_getter.md) and
[`#[cgp_getter]`](../../reference/macros/cgp_getter.md) have the syntax, the refused methods, and
the expansions.

`parse_getter_fields` reads the trait for both macros and gives a `GetterField` for each method:
the name, the type of the field, the form of the read, and the receiver. `#[cgp_getter]` first
runs the stages of `#[cgp_component]`, and `ItemCgpGetter` adds its impls to the evaluated
component.

## The forms of a read

`parse_field_type_with` maps the return type of a getter, or the type of an implicit argument, to
a `FieldMode`. `FieldMode::apply` is the one place that writes the conversion:

| `FieldMode` | Type | Shared read | Mutable read |
| --- | --- | --- | --- |
| `Reference` | `&T` | the field | the field |
| `Str` | `&str` | `AsRef::as_ref` | `AsMut::as_mut` |
| `Slice` | `&[T]` | `AsRef::as_ref` | `AsMut::as_mut` |
| `OptionRef` | `Option<&T>` | `Option::as_ref` | `Option::as_mut` |
| `OptionStr` | `Option<&str>` | `OptionAsRef::option_as_ref` | `Option::as_deref_mut` |
| `MRef` | `MRef<'_, T>` | `MRef::Ref` | |
| `Copy` | an owned `T` | `copy_value` | |

- **The type beside the mode is not always the type of the field.** For `Slice` it is the element.
  For `Str` and `OptionStr` it is `str` in an implicit argument, apart from `Option<&mut str>`,
  and `String` or `Option<String>` in a getter. `HasFieldBound` tells the two apart by comparing
  the printed type with `"str"`, so a change of either side has to keep that text.
- **A `&str` getter asks for a `String`** because `parse_field_type` leaves `borrow_str` off. The
  code has no reason for it, and
  [the reference](../../reference/macros/cgp_auto_getter.md#known-issues) records it as an issue.
- **`copy_value` takes a `T: Copy` and does not call `Clone`.** A type can be `Copy` and have a
  `Clone` that returns another value. The test `getters/copy_concern.rs` has one. `CopyField`
  calls the function too.
- **An `Option` keeps the path that the author wrote.** The field of a
  `core::option::Option<&str>` is a `core::option::Option<String>`, so the form works where the
  bare name is not in scope.
- **Each read and each conversion is a call by path.** With `self.get_field(..)`, a method
  `get_field` of the context's own would be called instead.

**The receiver of a getter decides whether the read is mutable,** while the type decides it for an
implicit argument. `parse_getter_method` drops the `mut` that the type gives. A shared `Option`
under `&mut self` therefore gets the mutable conversion, which is [a known
issue](../../reference/macros/cgp_auto_getter.md#known-issues).

## The four impls

The impls differ in who is asked for the field, and under which tag:

| Impl for | Written by | Who has the field | Tag | Methods |
| --- | --- | --- | --- | --- |
| `__Context__`, of `#[cgp_auto_getter]` | `derive_blanket_impl` | the receiver's type | the method's name | any number |
| `UseFields` | `to_use_fields_impl` | the receiver's type | the method's name | any number |
| `UseField<__Tag__>` | `derive_use_field_impl` | the receiver's type | `__Tag__` | one |
| `WithProvider<__Provider__>` | `derive_with_provider_impl` | `__Provider__`, a `FieldGetter` | the component's key | one |

The receiver's type is the context for `&self`, and the written type for a getter of another type.
The bound and the read both use it, so such a getter needs no further rule.

**A change to one impl usually belongs in all four.** The functions share `derive_getter_method`
and `HasFieldBound`, and `AssocTypeParam` for an associated type. The functions repeat the
rest: the receiver's type and the predicate.

**A lent slice bounds the tag or the provider by `'static`.** The compiler knows the field's type
there only by the context and a parameter of the impl, and refuses to lend from it without the
bound (`E0311`). An impl with a concrete tag needs none, which leaves out the first two rows and
the implicit arguments. A bound on the field would compile as well, and then refuse each context
whose field holds a borrow, with an error at the caller (`E0597`).

## The associated type

**The type becomes the parameter `__Type__` of each impl.** The field's bound fixes the parameter,
and the impl has `type Name = __Type__;`. So the impl learns the type from the context, without a
rule on what it is. `AssocTypeParam` builds the parameter with its bound, as [for
`#[cgp_type]`](cgp_type.md#the-two-extra-impls). The name is reserved, so it hides no name that the
bound uses.

**Each macro reads the bound from the trait whose `Self` fits its impls.** The impls of
`#[cgp_getter]` are on providers, so the bound comes from the provider trait, which has the context
in the place of `Self`. The impl of `#[cgp_auto_getter]` is on the context itself, so the bound
comes from the trait as the user wrote it.

Two limits follow from how little is rewritten:

- **Only `Self::Name` in the type's own bounds becomes the parameter.** The `where` clause and the
  supertraits of the trait are not rewritten, so one that names the type overflows (`E0275`).
- **The check of the return type looks at the field's type, and not at the type as written.** For
  a slice, that is the element. `&[Self::Item]` therefore passes and fails with an `E0207`, while
  `Option<&Self::Item>` is refused with a message.
  [The reference](../../reference/macros/cgp_auto_getter.md#known-limitations) has the forms.

## What no test covers

- **The message for a trait without a leading `Has`,** which comes from the arguments of the
  component.
- **A `&mut str`, an `Option<&mut T>`, or an `Option<&mut str>` through `#[cgp_getter]`.** The
  tests have these returns for `#[cgp_auto_getter]` alone. All three work with each of the
  providers, as tried by hand.
