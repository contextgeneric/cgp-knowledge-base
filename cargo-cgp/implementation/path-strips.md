# Path strips

A path strip shortens each path in a message to the item it names, unless the qualifier tells two
items apart. It is the first step of [post-processing](post-processing.md#the-transforms), because
the [resugaring](resugaring.md) after it matches bare type names.

The strip is also needed for its own effect. rustc shortens a path only when the name is unique in
the build and no glob import brought it in. The CGP types that a crate imports through
`use cgp::prelude::*` therefore print qualified. In a message that the tool built, or around a
construct that it resugared, those qualifiers are ones the reader did not write. A diagnostic that
the tool otherwise left alone keeps them, as plain `cargo check` prints them.

## What a strip keeps of a path

`strip_unambiguous_paths` works on each run of identifiers joined by `::`. A module is named in
lowercase and a type or trait in uppercase, so a shortened run keeps everything from its first
uppercase segment. A trait's method keeps its trait that way:
`cgp::cgp_extra::cgp_handler::TryComputer::try_compute` reads `TryComputer::try_compute`. A run
without an uppercase segment keeps its last one.

These parts of a message stay as they are:

- **A string literal,** so a name inside `Symbol!("a::b")` is never changed.
- **A turbofish, an associated-type `>::Assoc` tail, and a lone identifier.**
- **The path right after the word `use`,** which is code that the reader types as written. The
  extensible-data `help` that names a method's import, with
  `use cgp::core::field::impls::CanDowncastFields;`, keeps its path
  (`tests/ui/data/extensible-data/downcast_on_remainder.rs`).

Identifiers are scanned by byte, and every other character is copied whole, so multi-byte text such
as the `└─` of a rendered dependency tree is never split.

## Ambiguous names

**rustc's own rule shows which qualifiers matter.** A name that rustc prints qualified is either
non-unique or glob-imported. So a qualified name that the crate does not glob-import is ambiguous,
and its qualifier stays.

A glob-imported name is qualified whether or not it collides, so the driver also reads which item
each glob brings in under the name. A printed path that is not one of those items keeps its
qualifier. In a crate that glob-imports its own `Error`, for example, `std::io::Error` stays
qualified (`tests/ui/checks/check-trait-failure/errors/glob_imported_error_route.rs`). Two modules
can each import another item of one name by a glob. The bare name would then read as either, so both
keep their qualifier
(`tests/ui/checks/check-trait-failure/resolution/same_named_traits_glob_imported.rs`).

**Each item counts under every path that rustc prints for it.** rustc prints a parent module by its
name alone when that name is unique. An item that a glob re-exports out of a private module
therefore prints from its nearest uniquely named module: `add::EvalAdd` for
`providers::eval::add::EvalAdd`. That path reads bare
(`tests/ui/wiring/wiring-cycle/glob_reexported_provider_cycle.rs`). A shorter path that starts at
the name of a crate-root item, or of a crate, does not count, because rustc prints a path from there
for that other item (`tests/ui/wiring/wiring-cycle/glob_reexported_provider_name_shared.rs`,
`tests/ui/checks/check-trait-failure/errors/glob_imported_error_under_crate_named_module.rs`).

**Two kinds of path always collapse:**

- **One rooted at the `cgp` crate,** since rustc qualifies a CGP name by the module that re-exports
  it, `cgp::prelude` or `cgp::macro_prelude`.
- **One ending in a name of CGP's encoding,** whichever crate re-exports it, because the later steps
  match those names bare. They are `Symbol`, `Chars`, `Nil`, `Cons`, `Either`, `Void`, `PathCons`,
  `Field`, `Index`, and `HasField`. Some are ambiguous, such as `std::str::Chars`, but in a CGP
  diagnostic they are the encoding that the resugaring folds away.

These examples show each outcome, with the reason beside it:

```text
cgp::prelude::HasErrorType                →   HasErrorType                    (CGP's own)
app::prelude::Chars                       →   Chars                           (encoding)
finance::QuantityTypeProviderComponent    →   QuantityTypeProviderComponent   (glob-imported)
std::io::Error                            →   std::io::Error                  (ambiguous)
```

Stripping every qualifier would turn `std::io::Error` beside a crate's `backend::Error` into two
bare `Error`s, which also read as CGP's abstract `Error` type
(`tests/ui/checks/check-trait-failure/errors/stripped_error_path.rs`,
`tests/ui/checks/check-trait-failure/errors/open_route_stripped_path.rs`). A block that the flush
merges from several failures keeps the qualifier too
(`tests/ui/checks/check-trait-failure/errors/coalesced_open_route_qualified_error.rs`).

## What the driver reads for a strip

The driver takes the glob-imported names from the resolver's `glob_map`, and the items from the
target module of each glob `use`. How much it can read depends on the message:

- **A message that the tool rewrote** gets both.
- **An untransformed message** gets the names alone and treats each glob-imported name as
  unambiguous. Reading the target module needs the HIR, and such a message can arrive during name
  resolution, before the HIR exists ([the hazard](panic-hazards.md#other-ways-to-take-the-lock)).
- **A rewritten message from before the crate store is frozen** gets neither, so every qualifier
  goes.

## The strip of every qualifier

`strip_module_paths` collapses every run, ambiguous or not. The missing-field check reads its
landmark through it, since rustc prints `HasField` qualified in a module that does not import the
trait by name.

The expand command strips differently, on purpose. It removes the `cgp::macro_prelude::` qualifier
that the macros emit, but **keeps** general module qualifiers. In printed source, a qualifier
carries information that a reader may want
([The expand command](expand-command.md#the-rustc-free-resugaring)).

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`cargo-cgp-strip-paths/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-strip-paths/tests):
  the paths that a strip collapses and those it leaves (`strip_modules.rs`), and the ambiguous names
  (`ambiguous.rs`).
- [`cargo-cgp-rustc-ambiguous-names/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-ambiguous-names/tests):
  which names of a program need their module, with and without the items behind each `*`.

## Source

- [`cargo-cgp-strip-paths/src/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-strip-paths/src):
  the two strips (`strip_modules.rs`), and `AmbiguousNames` (`ambiguous.rs`).
- [`cargo-cgp-rustc-ambiguous-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-ambiguous-names):
  what the driver reads from the compiler.
