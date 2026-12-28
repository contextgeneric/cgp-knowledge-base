# The `cgp_module` AST stack

`#[cgp_module]` parses into an `ItemCgpModule`, whose `preprocess` sorts and checks the module,
infers its types' parameters, emits their items and aliases, and lowers its functions into a
`PreprocessedItemCgpModule`, whose `to_items` emits the module and its re-export. The
[entrypoint document](../entrypoints/cgp_module.md) gives the pipeline; this page covers the types
and the pure functions behind it.

## `ItemCgpModule` and `ModuleItems`

`ItemCgpModule` holds the attribute's optional trait name and the `ItemMod`. `ModuleItems::sort`
splits the module's body into its `use` declarations, its module types as `ModuleTypeItem`s (a
struct, an enum, or a type alias), and its functions, and rejects a module without an inline body
and every other item kind. `ModuleAttributes` holds the `#[generics]` parameters beside the
`FunctionAttributes` that `#[cgp_fn]` parses, `parse_type_bounds` reads a module type's
`#[bounds(...)]` lists, and `MODULE_LEVEL_ATTRIBUTES` names the attributes an item cannot carry.

## The checks

The checks in `checks.rs` are pure functions, each with its postcondition in its doc:
`reject_restricted_visibility`, `reject_item_attributes`, `reject_public_lifetimes`,
`reject_name_collisions`, `reject_implicit_method_generics`, and
`reject_conflicting_implicit_fields`, which compares the field types `pinned_field_type` gives each
implicit argument's bound across the module's functions, for each type that has the field.
`reject_name_collisions` reads `ReservedNames`: the trait's name, the `#[use_type]` imports, the
type and const `#[generics]` parameters, and the `#[generics]` lifetimes, held apart from the names
of types. No `#[generics]` parameter, imported alias, or module type may be named `__Context__`, no
`#[generics]` parameter may take an imported alias's name, and a module type's own lifetime or const
may not take a `#[generics]` name.

## Parameter inference

`collect_type_mentions` (`mentions.rs`) reads, from each module type's fields, variants, alias body,
and `where` clause, the abstract-type aliases, the `#[generics]` parameters, and a bare `Self`
through the shared `bare_alias_ident` guard, and the module types it names as single-segment paths
with or without arguments, so a path of more than one segment counts as neither.
`infer_module_type_params` (`params.rs`) grows each type's set through the types it mentions until
no set changes, so recursive and mutually recursive types end with finite lists, and orders each set
as `Self`, the `#[use_type]` aliases, and then the `#[generics]` parameters.
`capture_module_generics` then gives every capturing type every type and const module generic, in
declaration order, and in a module with `#[generics]` every type captures. A const named only in an
expression, as `[u8; N]`, is not a mention, and the capture still gives it to every type of the
module. The module's lifetimes reach every type through `ModuleTypeNames::new`, not the inference.

## `ModuleTypeNames` and the emitted types

`ModuleTypeNames` (`names.rs`) maps each module type's name to whether it is `pub`, its inferred
parameters, the module's lifetimes, and its kind: an item, or an alias with its generics and body.
A parameter is a `ModuleParam`: the context, an abstract type, or a module generic, which keeps
its declaration without bounds and with its default, so a const is declared with its type.
`has_params`, `has_inner_item`, and `module_generics` answer the rewrites' questions.
[`inner_module_ident`](../functions/derive/idents.md) names the inner module, as `transfers_types`,
and `inner_path` gives the one path that every reference to an inner item takes, as
`transfers_types::Amount`. The path resolves inside the inner module too, through its
`use super::*`, so no rewrite has to know which of the two modules it writes for.

In `types.rs`, `inner_item` emits a struct or an enum with parameters for the inner module, and
`plain_item` a type without parameters, both without `#[bounds]`. An inner item declares the
module's lifetimes before the type's own, and `__Context__` first among its parameters when its body
reaches `Self`. It stands one module deeper than the author wrote it, so `raise_visibility` gives a
private type or field `pub(super)`, and a path from `super` one more `super`.
`context_alias` emits the alias `Amount<Context, T>`, or
`Tag<'a, Context, T, const N: usize>` with module lifetimes, over the projections that
`UseTypeAttributes::resolved_specs_for(Context)` gives. The alias declares every type and const
module generic, with its default when the type has no type or const parameters of its own, and
carries the item's doc comment and `#[cfg]`, and `#[allow(dead_code)]` when private.

## The rewrites

The place of a reference decides the form of a module type's name, so `RewriteModuleTypes`
(`rewrite.rs`) is one visitor with a constructor for each place. A constructor sets what the visitor
reads, a bare name or a projection on `Self`, and the `NameForm` that it writes:

