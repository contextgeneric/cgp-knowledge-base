# `Path!`

`Path!(@app.error.ErrorRaiserComponent)` writes a type-level path: a
[`PathCons`](../types/path_cons.md) list of segments that a wiring table can hold as one key.

## Purpose

CGP uses a path where a component's name alone does not say which entry is meant, as behind a
[`#[prefix]`](../attributes/prefix.md) or for one type of a component. The whole path is one key,
which [`RedirectLookup`](../providers/redirect_lookup.md) looks up.

The macro itself is seldom needed. The same `@` syntax stands in the entries of
[`delegate_components!`](delegate_components.md) and [`cgp_namespace!`](cgp_namespace.md), in
`#[prefix]`, and in [`#[default_impl]`](../attributes/default_impl.md). `Path!` writes such a path
where a type is expected. For a general list of types, use [`Product!`](product.md), which has no
rule on names.

## Syntax

A path is an `@` and one or more segments with dots between them:

```rust
Path!(@app)
Path!(@app.error)
Path!(@app.error.ErrorRaiserComponent)
```

**The spelling of a segment decides whether it is a string or a type.** A single name that begins
with a lowercase ASCII letter is a string, unless it is the name of a primitive type. Everything
else is a type:

| Segment | Read as |
| --- | --- |
| `app`, `my_type`, `f`, `u2` | the string, as `Symbol!("app")` |
| `r#type`, `r#Foo` | the string without the `r#`, as `Symbol!("type")` and `Symbol!("Foo")` |
| `ErrorRaiserComponent`, `_Foo` | the type of this name |
| `u32`, `bool`, `char`, `str`, and the other primitive types | the primitive type |
| `Vec<u8>`, `&'static str`, `self::my_type` | the type |

So a raw name is the way to write a string that is a keyword or begins with a capital letter.

A segment has to be a type in Rust's syntax. A keyword such as `type`, a number, or a string literal
is refused, and so is a path that ends in a dot. The error stands at the place, and lists what a
type can begin with.

## Syntax Grammar

The input is an `@` and one or more segments:

```ebnf
PathInput   -> `@` PathSegment ( `.` PathSegment )*

PathSegment -> Type
```

A key of `delegate_components!` or `cgp_namespace!` also takes groups and generic parameters in a
segment, as [`delegate_components!`](delegate_components.md) defines. The value after `=>`,
`#[prefix]`, and `#[default_impl]` take the plain form alone.

## Expansion

The segments become a list that ends in `Nil`:

```rust
// Path!(@app.error.ErrorRaiserComponent)
PathCons<
    Symbol!("app"),
    PathCons<
        Symbol!("error"),
        PathCons<ErrorRaiserComponent, Nil>,
    >,
>
```

An `@`-key of a table or a namespace ends in a generic parameter and not in `Nil`, so that it covers
every longer path. For that reason, `cargo cgp expand` prints such a key as a raw `PathCons` list,
and other paths in the `Path!(@…)` form.

## Examples

This route is the path at which `DefaultNamespace` looks up the component that raises errors:

```rust
use cgp::core::error::ErrorRaiserComponent;
use cgp::prelude::*;

type ErrorRoute = Path!(@cgp.core.error.raiser.ErrorRaiserComponent);
```

A context binds the same path in its table, without the macro:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error.raiser.ErrorRaiserComponent.String: ReturnError,
    }
}
```

## Known issues

- **A name that begins with `_` or a non-ASCII letter is read as a type.** Severity: low.
  Confidence: confirmed. `@_app` and `@été` fail with an `E0425`, "cannot find type". They should be
  strings, as other lowercase names are. A raw name works, as `@r#_app`. The test on the first
  letter is in `PathElement::parse`.

## Known limitations

- **The macro does not notice a segment of the wrong kind.** `@app` is a string and `@App` a type,
  and `@app.my_type` is a string although a type `my_type` exists. Each compiles, and names an entry
  that nobody wrote. A [`check_components!`](check_components.md) then reports the missing entry
  with the path. A macro sees only the name and cannot look the type up. Write a lowercase type by a
  path, as `self::my_type`.
