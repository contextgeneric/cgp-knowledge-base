# Path strips

A path strip is not a resugaring but must run before them, since every rule above matches bare type
names. It also does real work of its own. rustc shortens a path only when the name is unique across
the build and was not brought in by a glob import, so the CGP types a crate imports through
`use cgp::prelude::*` print qualified, and in a message the tool built, or around a construct it
resugared, those qualifiers are noise the reader did not write. A diagnostic the tool otherwise left
alone keeps them, as plain `cargo check` prints them.

The chain's strip,
[`strip_unambiguous_paths`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/postprocess/strip_modules.rs),
drops the module segments of an `a::b::C` identifier run unless the qualifier tells two types apart.
A module is named in lowercase and a type or trait in uppercase, so the run keeps everything from
its first uppercase segment: a trait's method keeps its trait
(`cgp::macro_prelude::TryComputer::try_compute` reads `TryComputer::try_compute`), and a run with no
uppercase segment keeps its last one. rustc's own rule decides which ones do: a name it prints
qualified is either non-unique or glob-imported, so a qualified name the crate does not glob-import
is ambiguous, and its qualifier stays. A glob-imported name is qualified whether or not it collides,
so the driver also reads which item each glob brings in under the name, and a printed path that is
not one of those items keeps its qualifier: in a crate that glob-imports its own `Error`,
`std::io::Error` stays qualified
([`glob_imported_error_route`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/glob_imported_error_route.rs)).
Each item counts under every path rustc prints for it. rustc prints a parent module by its name
alone when that name is unique, so an item a glob re-exports out of a private module prints from its
nearest uniquely named enclosing module, `add::EvalAdd` for `providers::eval::add::EvalAdd`, and
reads bare
([`glob_reexported_provider_cycle`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/glob_reexported_provider_cycle.rs)).
A shorter path that starts at the name of a crate-root item or of a crate is left out, since rustc
prints a path from there for that other item
([`glob_reexported_provider_name_shared`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/wiring-cycle/glob_reexported_provider_name_shared.rs),
[`glob_imported_error_under_crate_named_module`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/glob_imported_error_under_crate_named_module.rs)).
The driver supplies the glob-imported names from the resolver's `glob_map`, and the items from each
glob `use`'s target module. Reading that module needs the HIR, so only a message the tool rewrote
gets it; an untransformed message, which can arrive during name resolution, treats a glob-imported
name as unambiguous. Two kinds of run always collapse: one rooted at the `cgp` crate, since rustc
qualifies a CGP name by the module that re-exports it, `cgp::prelude` or `cgp::macro_prelude`, and
one ending in a name of CGP's encoding (`Symbol`, `Chars`, `Nil`, `Cons`, `Either`, `Void`,
`PathCons`, `Field`, `Index`, `HasField`), whichever crate re-exports it, because the stages after
the strip match those names bare. Some of them are ambiguous (`std::str::Chars`), but in a CGP
diagnostic they are the encoding the resugaring folds away:

```text
cgp::prelude::HasErrorType                        →   HasErrorType
app::prelude::Chars                               →   Chars                           (encoding)
finance::QuantityTypeProviderComponent            →   QuantityTypeProviderComponent   (glob-imported)
std::io::Error                                    →   std::io::Error                  (ambiguous)
```

Stripping every qualifier would turn `std::io::Error` beside a crate's `backend::Error` into two
bare `Error`s, which also read as CGP's abstract `Error` type
([`stripped_error_path`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/stripped_error_path.rs),
[`open_route_stripped_path`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/errors/open_route_stripped_path.rs)).
[`strip_module_paths`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/postprocess/strip_modules.rs),
which collapses every run, supplies the form the missing-field check reads a landmark through.

Both scan the ASCII identifier run by byte but copy every other character whole by its UTF-8 width,
so multi-byte text (a rendered dependency tree's `└─`) is never split into invalid bytes. They skip
string literals, so a name inside a `Symbol!("a::b")` is never mangled, and they leave a turbofish,
an associated-type `>::Assoc` tail, and a lone identifier alone. A run right after the word `use`
keeps every segment too, since a `use` statement is code the reader types as written: the
extensible-data `help` that names a method's import
(`` with `use cgp::core::field::impls::CanDowncastFields;` in scope ``) keeps its path
([`downcast_on_remainder`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/data/extensible-data/downcast_on_remainder.rs)).

The expand command treats these differently from a diagnostic, and deliberately so: it strips the
`cgp::macro_prelude::` qualifier the macros emit, because that is pure noise, but **keeps** general
module qualifiers, because in printed source a qualifier carries information a reader may want (see
[The expand command](expand-command.md#the-rustc-free-resugaring)).

## Tests

- [`postprocess/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-error-processing/tests/error_processing/postprocess):
  each run that a strip collapses, and each that it leaves.

## Source

- [`postprocess/strip_modules.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/postprocess/strip_modules.rs)
  and
  [`postprocess/ambiguous.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-error-processing/src/postprocess/ambiguous.rs):
  the strips, and which qualifiers tell two types apart.
- [`detect/ambiguous_names.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/detect/ambiguous_names.rs):
  what the driver reads for them.
