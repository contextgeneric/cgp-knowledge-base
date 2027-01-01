# Configuration file tutorial

The third applied tutorial: a single page that builds a program whose configuration file names the
channel of its notifications, so that a reader can choose a provider while the program runs, and
test what the program sends.

- **URL**: <https://contextgeneric.dev/docs/tutorials/configuration-file>
- **Source**:
  [docs/tutorials/configuration-file.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/tutorials/configuration-file.md)
- **Pages**: one, at `sidebar_position: 5` in the tutorials category, after the tutorial on [errors
  and logging](errors-and-logging.md)
- **Status**: Current
- **How it was made**: written by an agent from the knowledge base; level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md), with the provenance line that
  links the disclosure page's documentation section

## What it teaches

1. **Write the two channels** defines the component `CanNotify`, two providers, a function
   `announce_release` that uses the component, and an `App` whose table names the email provider.
2. **Read the file** loads the settings from `notify.toml`. The file says `slack`, and the program
   still sends an email, because the table is read at compile time.
3. **Let the file choose** adds `#[derive_dyn]`, a field for the notifier, and `UseDyn` in the
   table. A change of one line in the file then changes the channel without a new build.
4. **Record what was sent** puts a notifier with a list into the field, in a test.
5. **Check every channel** adds a check of the field and one of both providers. The reader then
   deletes a setting, to see the error.

## The teaching contract

**Objective.** A reader can let a configuration file choose among providers, and replace the chosen
one in a test.

**Prerequisites.** Rust with traits and `dyn Trait`. The page assumes no CGP, and names Hello World
as a shorter first look.

**Register and shape.** Applied, without a desugaring section. `App` is an **environmental
context**, introduced as a struct that stands for the program, with its settings as fields. The
component is self-targeted.

**Concept sequence.** `#[cgp_component]` and two providers with `#[implicit]` arguments → `#[uses]`
→ a table → a file that has no effect → `#[derive_dyn]`, `UseDyn`, and `AsDyn` → a type that
implements `DynNotifier` → `check_components!` with `#[check_providers]`.

**Payoff.** The second run in *Let the file choose*: the file changes, nothing is compiled, and the
channel is another one. The run before it, where the file has no effect, is its motivation. A
version that starts with `#[derive_dyn]` would lose both.

**Level of explanation.** Shallow. `UseDyn` is explained by what it calls, and the value form of a
provider by one sentence. The reasons are on the concept page that the last section links.

**Vocabulary.** "Component" and "provider" in bold at their first use. The page does not use
"consumer trait", "provider trait", "trait object", or "vtable".

## How it relates to the knowledge base

The scenario is the [configured notifier](../../examples/configured-notifier.md), with its names
`CanNotify`, `NotifyByEmail`, `NotifyBySlack`, `App`, and `RecordingNotifier`. The crate raises its
errors in the same way, with `#[handle_error]` and `anyhow`. The tutorial adds a real file and a
function that uses the component. It leaves out the applications with a fixed channel, which the
concept page shows. The constructs are
[`#[derive_dyn]`](../../cgp/reference/attributes/derive_dyn.md),
[`UseDyn`](../../cgp/reference/providers/use_dyn.md),
[`AsDyn`](../../cgp/reference/providers/as_dyn.md), and
[`check_components!`](../../cgp/reference/macros/check_components.md). The idea behind them is in
[runtime choice](../../cgp/concepts/runtime-choice.md).

## Where it diverges from current CGP

**Nothing.**

## Maintaining it

- **The providers and `announce_release` never change** after the first step, which the page says.
- **No provider sends anything.** Each returns a line, so the program runs without an account, and
  the page can show its output.
- **The missing setting gives two errors,** and the page quotes the first. The second is at the
  conversion in `notifier_from_config`, whose message the tool passes on, as [the open
  issue](../../cargo-cgp/issues/usability.md) on a dyn provider says. Once that is fixed, the
  sentence on the second error changes.
- **The setup uses `cargo add` and no pinned versions,** for the reason in the record of [errors and
  logging](errors-and-logging.md#maintaining-it). The crates for the file are added where the file
  appears.
- **The code and the output are checked.** `tests/tutorials/configuration_file.rs` in the website's
  [`example-code` crate](../site.md#the-example-code-crate) has one module for each step, and
  compares the lines. The program without the setting is
  `tests/compile_fail/tutorials/configuration_file_missing_field.rs`.
