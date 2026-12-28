# `#[use_builder(...)]`

`#[use_builder(Step => Name, ...)]` on a [`#[cgp_builder]`](../macros/cgp_builder.md) function
declares one chain of builder steps that the function's body calls, and binds the output of each
step that takes a `=> Name` to a type parameter of the composite's impl.

## Purpose

A composite builder is generic over the partial record it consumes. The compiler therefore checks
its body against bounds rather than against one concrete record. `#[use_builder]` states those
bounds: each step's trait on the output of the step before it, starting from `Self`. A name after
`=>` lets the body and the function's `where` clause refer to the partial record after that step,
and the composite returns the last step's name, which becomes its `Output`.

## Syntax

Each attribute holds one chain, its steps in the order the body calls them, separated by commas.
A step is the path of a builder trait, which [`#[builder]`](builder.md) or another
`#[cgp_builder]` generates, with its own arguments if it has any, and an optional `=> Name`:

```rust
#[cgp_builder]
#[use_type(HasErrorType.Error)]
#[use_builder(BuildConfig => WithConfig, BuildDatabase => WithDatabase)]
pub fn build_config_and_database(self, text: &str) -> Result<WithDatabase, Error> {
    let with_config: WithConfig = self.build_config(text)?;

    with_config.build_database()
}
```

The chains follow these rules:

- **Repeated attributes:** each `#[use_builder]` declares a chain of its own, and several declare
  branches that the body chooses among, as
  [`#[cgp_builder]`](../macros/cgp_builder.md#branching-composites) describes. Attributes never join
  into one longer chain.
- **Names:** a `=> Name` may follow any step. A name repeated across chains, at any step, states
  that those outputs are one type. A step without a name gets a hidden parameter,
  `__Chain{c}Step{s}__`.
- **Shared steps:** two steps with the same input and the same trait path, with its arguments, take
  one output: the name that one of them gives, or the first chain's hidden name when neither names
  it. The steps after a shared step share by the same rule, from its one output.
- **The last step:** every chain ends at the composite's one output. Either every chain names its
  last step, with one shared name, or none does. A last step without a name is allowed only
  under [`#[finalize]`](finalize.md), where the output takes the hidden name `__Last__`.
- **Step arguments:** a step written with its own arguments, as `BuildLabel<T>`, takes the `Output`
  binding inside the same angle brackets, as `BuildLabel<T, Output = Built>`.
- **Shadowing:** a name hides any type of the same name in the body and the `where` clause, so a
  name should describe the partial record, as `WithConfig`, rather than repeat a record's name.

## Syntax Grammar

The grammar covers the tokens inside one `#[use_builder(...)]`:

```ebnf
UseBuilderArgs -> UseBuilderStep ( `,` UseBuilderStep )* `,`?

UseBuilderStep -> TypePath ( `=>` IDENTIFIER )?
```

`TypePath` is the builder trait's path, with its generic arguments.

## Expansion

The chain becomes one `where` predicate per step, and each name becomes an impl type parameter, in
the order the chains first name them. The `build_config_and_database` example expands to this impl
header, as the `builder_functions` target's snapshot pins it:

```rust
impl<__Context__, WithConfig, WithDatabase> BuildConfigAndDatabase for __Context__
where
    Self: HasErrorType,
    Self: BuildConfig<Output = WithConfig>,
    WithConfig: BuildDatabase<Output = WithDatabase>,
    WithConfig: HasErrorType<Error = <Self as HasErrorType>::Error>,
    WithDatabase: HasErrorType<Error = <Self as HasErrorType>::Error>,
```

A predicate that two chains share, such as a common first step, appears once. The last two
predicates come from the composite's `#[use_type]` import, which bounds every step output, as
[`#[cgp_builder]`](../macros/cgp_builder.md#shared-abstract-types) describes.

## Examples

Two chains that share their first step and their last name, and differ in between, let the body
build the database or the cache first:

```rust
#[cgp_builder]
#[use_type(HasErrorType.Error)]
#[use_builder(BuildConfig => WithConfig, BuildDatabase, BuildCache => Built)]
#[use_builder(BuildConfig => WithConfig, BuildCache, BuildDatabase => Built)]
pub fn build_in_either_order(self, text: &str, database_first: bool) -> Result<Built, Error> {
    let with_config: WithConfig = self.build_config(text)?;

    if database_first {
        Ok(with_config.build_database().build_cache())
    } else {
        Ok(with_config.build_cache().build_database())
    }
}
```

The middle steps take the hidden names `__Chain0Step1__` and `__Chain1Step1__`, and
`Self: BuildConfig<Output = WithConfig>` appears once.

## Related constructs

`#[use_builder]` is the step list of [`#[cgp_builder]`](../macros/cgp_builder.md); its steps come
from [`#[builder]`](builder.md) or from other composites, and [`#[finalize]`](finalize.md) changes
what the last step's output must be. It reads like [`#[uses]`](uses.md), which a composite rejects.

## Known issues

These cases are rejected or worth recognizing:

- **Rejections:** an empty `#[use_builder()]`, a composite without any `#[use_builder]`, chains
  whose last names differ, chains that mix named and unnamed last steps, and an unnamed last step
  without `#[finalize]`, each with its own message. `#[cgp_fn]`, `#[cgp_module]` and its functions,
  and `#[cgp_impl]` reject `#[use_builder]`.
- **Unused chains still bind.** The impl carries every declared chain's predicates, so a context
  gets the composite only when it supports every chain, even one the body never calls; the macro
  cannot see which chains the body calls and does not warn. The same holds for a last step that the
  body leaves out, as [`#[cgp_builder]`](../macros/cgp_builder.md#checks-at-the-definition) shows.
- **A step the body calls out of order** fails at the composite's definition, as
  [`#[cgp_builder]`](../macros/cgp_builder.md#checks-at-the-definition) describes.
- **Two different names on a shared step** keep two outputs, so the composite's definition fails
  with `E0284`. **A last step beside another chain's intermediate step** shares the last output, so
  every call fails. [`#[cgp_builder]`](../macros/cgp_builder.md#known-issues) describes both.

## Source

- Parsing: `UseBuilderStep`, `BuilderChain`, and `BuilderChains` in
  [crates/macros/cgp-macro-core/src/types/attributes/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/builder.rs).
- The names, predicates, and parameters: `chain_step_names`, `chain_predicates`, `chain_params`,
  and `with_output_binding` in
  [crates/macros/cgp-macro-core/src/types/cgp_builder/chains.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_builder/chains.rs).
- Implementation document:
  [implementation/entrypoints/cgp_builder.md](../../implementation/entrypoints/cgp_builder.md).
