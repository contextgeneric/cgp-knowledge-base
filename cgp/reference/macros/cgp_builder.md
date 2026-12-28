# `#[cgp_builder]`

`#[cgp_builder]` turns a function that calls builder steps into a **composite builder**: a blanket
trait whose method consumes a partial record, runs the steps that its
[`#[use_builder]`](../attributes/use_builder.md) chains declare, and returns the partial record
after them, or the finished context under [`#[finalize]`](../attributes/finalize.md).

## Purpose

A builder step that [`#[builder]`](../attributes/builder.md) generates inserts one field or one
record. `#[cgp_builder]` names a sequence of steps, so a project can reuse a whole part of a build,
such as loading a configuration and connecting a database from it, in every context that has those
fields. The composite is itself a builder step, with an `Output`, so another composite can chain
it. Without a receiver it starts a build, and with `#[finalize]` it finishes one. A program can
then build a context in one call:

```rust
let app = App::load_app(text)?;
```

The composite is generic over the partial record it consumes. rustc checks each step that its body
calls against the declared chains where the composite is defined, and each step's field requirements
where it is called, on the concrete partial record.

## Syntax

`#[cgp_builder]` goes on a free function that takes `self` or `mut self`, or lacks a receiver. The
function's name in PascalCase names the trait, by the [rules of `#[cgp_fn]`](cgp_fn.md#syntax),
unless the attribute names it, as `#[cgp_builder(BuildEverything)]`:

```rust
#[cgp_builder]
#[use_type(HasErrorType.Error)]
#[use_builder(BuildConfig => WithConfig, BuildDatabase => WithDatabase)]
pub fn build_config_and_database(self, text: &str) -> Result<WithDatabase, Error> {
    let with_config: WithConfig = self.build_config(text)?;

    with_config.build_database()
}
```

The body calls the builder methods, not the source functions, since each builder method returns the
next partial record. The success type names the last step's output, `WithDatabase`, which the macro
replaces with `Self::Output` in the trait.

### Receivers

The receiver decides where the composite runs:

- **`self` and `mut self`:** the composite continues a build, passing the partial record from step
  to step. A `mut self` lets the body borrow it before the first step, and the trait's declaration
  drops the `mut`.
- **Without a receiver:** an **initializer composite**, which starts a build on the context type.
  Its first step is an initializer, called as `Self::init_config(text)`. A step on a partial record
  does not apply to the context type, which lacks `BuildField` impls.

### What a composite accepts

A composite takes only what chaining steps needs:

| Attribute or item | Composite | Reason |
| --- | --- | --- |
| [`#[use_builder(...)]`](../attributes/use_builder.md) | accepted, one or more | Declares the chains and names their outputs. |
| [`#[use_type(...)]`](../attributes/use_type.md) | accepted | Imports the abstract types and bounds every step output. |
| [`#[finalize]`](../attributes/finalize.md) | accepted | Finishes the build into the success type. |
| function generics and `where` clause | accepted | The generics go on the trait and the impl, as for `#[cgp_fn]`; the `where` clause goes on the impl and bounds named outputs. |
| `#[uses]`, `#[extend]`, `#[extend_where]` | rejected | Where their bounds belong among the step outputs is unclear; a named output's bound goes in the `where` clause. |
| `#[use_provider]`, `#[impl_generics]` | rejected | Not needed to chain steps. |
| `#[handle_error]`, `#[handle_log]` | rejected | Their magic methods call through `self`, which the first step moves. |
| [`#[builder]`](../attributes/builder.md) | rejected | A composite chains steps rather than becoming one from a source. |
| `#[implicit]` arguments | rejected | A read from `self` competes with the first step's move of `self`. The macro rejects a read from another argument as well. |

Other attributes, such as `#[async_trait]`, `#[cfg]`, and `#[allow]`, pass through to the trait and
the impl, and the function's doc goes on the trait's method. An `async fn` composite carries
`#[async_trait]` and awaits its async steps.

