# `#[use_builder(...)]`

`#[use_builder(Step => Name, ...)]` on a [`#[cgp_builder]`](../macros/cgp_builder.md) function
declares one chain of builder steps that the body calls. A step with a `=> Name` binds its output
to a type parameter of that name.

## Purpose

A composite is generic over the partial record that it consumes, so the compiler checks its body
against bounds and not against one record. `#[use_builder]` states those bounds: each step's trait
on the output of the step before it, from `Self` on. A name lets the body and the `where` clause
refer to the partial record after that step. The composite returns the last step's name.

## Syntax

An attribute holds one chain, with its steps in the order in which the body calls them. A step is
the path of a trait that [`#[builder]`](builder.md) or another `#[cgp_builder]` generates, with
its arguments if it has any:

```rust
#[cgp_builder]
#[use_type(HasErrorType.Error)]
#[use_builder(BuildConfig => WithConfig, BuildDatabase => WithDatabase)]
pub fn build_config_and_database(self, text: &str) -> Result<WithDatabase, Error> {
    let with_config: WithConfig = self.build_config(text)?;

    Ok(with_config.build_database())
}
```

Every composite has at least one `#[use_builder]`, and every chain at least one step. `#[cgp_fn]`,
`#[cgp_module]`, and `#[cgp_impl]` refuse the attribute.

### Names

- **Any step may have a name.** One without a name gets a hidden one, such as `__Chain0Step1__`.
- **The last step** needs a name, which the return type uses. Only under
  [`#[finalize]`](finalize.md) can it be left out.
- **A name hides a type of the same name** in the body and the `where` clause. Describe the
  partial record, as `WithConfig`, and do not repeat the name of a field's type. The name of an
  imported type, as `=> Error` beside `#[use_type(HasErrorType.Error)]`, fails with an `E0207`,
  and the name of a parameter of the function with an `E0403`.
- **Two steps of one chain** take two names. One name for both says that the second step changes
  nothing, so every call fails when it inserts a field.

### Several chains

Each `#[use_builder]` declares a chain of its own, and the body chooses among them, as
[branching composites](../macros/cgp_builder.md#branching-composites) do. Several attributes never
join into one longer chain. These rules hold for the chains together:

- **All chains end at one output.** Either each names its last step, with one name, or none does.
  The macro refuses two names, or a name in some chains alone.
- **All chains build the same fields,** in any order. The type of a partial record says which
  fields it holds, so chains that build different fields cannot end at one type.
- **All chains bind.** A context needs the fields and the wiring of every chain, also of one that
  a run never takes. The macro cannot see which chains the body calls.
- **A step that two chains share has one output.** Two steps are shared when they have the same
  input and are written with the same path. The output takes the name that one of the chains gives
  it, and the steps after it are shared by the same rule.

So do not give a shared step two names. `BuildConfig => A` in one chain and `BuildConfig => B` in
another state two types, and the definition fails with an `E0284`, "type annotations needed", on
`#[cgp_builder]`. The macro compares the paths as they are written, so `BuildConfig` and
`self::BuildConfig` are two steps to it. They fail in the same way, unless both chains give the
step one name.

## Syntax Grammar

The grammar covers the tokens inside one `#[use_builder(...)]`:

```ebnf
UseBuilderArgs -> UseBuilderStep ( `,` UseBuilderStep )* `,`?

UseBuilderStep -> TypePath ( `=>` IDENTIFIER )?
```

`TypePath` is the path of the step's trait, with its generic arguments.

## Expansion

Each step becomes one predicate, and each name an impl parameter. The example has this header:

```rust
impl<__Context__, WithConfig, WithDatabase> BuildConfigAndDatabase for __Context__
where
    Self: HasErrorType,
    Self: BuildConfig<Output = WithConfig>,
    WithConfig: BuildDatabase<Output = WithDatabase>,
    WithConfig: HasErrorType<Error = <Self as HasErrorType>::Error>,
    WithDatabase: HasErrorType<Error = <Self as HasErrorType>::Error>,
```

A predicate that two chains share appears once. A step with arguments takes the binding behind
them, as `BuildLabel<T, Output = Built>`. The last two predicates come from the `#[use_type]`
import, as [shared abstract types](../macros/cgp_builder.md#shared-abstract-types) describes.

## Examples

Two chains share their first step and end at one output, so the body can build the database or the
cache first:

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

The steps in the middle have the hidden names `__Chain0Step1__` and `__Chain1Step1__`, and
`Self: BuildConfig<Output = WithConfig>` appears once.

## Chains that no call can meet

A composite can compile and still fail at every call on a partial record. The macro sees only the
names of the steps, and not which fields they build. It cannot refuse these, since a step that
inserts nothing would make the first three valid:

| Mistake | Example |
| --- | --- |
| chains that build different fields | `BuildDatabase => Built` beside `BuildCache => Built` |
| a last step that another chain goes on from | `BuildDatabase => Built` beside `BuildDatabase, BuildCache => Built` |
| one name for two steps of a chain | `BuildDatabase => Built, BuildCache => Built` |
| an initializer in a composite that takes `self` | `InitConfig => Built` |

A call as a method fails with a bare `E0599`, "its trait bounds were not satisfied". For the first
three, its notes on stable Rust list `&__PartialApp<..>`, which has nothing to do with the
mistake. Call the composite through its trait, as `BuildRest::build_rest(partial)`. The error is
then an `E0271` that names two partial records which should be one. For the last one, the notes of
the `E0599` say that the partial record lacks the initializer's trait.

## Known limitations

- **A chain that the body never calls still binds,** and so does a declared step that the body
  leaves out, as [the checks of a composite](../macros/cgp_builder.md#checks-at-the-definition)
  show. Write a composite for each group of contexts whose fields differ.
- **Two names on one shared step are not refused with a message of their own.** The form never
  compiles, so the macro leaves the error to the compiler, by the
  [limit on checks](https://github.com/contextgeneric/cgp/blob/main/crates/macros/README.md#keep-the-macros-simple).
