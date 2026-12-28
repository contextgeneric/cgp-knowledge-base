# Writing the implementation documents

This guide holds the rules for writing and revising the documents on the macro internals. The
knowledge base's [AGENTS.md](../../AGENTS.md) holds the rules every document follows, and
[the `cgp` writing guide](../writing-guide.md) the rules for the reference documents they pair with.

## Keeping a document in step with the code

An implementation document changes with the code it describes:

- Verify every claim against the `types/<construct>/` modules, the `functions/` helpers, and the tests.
- Improve the code's inline docs in the same pass: add a one-line `///` to a public item that lacks
  one, correct a stale comment, and delete a comment that restates the code.
- Keep inline docs terse and leave the deep mechanics to the implementation document.

## Placing and shaping a document

An implementation document is placed by the source construct it describes and gives the high-level
picture:

- Place a document by the source construct it describes.
- Make one `asts/` document cover one evaluation stack, not one type.
- Split `functions/` by what a helper does, adding a sub-directory when a family grows.
- Link an entrypoint to the AST stack, the functions, and the internal macros it drives. Write one
  document for both when the macro only wraps another one.
- Follow the document shape: a level-one heading and one-sentence summary, the prescribed middle
  sections for the kind, and Known issues and Known limitations when needed.
- Leave out lists of tests, snapshots, and sources. Name the directory of the tests once where a
  reader could not find it from the construct's name.
- Keep the reason for an order that matters, and leave out the order of the steps otherwise.
- Give the high-level picture and leave the line-by-line mechanics to the code.
- Name an internal function only as an entry point into the code.
- Use a short before/after snippet where it makes a transform concrete.

## Tests, issues, and limitations

A document says what the tests leave open, and records the problems that only a maintainer meets:

- State a variant without a test or a snapshot in the text on that variant, since no file shows the
  gap.
- Name a test only as the evidence beside one claim that a reader would check.
- Record a problem as an issue or a limitation, as the base's
  [rules on them](../../AGENTS.md#issues-and-limitations) say, with a short snippet. A problem that
  a user meets belongs in the reference document, which this document links.

## Documenting failure modes

A failure the macro defers to the compiler is documented as acceptable only when it passes the
adjacency test:

- Separate an acceptable failure, which the macro intentionally defers to the compiler, from a
  problematic failure, which is a defect.
- Treat an acceptable failure as a rule of use: state it with the behavior that it limits, link its
  class in the error catalog, and keep it out of Known issues.
- Apply the adjacency test before calling a failure acceptable: if the construct already handles the
  neighbouring case, the gap is a defect.
- Distrust the justification that the macro cannot know the author's intent; only missing
  expansion-time information or genuine ambiguity in the language justifies a deferral.
- Record a problematic failure under `## Known issues`.
- Give every documented case a short snippet, and update the class document and the fixture in the same
  change.
- Update the error catalog class and the owning macro's implementation document when you add or bless a
  fixture.

## Alignment with the reference

The reference and the implementation document split one construct between them:

- Keep in the reference document the user-facing contract, syntax, expansion, and user-visible
  corner cases, with the rejected uses and their messages.
- Keep in the implementation document the reasons, the invariants, the parts of the code that work
  together, and what the tests leave open. Show only what differs from the reference's expansion.
- Update both views in the same change; cross-link rather than duplicate.
