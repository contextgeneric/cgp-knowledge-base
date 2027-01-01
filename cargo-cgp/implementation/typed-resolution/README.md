# Typed root-cause resolution

This directory documents the resolver: the emitter transformation that turns a CGP wiring failure
into one coded headline over a `cargo tree`-style dependency chain, by asking the trait solver what
failed rather than parsing rustc's text. Start with the overview, which holds the worked example,
what the resolver declines and why, and its boundaries. The other documents each cover one stage, in
the order a failure passes through them.

- [Overview](overview.md): the worked example, the candidate gate, when the resolver runs, its
  stages, and the boundaries.
- [Anchoring the starting obligation](anchors.md): the order of the thirteen anchors, and the eight
  that recover the failing obligation from a diagnostic's spans.
- [The call-site anchor](call-site.md): the five anchors that re-read a failing call from HIR.
- [The expression typer](expression-typer.md): an expression's type without type checking, the
  unification of a call's arguments, and the rigid placeholders that stand in for what the call
  never types.
- [Recognizing CGP's items](recognizers.md): what tells CGP's traits and types from lookalikes, and
  which entries a wiring table has.
- [Walking to the root cause](walk.md): the descent to every terminal unmet bound, the decisions a
  simpler walk would get wrong, and the class of a walk.
- [Lookups that never end](endless-lookups.md): the guards that stop the walk in a cycle or a
  lookup that grows, the reasons of an overflow, and what the tool says of it.
- [Root causes](../causes/README.md), a directory of its own: which cause each terminal bound is,
  how it is worded, and its `help`.
- [The transformed diagnostic](output.md): the headline classes, the single `root cause:` note, and
  the plan applied to rustc's diagnostic.

Two documents outside this directory serve the resolver and other parts of the tool:
[Cached dependency resolution](../cached-dependency-resolution.md) memoizes the walk, and
[Dependency-graph rendering](../dependency-graph-rendering.md) merges its paths into the note's tree.
