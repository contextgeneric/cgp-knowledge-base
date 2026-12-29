# Application builder

The program assembles an application with a database pool, an HTTP client, and an AI agent. Each
part comes from a provider that knows neither the application nor the other parts. It fits any
context that is built from parts which change independently.

The contexts are **environmental contexts** and the component is **self-targeted**: each builder
context stands for the application under construction. The result of the build is an application
too. See the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The program

The crate [`builder`](https://github.com/contextgeneric/cgp-examples/tree/main/builder) holds the
program, on `cgp` 0.8.0. It has neither a binary nor a test, and its checks run when it compiles.
[Its section](../projects/cgp-examples/builder/README.md) documents every item, and
[says what a run gave](../projects/cgp-examples/builder/testing.md).

## What it demonstrates

1. **The constructor that grows.** `App::new` in
   [`app.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/builder/src/contexts/app.rs)
   sets up every part, so each new part adds parameters to it. `App` derives
   [`CgpData`](../cgp/reference/derives/derive_cgp_data.md), which lets it be
   [filled field by field](../cgp/concepts/extensible-records.md).
2. **A provider for each part.**
   [`BuildSqliteClient`](https://github.com/contextgeneric/cgp-examples/blob/main/builder/src/providers/sqlite.rs)
   is a [`Handler`](../cgp/reference/components/handler.md) that reads its settings from the builder
   context, and returns a struct with one field.
3. **Merging by name.**
   [`FullAppBuilder`](https://github.com/contextgeneric/cgp-examples/blob/main/builder/src/contexts/full_builder.rs)
   has the settings, and wires the handler to
   [`BuildAndMergeOutputs`](../cgp/reference/providers/dispatch_combinators.md). It runs each
   provider, moves the fields of each result into the application, and finishes the build. A field
   that no provider supplies is an error of the compiler.
4. **Another database.**
   [`postgres.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/builder/src/contexts/postgres.rs)
   replaces one provider in the list, for an application with a Postgres pool. Both variants compile
   together, where a feature flag would leave one of them unchecked in each build.
5. **Several applications from one builder.**
   [`anthropic_and_chatgpt.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/builder/src/contexts/anthropic_and_chatgpt.rs)
   opens the handler on its `Code`, so a marker type chooses which application a call builds. Two of
   the providers share one setting, without knowing of each other.

The providers suit parts that each context chooses by its wiring. When a step needs the result of
another one, as an agent that is made from its client,
[builder functions](../cgp/concepts/extensible-records.md#builder-functions) fit better, and that
section compares the two.
