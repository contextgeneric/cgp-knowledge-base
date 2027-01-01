# The framework of the macros

All macros of CGP share one small framework in `cgp-macro-core`. It names CGP's items in the
generated code, builds and parses `syn` nodes, reads keywords and lists of parameters, and makes
the names of new items. This document says how each part works and which rules a macro has to
keep. The [document on spans](spans.md) covers the places of the generated tokens.

## Names of CGP items

**A macro writes the name of a CGP item through a marker.** `export_constructs!` declares one
struct for each item in
[`exports.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/exports.rs),
and quoting the struct `HasField` prints `::cgp::macro_prelude::HasField`. The expansion therefore
works without the prelude, and beside an item of the author's with the same name. The form
`CopyValue => copy_value` gives the marker another name than the item. The macros
`#[cgp_computer]` and `#[cgp_producer]` have a list of their own, in `cgp-macro-extra-core`.

A marker also protects an editor. Its tokens have the place of the whole call, so go-to-definition
on a word of the author's does not offer the item. A macro must therefore [not move a marker onto
such a word](spans.md#which-tokens-may-move).

**To let a macro write a new item,** add its marker to the list, and its name to a
`macro_prelude`, as the next section says. `cgp::macro_prelude` holds the names of the markers and
no others. No test compares the two lists.

## The facade crates

**The path of a marker is fixed, and that is why `cgp` has five facade crates.** The crates of CGP
use the macros too, and a macro writes `::cgp` there as well. Each of these crates therefore
depends on a facade under the name `cgp`, and the facade has to lie below it:

| Facade | Adds | Stands for `cgp` in |
| --- | --- | --- |
| `cgp-base` | the type-level names and the wiring traits | `cgp-type` |
| `cgp-base-extra` | `TypeProvider` and `UseType` | `cgp-error`, `cgp-log`, `cgp-log-extra` |
| `cgp-core` | errors, logging, fields, and the macros | the crates in `crates/extra/`, apart from `cgp-field-extra` |
| `cgp-extra` | the handlers | none |
| `cgp` | joins the last two | every project that uses CGP |

The other library crates, such as `cgp-field`, use no macro that writes a CGP name, so they need
no facade.

**A new name goes into the `macro_prelude` of the lowest facade whose users write it.** It has to
stand in each facade above that one too. `cgp-core` and `cgp-extra` list their names one by one.
`cgp-base` takes its names from the `macro_prelude` of `cgp-base-types` and of `cgp-component`,
and the other two take over what lies below them. A name in the wrong layer fails in a crate that
the change did not touch.

A project that gives the dependency another name meets the same fixed path, as
[a known limitation](../reference/crates-and-features.md#known-limitations).

## Building nodes

`parse_internal!` quotes tokens and parses them into the `syn` type that the place asks for. It
ends in a `?`, so it stands in a function that returns `syn::Result`. The function
`parse_internal` takes tokens that exist already. Choose by the origin of the tokens:

- **Tokens that the macro made:** `parse_internal!`. A failure is a bug of the macro, and a second
  error helps to find it. It names the `syn` type and prints the tokens without
  `::cgp::macro_prelude::`.
- **Tokens that are sure to parse:** `parse_quote!` works too. It panics on a failure, and the
  author then sees a panic of the macro and no place.
- **Tokens of the author:** `syn::parse2`. With `parse_internal!`, a mistake of the author's gives
  the second error too, with the name of an internal type. The parameters behind `new` still go
  through it, which is [a known issue](../reference/macros/cgp_impl.md#known-issues).

`syn` takes much that Rust refuses, such as a type in front of a lifetime. A node that was built
without an error can therefore still be wrong code.

## Keywords

The words `new`, `open`, and `namespace` are no keywords of Rust, so `define_keyword!` declares a
marker for each, and `Keyword<K>` parses one. A parser calls `peek_keyword` or
`parse_optional_keyword` first, which look at the next word and consume nothing when it differs.
An author therefore does not meet the error "expect keyword".

`new` stands in `#[cgp_impl]`, `delegate_components!`, a nested table, and `cgp_namespace!`.
`#[cgp_provider(new)]` takes it for a type and fails with an `E0425`, since `#[cgp_new_provider]`
is the form that declares the struct. A raw identifier is another word, so `r#new` is not read as
`new`.

## Arguments and parameters

**The macros read a name with a list more strictly than `syn` does,** since `syn` accepts a
binding, a bound, or a default where the generated code has no place for it. Three types cover
most of the input:

- **`PathWithTypeArgs`** reads a path with arguments, as `a::Foo<'a, T>`: a trait, a namespace, or
  the context behind `in`. It keeps the arguments in a field of their own, a list of `TypeArg`.
  `to_bound_tokens` prints the path as a bound with bindings, as `Trait<A, Item = u8>`.
- **`IdentWithTypeGenerics`** reads a name with parameters, as `Foo<'a, T, const N: usize>`: the
  key of a component, or a struct that `new` declares.
- **`ImplGenerics`** reads the list in front of a table or a key, as `<T: Clone>`, where bounds
  are allowed.

`IdentWithTypeArgs` is the first form for a single name. The namespace that `cgp_namespace!`
declares is read with it.

They treat these inputs differently:

| Input | `PathWithTypeArgs` | `IdentWithTypeGenerics` | `ImplGenerics` |
| --- | --- | --- | --- |
| a bound, `A: Clone` | refused | refused | accepted |
| a default, `A = B` | refused, as a binding | refused | refused, "invalid impl generics syntax" |
| `3`, `{ N }` | accepted | no parameter | no parameter |
| `const N: usize` | no argument | accepted | accepted |
| a turbofish, `Foo::<A>` | refused | refused | no such form |
| arguments before the last segment, `a<X>::Foo` | refused | no such form | no such form |
| an empty list, `<>` | accepted | accepted | refused, "invalid impl generics syntax" |
| a type in front of a lifetime | accepted | accepted | refused, "invalid impl generics syntax" |

The first two types name most mistakes in their messages. `ImplGenerics` prints the list, parses
it again, and compares the two, so it has one message for everything, and refuses `<>`, which
prints as nothing.

- **A bare `N` is a type.** The syntax does not tell a const argument from a type, so `Foo<N>`
  holds a `TypeArg::Type`.
- **Parentheses fail at the next token.** `syn` ends a path in front of them, so
  `#[use_type(Fn(u8).Output)]` gives ``expected `.` ``. The branch of `PathWithTypeArgs` with a
  message for this form does not run.
- **The context of a check is any type.** It is read as a path only for the name of the check
  trait, so a tuple works with `#[check_trait]` alone.

**`TypeGenerics` is a fourth type, with two uses.** It reads the name of a nested table, and turns
the parameters of a trait into arguments, where `const N: usize` becomes `N`. Take
`IdentWithTypeGenerics` for new input. A nested table is tried on a fork, so the messages of
`TypeGenerics` do not reach an author.

**A type from a `macro_rules!` arrives in an invisible group.** `ungrouped` takes that and any
parentheses off. Call it before a match on the form of a type, or the fragment `$t:ty` behaves
differently from the type that the author sees.

A parameter also changes its form with its place:

- **A lifetime** in the place of a type is `Life<'a>`, as in
  [the marker's tuple of parameters](entrypoints/cgp_component.md#the-provider-trait) and in the
  `PhantomData` of a struct.
- **A const** has no such form. A component cannot take one, while
  [a provider's struct](entrypoints/cgp_provider.md) and a table can.

## The order of lifetimes

**Inserting the context in front of a lifetime is right, although it looks wrong.** The macros add
the context or the provider with `insert(0, ..)`. Rust wants the lifetimes first, and refuses
`impl<C, 'a>` as well as `Foo<C, 'a>` (`E0747`). `syn` restores the order when it prints:

- **`syn::Generics`** and the arguments in a **`syn::Path`** print each lifetime first, whatever
  the order in the list.
- **`TypeArgs`** and **`TypeGenericParams`,** the lists of the framework, print what they hold.
  Tokens from them need one more step through `syn`, as `#[cgp_impl]` and `#[prefix]` take with
  `parse_internal`.

So the impl `ReferenceGetter<'a, str> for App<'a>` first holds the arguments `App<'a>, 'a, str`,
and prints `ReferenceGetter<'a, App<'a>, str>`. Code that prints one of the framework's lists
without the step gives an error on valid input. Each place that inserts a leading parameter has a
comment on this.

## Reserved names

**A name that a macro adds begins with a double underscore,** and ends with one where it can, as
`__Context__`, `__arg_0__`, and the lifetime `'__a__`. CGP reserves these names, and nothing
checks that an author keeps away from them. A type parameter `__Context__` fails with an `E0403`.
A local variable `__context__` in the body of a provider takes the place of `self` without an
error. The parameters `arg_0`, `_context`, and `_code` of `#[cgp_computer]`, and the last two of
`#[cgp_producer]`, do not follow the rule yet, which is [a known
issue](../reference/macros/cgp_computer.md#known-issues).

**A `self` becomes `__context__` under every macro that rewrites it,** whatever the author calls
the context's type. A name that followed the type, as `_ctx` for `_Ctx`, could meet a variable of
the author's. [`cargo-cgp`](../../cargo-cgp/README.md) also knows a rewritten `self` by this name.

[The rules for the generated code](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#rules-for-the-generated-code)
say what else keeps an expansion apart from the author's names, such as the trait in each call.

### Names of the standard library

**A macro writes such a name by its path in `::core`,** as `::core::result::Result::Ok`. A bare
`Ok` or `AsRef` would mean the author's own item where the module has one. The test
[author_scope/without_prelude.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/author_scope/without_prelude.rs)
expands the macros in a module without Rust's prelude, so a bare name fails its build. Give a new
macro or form an input there.

### Names from the caller's scope

Three names come from the scope of the call on purpose:

- **`Box`,** with which the variant derives build
  [the payload of an empty variant](entrypoints/derive_cgp_data.md#a-variant-without-fields).
  `cgp` links no `alloc`, so it has no `Box` to export, and a `no_std` crate has to import it.
- **`String`,** the type of the field that a getter reads for a `&str` or an `Option<&str>`, for
  the same reason. The `Option` around it is the author's own, from the return type.
- **`Sized`,** in the bound `?Sized`. It is part of Rust's syntax, and its path would only make
  each expansion longer.

## Derived names

The module `names` makes every name that follows from one in the input, such as the key
`GreeterComponent` from `Greeter`. Call its function, and do not format a name in a macro. All
macros then treat these cases alike:

- **A raw name** loses its `r#`, so `fn r#type` gives the trait `Type`.
- **A name without a form in PascalCase,** as `_2d`, gives an error that asks for a name in the
  attribute. A provider trait whose snake case is a keyword, as `Move`, gives [the module of a
  key](entrypoints/cgp_type.md#the-modules-of-the-key) no name, and an error too.
- **The place** is that of the original name, for the reason that [the document on
  spans](spans.md#a-derived-name) gives. The private module of a key has the macro's place
  instead, as [its document](entrypoints/cgp_type.md#the-modules-of-the-key) explains.

`cargo-cgp` recognizes some of these names, such as
[the walks of a dispatch](asts/dispatch.md#the-names), so a change to one changes the tool too.

## Doc comments

**Each public item that a macro adds has a doc comment,** so that a crate which denies
`missing_docs` can use the macros. A new macro or item gets an input in
[generated_docs.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/src/generated_docs.rs),
which denies the lint. The file has no `#[cgp_new_provider]`. An item gets its text in one of
these ways:

- **The author's text is copied** to what stands for the author's item. The provider trait, the
  forwarding impls, and the dyn-compatible trait have the text of the consumer trait. The method
  of a `#[cgp_fn]` has that of the function, and the associated type and the alias of a module
  have that of the type.
- **A line names the source** of any other item, such as a key, its module and its short name, the
  struct of a provider, the trait of a `#[cgp_fn]` or a module, a step, a table, or the companion
  of a data type. A function without a doc gets such a line too.
- **A paragraph follows the copied text** on the provider trait and on the dyn-compatible one. It
  names the key, which an editor then shows on the trait.
- **`#[doc(hidden)]`** stands on the traits of a dispatch walk and on the inner module of a
  `#[cgp_module]`.

An attribute macro sees a doc comment as an attribute of the item. On the call of a macro such as
`cgp_namespace!`, the comment does not reach the macro, and a namespace has no other place for
one. `delegate_components!` takes a comment in front of `new`, inside the call.

## Building on another macro

**A macro that extends another one builds that macro's node and calls its method.** It does not
write a call of the macro. `#[cgp_impl]` hands its impl to `ItemCgpProvider`, the type that
`#[cgp_provider]` parses into. `#[cgp_computer]` builds [two such
nodes](entrypoints/cgp_computer.md), one for the provider and one for its table. This has three
advantages:

- **The expansion is final in one pass,** so the compiler does not call a second macro.
- **The names stay qualified.** A written `delegate_components!` would work only where the author
  has imported it.
- **The rules of the inner macro hold,** since the same code lowers the node.

Set each field that the inner parser would read from its attribute, such as `new` and the key of
an `ItemCgpProvider`.
