# Errors and logging tutorial

The second applied tutorial: a single page that builds a small program which checks a network
address, so that a reader can raise errors, add context to them, and log, with two entries in the
wiring.

- **URL**: <https://contextgeneric.dev/docs/tutorials/errors-and-logging>
- **Source**:
  [docs/tutorials/errors-and-logging.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/tutorials/errors-and-logging.md)
- **Pages**: one, at `sidebar_position: 4` in the tutorials category, after the storage tutorial
- **Status**: Current
- **How it was made**: written by an agent from the knowledge base; level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), with the provenance line that
  links the disclosure page's documentation section

## What it teaches

Each step changes one program, and ends with a run of it:

1. **Raise an error** writes `parse_port` with `#[handle_error]`, and the table of `App` with the
   entry for `anyhow`. A bad port prints only the error of `parse`.
2. **Say what was wrong** adds a message, because that error does not name the text.
3. **Pass an error on** adds `parse_address`, which calls `parse_port` through `#[uses]` and wraps
   its error. The output shows both messages and the cause.
4. **Log a line** adds `#[handle_log]` and `log_info!`. The program does not compile until the table
   has an entry for `tracing`.
5. **Log from another function** adds `log_warn!` to `parse_port`, without a change to the table.

## The teaching contract

**Objective.** A reader can raise, wrap, and log in functions of their own, and wire `anyhow` and
`tracing` for them.

**Prerequisites.** Rust, `Result`, and `?`. The page assumes no CGP, and no knowledge of `tracing`.
It names Hello World as a shorter first look.

**Register and shape.** Applied, so it has no desugaring section. It says what each call does by the
call of `anyhow` or `tracing` that it resembles. Its `App` is an **environmental context** without
fields, introduced as a struct that stands for the program.

**Concept sequence.** `#[cgp_fn]` with `#[handle_error]` → a context and its table with one entry →
`.raise_and_wrap_error` → `#[uses]` and `.wrap_error` → `#[handle_log]` → the missing entry → the
second entry. Components and providers of one's own do not appear.

**Payoff.** The last step: two functions raise, wrap, and log, and only the table names the
libraries. A third function needs no further wiring, as long as it raises messages and errors with
the standard `Error` trait.

**Level of explanation.** Shallow. `Error` gets one sentence, and so does the path
`@cgp.core.error`. The page does not use the terms "magic method", "provider trait", or "component".

**One library each.** By [the rule on default
backends](../../communication-strategy/messaging.md#default-backends), another library appears only
in the last link.

## How it relates to the knowledge base

The program is the one-application version of the [port
parser](../../communication-strategy/voice.md#canonical-examples-diagrams-and-diffs), with a second
function that gives `parse_port` a caller. The constructs are
[`#[handle_error]`](../../cgp/reference/attributes/handle_error.md),
[`#[handle_log]`](../../cgp/reference/attributes/handle_log.md),
[`#[cgp_fn]`](../../cgp/reference/macros/cgp_fn.md), and
[`#[uses]`](../../cgp/reference/attributes/uses.md). The reasons behind them are in [modular error
handling](../../cgp/concepts/modular-error-handling.md) and [modular
logging](../../cgp/concepts/modular-logging.md).

## Where it diverges from current CGP

**Nothing.**

## Maintaining it

- **The missing entry is the page's deliberate failure.** The functions have to log before the table
  names a library. An entry that is added first would leave the page without a failure, which [the
  guide](../writing-guides/tutorial.md#errors-checking-and-the-tooling) asks for. The program has no
  component of its own, so the page does not use `check_components!`.
- **The logging crates are added at the logging step.** Current cargo warns about a dependency that
  nothing uses, and the reader would see this warning in the first three steps.
- **The setup uses `cargo add` and no pinned versions.** The backend crates have numbers of their
  own, which differ from that of `cgp`. Once the release has fixed them, the setup can show a pinned
  `Cargo.toml`, as the other tutorials do.
- **The code and the output are checked.** `tests/tutorials/errors_and_logging.rs` in the website's
  [`example-code` crate](../site.md#the-example-code-crate) has one module for each step, and
  compares the errors and the log lines. The step that fails is
  `tests/compile_fail/tutorials/errors_and_logging_missing_entry.rs`. The line of `cargo cgp check`
  comes from a run of the tool on that program.
