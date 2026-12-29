# Reading context fields

A provider reads values from the fields of its context, and often from the fields of its arguments
too. This guide is about reading both with an argument that looks like an ordinary parameter, rather
than with a getter trait declared just to fetch the value.

This guide is the value-level counterpart to [writing providers](writing-providers.md): the same
move from visible machinery to an ordinary-looking parameter, applied to reading a field.

## Read context fields with implicit arguments

Read a value from a context field with an [`#[implicit]`](../reference/attributes/implicit.md)
argument, in a [`#[cgp_impl]`](../reference/macros/cgp_impl.md) provider method just as in a
[`#[cgp_fn]`](../reference/macros/cgp_fn.md) or a function of a
[`#[cgp_module]`](../reference/macros/cgp_module.md), rather than declaring a getter trait with
[`#[cgp_auto_getter]`](../reference/macros/cgp_auto_getter.md). An implicit argument names both a
local variable and the field it is read from, so the field access reads like an ordinary parameter
and the `HasField` machinery stays out of sight. This is the default way to pull a field into a
provider, and it covers the great majority of field reads: a value used throughout a body is bound
once at the top, and a value shared across several methods is simply declared as an implicit
argument on each. The getter-trait version pairs a `#[cgp_auto_getter]` declaration with a
`#[uses(...)]` import:

```rust
#[cgp_auto_getter]
pub trait HasDimensions {
    fn width(&self) -> &f64;
    fn height(&self) -> &f64;
}

#[cgp_impl(new RectangleArea)]
#[uses(HasDimensions)]
impl AreaCalculator {
    fn area(&self) -> f64 {
        self.width() * self.height()
    }
}
```

collapses to a provider that reads the two fields directly:

```rust
#[cgp_impl(new RectangleArea)]
impl AreaCalculator {
    fn area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
        width * height
    }
}
```

An implicit argument copies an owned `Copy` value, as the `f64` here, and takes a `&T` by
reference without cloning. It covers the reads of the provider's own context, including a field
that several providers each consume.

## Read an argument's fields with a source

Read a field of another argument with `#[implicit(in request)]`, where `request` is an earlier
argument of the same function. It replaces a getter trait whose only use is to read that field. In
the getter-trait version, the trait takes the context as a parameter, so that its return type can
name the context's `UserId`, and the function bounds the request type by it:

```rust
#[cgp_auto_getter]
#[use_type(HasUserIdType.UserId in App)]
pub trait HasRecipient<App> {
    fn recipient(&self) -> &UserId;
}

#[cgp_fn]
#[use_type(HasUserIdType.UserId)]
pub fn is_recipient<Request>(&self, user: &UserId, request: &Request) -> bool
where
    Request: HasRecipient<Self>,
    UserId: PartialEq,
{
    user == request.recipient()
}
```

An implicit argument with a source needs neither the trait nor the bound:

```rust
#[cgp_fn]
#[use_type(HasUserIdType.UserId)]
pub fn is_recipient<Request>(
    &self,
    user: &UserId,
    request: &Request,
    #[implicit(in request)] recipient: &UserId,
) -> bool
where
    UserId: PartialEq,
{
    user == recipient
}
```

The source can be an implicit argument as well, so `#[implicit] config: &Config` followed by
`#[implicit(in config)] host: &str` reads part of a field without fixing the type of the whole. A
function that already names a concrete type, as `config: &AppConfig`, reads `config.host` and needs
neither form. [Sources](../reference/attributes/implicit.md#sources) gives the rules on the order of
the arguments, on the source's type, and on returning a borrow.

The cost is a longer signature. When many functions read the same several fields of one type, a
getter trait that groups the fields can still be the shorter choice.

## Keep getter traits for the other reads

Declare a getter trait with `#[cgp_auto_getter]` only where an implicit argument cannot reach the
field, or cannot read it at the right time:

- **A value that is not an argument:** a call returns it, or the body builds or matches it.
- **A write to another type, or a read at a certain point of the body:** an implicit argument is
  read before the body runs, and a source gives only shared and owned reads.
- **A named accessor:** other code depends on the trait through `#[uses(HasName)]` or a supertrait.
- **An abstract field type:** the getter's associated type is inferred from the field
  (`type Name; fn name(&self) -> &Self::Name;`), so the type stays abstract for callers.

On a type other than the context, the function requires the getter as a `where` bound on that type,
as `Request: HasBasicAuthHeader<Self>`.

Both idioms read a plain `&T` by reference, and a slice from any type with `AsRef<[T]>`. They
differ on text: a `&str` argument reads any type with `AsRef<str>`, such as `Box<str>`, and [a
`&str` getter only a `String`](../reference/macros/cgp_auto_getter.md#known-issues). An
`Option<&str>` differs in the same way. Owned values are `Copy`-only by default. A bare owned
implicit argument copies through `CopyField`, and one of a non-`Copy` type names
`#[implicit(CloneField)]`. A getter trait's owned return copies through `copy_value` and needs
`&T` for a borrowed value.

Avoid [`#[cgp_getter]`](../reference/macros/cgp_getter.md) in ordinary code. It builds a full
wireable component so the source field name can be chosen at wiring time through a
[`UseField`](../reference/providers/use_field.md) provider, and that flexibility is reserved for the
advanced case where you want full control over the context implementation: deciding per context
which field a getter reads from, or supplying the value by means other than a same-named field. For
the common case of reading a field, an implicit argument is the form to write, with
`#[cgp_auto_getter]` held back for the getter-only cases above.

## Related guides

- [Writing providers](writing-providers.md): the `#[cgp_impl]` provider these arguments live in.
- [Importing abstract types](importing-abstract-types.md): for a getter whose return type is an
  abstract type shared across contexts.
- [Guides summary](README.md#summary): the cheat-sheet across all the guides, and the cases where a
  getter trait is still the right tool.
