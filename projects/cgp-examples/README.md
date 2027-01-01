# cgp-examples

`cgp-examples` is a repository of independent example crates, each a small program that shows one
area of CGP in use. These documents treat five of them as subprojects: an HTTP service, a modular
interpreter, an application builder, a study of wiring at scale, and a greeting program. The other
crates are the programs of worked examples, and [their documents](#crates-of-the-worked-examples)
describe them.

- **Repository**: <https://github.com/contextgeneric/cgp-examples>
- **Local checkout**: `../cgp-examples`, per [sibling-projects.md](../../sibling-projects.md)
- **Branch documented**: `main`
- **Crates**: each is named after its directory, such as `cgp-example-transfer`, and all are at
  0.1.0 and unpublished
- **Tracks**: `cgp`'s `v0.9.0` branch by Git, on the repository's `v0.9.0` branch; `main` takes
  `cgp` 0.8.0 from crates.io
- **Status**: Demonstrations rather than libraries; see [Workspace gaps](#workspace-gaps)

## What it is

Each subproject develops one scenario, and all but `greet` are the program of a worked example
under [examples/](../../examples/README.md), which says what the program demonstrates. The table
records, for each one, what kind of context it wires, which blog post presents its code, and
whether it runs. Every post in it links the repository at the crate or directory it shows. Every
subproject uses the idioms of `cgp` 0.8.0, so its code is safe to copy for the patterns it shows,
apart from `greet`'s hand-written expansion, which is not the macro's current output:

| Subproject | Scenario | Context shape | Worked example | Blog post | Runs |
|---|---|---|---|---|---|
| [`transfer`](transfer/README.md) | balance and transfer endpoints served over HTTP | environmental; self-targeted, with one handler dispatched per endpoint | [money-transfer API](../../examples/money-transfer-api.md) | [v0.5.0 release](../../website/blog/cgp-release-posts.md#v050), linking | yes, a server binary |
| [`expression`](expression/README.md) | an arithmetic interpreter open to new variants and operations | environmental; parameter-targeted | [expression interpreter](../../examples/expression-interpreter.md) | [extensible data types, part 2](../../website/blog/extensible-datatypes.md#part-2-interpreters), linking | three unit tests |
| [`builder`](builder/README.md) | an application context assembled from per-subsystem builders | environmental; self-targeted | [application builder](../../examples/application-builder.md) | [extensible data types, part 1](../../website/blog/extensible-datatypes.md#part-1-builders), linking | no entry point |
| [`web-app`](web-app/README.md) | one social-media backend wired four ways, up to namespace defaults | environmental; self-targeted | [social media app](../../examples/social-media-app.md) | [v0.8.0 release](../../website/blog/v0-8-0-release.md), linking | compiles only |
| [`greet`](greet/README.md) | a greeting written as a function, a component, and over an abstract type | value context; self-targeted | none | none | yes, three binaries |

## Crates of the worked examples

These crates were written as the programs of worked examples. They have no section of their own
here: the example's document describes the crate, and its `src/lib.rs` gives the order of the
modules. The runs of two of them, and the changes that their website pages describe, are in
[notifier.md](notifier.md) and [payment-import.md](payment-import.md).

| Crate | Worked example | Context shape | Tests |
|---|---|---|---|
| [`area`](https://github.com/contextgeneric/cgp-examples/tree/main/area) | [area calculation](../../examples/area-calculation.md) | value context; self-targeted | the results of each step |
| [`notifier`](https://github.com/contextgeneric/cgp-examples/tree/main/notifier) | [configured notifier](../../examples/configured-notifier.md) | environmental; self-targeted | each channel, the choice by configuration, and a recording notifier |
| [`shapes`](https://github.com/contextgeneric/cgp-examples/tree/main/shapes) | [extensible shapes](../../examples/extensible-shapes.md) | environmental and parameter-targeted for the area, a value context for the perimeter | each operation on an enum, and the conversions between enums |
| [`payment-import`](https://github.com/contextgeneric/cgp-examples/tree/main/payment-import) | [payment import](../../examples/payment-import.md) | environmental; self-targeted | the report, the errors, and the log, in the nightly application and in one of the tests |

## Which revision these documents describe

These documents describe `main`. None of the crates is published. Source links point at `main`,
per [../writing-guide.md](../writing-guide.md#a-project-section-documents-its-project-in-depth).

The repository also carries an unmerged `profile-picture` branch, which adds a `profile-picture`
crate and drops `web-app`. Nothing on that branch is documented here; the published version of that
scenario is the separate
[cgp-example-profile-picture](https://github.com/contextgeneric/cgp-example-profile-picture)
repository, taught as the [profile picture](../../examples/profile-picture.md) worked example.

## Building

The workspace takes `cgp` from its `v0.9.0` branch by Git, and its [error](../error/README.md) and
[logging](../log/README.md) backends from `cgp-crates` in the same way. The lockfile pins each
commit. The repository's
[README](https://github.com/contextgeneric/cgp-examples/blob/main/README.md#building) has the patch
for building against a local change to `cgp`.

The workspace needs stable Rust 1.90 or later, uses the 2024 edition, and pins 1.90 in
`rust-toolchain.toml`, the same version as the workspace's `rust-version`. `cargo test --workspace`
passes on it. Among the subprojects, only `expression` has tests. The others check their wiring at
compile time with `check_components!` blocks, so a successful build is most of their verification.

## Workspace gaps

These gaps belong to the repository as a whole rather than to one crate, so they are recorded here
rather than in a subproject's `issues.md`:

- **Only `transfer` has a README of its own**: a reader who opens another crate's directory finds
  the code alone, with its scenario described only here and on the website.

## The documents

Each subproject has its own section, sized to its crate, with its own `testing.md` and `issues.md`,
per [../writing-guide.md](../writing-guide.md#the-shape-of-a-project-section). One document spans
them:

- [constructs.md](constructs.md): each CGP construct the crates use, mapped to the place that
  shows it in running code.
- [notifier.md](notifier.md) and [payment-import.md](payment-import.md): what the two crates print,
  and the changes that their website pages describe.

- [transfer/](transfer/README.md): the money-transfer HTTP service:
  - [architecture/](transfer/architecture/README.md): the design on one page, and:
    - [module-layout.md](transfer/architecture/module-layout.md): the five modules and which kind of
      item each holds.
    - [error-design.md](transfer/architecture/error-design.md): status-code markers, one error type,
      and the per-detail dispatch of the error provider.
    - [namespace-organization.md](transfer/architecture/namespace-organization.md): the prefix tree,
      the two tables the context draws on, and the one path it overrides.
    - [request-lifecycle.md](transfer/architecture/request-lifecycle.md): one balance query traced
      through every layer, with the recorded responses.
  - [reference/](transfer/reference/README.md): every public item, grouped by family.
  - [guides/](transfer/guides/README.md): adding an endpoint, and swapping the backend.
  - [testing.md](transfer/testing.md): what the checks pin, and what nothing tests.
  - [issues.md](transfer/issues.md): defects, missing features, and housekeeping.
- [expression/](expression/README.md): the modular arithmetic interpreter:
  - [architecture/](expression/architecture/README.md): the design on one page, and
    [dispatch-layers.md](expression/architecture/dispatch-layers.md) on the two ways the contexts
    key their dispatch and the wrapper every context needs.
  - [reference/](expression/reference/README.md): the types, abstract types, evaluation and
    conversion providers, and dispatchers.
  - [examples/](expression/examples/README.md): one document per context, with its tests and checks.
  - [testing.md](expression/testing.md): the three tests, the four check blocks, and what nothing
    tests.
  - [issues.md](expression/issues.md): missing features and housekeeping.
- [builder/](builder/README.md): the application builder:
  - [architecture/](builder/architecture/README.md): the design on one page.
  - [reference/](builder/reference/README.md): the subsystem providers, the application structs, and
    the builder contexts.
  - [testing.md](builder/testing.md): what the checks catch, what a probe ran, and what nothing
    tests.
  - [issues.md](builder/issues.md): missing features and housekeeping.
- [web-app/](web-app/README.md): the social-media wiring study, one document per stage:
  - [coarse-grained.md](web-app/coarse-grained.md): one manager trait per domain.
  - [fine-grained.md](web-app/fine-grained.md): one trait per operation, filter wrappers, and
    bundles.
  - [namespaces.md](web-app/namespaces.md): the prefix tree and the production and test contexts.
  - [default-impls.md](web-app/default-impls.md): a custom namespace that supplies seven of the nine
    components.
  - [testing.md](web-app/testing.md): what the checks pin and catch, and what nothing tests.
  - [issues.md](web-app/issues.md): missing features and housekeeping.
- [greet/](greet/README.md): the greeting program, with its three binaries:
  - [expansion.md](greet/expansion.md): the hand-written expansion against the macro's output.
  - [testing.md](greet/testing.md): what running the binaries shows, and what nothing tests.
  - [issues.md](greet/issues.md): the missing check blocks and housekeeping.

## Public material derived from these documents

These documents are the verified source for the repository's own READMEs, above all the `transfer`
walkthrough, whose drift from the code is recorded in [transfer/issues.md](transfer/issues.md). They
also feed the [cgp-examples section](../../website/projects/cgp-examples.md) of the website's
Projects pages, which writes each crate's programs as example pages and builds its section index
from [constructs.md](constructs.md); its pages on `notifier`, `payment-import`, `expression`, and
`web-app` are written. They also feed the unfinished [v0.8.0 release
post](../../website/blog/v0-8-0-release.md), whose code follows `web-app`.

## How it relates to the base

A worked example says what its crate demonstrates and why. An agent learning a pattern reads it
first, beside the code, and an agent changing a subproject reads its section here. The blog
records in the table track how far each post has drifted from the current release, and link here
for the code as it stands. The CGP constructs the crates use are documented under
[cgp/](../../cgp/README.md) and linked from each subproject rather than re-explained.
