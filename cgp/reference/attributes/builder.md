# `#[builder(...)]`

`#[builder(field => method)]` on a function of [`#[cgp_fn]`](../macros/cgp_fn.md), or on a `pub`
function of a [`#[cgp_module]`](../macros/cgp_module.md), also generates a **builder step**. The
step is a blanket trait whose method consumes a partial record of the context, runs the function
on it, and inserts the function's value into one field.

## Purpose

`#[builder]` lets a project build a CGP context field by field from functions that it already has.
The compiler checks that every field is built once, and only after the fields that it reads. A
program calls the steps in a chain:

```rust
let app = App::builder()
    .build_config("main, 4")?
    .build_database()
    .finalize_build();
```

A step runs on a partial record, the type through which [`HasBuilder`](../traits/has_builder.md)
builds a record. Its function reads the fields that earlier steps built as `#[implicit]`
arguments. It also uses the wiring of the record, since a record with
[`CgpData`](../derives/derive_cgp_data.md), [`CgpRecord`](../derives/derive_cgp_record.md), or
[`CgpVariant`](../derives/derive_cgp_variant.md) forwards every component of its partial types to
itself.

The function's own trait stays as it is, so the function can be called on any context.
[`#[cgp_builder]`](../macros/cgp_builder.md) chains several steps into one with a name of its own,
and [`#[finalize]`](finalize.md) finishes the build there. [Application
builders](../../concepts/application-builders.md) explains the idea, and compares builder functions
with providers whose results are merged.

## Syntax

The attribute names what the step inserts, then `=>` and the name of the builder method. It goes
below `#[cgp_fn]`:

```rust
#[cgp_fn]
#[use_type(HasErrorType.Error)]
#[uses(CanRaiseError<String>)]
#[builder(config => build_config)]
pub fn load_config(&self, text: &str) -> Result<Config, Error> {
    // ...
}
```

