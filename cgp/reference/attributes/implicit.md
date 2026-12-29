# `#[implicit]`

`#[implicit]` on a function argument reads the argument from a field of the context. The caller
does not pass it, and the public signature does not show it. With `#[implicit(in foo)]`, the field
belongs to an earlier argument, `foo`, instead.

## Purpose

The attribute makes a field that a function needs look like a parameter. `#[implicit] width: f64`
says that the function needs a `width` of type `f64`. Written by hand, the function would bound
its context by `HasField<Symbol!("width"), Value = f64>` and call `get_field` in its body.

```rust
use cgp::prelude::*;

#[cgp_fn]
pub fn describe(
    &self,
    #[implicit] name: &str,
    #[implicit] width: f64,
    #[implicit] height: f64,
) -> String {
    format!("{name}: {}", width * height)
}

#[derive(HasField)]
pub struct Rectangle {
    pub name: String,
    pub width: f64,
    pub height: f64,
}

fn print_description(rectangle: &Rectangle) {
    println!("{}", rectangle.describe());
}
```

The text is borrowed, and the two numbers are copied. `Rectangle` is a value context here. Every
other type that derives [`HasField`](../traits/has_field.md) and has the three fields gets
the method as well.

An implicit argument is the default way to read a field of a function's own context.
[Reading context fields](../../guides/reading-context-fields.md) says when a getter trait is
needed instead.

## Syntax

The attribute stands on an argument of a [`#[cgp_fn]`](../macros/cgp_fn.md), of a method in a
[`#[cgp_impl]`](../macros/cgp_impl.md) block, or of a function in a
[`#[cgp_module]`](../macros/cgp_module.md). It takes a getter, a source, both, or nothing:

