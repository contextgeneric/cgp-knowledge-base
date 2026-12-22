# Hypershell: A Type-Level DSL for Shell-Scripting in Rust

The longest post on the site, announcing [Hypershell](../../projects/hypershell/README.md) and using
it to teach both the type-level DSL technique and CGP's whole wiring model. It is still the fullest
account of building a DSL whose programs are Rust types, and its CGP introduction is one of the best
on the site, but its wiring code is four breaking releases out of date.

- **URL**: <https://contextgeneric.dev/blog/hypershell-release>
- **Source**: [blog/2025-06-14-hypershell-release/index.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/blog/2025-06-14-hypershell-release/index.md)
- **Published**: 14 June 2025, tagged `release` and `deepdive`
- **Status**: Historical
- **Notice**: a note at the top links the [Hypershell
  pages](https://contextgeneric.dev/docs/projects/hypershell/), as [the
  blueprint](../projects/README.md#notices-on-the-source-posts) describes

## What it covers

Five parts, estimated by the post at one to two hours of reading:

- **Overview:** a program is a Rust *type* written with the `hypershell!` macro, whose shell-like
  syntax (a pipe operator, bracketed variadic argument lists, bare string literals) desugars into
  `Pipe<Product![...]>` over `Symbol!` strings. It works through hello world, variable parameters
  via `FieldArg<"name">` read from a custom context, streaming one child process's `STDOUT` into the
  next's `STDIN`, a `reqwest`-backed HTTP handler replacing `curl`, and JSON around a request to the
  Rust Playground API.
- **CGP introduction:** a self-contained primer on the consumer/provider split, why a unique `Self`
  type escapes coherence, and how `delegate_components!` builds a type-level lookup table, compared
  at length, with diagrams, to **JavaScript prototypal inheritance** resolved at compile time.
- **Implementation:** a syntax type such as `SimpleExec<CommandPath, Args>` is a bare `PhantomData`
  struct with no impls, abstract syntax decoupled from its interpretation. A provider implements
  `Handler` for that shape, destructuring the `Code` parameter, and injects what it needs from the
  context: `CanExtractCommandArg`, `CanUpdateCommand`, `CanRaiseError<std::io::Error>`, and
  `CanWrapError<CommandNotFound>`. Because CGP names concrete types last, the dependency graph
  inverts, and `hypershell-tokio-components` builds without `reqwest` in its tree.
- **Extension:** `Checksum<Hasher>` and `BytesToHex` with their providers and a preset layering them
  onto the base language, showing an extension needs no upstream coordination or fork.
- **Discussion:** the steep learning curve, poor error messages, no dynamic loading, and slow
  compilation of executables named as costs; comparisons to
  [tagless final](https://okmij.org/ftp/tagless-final/) and Haskell's
  [Servant](https://www.servant.dev/posts/2018-07-12-servant-dsl-typelevel.html); and future DSLs for
  lambda calculus, HTML, parsers, and monadic computation.

## How it relates to the knowledge base

- **The source to quote:** the [shell-scripting DSL example](../../examples/shell-scripting-dsl.md),
  which re-derives the scenario in current syntax, over
  [type-level DSLs](../../cgp/concepts/type-level-dsls.md). Facts about the project come from
  [projects/hypershell/](../../projects/hypershell/README.md), verified against its source.
- **Strategy assets:** the prototypal-inheritance comparison is a bridge for the OOP-background
  reader in [readers.md](../../communication-strategy/readers.md#the-comprehension-barriers), with
  the caveat the post states, that the lookup is compile-time and zero-cost, which
  [vocabulary.md](../../communication-strategy/vocabulary.md) requires beside any runtime-flavored
  analogy. The disadvantages section's compile-time observations are among the project's few
  concrete statements on that topic. A new post does not repeat the section, since the
  [strategy](../../communication-strategy/messaging.md#when-a-downside-is-directly-related) keeps
  CGP's general costs on the evaluation pages.

## Where it diverges from CGP v0.8.0

The ideas are current, and the wiring code is stale throughout. It was written against v0.4.1, so
[every shared change](README.md#reading-the-drift-at-a-glance) affects it: the provider form,
`#[cgp_context]`, `HasAsyncErrorType`, `UseDelegate`, presets, and hand-written bounds. These points
are the post's own:

- **The four-level preset trace** (`HypershellPreset` → `HypershellHandlerPreset` →
  `TokioHandlerPreset` → `HandleSimpleExec`) describes a mechanism that no longer exists.
- **Most field reads cannot become `#[implicit]` arguments,** because `FieldArg` reads a field that
  the program names. The one candidate is the HTTP client getter, which the project's
  [issues](../../projects/hypershell/issues.md#housekeeping) leave open.
- **Hypershell dispatches on a stage's input with two-segment path keys.** The post's "Input-Based
  Dispatch" exercise points at `UseInputDelegate`, and its `Checksum` wiring uses a fixed adapter
  pipeline where the project starts with the `HandleToFuturesStream` dispatcher; see [streams and
  input dispatch](../../projects/hypershell/architecture/streams-and-input-dispatch.md).
- **The crate graph is drawn flatter than it is.** The post lists `hypershell-reqwest-components` as
  depending only on `cgp`, `hypershell-components`, and `reqwest`; it also depends on
  `hypershell-tokio-components`, for the stream wrappers and input dispatchers; see [crate
  layout](../../projects/hypershell/architecture/crate-layout.md). The inversion argument holds.
- **The install snippet pins `cgp = "0.4.1"` and `hypershell = "0.1.0"`.** Hypershell 0.2.0 builds
  on `cgp` 0.8.0.
- **It offers AI editors as the answer to CGP's diagnostics.**
  [`cargo-cgp`](../../cargo-cgp/README.md) now rewrites the common wiring errors.
- **It argues that tutorials are not the priority.** Several now exist, in
  [tutorials/](../tutorials/README.md).

## Maintaining it

Leave it alone, and do not attempt a syntax refresh: the preset architecture it traces does not
translate line by line into namespaces, so a partial update would be worse than none. A current
Hypershell article would be a new post, under the [conference talk and deep-dive
playbooks](../../communication-strategy/formats.md), carrying forward the prototypal-inheritance
bridge.