| Constructor | Place | Reads | Writes for a type with parameters |
| --- | --- | --- | --- |
| `in_type_body` | an inner item or an alias | `Amount` | `transfers_types::Amount<Currency, Quantity>`, or an alias's body |
| `in_functions` | a function, and a bound on the traits | `Amount` | `Self::Amount`, or `Mismatch<Self>` for a private type |
| `in_impl_bounds` | a bound that the author writes for the impls | `Amount` | `Amount<Self>` |
| `in_lowered_impl_bounds` | the predicates of each built impl | `Self::Amount` | `Amount<Self>` |
| `in_step_signatures` | a builder step's signature | `Self::Amount` | `<Self as Transfers>::Amount` |

A type without parameters keeps its name in each of them, apart from a `pub` one in a projection.
These rules go beyond the table:

- **Arguments:** the module's lifetimes stand before the reference's own, and its type and const
  generics after the context, as `Mismatch<'a, Self, T, N>`.
- **Bodies of types:** an alias becomes its body, with its own lifetimes, types, and consts replaced
  by the reference's arguments, inlined once when it is recursive. A bare `Self` becomes
  `__Context__` in an inner item and `Context` in an alias.
- **Bodies of functions:** a struct or an enum in an expression or a pattern becomes its inner item,
  as `transfers_types::Amount { .. }`. A nested item keeps its names.

`module_type_in_impls` gives a `pub` type's value on the impl in the form `Amount<Self>` too.

## `PreprocessedItemCgpModule`

`PreprocessedItemCgpModule` (`preprocessed.rs`) holds the trait's name, the module's name,
visibility, and remaining attributes, the attributes copied onto the traits and impls, the companion
attributes in their trait form and their impl form, the generics with and without defaults, the
`use` declarations, the emitted types, the associated types and their `#[bounds]` predicates, the
public and private methods, and the implicit, error, and log bounds of every function.
`to_items` builds the traits and impls through `BlanketTraitBuilder`, then each `pub` function's
builder step from its `ModuleBuilderStep`, and wraps them in the private module and its re-export,
as [entrypoints/cgp_module.md](../entrypoints/cgp_module.md#builder-steps) describes.

## Tests

The `module_types` target of `cgp-macro-tests` holds the unit tests of the pure functions, one
file each:

- [inference_matches_reachability.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/inference_matches_reachability.rs): inference agrees with
  a depth-first model on every graph of three types and two aliases.
- [capture_takes_every_module_generic.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/capture_takes_every_module_generic.rs):
  `capture_module_generics` against a filter model, exhaustively, with and without `#[generics]`.
- [inference_orders_generics_after_aliases.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/inference_orders_generics_after_aliases.rs):
  the order of the inferred parameters.
- [mentions_by_position.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/mentions_by_position.rs) and
  [mentions_of_generic_module_types.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/mentions_of_generic_module_types.rs): what
  `collect_type_mentions` reads, and
  [mentions_of_self.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/mentions_of_self.rs) its reading of a
  bare `Self` beside the near miss `Self::Amount`.
- [inner_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/inner_items.rs), [context_aliases.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/context_aliases.rs), and
  [generic_aliases_take_their_arguments.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/generic_aliases_take_their_arguments.rs): the hidden
  items, the aliases, and a generic alias inlined with its arguments or defaults, its own lifetime
  and const included, and a const argument given to a type parameter passed as written.
- [recursive_aliases_end.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/recursive_aliases_end.rs): a recursive alias is inlined once.
- [function_rewrite_by_position.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/function_rewrite_by_position.rs): each position against
  each kind of module type.
- [nested_items_keep_their_names.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/nested_items_keep_their_names.rs): a nested item stays
  as written.
- [impl_predicates_name_aliases.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/impl_predicates_name_aliases.rs) and
  [self_projections_in_impl_predicates.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/self_projections_in_impl_predicates.rs): the two
  impl rewrites.
- [module_generics_follow_self.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/module_generics_follow_self.rs):
  every type of a generic module takes the context and every module generic on its alias and on
  every form over `Self`.
- [self_names_the_context.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/self_names_the_context.rs): a
  body's `Self` becomes the inner item's `__Context__` and the alias's `Context`, also when reached
  through another type.
- [lifetime_and_const_generics.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/module_types/lifetime_and_const_generics.rs): the module's
  lifetimes lead every declaration and reference, a const keeps its type, and a lifetime alone makes
  every type capture.

## Source

- [cgp-macro-core/src/types/cgp_module/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_module/): `item.rs`, `items.rs`,
  `attributes.rs`, `checks.rs`, `mentions.rs`, `params.rs`, `names.rs`, `module_type.rs`,
  `types.rs`, `rewrite.rs`, and `preprocessed.rs`.
- The builder of the traits and impls:
  [cgp-macro-core/src/types/blanket_trait/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/blanket_trait/builder.rs).
