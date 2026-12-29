# `#[cgp_builder]`

`#[cgp_builder]` turns a function that calls builder steps into a **composite builder**. The
composite is a blanket trait whose method consumes a partial record and runs the steps that its
[`#[use_builder]`](../attributes/use_builder.md) chains declare. It returns the partial record
after them, or the finished context under [`#[finalize]`](../attributes/finalize.md).

## Purpose

A step of [`#[builder]`](../attributes/builder.md) inserts one field or one record.
`#[cgp_builder]` gives a name to a sequence of steps, such as loading a configuration and
connecting a database with it. Every context that has those fields can then reuse the sequence. A
composite is a builder step itself, so another composite can chain it. One without a receiver
starts a build, and one with `#[finalize]` finishes it, so that one call builds a context:

```rust
let app = App::load_app(text)?;
```

The compiler checks a composite in two places. At the definition, it checks that the body calls
steps that the chains declare. At a call, it checks the fields that each step needs on the
concrete partial record.

## Syntax

`#[cgp_builder]` goes on a free function. The trait takes the function's name in PascalCase, by
the [rules of `#[cgp_fn]`](cgp_fn.md#syntax), or the name in the attribute, as
`#[cgp_builder(BuildEverything)]`:

```rust
#[cgp_builder]
#[use_type(HasErrorType.Error)]
#[use_builder(BuildConfig => WithConfig, BuildDatabase => WithDatabase)]
pub fn build_config_and_database(self, text: &str) -> Result<WithDatabase, Error> {
    let with_config: WithConfig = self.build_config(text)?;

    Ok(with_config.build_database())
}
```

The body calls the builder methods, and not the functions behind them, since each builder method
returns the next partial record. `build_database` cannot fail, so its result stands in `Ok`. A
step that returns a `Result` with the same error can be the last expression without it.

The return type names the output of the last step, here `WithDatabase`. `Self::Output` in its
place fails with an `E0275`. The return type has the same forms as
[a step's](../attributes/builder.md#the-return-type).

### Receivers

- **`self` or `mut self`:** the composite continues a build. With `mut self`, the body can borrow
  the partial record mutably before the first step.
- **No receiver:** the composite starts a build on the context itself. Its first step is an
  initializer, called as `Self::init_config(text)`. An initializer can stand nowhere else, since
  the outputs of steps are partial records.
- **`&self`, `&mut self`, and typed receivers** are refused, since each step consumes the partial
  record.

### What a composite accepts

| Attribute or item | | Reason |
| --- | --- | --- |
| [`#[use_builder(...)]`](../attributes/use_builder.md) | one or more | It declares the chains and names their outputs. |
| [`#[use_type(...)]`](../attributes/use_type.md) | accepted | It imports the abstract types for every output. |
| [`#[finalize]`](../attributes/finalize.md) | accepted | It finishes the build. |
| generics | accepted | They go on the trait and the impl, as for `#[cgp_fn]`. |
| a `where` clause | accepted | It goes on the impl, and can bound a named output, as `where Built: CanRaiseError<String>`. |
| `#[uses]`, `#[extend]`, `#[extend_where]` | refused | It is unclear which output their bounds belong to. Write the bound in the `where` clause. |
| `#[use_provider]`, `#[impl_generics]` | refused | Steps can be chained without them. |
| `#[handle_error]`, `#[handle_log]` | refused | Their calls go through `self`, which the first step moves. |
| `#[builder]` | refused | A composite is a step already. |
| `#[implicit]` arguments | refused | A read from `self` competes with the first step, which moves it. Read the field in a step. |

Attributes such as `#[async_trait]`, `#[cfg]`, and `#[allow]` go on the trait and the impl, and
the doc comment on the method. An `async fn` has `#[async_trait]`, and awaits its async steps.

## Syntax Grammar

The argument of `#[cgp_builder]` is an optional name for the trait:

```ebnf
CgpBuilderArgs -> TraitName?

TraitName      -> IDENTIFIER
```

## Expansion

`#[cgp_builder]` writes a trait and its blanket impl. The example above becomes:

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
        Ok(with_config.build_database())
    }
}
```

The first supertrait, `IsCompositeBuilderStep`, marks the trait as a composite for tools, as
[the markers of a step](../attributes/builder.md#expansion) do. It holds for every type.

Each name in the chains is a parameter of the impl, and so is each hidden name.
[`#[use_builder]`](../attributes/use_builder.md#expansion) has the predicates that tie them
together. `type Output` is the success type as the function writes it. The body stays as it is,
apart from the wrapper that [`#[finalize]`](../attributes/finalize.md#expansion) adds.

### Shared abstract types

An import of `#[use_type]` bounds the output of every step, so that it has the same type as the
context. `#[use_type(HasErrorType.Error)]` gives each output
`HasErrorType<Error = <Self as HasErrorType>::Error>`. Without this bound, the composite could not
see that a partial record has the error type of its context, and `?` would not fit.

- **A step with an error of its own,** such as `ParseIntError`, needs a conversion in the `where`
  clause, as `where Error: From<ParseIntError>`. When the composite returns that same error, it
  needs neither the import nor the conversion.
- **A type of a module,** as in `#[use_type(Reports.Report)]`, is shared in the same way, when it
  is a type over the context's abstract types.
- **An import `in` another context,** and a type that takes arguments, add no bound.

### Branching composites

A composite with several chains chooses one at runtime:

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

[The rules for several chains](../attributes/use_builder.md#several-chains) say what they have to
share. A context needs what every chain needs, also the ones that a run never takes. The chains
have to build the same fields, and may differ in their length and order. Here, three field steps
stand beside a record step and a field step.

### Checks at the definition

The body is checked against its chains before any call. A step that no chain declares at that
point, or a call in another order, fails at the definition:

```text
error[E0599]: no method named `build_database` found for type parameter `__Context__` in the current scope
help: the following trait defines an item `build_database`, perhaps you need to restrict type parameter `__Context__` with it:
```

Do not follow the help, which would ask for the step on the context itself. Call the steps in the
order of a chain, or declare the chain that the body needs. `cargo cgp check` names the step that
has to come first, as `[CGP-E072]`, when a chain has the called step.

A declared step that the body leaves out is not an error. In this composite, the success type
names the output of an earlier step, and `build_cache` never runs:

```rust
#[cgp_builder]
#[use_builder(BuildDatabase => WithDatabase, BuildCache => Built)]
pub fn build_rest(self) -> WithDatabase {
    self.build_database()
}
```

It compiles, and `Output` is then `WithDatabase`. A context still needs the fields and the wiring
of `BuildCache`. The macro does not check the success type, because its expansion does not depend
on it, and other types can be useful there, as a tuple `(Built, u8)`. Name the last step's output,
and declare only steps that the body calls.

Some composites compile and fail at every call.
[`#[use_builder]`](../attributes/use_builder.md#chains-that-no-call-can-meet) lists them, and
shows how to see the cause.

## Examples

A composite without a receiver, under `#[finalize]`, builds an `App` in one call. Its first step
can fail, and its second cannot:

```rust
use cgp::core::error::{ErrorRaiserComponent, ErrorTypeProviderComponent};
use cgp::extra::error::RaiseFrom;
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

## Known issues

- **`#[inline]` on a composite fails,** and `#[must_use]` gives a warning. Severity: low.
  Confidence: confirmed. The macro copies both to the trait or the impl, where Rust does not allow
  them. A fix places each attribute on the item that it is meant for.

## Known limitations

- **Names with two underscores are taken,** such as `__Context__`, `__Last__`, and
  `__Chain0Step0__`. A type parameter that has the name of a generated one fails with an `E0403`.
  An output with the hidden name of another step stands for both, which the macro does not notice.
  All macros of CGP [reserve these names](../../implementation/framework.md#reserved-names).
