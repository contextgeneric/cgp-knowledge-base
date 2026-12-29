# Ill-formed generated type

A getter or an `#[implicit]` argument reads an `Option<&T>` whose `T` has no known size. The macro
turns it into a bound on an `Option<T>` field, and no such type exists.

**An `E0277`, "the size for values of type `[u8]` cannot be known at compilation time", on a CGP
macro's attribute is the sign of this class:**

```rust
#[cgp_auto_getter]
pub trait HasConfigPath {
    fn config_path(&self) -> Option<&Path>;
}
```

An `Option` holds only a sized value, and `Path` wraps an `OsStr`, which wraps a `[u8]`.
[`#[cgp_auto_getter]`](../../reference/macros/cgp_auto_getter.md),
[`#[cgp_getter]`](../../reference/macros/cgp_getter.md), and an
[`#[implicit]`](../../reference/attributes/implicit.md) argument read their types by [the same
rules](../../implementation/entrypoints/cgp_getter.md#the-forms-of-a-read), so each has the limit.

The macros refuse the references whose form shows that the value has no size, `Option<&[T]>` and
`Option<&dyn Trait>`, with a message that names the container to read. The name of a type shows
nothing, so `Path`, `OsStr`, `CStr`, and a struct of your own without a known size reach the
compiler.

## The error

The headline has the innermost type, `[u8]`, and not the one that the program wrote. rustc words a
missing `Sized` [in its own way](../rust-codes.md#a-missing-sized), so `Sized` stands only in the
`help:`, "within `Path`, the trait `Sized` is not implemented for `[u8]`". That line and the note
after it name `Path`. A last note, "required by an implicit `Sized` bound in `Option`", says where
the size is needed. The caret is on the attribute, since the macro wrote the type.

`cargo-cgp` leaves the error as rustc words it, since the mistake is [inside one
signature](../../../cargo-cgp/issues/usability.md#left-to-rustc)
([`option_unsized_path`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/lowering/ill-formed-generated-type/option_unsized_path.rs)).

## Resolving it

**Return a reference to the type that owns the value,** as `Option<&PathBuf>` from a field
`Option<PathBuf>`.

To return an `Option<&Path>`, declare a plain trait without the macro, and write its impl over
[`HasField`](../../reference/traits/has_field.md) by hand, with `as_deref()` on the field.
