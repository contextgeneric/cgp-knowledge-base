# Implicit arguments

Implicit arguments are a programming model in which a provider is written like an ordinary function
taking arguments, where arguments marked `#[implicit]` are sourced not from the caller but from
fields of the context, or from fields of another argument.

## The idea

A provider almost always needs values from its context, and CGP makes asking for them look like
asking for function parameters. Instead of declaring a `HasField` bound and calling `get_field`
inside the body, the author writes a normal-looking parameter, `#[implicit] width: f64`, that reads
as "this function needs a `width` of type `f64`." The macro removes that parameter from the public
signature, adds the matching field bound, and binds the value at the top of the body, so the code
keeps the shape of a plain function while behaving like a provider that pulls its inputs from the
context.

This framing is the recommended on-ramp to CGP precisely because it requires no new vocabulary. A
programmer who understands functions and arguments can write a complete provider without first
meeting `HasField`, type-level symbols, or `PhantomData` tags; those mechanics stay hidden behind a
parameter that looks ordinary. The model defers the underlying machinery until the author has a
reason to care about it.

## How CGP expresses it

An implicit argument is a function parameter carrying the
[`#[implicit]`](../reference/attributes/implicit.md) attribute, whose name doubles as the context
field name it reads from. Three macros take the attribute:
[`#[cgp_fn]`](../reference/macros/cgp_fn.md), which turns a free function into a trait with a
single blanket implementation, [`#[cgp_module]`](../reference/macros/cgp_module.md), which does so
for the functions of a module, and [`#[cgp_impl]`](../reference/macros/cgp_impl.md), which writes
a provider for an existing component. In each, the marked argument disappears from the signature
and is fetched from the context instead.

```rust
use cgp::prelude::*;

#[cgp_fn]
pub fn rectangle_area(&self, #[implicit] width: f64, #[implicit] height: f64) -> f64 {
    width * height
}
```

The desugaring is the impl-side dependency pattern applied to values: each implicit argument
becomes a predicate on the generated impl and a `let` binding that reads the value at the top of
the body. An owned argument becomes a
[`CopyField: ValueGetter<Self, Tag, Value = T>`](../reference/traits/value_getter.md) predicate
and a `get_value` binding; a reference argument becomes a
[`HasField`](../reference/traits/has_field.md) bound and its conversion. The function above
generates a `RectangleArea` trait whose method takes no arguments, and a blanket impl requiring
`CopyField: ValueGetter<Self, Symbol!("width"), Value = f64>` and the matching `height` predicate,
with `width` and `height` copied from the context before the body runs. The same rewrite happens
identically inside a [`#[cgp_impl]`](../reference/macros/cgp_impl.md) method, where the predicates
join the provider impl's `where` clause. The predicates are satisfied by any context that derives
[`HasField`](../reference/traits/has_field.md) and has fields of the matching names and types,
where the type of a bare owned form is `Copy`. No wiring is involved for `#[cgp_fn]`, since its
blanket impl applies to every context that has the fields.

Because the argument name is the field name, the values are addressed by name through the type-level
symbol [`HasField`](../reference/traits/has_field.md) uses internally, and the whole
`Symbol!`/`get_field`/`PhantomData` apparatus stays out of sight. What the author sees is a function
with arguments; what the compiler sees is a provider with injected dependencies.

## Reading from another argument

