# `#[builder(...)]`

`#[builder(field => method)]` on a [`#[cgp_fn]`](../macros/cgp_fn.md) function, or on a `pub`
function of a [`#[cgp_module]`](../macros/cgp_module.md), also generates a **builder step**: a
blanket trait whose method consumes a partial record of the context, runs the function on it, and
inserts the function's value into one field.

## Purpose

`#[builder]` lets a project build a CGP context field by field from functions it already has, with
the compiler checking that every field is built once and only after the fields it reads. A builder
step runs on a partial record, the type that [`HasBuilder`](../traits/has_builder.md) builds a
record through, as its context. The step reads the fields that earlier steps built as `#[implicit]`
arguments. It also uses the record's own wiring: a record that derives
[`CgpData`](../derives/derive_cgp_data.md), [`CgpRecord`](../derives/derive_cgp_record.md), or
[`CgpVariant`](../derives/derive_cgp_variant.md) forwards every component of its partial types to
itself. A program then calls the steps as methods in a chain:

```rust
let app = App::builder()
    .build_config("main, 4")?
    .build_database()
    .finalize_build();
```

The source function's own trait stays as it is, so the function stays callable on any context.
[`#[cgp_builder]`](../macros/cgp_builder.md) chains several steps into one named step, and
[Extensible records](../../concepts/extensible-records.md#builder-functions) places the feature
beside the other forms of the extensible builder pattern.

## Syntax

The attribute names what the step inserts, then `=>` and the builder method's name. The builder
trait takes the method's name in PascalCase, by the [rules of
`#[cgp_fn]`](../macros/cgp_fn.md#syntax). The attribute has no other way to name the trait, so
choose another method name when the module already has an item of the trait's name. Two items of one
name fail with `E0428`:

```rust
#[cgp_fn]
#[use_type(HasErrorType.Error)]
#[uses(CanRaiseError<String>)]
#[builder(config => build_config)]
pub fn load_config(&self, text: &str) -> Result<Config, Error> {
    // ...
}
```

The attribute has three forms of target:

- **A field name,** as `config` or `r#type`: a **field step**, which inserts the function's value
  into that field with [`BuildField`](../traits/has_builder.md). A raw identifier takes the tag
  that the derive gives the field, `Symbol!("type")`.
- **A tuple index,** as `0`: a field step into a tuple record's field, tagged `Index<0>`.
- **`..`:** a **record step**, which inserts every field of the record the function returns with
  `CanBuildFrom`, as `build_from` does. The returned record needs `HasFields` and `IntoBuilder`,
  which [`#[derive(CgpData)]`](../derives/derive_cgp_data.md) supplies, and every one of its fields
  must exist on the target and still be absent.

The source function's receiver decides where the step runs:

- **`&self`:** the step consumes the partial record and calls the source with a borrow of it.
- **`&mut self`:** the same, with a mutable borrow.
- **Without a receiver:** an **initializer step**, which starts a build rather than continuing one.
  The trait is implemented on the context type itself, so a chain starts as
  `App::init_config(text)`. Without `self`, every implicit argument reads from another argument, as
  `#[implicit(in settings)] host: &str`. The step inserts into `<App as HasBuilder>::builder()`. A
  record that derives only [`BuildField`](../derives/derive_build_field.md) has `HasBuilder` too, so
  it takes initializers.

The step keeps the source function's form. Its method returns the partial record after the step,
`Self::Output`, wrapped as the source wraps its value:

| Source function | Builder method |
| --- | --- |
| `fn f(&self, args) -> T` | `fn build_f(self, args) -> Self::Output` |
| `fn f(&self, args) -> Result<T, E>` | `fn build_f(self, args) -> Result<Self::Output, E>` |
| `async fn f(&self, args) -> T` | `async fn build_f(self, args) -> Self::Output` |
| `async fn f(&self, args) -> Result<T, E>` | `async fn build_f(self, args) -> Result<Self::Output, E>` |
| `fn f(args) -> T` | `fn init_f(args) -> Self::Output` |
| `fn f(args) -> Result<T, E>` | `fn init_f(args) -> Result<Self::Output, E>` |

The macro reads a return type whose last path segment is `Result` with two type arguments as
fallible. It keeps the path the source wrote, so `core::result::Result<T, E>` beside a local
one-argument `Result` alias still resolves. Every other return type is a plain value. The step keeps
the source's explicit arguments, in order, and drops its `#[implicit]` ones, since the source reads
those from the partial record. One that names another argument, as
[`#[implicit(in settings)]`](implicit.md#sources), is read from that argument instead. An `async`
source carries `#[async_trait]` under `#[cgp_fn]`, and the step takes it too.

## Syntax Grammar

The grammar covers the tokens inside `#[builder(...)]`:

```ebnf
BuilderArgs   -> BuilderTarget `=>` IDENTIFIER

BuilderTarget -> IDENTIFIER | INTEGER_LITERAL | `..`
```

`IDENTIFIER` in `BuilderTarget` is a field name, raw or not, and `INTEGER_LITERAL` a tuple field's
index. The `IDENTIFIER` after `=>` names the builder method.

## Expansion

`#[builder]` adds a trait and its blanket impl beside the two items that `#[cgp_fn]` already
emits. The `load_config` field step above expands, as the `builder_functions` target's snapshot
pins it, to this trait and impl after `LoadConfig` and its impl:

```rust
/// The builder step `build_config`, which inserts the value of `load_config`.
pub trait BuildConfig: IsFieldBuilderStep<Symbol!("config")> + HasErrorType {
    /// The partial record after this step.
    type Output;
    /// Runs `load_config` and inserts its value into the record.
    fn build_config(
        self,
        __arg0__: &str,
    ) -> Result<Self::Output, <Self as HasErrorType>::Error>;
}

impl<__Context__, __Output__> BuildConfig for __Context__
where
    Self: HasErrorType,
    __Context__: LoadConfig,
    __Context__: BuildField<Symbol!("config"), Value = Config, Output = __Output__>,
{
    /// The partial record after this step.
    type Output = __Output__;
    fn build_config(
        self,
        __arg0__: &str,
    ) -> Result<Self::Output, <Self as HasErrorType>::Error> {
        let __context__ = self;
        let __value__ = <__Context__ as LoadConfig>::load_config(&__context__, __arg0__)?;
        ::core::result::Result::Ok(
            <__Context__ as BuildField<Symbol!("config")>>::build_field(
                __context__,
                ::core::marker::PhantomData,
                __value__,
            ),
        )
    }
}
```

The trait's supertraits include the step's **marker**, from `cgp::core::field::traits`:
`IsFieldBuilderStep<Tag>` for a field step, with the field's tag, and `IsRecordBuilderStep<Record>`
for a record step, with the returned record, as `IsRecordBuilderStep<Storage>`. An initializer
takes the marker of its target in the same way. Each marker has a blanket impl for every type, so
the bound always holds and adds no requirement. The marker lets a tool recognize a builder step, and
the field or record it builds, from the trait's supertraits.

The other forms change one part each:

- **The impl's bounds:** the step requires the source's trait, which carries the source's `#[uses]`,
  implicit arguments, and `#[handle_error]` and `#[handle_log]` bounds into the step, and the
  insertion: `BuildField<field, Value = T, Output = __Output__>` for a field step, or
  `CanBuildFrom<T, Output = __Output__>` for a record step. A type that the source imports with
  `#[use_type]` appears in `T` through its trait, as `<Self as HasDatabaseType>::Database`. Of the
  source's companion attributes, the step's trait takes only the `#[use_type]` imports,
  `#[handle_error]`'s import included, which give it the `HasErrorType` supertrait and the `Error`
  alias above.
- **The body:** a `&mut self` source binds `let mut __context__ = self;` and passes
  `&mut __context__`; an async source awaits the call before the insertion; a plain source returns
  the insertion without `Ok`.
- **An initializer:** the method has no receiver, the impl requires
  `__Context__: Source + HasBuilder` and puts the insertion bound on
  `<__Context__ as HasBuilder>::Builder`, and the body runs the source first, then inserts into
  `<__Context__ as HasBuilder>::builder()`.
- **Generics:** a generic source gives its parameters to both traits, so a step of
  `make_label<T>` is `BuildLabel<T>`, while `#[impl_generics]` stays on the source's impl.
- **Other attributes:** an attribute the macro passes through, such as `#[async_trait]`, `#[cfg]`,
  or `#[allow]`, goes on the step's trait and impl as on the source's; the function's doc stays on
  the source's method, and the step's items get the generated doc lines above.

The body names `BuildField`, `CanBuildFrom`, and `HasBuilder` by their trait paths, so the user's
module imports none of them. The steps in a module follow
[`#[cgp_module]`'s builder steps](../macros/cgp_module.md#builder-steps).

## Examples

A field step, a record step, and an initializer together build a three-field `App`, whose
`database` and `cache` come from one record:

```rust
use cgp::core::field::traits::FinalizeBuild;
use cgp::prelude::*;

#[derive(CgpData)]
pub struct Storage {
    pub database: Database,
    pub cache: Cache,
}

#[cgp_fn]
#[builder(config => init_config)]
pub fn parse_config(text: &str) -> Config {
    Config { name: text.trim().to_owned() }
}

#[cgp_fn]
#[builder(.. => build_storage)]
pub fn open_storage(&self, #[implicit] config: &Config) -> Storage {
    Storage {
        database: Database { url: format!("db://{}", config.name) },
        cache: Cache { capacity: 16 },
    }
}

#[derive(CgpData)]
pub struct App {
    pub config: Config,
    pub database: Database,
    pub cache: Cache,
}

fn build_app(text: &str) -> App {
    App::init_config(text).build_storage().finalize_build()
}
```

`open_storage` reads `config`, so `build_storage` compiles only after a step builds `config`. The
chain then reaches `finalize_build`, which exists only with every field present.

## Rules for writing steps

These rules follow from the partial record, and the compiler enforces each:

- **Order:** through the source's `HasField` bound, a step that reads a field compiles only after
  an earlier step builds the field. A step that builds a field twice fails at `BuildField`, which
  needs the field absent, and a chain that leaves a field absent lacks `finalize_build`. The
  method-call form of an ordering mistake hides its cause, and the trait-path form names it, as
  [Known issues](#known-issues) shows.
- **Own fields:** a step reads only other fields. A source that reads the field its step inserts
  needs the field present for `HasField` and absent for `BuildField`, so every call fails.
- **Owned values:** the step moves the partial record into the insertion after the source returns,
  so the source returns an owned value. A value that borrows from `self` fails in the borrow
  checker.
- **Wiring:** a step runs on a partial record. The partial record uses the record's wiring through
  `delegate_components!`, but it is a different type with fewer fields. A component that `App`
  implements directly, a provider written for `App` alone, and a field whose type names `App`, such
  as a [`UseDyn`](../providers/use_dyn.md) component's trait object, do not reach the step, as
  [`#[derive(CgpData)]`](../derives/derive_cgp_data.md#wiring-of-partial-types) describes. A
  provider that reads a context field, such as an error raiser with a context, needs that field
  built first.

## Related constructs

`#[builder]` is a companion attribute of [`#[cgp_fn]`](../macros/cgp_fn.md) and of a `pub`
[`#[cgp_module]`](../macros/cgp_module.md) function, and relates to these constructs:

- [`#[cgp_builder]`](../macros/cgp_builder.md) chains steps into a composite, which
  [`#[use_builder]`](use_builder.md) declares and [`#[finalize]`](finalize.md) can finish.
- [`HasBuilder`](../traits/has_builder.md) and its family hold the insertion, `BuildField`, and the
  finish, `FinalizeBuild`; `CanBuildFrom` from the [casts](../traits/cast.md) holds a record
  step's merge. The builder-step markers sit beside the family in `cgp::core::field::traits`.
- [`#[derive(CgpData)]`](../derives/derive_cgp_data.md) generates the partial records and their
  forwarded wiring.
- `BuildAndMergeOutputs` among the [dispatch combinators](../providers/dispatch_combinators.md)
  builds a record from handler providers that a separate builder context wires, rather than from
  steps on the record's own partial records.

## Known issues

These cases are rejected or worth recognizing:

- **Rejections:** the macro rejects a second `#[builder]` on one function; a target or `=>`
  missing; a source that takes `self` by value, which would consume the partial record before the
  insertion, or a typed receiver such as `self: Box<Self>`; a source without a return type; a
  `Result` with one type argument, such as `anyhow::Result<T>`, whose error the step cannot name;
  a builder method named like its source function, which would make a call ambiguous; `#[builder]`
  on a `#[cgp_module]` module, on a private module function, and on a
  [`#[cgp_impl]`](../macros/cgp_impl.md) provider; and `#[builder]` on a `#[cgp_builder]` function.
  Each rejection points at the attribute or receiver with its own message.
- **Ordering errors hide their cause in the method-call form.** A step called before the field it
  reads, as `App::builder().build_database()`, fails with `E0599`,
  ``the method `build_database` exists for struct `__PartialApp<IsNothing, IsNothing, IsNothing>`, but its trait bounds were not satisfied``,
  naming the source trait (``the trait `ConnectDatabase` must be implemented``) but not the field.
  The same mistake through the trait path, `BuildDatabase::build_database(App::builder())`, fails
  with `E0277` and names the missing `HasField` for `config`, followed by
  ``required for `__PartialApp<IsNothing, IsNothing, IsNothing>` to implement `ConnectDatabase` ``.
  `cargo cgp check` names `config` in both forms, as ``field `config` of `App` is not set``, with
  the help to run `build_config` first. The
  [extensible-data error class](../../errors/data/extensible-data.md#builder-steps-out-of-order)
  shows both.
- **A step cannot change a field that is already set.** Severity: medium. Confidence: confirmed. A
  source with `&mut self` and `#[implicit] log: &mut Vec<u8>` works on the finished struct, but its
  step fails at every call, also once `log` is set. The partial record implements `HasField` for
  each field that it holds, and not `HasFieldMut`, so the error asks for `DerefMut` on the partial
  record. A fix would add that impl to `#[derive(BuildField)]`. Until then, let the step return its
  value, and change the field on the finished struct.
- **A step on a `#[cgp_module]` function needs every function of the module**, since the module has
  one blanket impl, as [`#[cgp_module]`](../macros/cgp_module.md#builder-steps) describes.

## Source

- Parsing: `BuilderAttribute` in
  [crates/macros/cgp-macro-core/src/types/attributes/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/builder.rs),
  read by `FunctionAttributes::parse` in `function.rs`.
- The return shape: `ReturnShape` in
  [crates/macros/cgp-macro-core/src/types/builder/return_shape.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/builder/return_shape.rs).
- The step's items: `to_builder_items` and `builder_signature_and_call` in
  [crates/macros/cgp-macro-core/src/types/cgp_fn/builder_items.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/cgp_fn/builder_items.rs).
- The markers: `IsFieldBuilderStep`, `IsRecordBuilderStep`, and `IsCompositeBuilderStep` in
  [crates/core/cgp-field/src/traits/builder_step.rs](https://github.com/contextgeneric/cgp/blob/main/crates/core/cgp-field/src/traits/builder_step.rs).
- Implementation documents:
  [implementation/entrypoints/cgp_fn.md](../../implementation/entrypoints/cgp_fn.md#builder-steps)
  and [implementation/entrypoints/cgp_module.md](../../implementation/entrypoints/cgp_module.md#builder-steps).
