# Derived names

The module `names` makes every name that a macro gives to an item after a name in its input, such as
the key `GreeterComponent` after the provider trait `Greeter`. A macro calls the function for the
name it needs, and does not format one itself, so the names of all macros keep the same rules.

## Shared rules

Each function takes an `Ident` and returns one, under these rules:

- **A raw name loses its `r#`,** which cannot stand inside a longer identifier. So a record `r#type`
  gets the builder `__Partialtype`.
- **The result has the span of the name it starts from,** as [Error spans](../../README.md#spans)
  requires. Only the context argument has the call-site span.
- **The result is an identifier.** A name around another one adds a prefix or a suffix that makes it
  so. Where the result can be none, the function returns an error or `None`.

## Names in PascalCase

`pascal_case_ident` names the trait of a function, a module, or a builder step's method, and the
provider of a `#[cgp_computer]` or `#[cgp_producer]` function. It splits the name at underscores and
makes the first letter of each word a capital, in any script, leaving the rest unchanged. So
`rectangle_area` gives `RectangleArea`, `getHTTP` gives `GetHTTP`, and `été` gives `Été`.

A name whose form is no identifier is an error at the name: `_2d` gives `2d`, `__` gives nothing,
and `self_` gives the keyword `Self`. The message ends with the caller's `remedy`, such as
``name the trait in the attribute, as `#[cgp_fn(Name)]` ``.

## The context argument

`context_value_ident` names the argument that stands for `self` in a provider's methods, after the
context type. It puts an underscore before each capital that does not follow an underscore or start
the name, lowers every letter, and wraps the result as `__…__`. So `Rectangle` gives
`__rectangle__`, and an acronym splits letter by letter. A name that starts with an underscore gets
no others, so `__Context__` gives `__context__`.

## Source

- The functions are in
  [cgp-macro-core/src/names.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/names.rs).
