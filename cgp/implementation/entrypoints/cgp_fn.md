# `#[cgp_fn]`: implementation

`#[cgp_fn]` turns a function into a trait and one blanket impl. It takes the `#[implicit]`
arguments out of the signature, lowers the attributes, and gives the function as one method to a
builder that several macros share. The references of
[`#[cgp_fn]`](../../reference/macros/cgp_fn.md) and
[`#[implicit]`](../../reference/attributes/implicit.md) have the syntax, the refused forms, and
the expansion.

`ItemCgpFn::preprocess` does the lowering, and `PreprocessedItemCgpFn::to_items` writes the items.
The implicit arguments are in `cgp-macro-core/src/types/implicits/`, since `#[cgp_impl]` and
`#[cgp_module]` lower them too. With `#[builder]`, `to_items` adds the two items of
[a step](builder_functions.md#a-step-over-its-source).

**The imports of `#[use_type]` are resolved in the generated trait and impl,** after the body is
lowered. The implicit arguments and the calls of
[`#[handle_log]`](../asts/attributes/handle_log.md#what-the-host-injects) and
[`#[handle_error]`](../asts/attributes/handle_error.md#what-the-host-injects) come before that, so
each of them can name an import by its alias. [The transform's
document](../asts/attributes/use_type.md#usetypeattributes-and-the-three-step-transform) says
which attributes have to come before it.

## The shared builder

`BlanketTraitBuilder` writes a trait and its impl for `__Context__` from a list of methods and a
list of associated types. It is in `types/blanket_trait/builder.rs`, although `#[blanket_trait]`
does [not use it](blanket_trait.md). These are its users:

| User | Methods | Beside them |
| --- | --- | --- |
| `#[cgp_fn]` | the function | |
| [`#[cgp_module]`](cgp_module.md) | the public functions for one trait, and the private ones for another | the associated types of the module, and the predicates of `#[bounds]` |
| [a builder step](builder_functions.md#a-step-over-its-source) | the step | `type Output`, a marker as a supertrait, and the predicates of the insertion |
| [a composite](builder_functions.md#the-chains-of-a-composite) | the composite | the same, with a predicate for each step |

- **The `where` clause of the impl** has
  [the order in the reference](../../reference/macros/cgp_fn.md#expansion), and after it the
  predicates of the user in `extra_predicates`. Those and the bounds of `#[use_provider]` join the
  impl after the imports are resolved, so they go through `add_late_predicates`, which resolves
  the aliases in them. Without that call, an alias in a late predicate is an unknown name.
- **A pattern of an argument reaches only the impl.** Rust refuses a pattern in a method without a
  body (`E0642`), and a `mut` there as well. `strip_patterns` therefore gives the trait the plain
  name, or `_` for a pattern such as `(a, b)`. `LoweredMethod::to_trait_item` calls it, so the
  rule holds for each user of the builder.
- **The attributes of the function** are divided among the trait, the method, and the impl in
  `PreprocessedItemCgpFn::to_builder`. Some of them get [the wrong
  place](../../reference/macros/cgp_fn.md#known-issues) today.

## An implicit argument

An argument is lowered into an `ImplicitArgField`: its source, its field with the way to read it,
and its type. These rules hold the parts together:

- **The type of the argument decides the read.** `parse_field_type_with` turns the type into
  [a form of a read](cgp_getter.md#the-forms-of-a-read), which the getter macros share. The `mut`
  comes from the reference in the type, and the receiver only has to allow it.
- **One source gives the bound and the receiver.** `ImplicitSource` has a method `owner` for the
  type in the predicate and a method `receiver` for the expression in the body, so the two cannot
  name different sources. It keeps the name as the attribute writes it, and so an error on the
  read, or a jump to the definition, starts at that name.
- **An implicit argument needs no rule of its own as a source.** The body binds it by a `let` with
  the declared type, as it would have a regular argument. A chain follows from this.
- **A host keeps the bounds alone.** `prepend_to_block` puts the reads into the body, and an
  `ImplicitBound` then has only the type with the field and the field. The host does not see how a
  source was borrowed. `#[cgp_impl]` and `#[cgp_module]` collect the bounds of all their methods
  for one impl, where `group_by_owner` keeps each distinct one once.

The decisions are in functions over plain values. Those that can refuse an argument return an
error enum with the messages, and `extract_and_parse_implicit_args` only gives an error its place:

| Function | What it decides | Its rule |
| --- | --- | --- |
| `find_source` | which argument `in foo` means | the nearest earlier argument that binds the name |
| `owner_of` | the type with the field, and the borrow | the type behind the reference, when it has fields and a `where` clause can name it |
| `implicit_read` | a plain bound, or a bound on a getter | an owned argument always has a getter, which is `CopyField` when none is named |
| `check_context_reads` | whether the reads from `self` go together | a mutable read is alone, and each read needs a `self` |
| `group_by_owner` | the order of the predicates | `Self` first, and then the types in the order of first use |

Their docs state the results as postconditions, and the targets `implicit_source` and
`implicit_read` of `cgp-macro-tests` compare each with its postcondition. Extend the test beside a
new case.

**A mutable read is alone** because `get_field_mut` borrows the whole context while the argument
is in use. A second borrow would fail with an `E0502` or an `E0499`, on a borrow that the author
did not write. An owned argument holds no borrow once it is read, and the check refuses it too,
which is [a known issue](../../reference/attributes/implicit.md#known-issues): the reads stand in
the order of the arguments, so an owned one after the mutable one would fail.

**Without a `self`, an argument is parsed as if the context could be borrowed mutably.** A `&mut`
argument then reaches `check_context_reads`, whose message says that `self` is missing, and not
that `&mut self` is required.

## What no test covers

- **Three failures of `#[impl_generics]`:** a parameter that nothing fixes (`E0207`), one with the
  name of the trait (`E0404`), and a default. A fixture of `cargo-cgp` has the fourth,
  [a parameter in the signature](../../errors/lowering/out-of-scope-generated-name.md).
- **A read from the context under another receiver than `&self` and `&mut self`,** which is
  [a known issue](../../reference/attributes/implicit.md#known-issues).
