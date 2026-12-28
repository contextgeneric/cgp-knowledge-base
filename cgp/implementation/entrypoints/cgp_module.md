# `#[cgp_module]`: implementation

`#[cgp_module]` turns an inline module into one blanket trait, with a private trait for the private
functions, by inferring each module type's parameters, emitting its inner item and its alias,
rewriting the module types in each function by position, and lowering each function as `#[cgp_fn]`
lowers its single function. This document covers how that works internally; for the accepted syntax
and the complete expansion a user sees, read the reference document
[reference/macros/cgp_module.md](../../reference/macros/cgp_module.md).

## Entry point

The macro is driven by the thin `cgp_module` function in
[cgp-macro-lib/src/cgp_module.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_module.rs),
which parses the item into a `syn::ItemMod` and the attribute into an optional trait-name `Ident`,
then runs the two-stage pipeline:

```rust
let item_cgp_module = ItemCgpModule { ident, item_mod };
let items = item_cgp_module.preprocess()?.to_items()?;
```

All real logic lives in `cgp-macro-core`, in the [`cgp_module` AST stack](../asts/cgp_module.md).

## Pipeline

The macro moves through two stages:

- **preprocess** sorts the module's items with `ModuleItems::sort`, parses `ModuleAttributes`
  (`#[generics]` beside the `FunctionAttributes` `#[cgp_fn]` parses), adds `#[handle_error]`'s
  `Error` import, resolves the trait name, and runs the checks. It then infers the module types'
  parameters, emits each type's item and alias, builds the `pub` types' associated types
  with their `#[bounds]` predicates, and lowers each function: its module types rewritten by
  `RewriteModuleTypes::in_functions`, its implicit arguments extracted, its `#[handle_log]` and then
  `#[handle_error]` calls rewritten, and their bounds joined across functions, each once.
- **to_items** builds the public trait and its impl, and the private trait and its impl when the
  module has private functions, each from a `BlanketTraitBuilder`, the builder `#[cgp_fn]` shares.
  The traits take the companion attributes with module types in their trait form, as
  `Self::Amount`, and the impls take them as aliases over `Self` through
  `in_impl_bounds`; each impl's predicates then pass `in_lowered_impl_bounds`, so an
  implicit argument's `HasField` or getter predicate names `Amount<Self>`. The private module and
  its glob re-export follow.

## Generated items

The macro emits two items: the module, private and under its own name, and `use module::*` with the
module's visibility. The module holds, in order, the user's `use` declarations, the inner module
when a type moves into it, the other types and the aliases, the public trait and its impl, and the
private trait `__{Trait}Private` and its impl. The public trait's generated doc reads "The trait for
the `money` module.", and a type or a function without a doc gets one, so a crate that denies
`missing_docs` accepts the expansion.

The **inner module**, as `transfers_types`, holds each struct and enum with parameters, so that the
type and its alias `Amount<Context>` can have one name. These reasons decide its form:

- **Its name holds the module's own,** because the re-export carries it into the parent. With one
  fixed name, two public modules in a parent would export it twice. rustc warns of that
  (`ambiguous_glob_reexports`), and an impl by hand could not name either of them.
- **It is `pub` and `#[doc(hidden)]`:** an impl by hand and a value built outside name the type in
  it, while rustdoc shows the alias alone.