The step's trait takes the method's name in PascalCase, here `BuildConfig`, by the
[rules of `#[cgp_fn]`](../macros/cgp_fn.md#syntax). The attribute cannot name the trait in another
way, so choose another method name when the module already has an item called like the trait
(`E0428`), or when the trait would hide one of Rust, as `=> send` and `Send`. The method needs
another name than the function too, which the macro checks.

A function takes one `#[builder]`. A provider of [`#[cgp_impl]`](../macros/cgp_impl.md) and a
composite of `#[cgp_builder]` take none.

### The target

- **A field name,** as `config` or `r#type`, gives a **field step**. It inserts the function's
  value into that field with [`BuildField`](../traits/has_builder.md). A raw identifier takes the
  tag of its field, `Symbol!("type")`.
- **A tuple index,** as `0`, gives a field step into a field of a tuple struct, with the tag
  `Index<0>`.
- **`..`** gives a **record step**. It inserts every field of the record that the function
  returns, as `build_from` does. The returned record needs
  [`#[derive(CgpData)]`](../derives/derive_cgp_data.md), and each of its fields has to exist on
  the target and still be absent.

### The receiver

- **`&self` or `&mut self`:** the step consumes a partial record and lends it to the function.
  Leave out a named lifetime, as in `&'a self`, which makes the step fail with an `E0505`. A
  `self` by value or a typed receiver, as `self: Box<Self>`, is refused, since the step needs the
  partial record afterwards.
- **No receiver:** the step is an **initializer**, which starts a build. Its trait is implemented
  on the context itself, so a chain starts as `App::init_config(text)`. An implicit argument then
  needs a [source](implicit.md#sources), as `#[implicit(in settings)] host: &str`. A context with
  only [`#[derive(BuildField)]`](../derives/derive_build_field.md) takes initializers too.

### The return type

The method returns the partial record after the step, in the form in which the function returns
its value:

| Function | Builder method |
| --- | --- |
| `fn f(&self, args) -> T` | `fn build_f(self, args) -> Self::Output` |
| `fn f(&self, args) -> Result<T, E>` | `fn build_f(self, args) -> Result<Self::Output, E>` |
| `async fn f(&self, args) -> T` | `async fn build_f(self, args) -> Self::Output` |
| `fn f(args) -> T` | `fn init_f(args) -> Self::Output` |

- **`Result` with two type arguments** makes a step that can fail, and the step inserts the
  success value. The macro goes by the name at the end of the path, so
  `core::result::Result<T, E>` works too.
- **`Result` with one argument,** as `anyhow::Result<T>`, is refused, because the step has to
  write the error type.
- **Any other type** is the value itself. A function without a return type is refused, and
  `-> impl Trait` fails with an `E0562`.

The method keeps the explicit arguments in their order, and drops the implicit ones. An `async`
function has `#[async_trait]` below `#[cgp_fn]`, and the step takes it too.

## Syntax Grammar

The grammar covers the tokens inside `#[builder(...)]`:

```ebnf
BuilderArgs   -> BuilderTarget `=>` IDENTIFIER

BuilderTarget -> IDENTIFIER | INTEGER_LITERAL | `..`
```

`IDENTIFIER` in `BuilderTarget` is a field name, raw or not, and `INTEGER_LITERAL` a tuple field's
index. The `IDENTIFIER` after `=>` names the builder method.

## Expansion

`#[builder]` adds a trait and its blanket impl beside the two items of `#[cgp_fn]`. For
`load_config`, these are:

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

The first supertrait is the step's **marker,** from `cgp::core::field::traits`:
`IsFieldBuilderStep<Tag>` for a field step, and `IsRecordBuilderStep<Record>` for a record step,
initializers included. A marker holds for every type and adds no requirement. By it, a tool
recognizes a step and what the step builds.

The other forms change one part each:

- **A record step** has `CanBuildFrom<Storage, Output = __Output__>` in place of `BuildField`.
- **A step on `&mut self`** passes `&mut __context__`, and an async one awaits the call. A step
  that cannot fail returns the insertion without `Ok`.
- **An initializer** requires `__Context__: LoadConfig + HasBuilder`, runs the function first, and
  inserts into `<__Context__ as HasBuilder>::builder()`.
- **The parameters of a generic function** go on both traits, so a step of `make_label<T>` is
  `BuildLabel<T>`. A parameter of `#[impl_generics]` stays with the function.
- **Attributes such as `#[async_trait]`, `#[cfg]`, and `#[allow]`** go on the step's items too. Of
  the companion attributes, the step's trait and impl take the imports of `#[use_type]`, with the
  one that `#[handle_error]` adds, and the predicates of [`#[extend_where]`](extend_where.md). The
  others reach the step through the bound on the function's trait.

The body names the builder traits by their paths, so a program that only calls steps does not
import them. `App::builder()` and `.finalize_build()` need `HasBuilder` and `FinalizeBuild` in
scope.

Code that is generic over the step states a predicate of `#[extend_where]` itself, and fails with an
`E0277` without it. A [`#[cgp_builder]`](../macros/cgp_builder.md) composite writes the predicate in
its `where` clause, as `where T: Into<u32>`. A predicate over a type of a module names the record
before the step, as `S: Into<<WithConfig as Amounts<S>>::Amount>`.

## Examples

An initializer, a record step, and the call that finishes the build make an `App` of three fields.
Its `database` and `cache` come from one record:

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

`open_storage` reads `config`, so `build_storage` can be called only after a step builds `config`.

## Rules for writing steps

The compiler enforces these rules, which follow from the partial record:

- **Order:** a step that reads a field can be called only after a step that builds the field. A
  field that is built twice fails, and so does `finalize_build` while a field is absent.
- **Own fields:** a function cannot read the field that its step inserts. The field would have to
  be present and absent, so every call fails.
- **Owned values:** the function returns a value that does not borrow from `self`, because the
  step moves the partial record into the insertion afterwards.
- **What the value's type may name:** the type stands in a bound of the step's impl, where the
  function's own scope does not reach. A borrowed value needs a named lifetime, as
  `fn mk<'a>(s: &'a str) -> &'a str` (`E0637` without it). In a module, the type cannot name a
  parameter that only the function declares, as the `T` of `Vec<T>` (`E0425`) or a lifetime
  (`E0261`). Declare the parameter in [`#[generics]`](generics.md). A parameter in an argument
  alone works.
- **Wiring:** the partial record uses the record's wiring, but it is another type with fewer
  fields. These do not reach a step: a component that `App` implements directly, a provider
  written for `App` alone, and a field whose type names `App`, such as the trait object of a
  [`UseDyn`](../providers/use_dyn.md) component. A provider that reads a field of the context,
  such as an error raiser with a context, needs that field built first.
  [`#[derive(CgpData)]`](../derives/derive_cgp_data.md#wiring-of-partial-types) has the details.

A step that is called too early, as `App::builder().build_database()`, fails with an `E0599`.
rustc names the function's trait there, and not the field:

```text
error[E0599]: the method `build_database` exists for struct `__PartialApp<IsNothing, IsNothing, IsNothing>`, but its trait bounds were not satisfied
```

`cargo cgp check` names it, as ``field `config` of `App` is not set``. Without the tool, call the
step through its trait, as `BuildDatabase::build_database(App::builder())`. The error is then an
`E0277` that has the missing `HasField`. The class
[extensible data](../../errors/data/extensible-data.md#builder-steps-out-of-order) shows both.

## Known issues

- **A step cannot change a field that is already set.** Severity: medium. Confidence: confirmed. A
  function with `&mut self` and `#[implicit] log: &mut Vec<u8>` works on the finished struct, and
  its step fails at every call. The partial record implements `HasField` for each field that it
  holds, and not `HasFieldMut`, so the error asks for `DerefMut` on the partial record. A fix
  would add that impl to `#[derive(BuildField)]`. Until then, let the step return its value, and
  change the field on the finished struct.
- **A step does not know a type that a supertrait declares.** Severity: low. Confidence:
  confirmed. Under `#[extend(HasUnitType)]`, a function may name `Self::Unit` in its signature or in
  `#[extend_where]`. Its step fails there with an `E0220`, "associated type `Unit` not found for
  `Self`". Import the type with `#[use_type(HasUnitType.Unit)]` in place of `#[extend]`, since a
  step repeats its imports. A fix passes the bounds of `#[extend]` to `BuilderStepSource`, in
  `builder_items.rs`.
- **A `Result` in parentheses, or from a `$t:ty` fragment of `macro_rules!`,** is taken for a
  plain value. Severity: medium. Confidence: confirmed. The step then inserts the whole `Result`,
  and every call fails with an `E0599`. Write `Result<$t, String>` with the fragment inside. A fix
  looks through the group in `result_arguments`, in `return_shape.rs`.

## Known limitations

- **A field whose own type is a `Result`** cannot take the value of a function that returns the
  same `Result`. The step takes the success value out, and every call fails with an `E0599`. A
  return type alone cannot say which of the two is meant. Give the field's type an alias, as
  `type Outcome = Result<u8, String>;`, and return `Outcome`. A function that can also fail
  returns `Result<Result<u8, String>, E>`.
- **A step in a `#[cgp_module]` needs the fields of every function in the module,** since the
  functions share one `where` clause.
  [The module's reference](../macros/cgp_module.md#builder-steps) has the ways around.
