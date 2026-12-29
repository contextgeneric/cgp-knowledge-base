# Writing the worked examples

This guide holds the rules for writing and revising the worked examples. The knowledge base's
[AGENTS.md](../AGENTS.md) holds the rules every document follows.

## What an example is

An example is a program in a sibling project, and its document here is a summary of that program.
The document says what the program concentrates on, what it demonstrates, and where its code is:

- Keep the program out of the document. A reader who wants code opens the project, whose build and
  tests check it.
- Copy an excerpt of a few lines only where a sentence would be harder to follow, and take it from
  the project as it stands there.
- Keep what the code does not show: the problem that each step solves, the reason for a form, and a
  mistake that a reader would make.
- Link a construct to its reference at the step that uses it, instead of explaining it.
- Send a fact on the project itself, such as its layout, its gaps, or its defects, to the project's
  section under [../projects/](../projects/README.md), and link it.

## Where the program lives

Each example stands in one of three relations to the project that holds its program. The relation
decides which `cgp` the example follows:

| Relation | Its program | The `cgp` that it follows |
| --- | --- | --- |
| Written as an example | a crate of its own in `cgp-examples`, with tests | the current release |
| Follows an existing program | the program's crate or repository, such as `transfer` in `cgp-examples` | the one that the project builds with |
| Built on a library | the examples and tests of the library, such as `cgp-serde` or Hypershell | the one that the library builds with |

- Link the project's code at the branch that
  [../sibling-projects.md](../sibling-projects.md) records, and check each statement against that
  branch.
- Describe a newer feature only once the project uses it. Until then, record the change that it
  would bring in the project's `issues.md`, or in the example itself when the project has no
  section.
- Add a section that the project does not have only for a reason, and say in its first sentence that
  the project lacks it.
- Use a project that already serves the use case before writing a new crate.

## A new program

A new example starts with its crate in `cgp-examples`, and its document follows:

- Give the crate a test that asserts the program's result, beside a `check_components!` for each
  context that no test calls.
- Develop the program in steps, from the simplest form to the wired one, with a module for each step
  that a reader would compare with the next.
- Treat an outside source as a reference for the scenario, and write the program fresh in current
  CGP. Do not cite, name, or link the source.
- Add the crate to the [section on the project](../projects/cgp-examples/README.md) in the same
  change.

## The document shape

A document follows the program's steps, and is read beside the code:

- Open with a level-one heading and a sentence on the use case. Say which context shape and which
  target the example uses, with the qualifiers that
  [vocabulary.md](../communication-strategy/vocabulary.md#qualifying-a-context-and-a-target)
  defines.
- Say next where the program is, how to run or test it, and what it gives.
- Give each step the problem that it solves, what changes, and the file that has it.
- Say what a program leaves out when a reader would expect it, such as a test or a server.
- Add a missing concept to the reference or a new concept page, and link it from the example.
- Register the example in the [catalog](README.md), with its context shape and its project.
