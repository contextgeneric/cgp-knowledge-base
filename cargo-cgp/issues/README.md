# Pending issues

This directory tracks what `cargo-cgp` does not do well today: a cause it cannot recover, or one it
recovers but presents poorly.

**The list is no queue.** An entry is recorded so that the gap is known, and nobody has to find it
again. Work on one needs the maintainer's word. A reader who came here for something to do should
ask first.

Three kinds of problem belong here, by
[what the tool is for](https://github.com/contextgeneric/cargo-cgp/blob/main/AGENTS.md#what-the-tool-is-for):

- **A semantic error:** each definition and each table compiles by itself, and the error appears
  only where they meet.
- **A mistake in a wiring table** that is hard to read. `delegate_components!` and its relatives are
  the core of CGP, so their messages are kept good, for a mistake inside one table too.
- **A fault of the tool:** its output is worse than rustc's own. It loses an error, states something
  false, or gives advice that fails.

Any other mistake inside one definition stays with rustc, and
[one section](usability.md#left-to-rustc) names the kinds of it. A plain Rust or Cargo error with
nothing to do with CGP is out of scope as well.

A fixture under [`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui) shows
each problem, and an entry without one says so. When an issue is fixed, delete its entry and change
the fixture's header to `//@quality: acceptable`. The fixture stays in its class directory.

The issues split on whether the root cause is *recoverable* from the tool's output, and one test
decides. If no downstream processing of the text could reconstruct the cause, it is a hidden root
cause. If a careful reader or tool could, it is a usability issue. The distinction decides how much
the tool must do, because recovering absent information needs the compiler's state, while
re-presenting present information is post-processing. Each fixture records it in its `//@quality:`
header.

- [Hidden root cause](hidden-root-cause.md): cases where the output lacks the cause, such as calls
  whose receiver the tool cannot follow, a `#[cgp_auto_dispatch]` call whose future is not `Send`,
  and a long lookup. The page also describes the two kinds that the pinned nightly and the
  driver's `--verbose` defeat, so they are recognized again.
- [Usability issues](usability.md): output that carries the cause but buries it, and the tool's
  false statements, failing advice, and lost errors, by subject. The faults on local mistakes have
  a section of their own. The harness lists these fixtures with
  `cargo test -p cargo-cgp-ui-tests --test ui -- --list`.

The [CGP error catalog](../../cgp/errors/README.md) maps every error class and whether its cause is
present in the output.
