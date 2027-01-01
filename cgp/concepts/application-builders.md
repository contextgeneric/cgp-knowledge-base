# Application builders

An application can be built from one function per field. Each function reads the fields that were
built before it, and the compiler rejects a build that leaves a field out.

## The constructor that grows

A constructor sets up every part of an application in one place:

```rust
pub struct App {
    pub config: Config,
    pub database: Database,
    pub cache: Cache,
}

impl App {
    pub fn new(name: &str, cache_size: &str) -> anyhow::Result<Self> {
        let config = Config { name: name.to_owned(), cache_size: cache_size.parse()? };
        let database = Database { url: format!("db://{}", config.name) };
        let cache = Cache { capacity: config.cache_size };

        Ok(Self { config, database, cache })
    }
}
```

Each new part adds lines here, and often a parameter. Everyone who adds a part edits this function.
A second application with some of the same parts, such as a worker without a database, copies the
lines that it needs. The constructor does have one strength that a replacement has to keep: the
struct literal compiles only with every field.

## One function for each field

[`#[builder]`](../reference/attributes/builder.md) turns an ordinary function into a **builder
step**, which runs the function and puts its value into a field. The function names what it needs as
[implicit arguments](implicit-arguments.md), and the application derives
[`CgpData`](../reference/derives/derive_cgp_data.md):

```rust
#[derive(CgpData)]
pub struct App {
    pub config: Config,
    pub database: Database,
    pub cache: Cache,
}

#[cgp_fn]
#[handle_error]
#[builder(config => init_config)]
pub fn parse_config(name: &str, cache_size: &str) -> Result<Config, Error> {
    let cache_size = cache_size
        .parse()
        .raise_and_wrap_error::<ParseIntError>("invalid cache size {cache_size:?}")?;

    Ok(Config { name: name.to_owned(), cache_size })
}

#[cgp_fn]
#[handle_log]
#[builder(database => build_database)]
pub fn connect_database(&self, #[implicit] config: &Config) -> Database {
    let url = format!("db://{}", config.name);
    log_info!(%url; "connecting");
    Database { url }
}

#[cgp_fn]
#[builder(cache => build_cache)]
pub fn open_cache(&self, #[implicit] config: &Config) -> Cache {
    Cache { capacity: config.cache_size }
}
```

The functions do not name `App`, so they can stand in different modules or crates. The application
chains the steps:

```rust
fn build_app(name: &str, cache_size: &str) -> anyhow::Result<App> {
    let app = App::init_config(name, cache_size)?
        .build_database()
        .build_cache()
        .finalize_build();

    Ok(app)
}
```

`parse_config` has no receiver, so its step starts the build. The others take `&self`, and read the
configuration that it built. A step can also insert several fields at once, when its function
returns a struct that has them. A second application, with wiring of its own, uses the steps that it
has fields for:

```rust
#[derive(CgpData)]
pub struct Worker {
    pub config: Config,
    pub cache: Cache,
}

// Worker::init_config("jobs", "2")?.build_cache().finalize_build()
```

`App` and `Worker` are **environmental contexts**.

## A build that the compiler checks

Between two steps, the application is a [partial record](extensible-records.md): a struct with the
same fields, whose type says which of them are set. A step is a method of each partial record that
has the fields its function reads, and returns one with a field more. The type therefore orders the
steps, and `finalize_build` exists only for a record with every field.

`cargo cgp check` names the field in each of the three mistakes:

| Chain | Error |
| --- | --- |
| `App::init_config(name, cache_size)?.build_database().finalize_build()` | ``field `cache` of `App` is not set`` |
| `App::builder().build_database()` | ``field `config` of `App` is not set`` |
| `App::init_config(name, cache_size)?.build_cache().build_cache()` | ``field `cache` of `App` is already set`` |

A plain constructor already has these guarantees. Builder functions keep them while the construction
is spread over independent functions.

## Steps use the application's wiring

A step can raise errors, log, and call components before the application exists, because a partial
record forwards its wiring to the finished type. The derives `CgpData`, `CgpRecord`, and
`CgpVariant` [write this
forwarding](../reference/derives/derive_cgp_data.md#wiring-of-partial-types). `App` wires its
libraries once:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
        @cgp.core.log: LogToTracingComponents,
    }
}
```

`build_app("main", "four")` then fails with an `anyhow` error that prints as
`invalid cache size "four": invalid digit found in string`, and `connect_database` logs through
`tracing` in the middle of the build.

## One call for a sequence of steps

[`#[cgp_builder]`](../reference/macros/cgp_builder.md) gives a name to a chain. With
[`#[finalize]`](../reference/attributes/finalize.md), one call builds the whole application:

```rust
#[cgp_builder]
#[finalize]
#[use_type(HasErrorType.Error)]
#[use_builder(InitConfig, BuildDatabase, BuildCache)]
pub fn load_app(name: &str, cache_size: &str) -> Result<Self, Error> {
    Ok(Self::init_config(name, cache_size)?.build_database().build_cache())
}

// App::load_app("main", "4")?
```

The function does not name `App` either. Any application with these three fields, and the wiring
that the steps need, can call it. Without `#[finalize]`, a named chain is a step itself, which a
longer chain can contain.

## Merging independent parts

Parts that do not read each other can come from providers that an application chooses by wiring.
Each provider is a [`Handler`](../reference/components/handler.md) or a
[`Computer`](../reference/components/computer.md) that returns a small struct with one or more
fields. `BuildAndMergeOutputs<Target, Product![...]>`, one of the [dispatch
combinators](../reference/providers/dispatch_combinators.md), runs every provider, moves the fields
of each result into the target, and finishes the build. This entry is from the [application
builder](../../examples/application-builder.md) example:

```rust
delegate_components! {
    FullAppBuilder {
        HandlerComponent:
            BuildAndMergeOutputs<App, Product![
                BuildSqliteClient,
                BuildHttpClient,
                BuildOpenAiClient,
            ]>,
    }
}
```

`FullAppBuilder` is a context of its own, with the settings that the providers read. Another
database is another name in the list. A builder that opens the handler on its `Code` parameter can
build several applications.

The two forms differ in these points:

| | Builder functions | `BuildAndMergeOutputs` |
| --- | --- | --- |
| A part reads | the fields built before it, and its arguments | the fields of the builder context, and the input |
| Errors and logs go through | the application's wiring | the builder context's wiring |
| A part is | a function, which a program can also call directly | a provider, which a context names in its wiring |
| Another part is chosen by | another step in the chain | another entry in the list |

Use builder functions when a part needs the result of another, such as a database that is opened
from the configuration. Use the combinator when the parts are independent, and each application
picks them by wiring. When one of the independent parts is a single field instead of a struct, use
[`BuildWithHandlers`](../reference/providers/dispatch_combinators.md#builders) with a list.

## The limits of a builder

- **A step sees what has been built.** A function that reads a field of the application runs only
  after the step that builds the field. An error raiser that reads the context needs its field first
  as well.
- **Some of the application's own implementations do not reach a step.** These are a component that
  `App` implements directly, a provider written for `App` alone, and a field whose type names `App`,
  such as the notifier of a [runtime choice](runtime-choice.md). [The
  reference](../reference/attributes/builder.md#rules-for-writing-steps) has the details.
- **A step builds a field once.** It cannot change a field that is already set.
- **The builder constructs values, and does not manage them.** It has no scopes, and creates nothing
  on demand, as a container of a dependency-injection framework can. The finished application is an
  ordinary struct.
