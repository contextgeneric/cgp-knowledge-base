# Application builder

This example assembles an application context, a struct holding a database pool, an HTTP client, and
an AI agent, from independent builder providers that each construct one subsystem and know nothing
of the final struct or of each other. It progresses from a hand-written constructor that grows
unmanageably, through a builder provider per subsystem, to a builder context that merges them all,
to swapping subsystems and producing several application variants from one builder, and finally to
builder functions that build the application from its own partial records. It is a template for any
use case where a context is configured from independently-evolving parts that should compose without
a central constructor.

The contexts here are **environmental contexts** and the components are **self-targeted**: each
builder context stands for the application under construction, and building a subsystem is something
that context does. Note that the *product* of the build is also an application context, so the
example has environmental contexts on both sides of the pattern; see the
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

The concepts each step demonstrates are documented in full in the reference; this example only notes
which one is in play and links to it:

- assembling a struct from independent contributions:
  [extensible records](../cgp/concepts/extensible-records.md) and the
  [extensible builder pattern](../cgp/concepts/extensible-records.md#the-extensible-builder-pattern)
- a struct that can be built field by field and merged:
  [`#[derive(CgpData)]`](../cgp/reference/derives/derive_cgp_data.md), and `build_from` from
  [casting](../cgp/reference/traits/cast.md)
- each subsystem builder is a handler:
  [`Handler` / `CanHandle`](../cgp/reference/components/handler.md) in the
  [handler family](../cgp/concepts/handlers.md)
- writing a builder provider: [`#[cgp_impl]`](../cgp/reference/macros/cgp_impl.md) reading config as
  [`#[implicit]`](../cgp/reference/attributes/implicit.md) arguments
- the abstract error and raising into it:
  [`HasErrorType`](../cgp/reference/components/has_error_type.md) and
  [`CanRaiseError`](../cgp/reference/components/can_raise_error.md)
- merging builder outputs into the target:
  [`BuildAndMergeOutputs`](../cgp/reference/providers/dispatch_combinators.md)
- wiring and checking a context:
  [`delegate_components!`](../cgp/reference/macros/delegate_components.md) and
  [`check_components!`](../cgp/reference/macros/check_components.md)
- choosing among build targets at the type level: the `open` statement of
  [`delegate_components!`](../cgp/reference/macros/delegate_components.md)
- building the application from its own partial records:
  [`#[builder]`](../cgp/reference/attributes/builder.md),
  [`#[cgp_builder]`](../cgp/reference/macros/cgp_builder.md), and
  [`#[finalize]`](../cgp/reference/attributes/finalize.md)

All snippets assume `use cgp::prelude::*;`, the handler items come from `cgp::extra::handler`, and
the builder dispatcher from `cgp::extra::dispatch`.

## The constructor that grows

The application context is an ordinary struct, and the direct way to build it is a constructor that
initializes every field at once:

```rust
#[derive(CgpData)]
pub struct App {
    pub sqlite_pool: SqlitePool,
    pub http_client: Client,
    pub open_ai_client: openai::Client,
    pub open_ai_agent: Agent<openai::CompletionModel>,
}

impl App {
    pub async fn new(
        db_options: &str,
        db_journal_mode: &str,
        http_user_agent: &str,
        open_ai_key: &str,
        open_ai_model: &str,
        llm_preamble: &str,
    ) -> Result<Self, Error> {
        let journal_mode = SqliteJournalMode::from_str(db_journal_mode)?;

        let db_options = SqliteConnectOptions::from_str(db_options)?.journal_mode(journal_mode);

        let sqlite_pool = SqlitePool::connect_with(db_options).await?;

        let http_client = Client::builder()
            .user_agent(http_user_agent)
            .connect_timeout(Duration::from_secs(5))
            .build()?;

        let open_ai_client = openai::Client::new(open_ai_key);
        let open_ai_agent = open_ai_client
            .agent(open_ai_model)
            .preamble(llm_preamble)
            .build();

        Ok(Self {
            open_ai_client,
            open_ai_agent,
            sqlite_pool,
            http_client,
        })
    }
}
```

Every subsystem's setup lives in one function, so each new field widens the parameter list and every
team touches the same constructor. The deriving line is the first move away from that: `App` derives
[`#[derive(CgpData)]`](../cgp/reference/derives/derive_cgp_data.md), which exposes it as a
[product of named fields](../cgp/concepts/extensible-records.md) and generates a partial-record
builder, so the struct can be filled in field by field instead of all at once.

## A builder provider for one subsystem

Each subsystem becomes its own provider that constructs a small output struct. The SQLite builder
reads its configuration from the context and produces a `SqliteClient`:

```rust
#[derive(CgpData)]
pub struct SqliteClient {
    pub sqlite_pool: SqlitePool,
}

#[cgp_impl(new BuildSqliteClient)]
#[uses(CanRaiseError<sqlx::Error>)]
#[use_type(HasErrorType.Error)]
impl<Code, Input> Handler<Code, Input> {
    type Output = SqliteClient;

    async fn handle(
        &self,
        _code: PhantomData<Code>,
        _input: Input,
        #[implicit] db_options: &str,
        #[implicit] db_journal_mode: &str,
    ) -> Result<Self::Output, Error> {
        let journal_mode =
            SqliteJournalMode::from_str(db_journal_mode).map_err(Self::raise_error)?;

        let db_options = SqliteConnectOptions::from_str(db_options)
            .map_err(Self::raise_error)?
            .journal_mode(journal_mode);

        let sqlite_pool = SqlitePool::connect_with(db_options)
            .await
            .map_err(Self::raise_error)?;

        Ok(SqliteClient { sqlite_pool })
    }
}
```

`BuildSqliteClient` is a [`Handler`](../cgp/reference/components/handler.md) provider written with
[`#[cgp_impl]`](../cgp/reference/macros/cgp_impl.md), so it reads like a method on the builder
context while staying generic over it. It does not know the final `App` type, only that its context
has `db_options` and `db_journal_mode` fields, read as
[`#[implicit]`](../cgp/reference/attributes/implicit.md) arguments that look like ordinary
parameters, and can raise an `sqlx::Error` into its own abstract error via
[`CanRaiseError`](../cgp/reference/components/can_raise_error.md). Its output `SqliteClient` derives
the same record traits as `App`, which is what lets its single field be merged into the larger
struct later.

The other subsystems follow the same shape. The HTTP and OpenAI builders each read their own config
and produce their own output struct:

```rust
#[derive(CgpData)]
pub struct HttpClient {
    pub http_client: Client,
}

#[cgp_impl(new BuildHttpClient)]
#[uses(CanRaiseError<reqwest::Error>)]
#[use_type(HasErrorType.Error)]
impl<Code, Input> Handler<Code, Input> {
    type Output = HttpClient;

    async fn handle(
        &self,
        _code: PhantomData<Code>,
        _input: Input,
        #[implicit] http_user_agent: &str,
    ) -> Result<Self::Output, Error> {
        let http_client = Client::builder()
            .user_agent(http_user_agent)
            .connect_timeout(Duration::from_secs(5))
            .build()
            .map_err(Self::raise_error)?;

        Ok(HttpClient { http_client })
    }
}
```

```rust
#[derive(CgpData)]
pub struct OpenAiClient {
    pub open_ai_client: openai::Client,
    pub open_ai_agent: Agent<openai::CompletionModel>,
}

#[cgp_impl(new BuildOpenAiClient)]
#[use_type(HasErrorType.Error)]
impl<Code, Input> Handler<Code, Input> {
    type Output = OpenAiClient;

    async fn handle(
        &self,
        _code: PhantomData<Code>,
        _input: Input,
        #[implicit] open_ai_key: &str,
        #[implicit] open_ai_model: &str,
        #[implicit] llm_preamble: &str,
    ) -> Result<Self::Output, Error> {
        let open_ai_client = openai::Client::new(open_ai_key);
        let open_ai_agent = open_ai_client
            .agent(open_ai_model)
            .preamble(llm_preamble)
            .build();

        Ok(OpenAiClient {
            open_ai_client,
            open_ai_agent,
        })
    }
}
```

Each provider states exactly what it needs from the context as an
[impl-side dependency](../cgp/concepts/impl-side-dependencies.md), and nothing more: the fields it
reads as implicit arguments, and the traits it calls through
[`#[uses(...)]`](../cgp/reference/attributes/uses.md). A builder whose construction cannot fail,
like `BuildOpenAiClient`, only imports the abstract error type with
[`#[use_type(HasErrorType.Error)]`](../cgp/reference/attributes/use_type.md) so it can name `Error`
in its return type, while a fallible one also lists the `CanRaiseError` it needs.

## Merging the outputs into the application

The builder context names the configuration fields and wires the providers together. It is a plain
struct that derives [`HasField`](../cgp/reference/derives/derive_has_field.md), which supplies the
fields the providers' implicit arguments read, and wires the `HandlerComponent` to
[`BuildAndMergeOutputs`](../cgp/reference/providers/dispatch_combinators.md):

```rust
#[derive(HasField, Deserialize)]
pub struct FullAppBuilder {
    pub db_options: String,
    pub db_journal_mode: String,
    pub http_user_agent: String,
    pub open_ai_key: String,
    pub open_ai_model: String,
    pub llm_preamble: String,
}

delegate_components! {
    FullAppBuilder {
        ErrorTypeProviderComponent:
            UseAnyhowError,
        ErrorRaiserComponent:
            RaiseAnyhowError,
        HandlerComponent:
            BuildAndMergeOutputs<
                App,
                Product![
                    BuildSqliteClient,
                    BuildHttpClient,
                    BuildOpenAiClient,
                ]>,
    }
}

check_components! {
    FullAppBuilder {
        HandlerComponent: ((), ()),
    }
}
```

`BuildAndMergeOutputs<App, Product![...]>` is the heart of the [extensible builder
pattern](../cgp/concepts/extensible-records.md): it starts an empty `App` builder, runs each
provider in the list, merges each output struct into the builder with `build_from` from
[casting](../cgp/reference/traits/cast.md), and finalizes the complete `App`. The merge is
name-driven, so `SqliteClient`'s `sqlite_pool` field lands in `App`'s `sqlite_pool` field with no
conversion written. The [`check_components!`](../cgp/reference/macros/check_components.md) block
asserts at compile time that the handler is wired for the unit `Code` and `Input` the build is
invoked with; if any provider's required field were missing from `FullAppBuilder`, the build would
fail at compile time rather than at runtime. The two error entries wire the [`anyhow`
backend](../projects/error/cgp-error-anyhow/reference.md): `UseAnyhowError` serves every error
component, here the one for the error type, which it sets to `anyhow::Error`. `RaiseAnyhowError`
raises each builder's standard errors into it, satisfying the `CanRaiseError` bounds the providers
declared. A context in `DefaultNamespace` needs a single entry for both,
`@cgp.core.error: UseAnyhowError`.

Building the `App` is then one call. The builder is constructed from its config fields (or
deserialized from a file, since it derives `Deserialize`) and `handle` runs the whole pipeline:

```rust
pub async fn main() -> Result<(), Error> {
    let builder = FullAppBuilder {
        db_options: "sqlite:./db.sqlite?mode=rwc".to_owned(),
        db_journal_mode: "WAL".to_owned(),
        http_user_agent: "SUPER_AI_AGENT".to_owned(),
        open_ai_key: "1234567890".to_owned(),
        open_ai_model: "gpt-4o".to_owned(),
        llm_preamble: "You are a helpful assistant".to_owned(),
    };

    let _app = builder.handle(PhantomData::<()>, ()).await?;

    /* Call methods on the app here */

    Ok(())
}
```

The `PhantomData::<()>` is the `Code` and the `()` the `Input`; neither is constrained here, so the
unit type stands in for both.

## Swapping a subsystem

Because each builder is decoupled from the target struct, replacing one subsystem reuses everything
else. An enterprise variant that uses Postgres instead of SQLite needs a new output struct and
builder, plus a target struct that holds a `PgPool`:

```rust
#[derive(CgpData)]
pub struct PostgresClient {
    pub postgres_pool: PgPool,
}

#[cgp_impl(new BuildPostgresClient)]
#[uses(CanRaiseError<sqlx::Error>)]
#[use_type(HasErrorType.Error)]
impl<Code, Input> Handler<Code, Input> {
    type Output = PostgresClient;

    async fn handle(
        &self,
        _code: PhantomData<Code>,
        _input: Input,
        #[implicit] postgres_url: &str,
    ) -> Result<Self::Output, Error> {
        let postgres_pool = PgPool::connect(postgres_url)
            .await
            .map_err(Self::raise_error)?;

        Ok(PostgresClient { postgres_pool })
    }
}
```

The new builder context swaps `BuildPostgresClient` in for `BuildSqliteClient` and reuses the HTTP
and OpenAI builders unchanged:

```rust
#[derive(CgpData)]
pub struct PostgresApp {
    pub postgres_pool: PgPool,
    pub http_client: Client,
    pub open_ai_client: openai::Client,
    pub open_ai_agent: Agent<openai::CompletionModel>,
}

#[derive(HasField, Deserialize)]
pub struct AppBuilder {
    pub postgres_url: String,
    pub http_user_agent: String,
    pub open_ai_key: String,
    pub open_ai_model: String,
    pub llm_preamble: String,
}

delegate_components! {
    AppBuilder {
        ErrorTypeProviderComponent:
            UseAnyhowError,
        ErrorRaiserComponent:
            RaiseAnyhowError,
        HandlerComponent:
            BuildAndMergeOutputs<
                PostgresApp,
                Product![
                    BuildPostgresClient,
                    BuildHttpClient,
                    BuildOpenAiClient,
                ]>,
    }
}

check_components! {
    AppBuilder {
        HandlerComponent: ((), ()),
    }
}
```

`PostgresApp` stands for the second struct that the project calls `App`, in a module of its own.

Unlike feature flags, which force an either/or split at compile time, the SQLite and Postgres
variants can coexist in the same codebase and even compile together, so the compiler checks both
paths on every build.

## Many applications from one builder

A single builder can produce several application variants by dispatching on its `Code` parameter.
Given a builder whose fields cover the needs of every variant, marker types name the build targets,
and opening `HandlerComponent` with the
[`open` statement](../cgp/reference/macros/delegate_components.md) lets a path key route each one to
its own provider list:

```rust
pub struct BuildAnthropicAndChatGptApp;

pub struct BuildChatGptApp;

pub struct BuildAnthropicApp;

delegate_components! {
    AnthropicAndChatGptAppBuilder {
        open HandlerComponent;

        ErrorTypeProviderComponent:
            UseAnyhowError,
        ErrorRaiserComponent:
            RaiseAnyhowError,

        @HandlerComponent.BuildAnthropicAndChatGptApp:
            BuildAndMergeOutputs<
                AnthropicAndChatGptApp,
                Product![
                    BuildSqliteClient,
                    BuildHttpClient,
                    BuildDefaultAnthropicClient,
                    BuildOpenAiClient,
                ]>,
        @HandlerComponent.BuildChatGptApp:
            BuildAndMergeOutputs<
                App,
                Product![
                    BuildSqliteClient,
                    BuildHttpClient,
                    BuildOpenAiClient,
                ]>,
        @HandlerComponent.BuildAnthropicApp:
            BuildAndMergeOutputs<
                AnthropicApp,
                Product![
                    BuildSqliteClient,
                    BuildHttpClient,
                    BuildDefaultAnthropicClient,
                ]>,
    }
}

check_components! {
    AnthropicAndChatGptAppBuilder {
        HandlerComponent: [
            (BuildAnthropicAndChatGptApp, ()),
            (BuildChatGptApp, ()),
            (BuildAnthropicApp, ()),
        ],
    }
}
```

Each marker selects a different target struct and provider list, and the `llm_preamble` field is
shared by both the Anthropic and OpenAI builders with no coordination, a value-level dependency
injected once and read by every provider that needs it. Choosing a variant is then a matter of which
`Code` is passed to `handle`:

```rust
let _chat_gpt_app: App = builder.handle(PhantomData::<BuildChatGptApp>, ()).await?;
let _anthropic_app: AnthropicApp = builder.handle(PhantomData::<BuildAnthropicApp>, ()).await?;
let _anthropic_and_chat_gpt_app: AnthropicAndChatGptApp = builder
    .handle(PhantomData::<BuildAnthropicAndChatGptApp>, ())
    .await?;
```

The same builder, the same config, three different application contexts, selected by type,
dispatched at compile time, with the builder pipeline for each one assembled from the same decoupled
providers.

## Building the application with builder functions

The handler providers above build each subsystem in a separate builder context, whose fields hold
the configuration. [Builder functions](../cgp/concepts/extensible-records.md#builder-functions)
build `App` from its own partial records instead: each subsystem is a `#[cgp_fn]` function marked
with [`#[builder]`](../cgp/reference/attributes/builder.md), whose step inserts the function's value
into one field of `App`, and a composite chains the steps:

```rust
#[cgp_fn]
#[use_type(HasErrorType.Error)]
#[uses(CanRaiseError<reqwest::Error>)]
#[builder(http_client => init_http_client)]
pub fn new_http_client(http_user_agent: &str) -> Result<Client, Error> {
    Client::builder()
        .user_agent(http_user_agent)
        .connect_timeout(Duration::from_secs(5))
        .build()
        .map_err(Self::raise_error)
}

#[cgp_fn]
#[async_trait]
#[use_type(HasErrorType.Error)]
#[uses(CanRaiseError<sqlx::Error>)]
#[builder(sqlite_pool => with_sqlite_pool)]
pub async fn connect_sqlite(
    &self,
    db_options: &str,
    db_journal_mode: &str,
) -> Result<SqlitePool, Error> {
    let journal_mode = SqliteJournalMode::from_str(db_journal_mode).map_err(Self::raise_error)?;

    let db_options = SqliteConnectOptions::from_str(db_options)
        .map_err(Self::raise_error)?
        .journal_mode(journal_mode);

    SqlitePool::connect_with(db_options)
        .await
        .map_err(Self::raise_error)
}

#[cgp_fn]
#[builder(open_ai_client => with_open_ai_client)]
pub fn new_open_ai_client(&self, open_ai_key: &str) -> openai::Client {
    openai::Client::new(open_ai_key)
}

#[cgp_fn]
#[builder(open_ai_agent => with_open_ai_agent)]
pub fn new_open_ai_agent(
    &self,
    #[implicit] open_ai_client: &openai::Client,
    open_ai_model: &str,
    llm_preamble: &str,
) -> Agent<openai::CompletionModel> {
    open_ai_client
        .agent(open_ai_model)
        .preamble(llm_preamble)
        .build()
}
```

`new_http_client` lacks a receiver, so its step is an initializer, which starts the build from
`App::builder()`. The other steps take `&self`, so each runs on the partial `App` that the step
before it returns. `new_open_ai_agent` reads the client from `with_open_ai_client` as an
[`#[implicit]`](../cgp/reference/attributes/implicit.md) argument. Calling `with_open_ai_agent`
before `with_open_ai_client` would not compile, since the partial `App` would lack that field. `App`
derives `CgpData`, so every partial `App` uses `App`'s wiring, and the steps raise errors through
it:

```rust
delegate_components! {
    App {
        ErrorTypeProviderComponent:
            UseAnyhowError,
        ErrorRaiserComponent:
            RaiseAnyhowError,
    }
}
```

A finalizing initializer composite, written with
[`#[cgp_builder]`](../cgp/reference/macros/cgp_builder.md) and
[`#[finalize]`](../cgp/reference/attributes/finalize.md), chains the four steps and finishes the
build, so the configuration arrives as arguments rather than as a builder context's fields:

```rust
#[cgp_builder]
#[finalize]
#[async_trait]
#[use_type(HasErrorType.Error)]
#[use_builder(InitHttpClient, WithSqlitePool, WithOpenAiClient, WithOpenAiAgent)]
pub async fn load_app(config: &AppConfig) -> Result<Self, Error> {
    Ok(Self::init_http_client(&config.http_user_agent)?
        .with_sqlite_pool(&config.db_options, &config.db_journal_mode)
        .await?
        .with_open_ai_client(&config.open_ai_key)
        .with_open_ai_agent(&config.open_ai_model, &config.llm_preamble))
}

let app = App::load_app(&config).await?;
```

The two forms suit different needs. The handler providers fit subsystems that each context chooses
by wiring, as the Postgres swap above shows, while builder functions fit steps that read each
other's results, such as the agent built from the client, and run on the target's own wiring. Each
source function also stays an ordinary `#[cgp_fn]` trait, which any context with the fields it reads
can call directly.

For an agent working on the builders themselves rather than learning their patterns, the crate is
documented as the [`builder`](../projects/cgp-examples/builder/README.md) subproject of
cgp-examples.
