# `#[implicit]`

`#[implicit]` marks a function argument as an implicit dependency: instead of being passed by the
caller, the value is read from a field of the context, and the argument disappears from the public
signature. A bare `#[implicit]` reads the same-named field, and `#[implicit(GetterType)]` names the
getter provider that supplies the value.

## Purpose

`#[implicit]` makes field-based dependency injection look like an ordinary function parameter.
Without it, a provider that needs a `width` from its context declares a
`HasField<Symbol!("width"), Value = f64>` bound and calls `self.get_field(PhantomData)` in its body.
That works, but it makes the author learn `HasField`, type-level symbols, and `PhantomData` tags
before writing the simplest provider. `#[implicit]` hides all of it behind a normal-looking
parameter.

An argument `#[implicit] width: f64` reads as "this function needs a `width` of type `f64`", the
intuition a Rust programmer already has. The macro removes the argument from the signature, adds a
bound for its value, and binds a local variable at the top of the body. Owned values are copied by
default through [`CopyField`](../providers/copy_field.md); an argument that needs a clone or a
different source field names a getter such as [`CloneField`](../providers/clone_field.md) or
[`UseField`](../providers/use_field.md).

This makes `#[implicit]` the recommended starting point for basic CGP, and the default way to read
any field of a provider's own context. A newcomer writes providers in
[`#[cgp_fn]`](../macros/cgp_fn.md) and [`#[cgp_impl]`](../macros/cgp_impl.md) with only familiar
function syntax, and meets the field-access machinery later, when it is actually needed.

## Syntax

`#[implicit]` is an attribute on a typed function argument whose pattern is a plain identifier. It
takes either no arguments, `#[implicit]`, or one getter type, `#[implicit(GetterType)]`:

```rust
fn area(&self, #[implicit] width: f64, #[implicit(CloneField)] label: String) -> f64 {
    let _ = label;
    width * 2.0
}
```

The getter is parsed as a Rust type, so it may take generic arguments, as in
`#[implicit(CloneField<UseField<Symbol!("first_name")>>)] name: String`. A malformed attribute, an
empty list `#[implicit()]`, or a name-value form `#[implicit = ...]` is rejected with
`` `#[implicit]` takes either nothing or one getter type, as `#[implicit(CloneField)]` ``.

The argument's name is also the field's tag: `width` is both the local the body uses and the tag
`Symbol!("width")` that a default getter reads. A raw identifier is read by its logical name, so
`#[implicit] r#type: String` reads the field `type`. The argument's type is the type the body sees,
and it decides how the field is read, as the next sections describe.

`#[implicit]` is meaningful only where CGP rewrites a function body: in
[`#[cgp_fn]`](../macros/cgp_fn.md) and in the methods of a [`#[cgp_impl]`](../macros/cgp_impl.md)
block. It is not a standalone macro, so anywhere else, such as a method of a
[`#[cgp_component]`](../macros/cgp_component.md) trait, it is left in place and fails with
``cannot find attribute `implicit` in this scope``.

### Rules

Three rules constrain an implicit argument, each rejected with a spanned error:

- **The function must take `self` first**, because the field is read from `self`. Otherwise it fails
  with ``The first argument of a function with implicit arguments must be `self` ``.
- **The pattern must be a bare identifier**, not a destructuring pattern (`Expected an identifier`)
  or a `mut` binding. For a mutable local, bind the injected value in the body instead.
- **A mutable implicit argument must be alone.** An argument whose type contains a `&mut`, whether
  the outer reference of `&mut T` or the inner one of `Option<&mut T>`, is read through
  `get_field_mut`, which borrows the whole context exclusively. It therefore requires a `&mut self`
  receiver and must be the function's only implicit argument; otherwise the error says
  ``a `&mut` implicit argument must be the only implicit argument, …``. A named getter on a mutable
  form is rejected as well, as the getter section describes.

Immutable implicit arguments have no such limit: they are shared borrows and combine freely, in any
number, on a `&self` or a `&mut self` receiver.

### Access forms