- **`use super::*` gives it the author's names,** private imports included. The
  [limits in the reference](../../reference/macros/cgp_module.md#known-limitations) follow from it.
- **The re-export names the module without `self::`.** That prefix would settle the clash with a CGP
  module called like the inner one. It would also break every CGP module inside a function, which
  `self::` does not reach.

The traits and the impls take the companion attributes in two forms, `Self::Amount` and
`Amount<Self>`, because each place reads a module type differently. A trait's `where` clause that
named the bare alias would lack its argument (`E0107`), and an impl predicate that named
`Self::Amount` would make the impl depend on itself (`E0275`).

## Behavior and corner cases

- **The shared `where` clause:** the implicit-argument bounds, the error bounds, and the log bounds
  of every function join one list each, so both impls require what any function needs, and the
  functions call each other in any direction. The private impl leaves out `Self: Trait`, which would
  make the module types opaque in the private functions (`E0609`).
- **Implicit arguments of one field:** two functions that read one field as different types would
  give the shared clause two equality bounds (`E0284`), so `reject_conflicting_implicit_fields`
  rejects them. Its key holds the type that has the field, the field name, and a named getter's
  tokens. Predicates on different getters or on fields of two types therefore do not conflict, and
  a `&str` or a `&[T]` argument asks only for a conversion and pins nothing.
- **A function's own parameters:** `reject_implicit_method_generics` runs on the extracted
  arguments. It rejects a type or const parameter of the function in an argument's type or getter,
  and a parameter or a lifetime in a source's type, since the shared clause sees none of them.
- **A module type as a source:** the bound names the type as `Self::Amount` after the function's
  rewrite, and `RewriteModuleTypes::in_lowered_impl_bounds` turns it into `Amount<Self>`, as for a
  field's type.
- **`#[generics]`:** the traits take the parameters with their bounds and defaults, and the impls
  without the defaults, since an impl rejects a default. `ModuleParam` keeps each parameter's kind:
  every module type takes the module's lifetimes, before its own, and the type and const parameters
  after its abstract types, a const declared with its type. The inner items and the forms over
  `Self` put the module's lifetimes before a reference's own, and the name checks hold lifetimes
  apart from the names of types.
- **Private aliases inlined:** a private module alias inlined into an inner item takes a reference's
  lifetimes for its own lifetimes and the other arguments for its type and const parameters, in
  order, with a const's default where the reference gives none; a const argument given to a type
  parameter reaches rustc as written.
- **The capture rule:** a module type captures when it reaches an abstract type, a module generic,
  or `Self`, and every type of a module with `#[generics]` captures; `capture_module_generics`
  widens each capturing type's inferred list to every module generic, and every capturing type's
  alias declares `Context`, a type over abstract types imported `in` another context included.
- **`Self` in a module type:** `collect_type_mentions` records a bare `Self` as a mention of the
  context, and `RewriteModuleTypes::in_type_body` writes it as `__Context__` in the inner item and
  `Context` in the alias; the context parameters take the type's own span, so rustc's `E0091` points
  at the user's type.
- **`#[async_trait]`:** copied onto both traits and both impls; the copies sit inside the module,
  so the body imports it.
- **`#[use_provider]`:** a module type in its bound stays as written.
- **Generic module types:** a `pub` type with its own type parameters becomes a generic associated
  type, and its `#[bounds]` declare the associated type's bounds without an impl predicate.

## Builder steps

A `pub` function's [`#[builder]`](../../reference/attributes/builder.md) becomes a step over the
module trait:

- **Lowering:** `take_builder_attribute` in `item.rs` takes the attribute off the function before
  its method is built, so it reaches neither the method nor rustc, and rejects a second one. The
  function's signature goes into a `ModuleBuilderStep` after the rewrite of its module types,
  without its implicit arguments, and with its `#[cfg]` attributes.
  `reject_module_builder_attributes` rejects the builder attributes on the module, and
  `reject_item_attributes` rejects `#[builder]` on a private function and `#[use_builder]` and
  `#[finalize]` on any function.
- **Signature:** `RewriteModuleTypes::in_step_signatures` in `rewrite.rs` turns each `Self::Amount`
  of a `pub` module type in the step's signature into `<Self as Module>::Amount`, since the step's
  trait lacks the module's associated types. When an argument names a module type, the step's trait
  takes the module trait as a supertrait. The return type needs it only in a record step, whose
  `IsRecordBuilderStep` marker names the record. A field step's trait declares `Self::Output` in the
  return type's place, and its marker names only the field's tag.
- **Items:** `to_builder_step_items` in `preprocessed.rs` calls `#[cgp_fn]`'s `to_builder_items`
  with the module trait and its generics, the module's `#[use_type]` imports, its shared attributes
  with the function's `#[cfg]`, and `pub` visibility. The steps' items follow the traits inside the
  module.

## Failure modes

The macro adds no field for a parameter a capturing type leaves unused and leaves the error to
rustc, as the design decided: a module generic or lifetime left unused fails with `E0392` on the
inner item, pointing at the `#[generics]` parameter, and the context left unused fails with `E0091`
on the alias, pointing at the type's name. The reference names the `PhantomData` fix. The macro adds
no outlives bound either: a type that borrows an abstract type for a module lifetime fails with
`E0309` on the impl until the module states the bound, as the reference describes. A private module
type that names `Self` needs `where Self: Sized` on the functions whose signatures name it
(`E0277`). An open import that omits a defaulted trait argument of a generic associated type fails
with `E0107` on the pin. A module function that names a module type inside another macro's call
fails with `E0284`, since the rewrite of a body does not read the call's tokens.

The unused parameters, the missing outlives bound, the missing `Self: Sized`, the omitted default,
and the name in a macro's call form a class of the catalog. So do an open import of a type without
abstract types or of a lifetime its alias lacks, and a use of a module type that does not open it or
name its context. It is the catalog's
[module type parameter mismatch](../../errors/lowering/module-type-parameters.md) class, whose
`cargo-cgp` fixtures sit under `lowering/module-type-parameters/`. A module's attribute trait
missing from its body and an open import's alias missing from the consumer's scope are
[out-of-scope generated names](../../errors/lowering/out-of-scope-generated-name.md), and a module
function called on a context that misses its dependency is an
[unsatisfied dependency](../../errors/hidden/unsatisfied-dependency.md).

## Known issues

The reference's [Known issues](../../reference/macros/cgp_module.md#known-issues) list the
user-visible cases. Two are implementation limits:

- **The rewrite sees only bare names,** so `self::Amount` and a module type inside a macro
  invocation stay as written.
- **`#[cfg]` on an item that adds a predicate** leaves the predicate on the shared clause, since
  attributes on `where` predicates are unstable; the combination is unsupported.

## Snapshots

The `cgp_modules` target of `cgp-tests` owns the `snapshot_cgp_module!` snapshots, apart from the
builder step's, which
[builder_functions/module_step.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/module_step.rs)
pins as `expand_cache_setup`: the step's trait and impl after the module trait, without the
function's `#[builder]` or its implicit argument in the trait's method.

- [cgp_modules/expand_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/expand_types.rs):
  a struct over two abstract types, a plain struct, and a type alias, with their associated types.
- [cgp_modules/expand_predicates.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/expand_predicates.rs):
  an implicit argument of a module type and `#[bounds]`, whose impl predicates name the alias.
- [cgp_modules/bounds_on_imports.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/bounds_on_imports.rs):
  `#[bounds]` that name a type the module imports. The impl predicate names the type through its
  trait.
- [cgp_modules/expand_private_functions.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/expand_private_functions.rs):
  a public and a private function that call each other, with the private trait and its impl.
- [cgp_modules/expand_emission.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/expand_emission.rs):
  a private and a `pub` module, with the re-export's visibility and its `allow`.
- [cgp_modules/expand_module_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/expand_module_generics.rs):
  a module with `#[generics]`, whose types take the context and every module generic, a body's
  `Self` as `__Context__`, and an alias default.
- [cgp_modules/expand_lifetime_const_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/expand_lifetime_const_generics.rs):
  a module with `#[generics('a, T, const N: usize = 3)]`, whose struct, enum, tuple struct, and type
  alias take `'a` first and `N` with its type, and whose impl carries the user's outlives bound.

## Tests

The behavioral tests run modules through the real macro, one test per file in the `cgp_modules`
target:

- [transfers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/transfers.rs): the design's
  `transfers` module end to end, with a raise through `#[handle_error]` and a private function.
- [derives.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/derives.rs): derives bound the abstract
  types, so a context that is neither `Clone` nor `Debug` holds and clones a module type.
- [plain_consumers.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/plain_consumers.rs): plain imports
  through builders, getters, `#[bounds]`, and a consumer's own bound.
- [generic_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/generic_types.rs): a module type with
  its own parameter as a generic associated type.
- [types_only.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/types_only.rs): a module of types alone,
  imported by a second module.
- [imports.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/imports.rs): `use` and `pub use` in the body.
- [module_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/module_generics.rs) and
  [generic_defaults.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/generic_defaults.rs):
  `#[generics]` on the types and the traits, and a parameter's default kept off the impls.
- [lifetime_and_const_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/lifetime_and_const_generics.rs):
  lifetime and const `#[generics]` end to end: a lifetime alone and a const alone, a borrowed
  abstract type with the user's outlives bound, every kind of module type with the lifetime first, a
  private type with a lifetime of its own, a lifetime's bound, and `#[cgp_fn]` consumers that open a
  type by a lifetime of their own or by `'static`.
- [self_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/self_context.rs): `PhantomData<Self>` names
  the context in a type without abstract types, and a unit struct of a generic module becomes a
  tuple struct.
- [implicit_sources.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/implicit_sources.rs):
  `#[implicit(in amount)]` over a public and a private module type, over the module's type and
  lifetime `#[generics]`, and fields of one name on two types.
- [logging.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/logging.rs) and
  [async_functions.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/async_functions.rs): `#[handle_log]`
  and `#[async_trait]` on a module.
- [recursion.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/recursion.rs): functions
  that recurse directly, through each other across the public and the private trait, in a generic
  module, and over a recursive module type. Its `async fn`s recurse through `Box::pin`, without
  which rustc rejects the recursion with `E0733`.
- [foreign_imports.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/foreign_imports.rs): a module type over
  an abstract type imported `in` another context, which names the context as `PhantomData<Self>`,
  alone and beside one of the module's context.
- [cfg_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/cfg_items.rs): `#[cfg]` on a type and on a
  function, on and off.
- [name_resolution.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/name_resolution.rs): an attribute that
  names its trait through `super::`.
- [private_self_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/private_self_types.rs): a private type that
  names `Self` needs `where Self: Sized` on the function whose signature names it, and not on one
  that only builds it and calls that function.
- [near_misses.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/cgp_modules/near_misses.rs): the near misses of the
  name checks, which the macro accepts, with a `pub` type that borrows for the module's lifetime, an
  implicit argument over the module's const, and a `#[generics]` parameter named apart from an
  import.
- The `open_*` files test [open imports](../asts/attributes/use_type.md#openmoduletypes) of module
  types from consumers, and `open_generic_modules.rs` opens a generic module's types by the
  trait's arguments, a generic associated type by its own, a default-filled argument, and `in`
  another context; `open_hand_written.rs` opens a hand-written trait's associated type with a
  lifetime argument.

- [builder_functions/module_step.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/builder_functions/module_step.rs):
  a field step and an initializer in modules, a module type as a step's value and argument, a
  composite whose `#[use_type]` imports a module type, a generic module's step, an async step, a
  `#[handle_error]` module's step, and a step under `#[cfg]`; and the unit test of
  `RewriteModuleTypes::in_step_signatures` in `cgp-macro-tests`'
  [module_types/step_signatures_qualify_projections.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/step_signatures_qualify_projections.rs).

The library's `generated_docs` module and `cgp-no-std-tests` each hold a module, so the build checks
the generated docs and the `no_std` build. The rejections are pinned in
[parser_rejections/cgp_module.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/cgp_module.rs),
each with its message: a module without an inline body, each unsupported item kind, restricted
visibilities, companion attributes on items, `#[bounds]` outside a public type, a public type with a
lifetime of its own, implicit arguments that disagree on a field's type through a bare read or one
named getter or through two sources of one type, a getter or a source that names a method generic,
duplicate names, and each name collision, the inner items' `__Context__`, a type's own lifetime or
const named like a `#[generics]` one, and a `#[generics]` parameter named like an import in each
import form included, with a test that runs the macro on the near miss of each; the passing cases of
the field check are pinned by `accepts_two_getters_on_one_field` and
`accepts_one_field_name_on_several_types`.

## Source

- Entry point: `cgp_module` in
  [cgp-macro-lib/src/cgp_module.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_module.rs).
- Pipeline and its AST types:
  [cgp-macro-core/src/types/cgp_module/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_module/),
  documented in [asts/cgp_module.md](../asts/cgp_module.md).
- Trait and impl builder:
  [cgp-macro-core/src/types/blanket_trait/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/blanket_trait/builder.rs).
- Snapshot macro: `snapshot_cgp_module!`, as [snapshot_macros.md](snapshot_macros.md) lists.