## Syntax Grammar

The attribute argument of `#[cgp_builder]` is a single optional trait name:

```ebnf
CgpBuilderArgs -> TraitName?

TraitName      -> IDENTIFIER
```

The companion attributes have their own grammars, on their own pages.

## Expansion

`#[cgp_builder]` emits a trait and its blanket impl. The example above expands, as the
`builder_functions` target's snapshot pins it, to:

```rust
/// The composite builder `build_config_and_database`, which chains builder steps.
pub trait BuildConfigAndDatabase: IsCompositeBuilderStep + HasErrorType {
    /// The record after the composite's steps.
    type Output;
    /// The `build_config_and_database` composite builder step.
    fn build_config_and_database(
        self,
        text: &str,
    ) -> Result<Self::Output, <Self as HasErrorType>::Error>;
}

impl<__Context__, WithConfig, WithDatabase> BuildConfigAndDatabase for __Context__
where
    Self: HasErrorType,
    Self: BuildConfig<Output = WithConfig>,
    WithConfig: BuildDatabase<Output = WithDatabase>,
    WithConfig: HasErrorType<Error = <Self as HasErrorType>::Error>,
    WithDatabase: HasErrorType<Error = <Self as HasErrorType>::Error>,
{
    /// The record after the composite's steps.
    type Output = WithDatabase;
    fn build_config_and_database(
        self,
        text: &str,
    ) -> Result<Self::Output, <Self as HasErrorType>::Error> {
        let with_config: WithConfig = self.build_config(text)?;
        with_config.build_database()
    }
}
```