An implicit argument can also read a field of an earlier argument, which it names with `in`. A
provider that handles a request needs fields of the request as often as fields of its context, and
`#[implicit(in request)] user_id: &UserId` asks for one in the same way:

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
```

The argument `request` is the **source** of `recipient`, as the context is the source of an argument
without `in`. The bound goes on the source's type, `Request: HasField<Symbol!("recipient"), …>`, and
the binding reads from `request`. The function works for every request type that derives `HasField`
and has the field, without a getter trait for the two to share. Since nothing here reads from
`self`, the function does not take it.

Sources can form a chain, because an implicit argument can be the source of a later one. With
`#[implicit] config: &Config` and then `#[implicit(in config)] host: &str`, a function reads part of
a field of its context without fixing the type of the whole field.
[Sources](../reference/attributes/implicit.md#sources) gives the rules: the order, the types that a
source can have, and how a function returns a borrow of one.

## Access rules

The argument type controls how the field is read, following a small set of rules so that the body
receives a value of exactly the declared type. An owned argument type, such as `f64`, is read by
value through [`CopyField`](../reference/traits/value_getter.md), which requires the context's
concrete field type to be `Copy`; the body gets a copy while the context keeps its field. A
non-`Copy` owned value needs `#[implicit(CloneField)]` to opt into a clone, such as
`#[implicit(CloneField)] name: String`. A reference argument reads a field that satisfies its bound:
a `&str` argument reads any field that implements `AsRef<str>`, such as `String`, with `.as_ref()`,
letting the body borrow without forcing the context to store a `&str`. A plain `&T` argument borrows
a field of type `T` directly, which includes a field whose type is itself a reference: a field of
type `&'a Config` is read as `&&'a Config`.

A named getter, `#[implicit(GetterType)]`, replaces the default reader: an owned argument's getter
implements [`ValueGetter`](../reference/traits/value_getter.md), and a `&T` argument's getter
implements [`FieldGetter`](../reference/traits/has_field.md), with no conversion applied. Getters on
`&str`, slices, option references, `MRef`, and mutable forms are rejected with a message naming the
form to read instead; [`#[implicit]`](../reference/attributes/implicit.md#getters) has the table and
messages.

Getter traits in [`#[cgp_auto_getter]`](../reference/macros/cgp_auto_getter.md) take the same
reference forms. But a getter that returns a `&str` or an `Option<&str>` [reads only a
`String`](../reference/macros/cgp_auto_getter.md#known-issues), while an argument also reads a
`Box<str>`. Their owned returns copy by value through `copy_value`, checking `Copy` on the trait's
declared return type. A getter trait that returns a non-`Copy` owned value fails at its
definition; return `&T` instead. The shared rule of thumb is that the declared type is what the
body works with, and the macro inserts whatever conversion, a copy or an `.as_ref()`, bridges it
to the stored field.

## When to use which

An implicit argument is the default way to read a field of the context or of another argument, and
a getter trait is the exception for the reads that an implicit argument cannot express. Their
[access rules](#access-rules) are nearly the same, so the choice depends on what the value *is*.
An implicit argument treats the value as a private input to one provider: it is bound as a local
at the top of the method and used freely from there, which covers reading a field once, using it
throughout a body, or declaring it on each of several methods that need it. This is the form to
reach for whenever a provider simply needs a value from its context.

The form depends on where the value with the field comes from, and on how the function uses the
field:

| The field is needed | Form |
|---|---|
| from the context | `#[implicit]` |
| from a value whose concrete type the function names, as `config: &AppConfig` | ordinary field access, `config.host` |
| from another argument, regular or implicit, whose type is abstract or generic | `#[implicit(in config)]` |
| from a value that a call returns, or that the body builds or matches | a getter trait |
| to be written on another type, or read at a certain point of the body | a getter trait |
| through an accessor that other code names, as in `#[uses(HasName)]` or a supertrait | a getter trait |
| with its type hidden from callers, as an associated type inferred from the field | a getter trait |

An implicit argument copies an owned `Copy` value, borrows a `&T` without cloning, or names
`CloneField` for an owned `Clone` value, and it is read before the body runs. It covers a field
that several providers each consume, declared as the same implicit argument in each. When many
functions read the same several fields of one type, a getter trait that groups them can still be
the shorter choice.

A getter trait written with [`#[cgp_auto_getter]`](../reference/macros/cgp_auto_getter.md) covers
the remaining rows. On another type, the function requires it as a `where` bound on that type, as
`Request: HasBasicAuthHeader<Self>`. Everywhere else, prefer the implicit argument. The full
wireable getter,
[`#[cgp_getter]`](../reference/macros/cgp_getter.md), is a further step still, reserved for the
advanced case of choosing the source field per context at wiring time.

## Related constructs

The [`#[implicit]`](../reference/attributes/implicit.md) attribute is the construct itself, usable
inside [`#[cgp_fn]`](../reference/macros/cgp_fn.md) and
[`#[cgp_module]`](../reference/macros/cgp_module.md), which produce a single-implementation trait
with no wiring, and inside [`#[cgp_impl]`](../reference/macros/cgp_impl.md), which produces a
provider for a [`#[cgp_component]`](../reference/macros/cgp_component.md). They desugar reference
arguments into [`HasField`](../reference/traits/has_field.md) bounds, and owned arguments into
[`ValueGetter`](../reference/traits/value_getter.md) predicates on `CopyField` or a named getter.
A context meets both with `#[derive(HasField)]`.

For the narrow cases an implicit argument cannot reach, such as a field of a returned value, a
named shared accessor, or a getter with an inferred associated type,
[`#[cgp_auto_getter]`](../reference/macros/cgp_auto_getter.md) is the getter-trait counterpart;
everywhere else, a provider reading a field should prefer an implicit argument. The whole model is
value-level [impl-side dependencies](impl-side-dependencies.md): an implicit argument is a context
dependency injected through a `where`-clause field or getter bound and dressed as a function
parameter.
