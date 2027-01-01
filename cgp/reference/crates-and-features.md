# Crates and features

CGP needs Rust 1.89 or later, and neither `std` nor `alloc` with its default features. This
document says what the `alloc` feature adds, what the error backends need, and which module
exports a name that is not in the prelude.

## Rust version

CGP builds on the stable toolchain from Rust 1.89 on. Each crate states the version as its
`rust-version`, so an older Cargo stops with a message that names it, and a CI job builds the
workspace on 1.89. A project that uses CGP can have the edition 2018, 2021, or 2024.
[`cargo cgp check`](../../cargo-cgp/reference/usage.md) uses a nightly of its own, and leaves the
project's toolchain as it is.

## Modules

`use cgp::prelude::*` brings the macros, `PhantomData`, and the traits and providers that most
code names, such as `CanRaiseError`, `UseType`, and `DefaultNamespace`. Import any other name from
the module that defines it:

| Module | Exports |
| --- | --- |
| `cgp::core::component` | the wiring traits, such as `DelegateComponent` and `IsProviderFor`; the general providers, such as `UseContext`, `RedirectLookup`, `UseDyn` with `AsDyn`, and `UseDispatch`; the tables `DefaultImpls1` and `DefaultImpls2` |
| `cgp::core::macros` | `#[blanket_trait]`, the one macro that the prelude lacks |
| `cgp::core::types` | `HasType`, `TypeProvider`, and the providers of an abstract type |
| `cgp::core::error` | the keys and provider traits for errors, and the providers that drop the context |
| `cgp::core::log` | the keys and provider traits for logging, the levels, the providers, and the values of a field |
| `cgp::core::field::traits` | the traits on fields, shapes, builders, and extractors, such as `HasField` and `HasFields` |
| `cgp::core::field::impls` | the getters, such as `UseField` and `CloneField`; the casts, such as `CanUpcast`; the markers, such as `IsPresent` |
| `cgp::core::field::functions` | `copy_value`, which the expansion of a getter with an owned return calls |
| `cgp::core::field::types` | `Cons`, `Nil`, `Either`, `Void`, `Field`, `Index`, `Symbol`, `Chars`, `Life`, and `MRef` |
| `cgp::core::base::traits`, `cgp::core::base::types` | `StaticFormat`, `ConcatPath`, and the kind traits `ErrorImplKind` and `DisplayImplKind`; `PathCons`, `IsImplemented`, and `IsUnimplemented` |
| `cgp::extra::handler` | the traits, keys, promotions, and combinators of the handlers |
| `cgp::extra::dispatch` | the matchers and the other dispatch combinators |
| `cgp::extra::monad` | the monads, in the modules `monadic`, `providers`, and `traits` |
| `cgp::extra::run`, `cgp::extra::runtime` | the runners, and the traits on a runtime |
| `cgp::extra::error` | the general error providers, such as `RaiseFrom`, and `DebugError` with [the `alloc` feature](#the-alloc-feature) |
| `cgp::extra::field::impls` | the optional fields of a builder |

**A derive in the prelude does not bring its trait.** `#[derive(HasField)]` works with the prelude
alone, while a bound `T: HasField<..>` or a call of `get_field` needs the trait's import. Without
it, the bound fails with an `E0404`, "cannot find trait `HasField` in this scope". Older compilers
say "expected trait, found derive macro".

**Do not import from `cgp::macro_prelude`,** which serves
[the generated code](../implementation/framework.md#names-of-cgp-items). The compiler proposes it
for a missing name, such as `use cgp::macro_prelude::HasField`. Take the module from the table
instead.

**An error can name the crates behind `cgp`,** as in `cgp_core::cgp_field::traits::..`. A program
depends on `cgp` alone, and imports from it.

## The `alloc` feature

The `alloc` feature turns on the parts that need an allocator, such as the
[`DebugError` and `DisplayError`](providers/error_providers.md) providers, and
[`LogValue`](traits/log_value.md) for `String` and `Box`. A `no_std` build without an allocator
leaves the feature off.

The error backends are separate crates with needs of their own: `cgp-error-anyhow` and
`cgp-error-std` need `alloc`, and `cgp-error-eyre` needs `std`.
[Their section](../../projects/error/README.md) documents them.

The `cgp-no-std-tests` crate builds the library for `x86_64-unknown-none`, with and without
`alloc`, so code that needs `std` or `alloc` by mistake fails that build. The
[README of the test suite](https://github.com/contextgeneric/cgp/blob/main/crates/tests/README.md)
says how to run it.

## Known limitations

- **The dependency has to be called `cgp`.** The macros write the fixed path `::cgp`, on which
  CGP's own crates depend too. With `my_cgp = { package = "cgp", .. }`, each macro that names a
  CGP item fails with an `E0433`, which says that `cgp` is not in the list of imported crates. Write
  `extern crate my_cgp as cgp;` in the root of the crate. A `use my_cgp as cgp;`, or the line in
  another module, does not help. Another design would have to read the project's manifest.
