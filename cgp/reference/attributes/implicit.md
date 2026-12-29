# `#[implicit]`

`#[implicit]` marks a function argument as an implicit dependency: instead of being passed by the
caller, the value is read from a field of the context, and the argument disappears from the public
signature. A bare `#[implicit]` reads the same-named field, and `#[implicit(GetterType)]` names the
getter provider that supplies the value. `#[implicit(in foo)]` reads the field from an earlier
argument, `foo`, instead of from the context.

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

A field of another argument is read in the same way, with `in` and the argument's name. A function
that takes a `request: &Request` of an abstract or a generic type reads its `user` through
`#[implicit(in request)] user: &User`. The bound then goes on `Request`, and the function needs no
getter trait for one read.

This makes `#[implicit]` the recommended starting point for basic CGP, and the default way to read
any field of a provider's own context. A newcomer writes providers in
[`#[cgp_fn]`](../macros/cgp_fn.md) and [`#[cgp_impl]`](../macros/cgp_impl.md) with only familiar
function syntax, and meets the field-access machinery later, when it is actually needed.

## Syntax

`#[implicit]` is an attribute on a typed function argument whose pattern is a plain identifier. It
takes no arguments, a getter type, a source, or a getter type and a source:

```rust
#[cgp_fn]
pub fn log_line<Request>(
    &self,
    request: &Request,
    #[implicit] prefix: &str,
    #[implicit(CloneField)] host: String,
    #[implicit(in request)] path: &str,
    #[implicit(CloneField in request)] user: String,
) -> String {
    format!("{prefix} {host} {user} {path}")
}
```