The trait's first supertrait is the marker `IsCompositeBuilderStep`, from
`cgp::core::field::traits`, the composite's counterpart of
[`#[builder]`'s step markers](../attributes/builder.md#expansion). Its blanket impl holds for every
type, so it adds no requirement. The impl's parts come from these rules:

- **Parameters:** each name in the chains, each hidden name, and the last output become impl type
  parameters, each once, after the function's own generics. A step that chains share takes one
  parameter, as [Branching composites](#branching-composites) describes.
- **Chain predicates:** one per step, binding the step's `Output` to the next name, from `Self`
  through the last output, as [`#[use_builder]`](../attributes/use_builder.md#expansion) describes.
- **Shared types:** each `#[use_type]` import bounds every step output, as
  [Shared abstract types](#shared-abstract-types) describes.
- **Output:** `type Output` is the function's success type, which should name the last output. The
  trait's signature names `Self::Output` in its place. Under `#[finalize]`, both change as
  [`#[finalize]`](../attributes/finalize.md#expansion) describes.
- **The `where` clause:** the function's own clause goes on the impl, with `#[use_type]` rewriting
  the imported aliases inside it.
- **The body:** kept as written, apart from the `#[finalize]` wrapper, so its spans stay the user's.

### Shared abstract types

Each `#[use_type]` import on a composite bounds every step output, named or hidden, the last one
included, to share the context's type: `#[use_type(HasErrorType.Error)]` gives each output
`HasErrorType<Error = <Self as HasErrorType>::Error>`. The bounds let `?` convert each step's error
into the composite's. Without them, the composite cannot see that a partial record has its context's
error type. They cover a plain step between fallible ones, whose own trait lacks a `HasErrorType`
supertrait, and a body that raises an error through its last output. An import of a module type, as
`#[use_type(Reports.Report)]`, bounds every output the same way, which holds for a module type over
the context's abstract types. A composite without `#[use_type]` lacks these bounds, so steps
with a concrete error, such as `ParseIntError`, chain with `?` alone. An import `in` another context
and a type that takes its own arguments do not add a bound.

A step whose concrete error differs from the composite's `Error` composes through `From`, which the
`where` clause states, as `where Error: From<ParseIntError>`.

### Branching composites

A composite with several `#[use_builder]` attributes declares several chains, and its body chooses
one at runtime with `if` or `match`:

```rust
#[cgp_builder]
#[use_builder(BuildDefaultConfig, BuildDatabase, BuildCache => Built)]
#[use_builder(BuildStorage, BuildCache => Built)]
pub fn build_default_or_named(self, name: Option<&str>) -> Built {
    match name {
        None => self.build_default_config().build_database().build_cache(),
        Some(name) => self.build_storage(name).build_cache(),
    }
}
```

Every chain ends at the one output, so the chains may differ in length and in their intermediate
outputs, as a three-field chain and a record step followed by a field step do here. The impl
carries every chain's bounds, which has two consequences:

- **Every chain must type-check:** a context gets the composite only when it has the wiring and the
  fields that every chain needs, including a chain that a run never takes.
- **Same fields, same type:** two chains end at one type only when they build the same set of
  fields, in any order, since the partial record's markers are per field. Chains that build
  different fields compile at the definition and fail at every call, as
  [Known issues](#known-issues) shows.

Chains also share the steps they have in common. Two steps with the same input, `Self` or the same
output before them, and the same trait path with its arguments take one output: the name that one
of them gives, or the first chain's hidden name when neither names it. The steps after a shared step
start from its one output and share by the same rule. In this composite, both chains start from one
`BuildConfig` output, `__Chain0Step0__`:

```rust
#[cgp_builder]
#[use_type(HasErrorType.Error)]
#[use_builder(BuildConfig, BuildDatabase => Built)]
#[use_builder(BuildConfig, BuildReplica => Built)]
pub fn build_either_way(self, text: &str, primary: bool) -> Result<Built, Error> {
    let with_config = self.build_config(text)?;

    if primary {
        Ok(with_config.build_database())
    } else {
        Ok(with_config.build_replica())
    }
}
```

Two different names on such steps state two types, so they stay apart, as
[Known issues](#known-issues) shows.

### Checks at the definition

The composite's body is checked against its declared chains before any call. A body that calls a
step the chains do not declare at that point, or in another order, fails at the definition:

```text
error[E0599]: no method named `build_database` found for type parameter `__Context__` in the current scope
help: the following trait defines an item `build_database`, perhaps you need to restrict type parameter `__Context__` with it:
```

Following rustc's help would make the composite demand the step on the context itself. The fix that
matches the design is to call the steps in the order a chain declares them, or to declare the chain
the body needs.

A declared step that the body leaves out is not an error. In this composite, the success type names
the output of an earlier step, and `build_cache` never runs:

```rust
#[cgp_builder]
#[use_builder(BuildDatabase => WithDatabase, BuildCache => Built)]
pub fn build_rest(self) -> WithDatabase {
    self.build_database()
}
```

It compiles, and `Output` is then `WithDatabase`. The impl still carries the predicate of
`BuildCache`, so a context needs the fields and the wiring of a step that never runs. The macro does
not check the success type, because its expansion does not depend on it. Name the last step's output
there, and declare only steps that the body calls.

## Examples

An initializer composite under `#[finalize]` builds a two-field `App` in one call, from an
initializer step and a fallible field step:

```rust
use cgp::prelude::*;

#[cgp_fn]
#[use_type(HasErrorType.Error)]
#[uses(CanRaiseError<String>)]
#[builder(config => init_config)]
pub fn parse_config(text: &str) -> Result<Config, Error> {
    let size = text
        .trim()
        .parse()
        .map_err(|_| Self::raise_error(format!("bad size in {text:?}")))?;

    Ok(Config { size })
}

#[cgp_fn]
#[builder(cache => build_cache)]
pub fn open_cache(&self, #[implicit] config: &Config) -> Cache {
    Cache { capacity: config.size * 2 }
}

#[cgp_builder]
#[finalize]
#[use_type(HasErrorType.Error)]
#[use_builder(InitConfig, BuildCache)]
pub fn load_app(text: &str) -> Result<Self, Error> {
    Ok(Self::init_config(text)?.build_cache())
}

#[derive(CgpData)]
pub struct App {
    pub config: Config,
    pub cache: Cache,
}

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
        ErrorRaiserComponent: RaiseFrom,
    }
}

let app = App::load_app(" 4")?;
```

A composite of composites names another composite in `#[use_builder]`, and its `where` clause can
bound a named output, as `where Built: CanRaiseError<String>` lets the body raise an error through
the record it returns.

## Related constructs

`#[cgp_builder]` chains the steps that [`#[builder]`](../attributes/builder.md) generates, and
relates to these constructs:

- [`#[use_builder]`](../attributes/use_builder.md) declares its chains, and
  [`#[finalize]`](../attributes/finalize.md) finishes its build.
- [`#[cgp_fn]`](cgp_fn.md) names its trait and moves its generics and `where` clause the same way,
  and [`#[use_type]`](../attributes/use_type.md) imports the abstract types it bounds.
- [`HasBuilder`](../traits/has_builder.md) and its family hold the start, the insertions, and the
  finish that the steps call.
- [Extensible records](../../concepts/extensible-records.md#builder-functions) compares builder
  functions with `BuildAndMergeOutputs`.

## Known issues

These cases are rejected or worth recognizing:

- **Rejections:** a borrowing receiver (`&self`, `&mut self`) or a typed one (`self: Box<Self>`); an
  `#[implicit]` argument; each excluded attribute in [What a composite accepts](#what-a-composite-accepts);
  a function without `#[use_builder]`; and the chain rejections that
  [`#[use_builder]`](../attributes/use_builder.md#known-issues) lists. Each has its own message at its
  span.
- **Chains that end in different partial records** compile at the definition and fail at every
  call with a bare `E0599`, ``the method `build_diverging` exists for struct
  `__PartialApp<IsNothing, IsNothing, IsNothing>`, but its trait bounds were not satisfied``, which
  does not name the cause. The macro cannot see which fields a step builds.
- **Two different names on a shared step,** such as `BuildConfig => Own0` in one chain and
  `BuildConfig => Own1` in the other, keep two outputs. The impl then bounds the context by
  `BuildConfig` with both, and the definition fails with `E0284`, "type annotations needed", at the
  attribute. Give the step one name in both chains, or none.
- **A last step beside another chain's intermediate step,** as
  `#[use_builder(BuildConfig => Built)]` beside
  `#[use_builder(BuildConfig, BuildDatabase => Built)]`, shares the last output, `Built`. The
  longer chain's next step then needs `Built: BuildDatabase<Output = Built>`, which no partial
  record meets. The definition compiles, and every call fails with a bare `E0599` on the
  composite's method, since the two chains cannot end at one type.
- **A step that needs a component the context does not wire** fails where the context's wiring is
  checked or the step is called, naming the key, as for any partial record; see
  [`#[derive(CgpData)]`](../derives/derive_cgp_data.md#wiring-of-partial-types).
- **Generated names:** the impl declares `__Context__`, `__Last__`, and hidden names such as
  `__Chain0Step0__`, and a finalizing body binds `__built__`. A user parameter or local of one of
  these names would collide.

## Source

- Entry point: `cgp_builder` in
  [crates/macros/cgp-macro-lib/src/cgp_builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-lib/src/cgp_builder.rs),
  which parses the optional trait name and the function and runs `ItemCgpBuilder::to_items`.
- Logic:
  [crates/macros/cgp-macro-core/src/types/cgp_builder/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_builder/):
  `item.rs` checks the input and assembles the items, `chains.rs` builds the chain predicates and
  parameters, and `shared_types.rs` the shared-type bounds.
- Trait and impl:
  [crates/macros/cgp-macro-core/src/types/blanket_trait/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/blanket_trait/builder.rs),
  the builder `#[cgp_fn]` shares.
- Implementation document:
  [implementation/entrypoints/cgp_builder.md](../../implementation/entrypoints/cgp_builder.md).
