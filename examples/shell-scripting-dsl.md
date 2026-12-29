# Shell-scripting DSL

The programs are shell scripts written as Rust types, in the language of
[Hypershell](../projects/hypershell/README.md). A context interprets such a type when the program is
compiled. The approach fits any embedded language whose syntax and meaning should vary separately,
and [type-level DSLs](../cgp/concepts/type-level-dsls.md) describes it in general.

The contexts are **environmental contexts** and the components are **parameter-targeted**: a context
carries wiring and a few values, the script is the parameter `Code`, and its data is the `Input`.
The wiring dispatches on both. See the
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The programs

The crate `hypershell-examples` holds the programs, and `cargo run --example hello` in the
repository runs the first. [The project's catalog](../projects/hypershell/examples/README.md) says
what each needs and prints. These four carry the example:

- [`hello`](../projects/hypershell/examples/hello.md): a fixed script on a context without fields.
- [`hello_name`](../projects/hypershell/examples/hello-name.md): an argument from a field.
- [`http_checksum_native`](../projects/hypershell/examples/http-checksum-native.md): two new pieces
  of syntax.
- [`compare_and_branch`](../projects/hypershell/examples/compare-and-branch.md): syntax whose
  operands are scripts.

## What it demonstrates

1. **A script is a type.** The `hypershell!` macro turns a pipeline into nested types without data.
   It is sugar, and [the reference](../projects/hypershell/reference/macro.md) shows the type that
   it gives.
2. **One component interprets everything.** Each stage is a case of
   [`Handler`](../cgp/reference/components/handler.md), keyed by its type. The syntax is an empty
   struct, and has no meaning until a context wires a provider for it. See
   [interpretation](../projects/hypershell/architecture/interpretation.md).
3. **Dispatch on syntax and input.** A key may end after the syntax and take any input, or go on
   with the type of the input. A streaming stage therefore accepts bytes and streams alike, as
   [streams and input dispatch](../projects/hypershell/architecture/streams-and-input-dispatch.md)
   shows.
4. **A language in three layers.** [Bundles](../cgp/concepts/aggregate-providers.md) map syntax to
   providers, a [namespace](../cgp/concepts/namespaces.md) sends syntax to bundles, and a context
   joins the namespace in one line. [Assembly](../projects/hypershell/architecture/assembly.md)
   follows one lookup through them.
5. **Values from the context.** `FieldArg<"name">` in a script reads the field `name` of the context
   that runs it.
6. **An extension.** `HypershellChecksumNamespace` inherits the language and adds two pieces of
   syntax with their bundle. The context names it in place of the first namespace, and nothing else
   changes. An extension cannot give existing syntax another provider, since both entries would
   conflict. [Extending the language](../projects/hypershell/guides/extending-the-language.md) has
   the steps, and the ways around that limit.