`prefix` and `host` are fields of the context, and `path` and `user` are fields of `request`. The
getter is parsed as a Rust type, so it may take generic arguments, as in
`#[implicit(CloneField<UseField<Symbol!("first_name")>>)] name: String`. The source is the name of
an argument, as [Sources](#sources) describes. An empty list `#[implicit()]`, a name-value form
`#[implicit = ...]`, more than one getter type, and every other list are rejected with
`` `#[implicit]` takes nothing, a getter type, a source, or both, … ``, followed by an example of
each form.

The argument's name is also the field's tag: `width` is both the local the body uses and the tag
`Symbol!("width")` that a default getter reads. A raw identifier is read by its logical name, so
`#[implicit] r#type: String` reads the field `type`. The argument's type is the type the body sees,
and it decides how the field is read, as the next sections describe.

`#[implicit]` is meaningful only where CGP rewrites a function body: in
[`#[cgp_fn]`](../macros/cgp_fn.md), in the methods of a [`#[cgp_impl]`](../macros/cgp_impl.md)
block, and in the functions of a [`#[cgp_module]`](../macros/cgp_module.md). It is not a standalone
macro, so anywhere else, such as a method of a [`#[cgp_component]`](../macros/cgp_component.md)
trait, it is left in place and fails with ``cannot find attribute `implicit` in this scope``.

### Rules

Three rules constrain an implicit argument, each rejected with a spanned error:

- **A read from the context needs `self`.** An implicit argument without a source reads its field
  from `self`, so the function must take `self` first. Otherwise the error on the argument says
  ``an implicit argument without a source reads its field from `self`, which this function does not take; …``.
  A function whose implicit arguments all have a source does not need `self`.
- **The pattern must be a bare identifier**, not a destructuring pattern (`Expected an identifier`)
  or a `mut` binding. For a mutable local, bind the injected value in the body instead. A `ref` or
  an `@` is not rejected, and has [no effect](#known-limitations).
- **A mutable implicit argument must be the only read from the context.** An argument whose type
  contains a `&mut`, whether the outer reference of `&mut T` or the inner one of `Option<&mut T>`,
  is read through `get_field_mut`, which borrows the whole context exclusively. It therefore
  requires a `&mut self` receiver, and no other implicit argument may read from `self`; otherwise
  the error says ``a `&mut` implicit argument must be the only one that reads from `self`, …``.
  Arguments with a source may stand beside it. A named getter on a mutable form is rejected as well,
  as the getter section describes.

Immutable implicit arguments have no such limit: they are shared borrows and combine freely, in any
number, on a `&self` or a `&mut self` receiver.

### Access forms

A bare argument's type decides the field type the bound requires and the conversion applied to the
read. The reference forms are shared with [`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md):

| Argument type | Field type | Conversion |
|---|---|---|
| an owned type (a path, tuple, or array) | the same type | copied through `CopyField` as a `ValueGetter` (`T: Copy`) |
| `&T` | `T` | none |
| `&str` | any type implementing `AsRef<str>` | `.as_ref()` |
| `Option<&T>` | `Option<T>` | `.as_ref()` |
| `Option<&str>` | any `Option<U>` whose `U` implements `AsRef<str>` | `.option_as_ref()` |
| `&[T]` | any type implementing `AsRef<[T]>` | `.as_ref()` |
| [`MRef<'_, T>`](../types/mref.md) | `T` | wrapped as `MRef::Ref(…)` |

A bare owned argument reads through [`CopyField`](../providers/copy_field.md), whose `ValueGetter`
impl requires the context's concrete field type to be `Copy`. An abstract type declared with only
`Clone` still works when its context wires a `Copy` type. To read a `Clone`-only field by value,
name [`CloneField`](../providers/clone_field.md), or take a borrow such as `&str` or `&[T]`. The
[v0.9.0 release notes](../../../releases/v0-9-0.md#breaking-changes) list the replacements.

A field may itself hold a borrow. A `&str` argument reads the `&'a str` or `Cow<'a, str>` field of a
`Request<'a>`, for a borrow of any length.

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

`MRef` has no mutable mirror. It borrows the field as a shared value, so it reads through
`HasField` whatever the receiver. It suits a body that wants a value that may be owned or borrowed,
without committing the field to either.

A form is recognized by its shape, since the macro cannot see what a name stands for:

- **Parentheses and fragments:** `(&str)` and a `$t:ty` fragment of a `macro_rules!` macro read as
  the type inside, and so does a referent, as in `&$t`.
- **`Option` and `MRef`:** any path that ends in the name counts, such as
  `core::option::Option<&str>`. A type of your own called `Option` is therefore taken for the
  standard one when its argument is a reference.
- **Aliases:** an alias hides its reference, so an argument of the type `Name`, for
  `type Name = &'static str;`, is read by value. `Name<'_>`, for `type Name<'a> = &'a str;`, fails
  with ``E0637: `'_` cannot be used here``.

### Getters

A getter names the provider that produces the argument's value. The argument's type decides which
trait the getter implements and whether a conversion applies:

| Argument type | Bare | Named getter `G` |
|---|---|---|
| owned `T` | `CopyField: ValueGetter<Self, Tag, Value = T>`, read with `get_value` | `G: ValueGetter<Self, Tag, Value = T>`, read with `get_value` |
| `&T` | `Self: HasField<Tag, Value = T>`, read with `get_field` | `G: FieldGetter<Self, Tag, Value = T>`, read with `get_field` |
| every other reference form | the conversion from the table above | rejected |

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
  value that borrows the field, and a `ValueGetter`'s value cannot borrow. Read `&Option<T>`, or
  `&T` for an `MRef`.
- **`&mut T` and every other mutable form:** a getter would need `MutFieldGetter`, which
  `ChainGetters` lacks. Read the field with a bare `#[implicit]`.

A getter that implements the other trait fails at the bound: `#[implicit(UseField<…>)] name: String`
fails because `UseField` is not a `ValueGetter`; write `CopyField<UseField<…>>` or
`CloneField<UseField<…>>`.

### Sources

`#[implicit(in foo)]` reads the field from the argument `foo`, which is the implicit argument's
**source**. An implicit argument without `in` has the context as its source. The access forms and
the getters work on a source as they do on the context.

A source is any argument that stands earlier in the signature, regular or implicit. The attribute
gives its name alone, because its declaration gives the type. That declaration decides which type
has the field:

| Source's declared type | Type that has the field | How the read borrows it |
|---|---|---|
| `foo: &Foo` | `Foo` | `foo` |
| `foo: Foo`, or `mut foo: Foo` | `Foo` | `&foo` |
| `foo: &mut Foo` | `Foo` | `&*foo` |

`Foo` may be an imported abstract type, a generic parameter, `Self`, or a concrete type. It may also
be a pointer to a type with the field, such as `Arc<Foo>` or `&'a Foo`, since
[`HasField`](../traits/has_field.md) reads through `Deref`. A function that already names a concrete
struct reads its fields as `config.host` and needs no source.

`in` has the same meaning here as in [`#[use_type]`](use_type.md), one for a value and the other for
a type. `#[use_type(HasBarType.Bar in Foo)]` finds the type `Bar` on `Foo` instead of `Self`, and
`#[implicit(in foo)] bar: &Bar` reads the field `bar` from `foo` instead of `self`.

#### Chains

An implicit argument can be the source of a later one, so sources form a chain. Each link reads from
the argument that it names:

```rust
#[cgp_fn]
#[impl_generics(Config, Database)]
pub fn database_url(
    &self,
    #[implicit] config: &Config,
    #[implicit(in config)] database: &Database,
    #[implicit(in database)] host: &str,
    #[implicit(in database)] port: u16,
) -> String {
    format!("db://{host}:{port}")
}
```

A chain starts at `self`, as here, or at a regular argument. It can have any length, and several
arguments can read from one link. A `&str`, a `&[T]`, or an `Option<&T>` can only end a chain. When
the type of a link does not matter, [`ChainGetters`](../providers/chain_getters.md) skips the link
in one attribute:

```rust
type HostPath =
    ChainGetters<Product![UseField<Symbol!("database")>, UseField<Symbol!("host")>]>;

#[cgp_fn]
#[impl_generics(Config)]
pub fn database_host(
    &self,
    #[implicit] config: &Config,
    #[implicit(HostPath in config)] host: &String,
) -> String {
    host.clone()
}
```

#### Returning a borrow

A function that returns a borrow of a regular source must tie its result to that source. The
implicit argument has left the signature, and Rust ties an elided lifetime of the result to `&self`.
So name the lifetime, which `#[cgp_fn]` moves onto the trait, or leave `&self` out. The examples
import abstract types from a trait `HasServerTypes`, which declares `Config`, `Server`, and `Name`:

```rust
#[cgp_fn]
#[use_type(HasServerTypes.{Config, Server})]
pub fn server_of<'a>(
    &self,
    config: &'a Config,
    #[implicit(in config)] server: &Server,
) -> &'a Server {
    server
}

#[cgp_fn]
#[use_type(HasServerTypes.{Config, Server})]
pub fn server_of_config(config: &Config, #[implicit(in config)] server: &Server) -> &Server {
    server
}
```

A result that borrows through a chain also needs a bound on the type of each link that the signature
no longer names. Below, the signature names `Config` and `Name` and not `Server`, so without
`Server: 'a` the function fails with `E0309`, "may not live long enough":

```rust
#[cgp_fn]
#[use_type(HasServerTypes.{Config, Server, Name})]
pub fn server_name<'a>(
    &self,
    config: &'a Config,
    #[implicit(in config)] server: &Server,
    #[implicit(in server)] name: &Name,
) -> &'a Name
where
    Server: 'a,
{
    name
}
```

A chain of references from `self` ties its result to `&self` as written, and needs the bound only
for a link whose type is a generic parameter, such as one from
[`#[impl_generics]`](impl_generics.md). Such a function names the lifetime of `self` for the bound:

```rust
#[cgp_fn]
#[impl_generics(Config)]
pub fn config_name<'a>(
    &'a self,
    #[implicit] config: &Config,
    #[implicit(in config)] name: &String,
) -> &'a String
where
    Config: 'a,
{
    name
}
```

A function that uses a read without returning it needs none of these. A source that the function
owns, such as `#[implicit(CloneField)] config: Config`, is a local variable, so a borrow of it
cannot be returned (`E0515`). Read it as `&Config` instead.

#### Rejected sources

The macro rejects a source that it cannot find or cannot bound. Unless noted, the error stands on
the source's name in the attribute:

| Form | What the message says |
|---|---|
| a name that no argument has | that no argument is named so |
| an argument that stands later | move it before the argument that reads from it |
| the argument itself, as `#[implicit(in bar)] bar` | name an earlier argument, or write `#[implicit]` |
| `#[implicit(in self)]` | leave `in self` out |
| a name inside a pattern, as `(foo, x): (Foo, X)` | bind the whole argument to a name |
| a `&str`, a slice, or a trait object | take a `T`, a `&T`, or a `&mut T` whose type has the field |
| an `Option<&T>` | take a `&T`, or match the option in the body |
| an `MRef<'_, T>` | take a `&T` |
| a type that holds an `impl Trait` | name the type with a generic parameter |
| a type that leaves out a lifetime, as `&Request<'_>` | name the lifetime, as `&Request<'a>` |
| a mutable read from a source, as `#[implicit(in foo)] bar: &mut Bar` (on `&mut Bar`) | read the field from `self`, or bound the source's type by `HasFieldMut` |
| in a `#[cgp_impl]`, an associated type that the block defines, as `foo: Self::Foo` (on that type) | write the type that `Foo` is set to |
| in a `#[cgp_module]`, a type over the function's own parameter or lifetime | declare the parameter in the module's `#[generics]` |

## Syntax Grammar

The attribute's arguments are an optional getter type and an optional source, at least one of them:

```ebnf
ImplicitArgs -> Getter Source? | Source

Getter -> Type

Source -> `in` IDENTIFIER
```

A bare `#[implicit]` has no arguments. `in` is a reserved word, so a getter type always ends before
it. `Source` names an argument of the same function.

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
`#[implicit] name: &str`, the bound is `HasField<Symbol!("name"), Value: AsRef<str>>` and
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

A source takes the place of `Self` in the predicate and of `self` in the read. Given a chain over
two abstract types:

```rust
#[cgp_fn]
#[use_type(HasServerTypes.{Config, Server})]
pub fn server_port(
    &self,
    config: &Config,
    #[implicit(in config)] server: &Server,
    #[implicit(in server)] port: &u16,
) -> u16 {
    *port
}
```

the impl bounds each source's type, and each binding reads from the argument before it:

```rust
impl<__Context__> ServerPort for __Context__
where
    <Self as HasServerTypes>::Config:
        HasField<Symbol!("server"), Value = <Self as HasServerTypes>::Server>,
    <Self as HasServerTypes>::Server: HasField<Symbol!("port"), Value = u16>,
    Self: HasServerTypes,
{
    fn server_port(&self, config: &<Self as HasServerTypes>::Config) -> u16 {
        let server: &<Self as HasServerTypes>::Server =
            HasField::get_field(config, PhantomData::<Symbol!("server")>);
        let port: &u16 = HasField::get_field(server, PhantomData::<Symbol!("port")>);
        *port
    }
}
```

With a getter, the source's type is the getter's context:
`#[implicit(CloneField in request)] name: String` needs
`CloneField: ValueGetter<Request, Symbol!("name"), Value = String>`.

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
`#[implicit] name: &str` contribute one `HasField<Symbol!("name"), Value: AsRef<str>>`
predicate, and two methods with the same bare owned `name: f64` contribute one
`CopyField: ValueGetter<…>` predicate. The comparison covers the type that has the field, the
field's name and type, the access form, the mutability, and the getter, so two methods reading the
same field in different ways each contribute a predicate. The name of the source does not count: two
methods that read `count` from a `first: &Request` and a `request: &Request` share one predicate.
The predicates on `Self` come first, and then those on each source's type, in the order of first
use. When bare field types differ, as with `count: u32` in one method and `count: u64` in another,
the predicates demand two `Value` types at once, and the provider fails where it is defined with
``E0284 type annotations needed: cannot satisfy `<__Context__ as HasField<…>>::Value == u32` ``,
headlined at the provider name in `#[cgp_impl(new …)]`. The `let` bindings are still emitted once
per method.

In a [`#[cgp_module]`](../macros/cgp_module.md), the conflicting-field check keys a bare argument by
the type that has the field and the field's name, and a named getter by the getter's tokens as well.
Two functions reading one field bare in different types fail the check, while fields of one name on
two types do not conflict. Two named getters on one field pass because
predicates on different getters cannot contradict each other. A named getter whose tokens match
another's is checked like a bare argument. A getter naming the function's generic parameter is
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

A function without `self` reads a field of its argument. The caller's context supplies the abstract
type `UserId`, and `Request` is any type with a `recipient` field of that type:

```rust
#[cgp_fn]
#[use_type(HasUserIdType.UserId)]
pub fn is_recipient<Request>(
    user: &UserId,
    request: &Request,
    #[implicit(in request)] recipient: &UserId,
) -> bool
where
    UserId: PartialEq,
{
    user == recipient
}

// App::is_recipient(&user, &transfer)
```

A mutable implicit argument modifies a field in place under `&mut self`:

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
- [`#[use_type]`](use_type.md): imports the abstract types that arguments and sources name.
- [`ChainGetters`](../providers/chain_getters.md): reads a nested field in one attribute, from the
  context or from a source.
- [`#[derive(HasField)]`](../derives/derive_has_field.md): supplies the field access the reference
  forms and default inner getters require.
- [`ValueGetter`](../traits/value_getter.md), [`CopyField`](../providers/copy_field.md), and
  [`CloneField`](../providers/clone_field.md): the owned-read trait and providers, with `CopyField`
  the default for bare owned arguments.
- [`#[cgp_auto_getter]`](../macros/cgp_auto_getter.md): shares the access forms, copies owned
  returns through `copy_value`, and is the choice only where an implicit argument cannot reach: a
  field of a value that a call returns or that the body builds, a field that the body writes or
  reads at a certain point, an accessor other code depends on by name, or a getter with an
  associated type inferred from the field.
- [`#[uses]`](uses.md): brings in other traits alongside implicit arguments.

## Known issues

These limits follow from where the bounds and the bindings go:

- **Two arguments of one name:** the macro does not reject them. The binding of an implicit argument
  shadows the other argument, so
  `fn both(&self, user: &User, #[implicit] name: &str, #[implicit(in user)] name: &str)` sees only
  the second `name`, with an unused-variable warning. Give one a name of its own and read its field
  through `UseField`, as `#[implicit(UseField<Symbol!("name")> in user)] user_name: &String`.
  `in name` after a repeated `name` means the nearest earlier argument.
- **A renamed `&str`:** a `&str` argument cannot name a getter, so a renamed text field is read as a
  `&String`.
- **A method's own generics:** the bound goes on the impl, where a type parameter or a lifetime of
  the method is not in scope. In a `#[cgp_impl]`, a source of type `&T` under `fn read<T>` fails
  with ``E0425: cannot find type `T` in this scope``. A `#[cgp_module]` rejects it with its own
  message.
- **A lifetime left out of a path:** for a struct `Request<'a>`, the argument `request: &Request`
  compiles, but the bound does not (`E0106`, "missing lifetime specifier"). The macro cannot see the
  omission, unlike `&Request<'_>`.
- **A getter sees only the source:** in `#[implicit(G in foo)]`, the getter's context is the type of
  `foo`. A getter written by hand that needs the wiring of the CGP context cannot find it there.
- **A source that the body moves:** a borrowed read of `request: Request` borrows it, so the body
  can move `request` only after the last use of the read (`E0505`).

## Known limitations

The macro checks only what its expansion needs, so it accepts these cases without a message of its
own:

- **A borrow of another unsized type than `str` or a slice.** An argument `path: &Path` or
  `name: &dyn Debug` compiles, and no context can have its field, since the value of a field is
  sized. The error comes at each call, where `cargo cgp check` says that the field "has type
  `PathBuf`, but `Path` is required". Changing the field to `Path` cannot help. Take a `&PathBuf`
  or a `&Box<dyn Debug>` instead.
- **A field that holds a `'static` borrow.** The macro takes each reference as a borrow of the
  field, so `label: &'static str` fails with "lifetime may not live long enough". To read the
  value, name the type by an alias, as `type Label = &'static str;`. A borrow with a lifetime of
  the function's own, as `user: &'a str`, is the same case, and its alias keeps the lifetime, as
  `User<'a>` for `type User<'a> = &'a str;`. A borrow of the borrow works too, as
  `label: &&'static str`. The advice in the message that rejects a getter there, to read a
  `&String`, does not apply to such a field.
- **An attribute on the argument.** A lint attribute has no effect, and neither has `#[cfg]`: the
  field is required although the condition is false. CGP's macros do not support `#[cfg]`.
- **Two `#[implicit]` on one argument.** The later getter and the later source count. Write both in
  one attribute, as `#[implicit(CloneField in request)]`.
- **The patterns `ref name` and `pair @ (a, b)`.** Each binds the name alone, and by value. Take a
  `&T`, or take the value apart in the body.
- **A `macro_rules!` macro that decorates a whole function.** When a macro puts `#[cgp_fn]` on an
  `$i:item`, the read from the context fails with `E0424`, "cannot find value `self` in this scope".
  Let the macro write the function's header itself.

## Source

- Parsing:
  [crates/macros/cgp-macro-core/src/functions/implicits/parse.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/implicits/parse.rs)
  extracts `#[implicit]` arguments, parses the getter and the source, enforces the identifier and
  `mut` rules, and rejects a malformed attribute and a mutable read from a source.
- Read decision and rejections:
  [crates/macros/cgp-macro-core/src/types/implicits/read.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/implicits/read.rs)
  decides `Field`, `Value`, or `Borrow`, selects `CopyField` for bare owned arguments, and carries
  each getter rejection's message.
- Per-argument model:
  [crates/macros/cgp-macro-core/src/types/implicits/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/implicits/):
  `find_source.rs` finds the argument that `in foo` names, `owner.rs` the type that has the field,
  and `context_read.rs` holds the rules on the reads from the context, each with its messages.
  `source.rs` gives the bound's type and the read's receiver, `field_read.rs` builds the predicate
  and the read, and `owner_bounds.rs` joins the predicates by type and keeps each distinct one once.
- Checks of the hosts: `cgp_impl/checks.rs` and `cgp_module/checks.rs` in
  [crates/macros/cgp-macro-core/src/types/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/).
- Argument-type-to-access mapping:
  [crates/macros/cgp-macro-core/src/functions/field/parse.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/field/parse.rs),
  with the conversions in
  [crates/macros/cgp-macro-core/src/types/getter/field_mode.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/getter/field_mode.rs).
- Implementation document (how implicit arguments are parsed and lowered, and the index of tests):
  [implementation/entrypoints/cgp_fn.md](../../implementation/entrypoints/cgp_fn.md).
