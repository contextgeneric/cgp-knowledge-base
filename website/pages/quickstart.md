# Quickstart

The Quickstart gets a reader to a running CGP program without teaching anything.

- **URL:** <https://contextgeneric.dev/docs/quickstart>
- **Source:** [docs/quickstart.md](https://github.com/contextgeneric/contextgeneric.dev/blob/main/docs/quickstart.md)
- **Written from:** the [`#[cgp_fn]`](../../cgp/reference/macros/cgp_fn.md) and
  [`#[implicit]`](../../cgp/reference/attributes/implicit.md) references
- **Status:** Current
- **How it was made:** written by an agent from this base, level one of the four in
  [ai-disclosure.md](../../communication-strategy/ai-disclosure.md)

## The page's job

**A reader who has Rust installed reaches a working result in under ten minutes, using only this
page.** The target is the site's [activation
signal](../../communication-strategy/evidence.md#what-we-watch). A draft that takes longer loses a
step rather than explaining it faster. The page follows the [orientation
guide](../writing-guides/orientation.md), and has four parts:

- **Install:** the minimum Rust version, the commands that create a project and add the crate, and
  the version they write.
- **One program,** complete and copyable into `src/main.rs`: one context, one operation, and one
  printed line. It is a `#[cgp_fn]` function whose `#[implicit]` argument reads a field, so it needs
  no wiring, generics, or trait.
- **What to expect:** the exact output.
- **One link onward,** to the [Hello World tutorial](../tutorials/hello-world.md).

## What to keep

- **Stop before the second context.** Hello World's payoff is the same function working unchanged on
  a second context. The two pages show similar code on purpose, so a reader sees at once what the
  tutorial adds.
- **Do not let the page grow.** A second example, an explanation of `#[implicit]`, or a note on the
  expansion turns it into a worse copy of the tutorial.
- **Name the minimum Rust version.** On an older toolchain, `cargo add cgp` selects an old release,
  and the program fails with "cannot find attribute `cgp_fn`" rather than naming the toolchain.

## Checks

- **Compile the program.** The [`example-code` crate](../site.md#the-example-code-crate) holds it as
  `tests/quickstart.rs`, and a second test compares the page's block with the compiled program.
- **Walk the page at each release,** when the [release
  checklist](../writing-guides/release-announcement.md#publishing) re-pins the version: create the
  project, add the crate, paste the program, and compare the output. A page published ahead of its
  release gives the git dependency in a one-line note, because the pin would not resolve.

## What is owed

- **The ten-minute target is unmeasured.** An agent's walk against the published `cgp` 0.8.0 printed
  the page's output, but no cold reader has walked it with a [friction
  log](../../communication-strategy/readers.md#keeping-the-model-observed).