A bare argument's type decides the field type the bound requires and the conversion applied to the
read. The reference forms are shared with [`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md):

| Argument type | Field type | Conversion |
|---|---|---|
| an owned type (a path, tuple, or array) | the same type | copied through `CopyField` as a `ValueGetter` (`T: Copy`) |
| `&T` | `T` | none |
| `&str` | any `'static` value implementing `AsRef<str>` | `.as_ref()` |
| `Option<&T>` | `Option<T>` | `.as_ref()` |
| `Option<&str>` | any `'static` `Option<U>` whose `U` implements `AsRef<str>` | `.option_as_ref()` |
| `&[T]` | any `'static` value implementing `AsRef<[T]>` | `.as_ref()` |
| [`MRef<'_, T>`](../types/mref.md) | `T` | wrapped as `MRef::Ref(…)` |

A bare owned argument no longer clones its field. It reads through
[`CopyField`](../providers/copy_field.md), whose `ValueGetter` impl requires the context's concrete
field type to be `Copy`; an abstract type declared with only `Clone` still works when its context
wires a `Copy` type. To read a `Clone`-only field by value, name
[`CloneField`](../providers/clone_field.md), or take a borrow such as `&str` or `&[T]`. The
[v0.9.0 release notes](../../../releases/v0-9-0.md#breaking-changes) list the replacements.

Each reference form has a mutable mirror, read through [`HasFieldMut`](../traits/has_field.md) and
`get_field_mut`: `&mut T`, `&mut str` (a field implementing `AsMut<str>`, via `.as_mut()`),
`&mut [T]` (a field implementing `AsMut<[T]>`, via `.as_mut()`), `Option<&mut T>` (via `.as_mut()`),
and `Option<&mut str>` (via `.as_deref_mut()`). Every mutable form needs a `&mut self` receiver and
must be alone, per the rules above.

The `Option<&T>` form needs a sized `T`, since an `Option` holds only a sized value. An optional
reference to a slice or a trait object (`Option<&[u8]>`, `Option<&dyn Debug>`) is rejected with a
spanned error naming the sized container to read instead, as `Option<&Vec<u8>>` from an
`Option<Vec<u8>>` field. An unsized type written as a path, such as `Path`, reaches the compiler
instead, as an `E0277` on the host attribute, so read `Option<&PathBuf>` from an `Option<PathBuf>`
field.

The mutability of the read follows the argument's own type, not the receiver. An immutable argument,
including a `&[T]` slice, reads through `HasField` even on a `&mut self` receiver. This is the one
rule that differs from a getter trait, which takes its mode from the receiver instead.

`MRef` has no mutable mirror. It borrows the field as a shared value, so it reads through `HasField`
whatever the receiver. It suits a body that wants a value that may be owned or borrowed, without
committing the field to either. The form is recognized by shape, not by name resolution: a
single-segment path named `MRef` with exactly a lifetime and a type argument. A differently shaped
`MRef`, or one reached through a qualified path, falls through to the owned-and-copied case, which
expects a field of that very type; with `'_` in it, as `cgp::core::field::types::MRef<'_, String>`,
the definition fails with ``error[E0637]: `'_` cannot be used here``.

### Getters

A getter names the provider that produces the argument's value. The argument's type decides which
trait the getter implements and whether a conversion applies:

| Argument type | Bare | Named getter `G` |
|---|---|---|
| owned `T` | `CopyField: ValueGetter<Self, Tag, Value = T>`, read with `get_value` | `G: ValueGetter<Self, Tag, Value = T>`, read with `get_value` |
| `&T` | `Self: HasField<Tag, Value = T>`, read with `get_field` | `G: FieldGetter<Self, Tag, Value = T>`, read with `get_field` |
| every other reference form | today's conversion from the table above | rejected |

A named getter applies no conversion: the argument's type is exactly what the getter provides. For
an owned argument the getter implements [`ValueGetter`](../traits/value_getter.md), and for a `&T`
argument it implements [`FieldGetter`](../traits/has_field.md). The default inner getter of
[`CopyField`](../providers/copy_field.md) and [`CloneField`](../providers/clone_field.md) is
`UseContext`, which reads the field named by `Tag`; `UseField<Tag>` and `ChainGetters` ignore the
argument's tag and read their own path, as in `CloneField<UseField<Symbol!("first_name")>>`.

`CopyField`, `CloneField`, `ValueGetter`, and the inner getters are not in `cgp::prelude`. Import a
provider from `cgp::core::field::impls` and `ValueGetter` from `cgp::core::field::traits` when a
getter argument names them.

The macro rejects a getter on a form it cannot serve without a conversion, with a message naming
the form to read instead:

- **`&str` and `&[T]`:** a `FieldGetter`'s `Value` is `Sized`, so `Value = str` or `Value = [T]`
  cannot hold. Read a `&String` or `&Vec<T>` argument instead.
- **`Option<&T>`, `Option<&str>`, and `MRef<'_, T>`:** without a conversion, each would be an owned
  value that borrows from the context, and a `ValueGetter`'s value cannot borrow. Read `&Option<T>`,
  or `&T` for an `MRef`.
- **`&mut T` and every other mutable form:** a getter would need `MutFieldGetter`, which
  `ChainGetters` lacks. Read the field with a bare `#[implicit]`.

A getter that implements the other trait fails at the bound: `#[implicit(UseField<…>)] name: String`
fails because `UseField` is not a `ValueGetter`; write `CopyField<UseField<…>>` or
`CloneField<UseField<…>>`.

## Expansion

`#[implicit]` rewrites each marked argument into a predicate and a `let` binding and leaves the rest
of the function alone. Given a `#[cgp_fn]` definition with bare owned arguments:

```rust
#[cgp_fn]
fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}
```

the macro produces a trait whose method takes no extra arguments, and an impl whose `where` clause
requires a `CopyField` predicate per owned argument:

```rust
pub trait RectangleArea {
    fn rectangle_area(&self) -> f64;
}

impl<__Context__> RectangleArea for __Context__
where
    CopyField: ValueGetter<Self, Symbol!("width"), Value = f64>,
    CopyField: ValueGetter<Self, Symbol!("height"), Value = f64>,
{
    fn rectangle_area(&self) -> f64 {
        let width: f64 = <CopyField as ValueGetter<Self, Symbol!("width")>>::get_value(
            self,
            PhantomData,
        );
        let height: f64 = <CopyField as ValueGetter<Self, Symbol!("height")>>::get_value(
            self,
            PhantomData,
        );

        width * height
    }
}
```

The `let` bindings are inserted at the top of the body in argument order, before the original
statements, so the names are in scope throughout. Each binding's type is the argument's declared
type. Bare reference arguments keep their joined `Self: HasField<…>` predicate and conversion; for
`#[implicit] name: &str`, the bound is `HasField<Symbol!("name"), Value: AsRef<str> + 'static>` and
the binding is `let name: &str = self.get_field(PhantomData::<Symbol!("name")>).as_ref();`, so the
field may be a `String`, a `Cow<str>`, or a `Box<str>` while the body works with a `&str`. A getter
trait keeps the `String` field, because its `HasField` bound is also used by the `WithProvider`
adapter.

A named getter produces its own predicate and binding. Given:

```rust
#[cgp_fn]
fn greeting(
    &self,
    #[implicit(CloneField)] name: String,
    #[implicit(UseField<Symbol!("first_name")>)] alias: &String,
) -> String {
    format!("{name} ({alias})")
}
```

the impl gains `CloneField: ValueGetter<Self, Symbol!("name"), Value = String>` and
`UseField<Symbol!("first_name")>: FieldGetter<Self, Symbol!("alias"), Value = String>`. The body
binds `name` through `<CloneField as ValueGetter<…>>::get_value(self, PhantomData)` and `alias`
through `<UseField<…> as FieldGetter<…>>::get_field(self, PhantomData)`, with no conversion.

Inside a [`#[cgp_impl]`](../macros/cgp_impl.md) block the rewrite is the same: the predicates are
added to the impl's `where` clause and the bindings are prepended to the method's body. Given:

```rust
#[cgp_impl(new RectangleAreaCalculator)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}
```

the impl gains `CopyField: ValueGetter<__Context__, Symbol!("width"), Value = f64>` and the matching
`height` predicate, and `area` binds `width` and `height` at its top.

A `#[cgp_impl]` block with several methods gathers the predicates of every method and removes exact
duplicates before adding them, since all methods share one impl. Two methods that each take
`#[implicit] name: &str` contribute one `HasField<Symbol!("name"), Value: AsRef<str> + 'static>`
predicate, and two methods with the same bare owned `name: f64` contribute one
`CopyField: ValueGetter<…>` predicate. The comparison covers the whole specification (field name,
argument type, field type, access form, mutability, and getter), so two methods reading the same
field in different ways each contribute a predicate. When bare field types differ, as with
`count: u32` in one method and `count: u64` in another, the predicates demand two `Value` types at
once, and the provider fails where it is defined with
``E0284 type annotations needed: cannot satisfy `<__Context__ as HasField<…>>::Value == u32` ``,
headlined at the provider name in `#[cgp_impl(new …)]`. The `let` bindings are still emitted once per
method.

In a [`#[cgp_module]`](../macros/cgp_module.md), the conflicting-field check keys a bare argument by
its field name and a named getter by the getter's tokens and the field name. Two functions reading
one field bare in different types fail the check, two named getters on one field pass because
predicates on different getters cannot contradict each other, and a named getter whose getter tokens
match another's is checked like a bare argument. A getter naming the function's generic parameter is
rejected, because the module's shared `where` clause cannot see that parameter.

## Examples

A `#[cgp_fn]` with bare owned arguments needs only a context that derives
[`HasField`](../derives/derive_has_field.md) and has the named `Copy` fields:

```rust
use cgp::prelude::*;

#[cgp_fn]
pub fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}

#[derive(HasField)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

fn print_area(rect: &Rectangle) {
    println!("area = {}", rect.rectangle_area());
}
```

`Rectangle` derives `HasField` for `width` and `height`, whose types are `Copy`, so `CopyField`'s
`ValueGetter` impl applies and the blanket impl gives it `RectangleArea`. The call
`rect.rectangle_area()` passes no arguments, because both are read from `rect`.

An owned `String` field is cloned when the argument names `CloneField`:

```rust
use cgp::core::field::impls::CloneField;
use cgp::prelude::*;

#[cgp_fn]
pub fn greeting(&self, #[implicit(CloneField)] name: String) -> String {
    format!("Hello, {name}!")
}

#[derive(HasField)]
pub struct Person {
    pub name: String,
}

fn call(person: &Person) -> String {
    person.greeting()
}
```

A mutable implicit argument modifies a field in place, alone and under `&mut self`:

```rust
#[cgp_fn]
pub fn shout(&mut self, #[implicit] name: &mut str) {
    name.make_ascii_uppercase();
}
```

## Related constructs

These constructs are the ones `#[implicit]` works with:

- [`#[cgp_fn]`](../macros/cgp_fn.md) and [`#[cgp_impl]`](../macros/cgp_impl.md): the two hosts that
  consume the attribute, with the functions of a [`#[cgp_module]`](../macros/cgp_module.md), whose
  implicit arguments join one `where` clause.
- [`#[derive(HasField)]`](../derives/derive_has_field.md): supplies the field access the reference
  forms and default inner getters require.
- [`ValueGetter`](../traits/value_getter.md), [`CopyField`](../providers/copy_field.md), and
  [`CloneField`](../providers/clone_field.md): the owned-read trait and providers, with `CopyField`
  the default for bare owned arguments.
- [`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md): shares the access forms, copies owned
  returns through `copy_value`, and is the choice only where an implicit argument cannot reach: a
  field on another type, an accessor other code depends on by name, or a getter with an associated
  type inferred from the field.
- [`#[uses]`](uses.md): brings in other traits alongside implicit arguments.

## Source

- Parsing:
  [crates/macros/cgp-macro-core/src/functions/implicits/parse.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/implicits/parse.rs)
  extracts `#[implicit]` arguments, parses the bare or getter form, enforces the `self`, identifier,
  `mut`, and mutable-exclusivity rules, and rejects a malformed attribute.
- Read decision and rejections:
  [crates/macros/cgp-macro-core/src/types/implicits/read.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/implicits/read.rs)
  decides `Field`, `Value`, or `Borrow`, selects `CopyField` for bare owned arguments, and carries
  each getter rejection's message.
- Per-argument model:
  [crates/macros/cgp-macro-core/src/types/implicits/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/implicits/):
  `arg_field.rs` builds the field or getter predicate and the `let` binding, and `arg_fields.rs`
  adds the predicates, prepends the bindings, and removes duplicate predicates across a
  `#[cgp_impl]` block's methods.
- Argument-type-to-access mapping:
  [crates/macros/cgp-macro-core/src/functions/field/parse.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/field/parse.rs),
  with the conversions in
  [crates/macros/cgp-macro-core/src/types/getter/field_mode.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/getter/field_mode.rs).
- Implementation document (how implicit arguments are parsed and lowered, and the index of tests):
  [implementation/entrypoints/cgp_fn.md](../../implementation/entrypoints/cgp_fn.md).