| Argument | What it reads |
| --- | --- |
| `#[implicit] name: &str` | the field `name` of the context |
| `#[implicit(CloneField)] name: String` | the same field, through the [getter](#getters) `CloneField` |
| `#[implicit(in request)] name: &str` | the field `name` of the argument `request`, its [source](#sources) |
| `#[implicit(CloneField in request)] name: String` | that field, through the getter |

The name of the argument is the name of the field, and a raw name counts without its `r#`, so
`r#type: &str` reads the field `type`. The macro refuses every other form, such as an empty list
or two getters, with a message that shows the forms above.

No other macro takes the attribute. [`#[cgp_builder]`](../macros/cgp_builder.md) refuses it with a
message of its own. In a method of a `#[cgp_component]` trait, or on a `#[cgp_computer]` function,
it fails with ``cannot find attribute `implicit` in this scope``.

### Rules

The macro refuses an argument that breaks one of these rules, with a message on it:

- **A plain name.** A pattern such as `(a, b)` and a `mut count` are refused. Take the value
  apart, or bind it again as mutable, in the body.
- **A `self` to read from.** A function without `self` has no context to read, so each of its
  implicit arguments needs a source. The function takes `&self` or `&mut self`, since a read
  borrows the context. A `self` by value is a [known issue](#known-issues).
- **One mutable read alone.** An argument with a `&mut` in its type, as `&mut T` or
  `Option<&mut T>`, borrows the whole context mutably. It needs `&mut self`, and no other implicit
  argument may read from `self`. Arguments with a source may stand beside it. Shared reads combine
  in any number, also under `&mut self`.

### Access forms

The type of a bare argument decides how the field is read, and which type the field must have:

| Argument | The field | Mutable form | Its field |
| --- | --- | --- | --- |
| an owned `T`, such as a path, a tuple, or an array | `T`, which is `Copy` | | |
| `&T` | `T` | `&mut T` | `T` |
| `&str` | any type with `AsRef<str>` | `&mut str` | any type with `AsMut<str>` |
| `&[T]` | any type with `AsRef<[T]>` | `&mut [T]` | any type with `AsMut<[T]>` |
| `Option<&T>` | `Option<T>` | `Option<&mut T>` | `Option<T>` |
| `Option<&str>` | an `Option` of any type with `AsRef<str>` | `Option<&mut str>` | `Option<String>` |
| [`MRef<'_, T>`](../types/mref.md) | `T` | | |

**An owned argument is copied.** Whether the field is `Copy` is checked where the function is
used, so an argument of an abstract type works in each context that sets the type to a `Copy` one.
For a `String`, take a `&str`, or name [`CloneField`](../traits/value_getter.md).

**An `Option<&str>` has a bound of its own,** `Value: OptionAsRef<str>`, because an
`Option<String>` does not implement `AsRef<str>`. The trait has one impl, for any `Option<U>` with
`U: AsRef<T>`, and its method `option_as_ref` gives an `Option<&T>`. So the field may be an
`Option<String>`, an `Option<Box<str>>`, or an `Option<Cow<str>>`. `OptionAsRef` comes from
`cgp::core::field::traits`, for a bound written by hand.

**A field may itself hold a borrow.** A `&str` argument reads the `&'a str` or the `Cow<'a, str>`
of a `Request<'a>`, for a borrow of any length.

**The type of the argument decides whether the read is mutable,** and not the receiver. A `&[T]`
under `&mut self` is a shared read. An `MRef` is one too, for a body that takes a value which is
owned or borrowed.

**An `Option` of a borrow needs a sized type.** The macro refuses `Option<&[u8]>` and
`Option<&dyn Debug>`, and names the form to read instead, as `Option<&Vec<u8>>` from an
`Option<Vec<u8>>`. It cannot see that a path such as `Path` is unsized, so `Option<&Path>` fails
with an `E0277` on the function. Read `Option<&PathBuf>` instead.

**A form is recognized by its shape,** since the macro cannot see what a name stands for:

- **Parentheses and fragments:** `(&str)` and a `$t:ty` fragment of a `macro_rules!` macro read as
  the type inside, and so does a referent, as in `&$t`.
- **`Option` and `MRef`:** any path that ends in the name counts, such as
  `core::option::Option<&str>`. A type of your own called `Option` is therefore taken for the
  standard one when its argument is a reference.
- **Aliases:** an alias hides its reference, so an argument of the type `Name`, for
  `type Name = &'static str;`, is read by value. `Name<'_>`, for `type Name<'a> = &'a str;`, fails
  with ``E0637: `'_` cannot be used here``.

### Getters

A getter names the provider that reads the value. Use one to clone a field, or to read a field
that has another name or lies inside another field:

```rust
use cgp::core::field::impls::{CloneField, UseField};
use cgp::prelude::*;

#[cgp_fn]
pub fn greeting(
    &self,
    #[implicit(CloneField)] title: String,
    #[implicit(UseField<Symbol!("first_name")>)] name: &String,
) -> String {
    title + " " + name
}
```

The type of the argument decides which trait the getter implements. A getter converts nothing, so
the argument has exactly the type that the getter returns:

| Argument | Getter |
| --- | --- |
| an owned `T` | a [`ValueGetter`](../traits/value_getter.md) with the `Value` `T`, such as `CloneField` or `CopyField<UseField<…>>` |
| `&T` | a [`FieldGetter`](../traits/has_field.md) with the `Value` `T`, such as [`UseField<…>`](../providers/use_field.md) or [`ChainGetters<…>`](../providers/chain_getters.md) |

A getter of the other kind, as `#[implicit(UseField<…>)] count: u32`, compiles, and each use of
the function then fails on the missing `ValueGetter`. Wrap it, as `CopyField<UseField<…>>`.

The macro refuses a getter on every other form, and its message names the argument to read
instead:

| Argument | Reason | Read instead |
| --- | --- | --- |
| `&str`, `&[T]` | the `Value` of a `FieldGetter` is sized | `&String`, `&Vec<T>` |
| `Option<&T>`, `Option<&str>` | the value of a `ValueGetter` cannot borrow | `&Option<T>` |
| `MRef<'_, T>` | the same | `&T` |
| each mutable form | `ChainGetters` cannot write | the field itself, without a getter |

The providers come from `cgp::core::field::impls`, and the traits from `cgp::core::field::traits`.
A bare argument needs no import.

### Sources

`#[implicit(in foo)]` reads the field from the argument `foo`. The bound then stands on the type
of `foo`, so a function reads from a value of an abstract or a generic type without a getter
trait. Here, any `Request` with a `recipient` of the context's `UserId` serves:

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

A source is any argument that stands earlier in the signature, regular or implicit, and the
attribute gives its name alone. The access forms and the getters work on it as on the context,
apart from the mutable forms. Its declared type decides which type has the field:

| Declaration | Type with the field | The read borrows |
| --- | --- | --- |
| `foo: &Foo` | `Foo` | `foo` |
| `foo: Foo`, or `mut foo: Foo` | `Foo` | `&foo` |
| `foo: &mut Foo` | `Foo` | `&*foo` |

`Foo` is an abstract type, a generic parameter, `Self`, or a concrete type. It may also be a
pointer to the type with the field, such as `Arc<Foo>`, since [`HasField`](../traits/has_field.md)
reads through `Deref`. A function that names a concrete struct can read `config.host` directly.
When the field's type is an abstract type of the source, import it from there, as
`#[use_type(HasBarType.Bar in Foo)]` with `#[implicit(in foo)] bar: &Bar`.

Two more rules follow from the bound:

- **Name each lifetime of a source's type.** For a `struct Request<'a>`, write
  `request: &Request<'a>`. The macro refuses `&Request<'_>` with a message. It cannot see that
  `&Request` leaves a lifetime out, so that form fails with an `E0106`, "missing lifetime
  specifier".
- **A getter sees the source alone.** In `#[implicit(G in foo)]`, the context of `G` is the type
  of `foo`. A getter written by hand cannot use the wiring of the function's own context there.

#### Chains

An implicit argument can be the source of a later one, so a function reads a nested field without
fixing the types on the way:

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
arguments can read from one link. A `&str`, a `&[T]`, an `Option<&T>`, and an `MRef` can only end
a chain.

When the body does not need a link, [`ChainGetters`](../providers/chain_getters.md) skips it in
one attribute:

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

A function that returns a borrow of a regular source has to tie its result to that source. The
implicit argument has left the signature, and Rust ties an elided lifetime of the result to
`&self`. So name the lifetime, or leave `&self` out. A named lifetime becomes [a parameter of the
trait](../macros/cgp_fn.md#known-limitations), so generic code writes `for<'a> ServerOf<'a>`, also
in `#[uses]`. The examples import their types from a trait `HasServerTypes`, which declares
`Config`, `Server`, and `Name`:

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

A result that borrows through a chain also needs a bound on the type of each link that the
signature does not name. Without `Server: 'a`, this function fails with an `E0309`, "may not live
long enough":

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

A chain of references from `self` ties its result to `&self` as written. It needs the bound only
for a link whose type is a generic parameter, such as one from
[`#[impl_generics]`](impl_generics.md), and fails with an `E0311` without it. The bound needs a
name for the lifetime of `self`:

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

A source that the function owns, such as `#[implicit(CloneField)] config: Config`, is a local
variable, so a borrow of it cannot be returned (`E0515`). Read it as `&Config` instead.

#### Rejected sources

The macro refuses these sources. Unless noted, the message stands on the source's name in the
attribute:

| Form | What the message says |
| --- | --- |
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
| a mutable read, as `#[implicit(in foo)] bar: &mut Bar` (on `&mut Bar`) | read the field from `self`, or bound the source's type by `HasFieldMut` |
| in a `#[cgp_impl]`, an associated type that the block sets, as `foo: Self::Foo` (on that type) | write the type that `Foo` is set to |
| in a `#[cgp_module]`, a type over a parameter or a lifetime of the function | declare the parameter in the module's `#[generics]` |

## Syntax Grammar

The arguments of the attribute are a getter, a source, or both:

```ebnf
ImplicitArgs -> Getter Source? | Source

Getter -> Type

Source -> `in` IDENTIFIER
```

A bare `#[implicit]` has no arguments. `in` is a reserved word, so the type of the getter always
ends before it.

## Expansion

Each argument becomes a bound of the impl and a `let` at the top of the body. This function has a
borrowed argument, an owned one, and one with a source:

```rust
#[cgp_fn]
pub fn log_line<Request>(
    &self,
    request: &Request,
    #[implicit] prefix: &str,
    #[implicit] level: u8,
    #[implicit(in request)] path: &String,
) -> String {
    format!("{prefix} {level} {path}")
}
```

The trait keeps only the regular argument, and the reads follow the order of the arguments:

```rust
pub trait LogLine<Request> {
    fn log_line(&self, request: &Request) -> String;
}

impl<__Context__, Request> LogLine<Request> for __Context__
where
    Self: HasField<Symbol!("prefix"), Value: AsRef<str>>,
    CopyField: ValueGetter<Self, Symbol!("level"), Value = u8>,
    Request: HasField<Symbol!("path"), Value = String>,
{
    fn log_line(&self, request: &Request) -> String {
        let prefix: &str =
            AsRef::as_ref(HasField::get_field(self, PhantomData::<Symbol!("prefix")>));
        let level: u8 =
            <CopyField as ValueGetter<Self, Symbol!("level")>>::get_value(self, PhantomData);
        let path: &String = HasField::get_field(request, PhantomData::<Symbol!("path")>);

        format!("{prefix} {level} {path}")
    }
}
```

A borrow bounds the type with the field, and an owned argument bounds its getter. A named getter
takes the place of `CopyField`, or for a `&T` gives a bound on `FieldGetter`. With a source, the
context of that bound is the type of the source, as in
`CloneField: ValueGetter<Request, Symbol!("user"), Value = String>`.

### Several methods in one impl

The methods of a `#[cgp_impl]` block share one impl, so its `where` clause has the bounds of all
of them, and equal bounds stand there once. Each method needs the fields of the others to be
there. Two methods may read one field in different ways, as `&str` and as `CloneField` into a
`String`.

**Two bare arguments cannot read one field as two types.** A `count: u32` in one method and a
`count: u64` in another fail where the provider is defined, with an
``E0284 type annotations needed: cannot satisfy `<CopyField as ValueGetter<…>>::Value == u32` ``.
Two borrows, `&u32` and `&u64`, give the same error on `<__Context__ as HasField<…>>::Value`. An
owned `u32` beside a `&u64` compiles, and then no context can use the provider.

A `#[cgp_module]` has one impl too, and refuses
[two types for one field](../macros/cgp_module.md#rejected-modules) with a message.

## Known issues

- **A function that takes `self` by value cannot read from it.** Severity: medium. Confidence:
  confirmed. Under `self`, `mut self`, `Box<Self>`, `Arc<Self>`, and `Pin<&mut Self>`, each read
  from the context fails with an `E0308` on the macro, "expected `&__Context__`". The read should
  borrow the context, as a read from a source by value does. Read the field in a function that
  takes `&self`, and call that one. `ImplicitSource::receiver` passes `self` as it stands.
- **An owned argument is refused beside a mutable one.** Severity: medium. Confidence: confirmed.
  `count: u32` with `name: &mut String` gives the message on the mutable read alone, although a
  copy or a clone that is read first holds no borrow of the context. Take the value in another
  function, and pass it on: `go(&mut self, #[implicit] count: u32)` calls `self.add(count)`, and
  `add` has the mutable argument. A fix would read the owned arguments first, and starts in
  `check_context_reads`.
- **`self: &mut Self` is not taken for `&mut self`.** Severity: low. Confidence: confirmed. A
  mutable argument is refused there with "&mut self is required". Under a `mut self`, which the
  check lets pass, it fails with an `E0308`. `extract_and_parse_implicit_args` looks at the `mut`
  of the receiver, which means something else in both.

## Known limitations

The macro checks only what its expansion needs, so most of these cases compile, or fail without a
message of its own:

- **A mutable read beside another borrow from `self`.** Rust sees that two fields are apart only
  in a concrete struct, and the generated impl knows the context by its bounds. Bound the context
  by [`HasFieldMut`](../traits/has_field.md), and access one field after the other in the body.
- **A renamed or nested field as a `&str`.** A getter returns the type of the field, and a `str`
  is unsized. Read a `&String`.
- **A parameter of the method.** The bound goes on the impl, where a type parameter or a lifetime
  of the method is not in scope, so `fn read<T>(&self, #[implicit] value: &T)` in a `#[cgp_impl]`
  fails with an `E0425`. Give the parameter to the component. A `#[cgp_fn]` moves its parameters
  onto the trait, so they work there.
- **An associated type that the block sets.** In a `#[cgp_impl]` with `type Output = u32;`, an
  argument `#[implicit] count: Self::Output` fails with an `E0275`, "overflow evaluating the
  requirement", since the bound of the impl would depend on the impl. Write `count: u32`.
- **Two arguments of one name.** An implicit argument hides an earlier one, and any regular one,
  of its name, with at most a warning on an unused variable. Give it a name of its own, and read
  the field through `UseField`, as
  `#[implicit(UseField<Symbol!("name")> in user)] user_name: &String`. After a repeated `name`,
  `in name` means the nearest earlier argument.
- **A borrow of another unsized type than `str` or a slice.** An argument `path: &Path` or
  `name: &dyn Debug` compiles, and no context can have its field, since the value of a field is
  sized. The error comes at each use, where `cargo cgp check` says that the field "has type
  `PathBuf`, but `Path` is required". Changing the field to `Path` cannot help. Take a `&PathBuf`
  or a `&Box<dyn Debug>` instead.
- **A borrow that the field holds.** The macro takes each reference as a borrow of the field, so
  `label: &'static str` fails with "lifetime may not live long enough", and so does
  `user: &'a str` for a lifetime of the function. To read the value, name the type by an alias, as
  `type Label = &'static str;` or `type User<'a> = &'a str;`. A borrow of the borrow works too, as
  `label: &&'static str`. The message that refuses a getter there advises a `&String`, which such
  a field is not.
- **An attribute on the argument.** A lint attribute has no effect, and neither has `#[cfg]`: the
  field is required although the condition is false. CGP's macros do not support `#[cfg]`.
- **Two `#[implicit]` on one argument.** The later getter and the later source count. Write both
  in one attribute, as `#[implicit(CloneField in request)]`.
- **The patterns `ref name` and `pair @ (a, b)`.** Each binds the name alone, and by value. Take a
  `&T`, or take the value apart in the body.
- **A `macro_rules!` macro that decorates a whole function.** When a macro puts `#[cgp_fn]` on an
  `$i:item`, a read from the context fails with an `E0424` on `self`. Let the macro write the
  function's header itself.
