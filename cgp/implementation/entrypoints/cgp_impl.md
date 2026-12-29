# `#[cgp_impl]`: implementation

`#[cgp_impl]` turns a block in the form of the consumer trait into an impl of the provider trait,
and hands it to [`#[cgp_provider]`](cgp_provider.md). The
[reference](../../reference/macros/cgp_impl.md) has the syntax, the expansion, and
[what `self` and `Self` mean](../../reference/macros/cgp_impl.md#self-and-self) in a block.

## Pipeline

The macro lowers the block twice, with the types in `cgp-macro-core/src/types/cgp_impl/`:

- **`ItemCgpImpl::lower`** applies the companion attributes and reads the header. The result,
  `LoweredCgpImpl`, has the context, the path of the provider trait, and the block without the
  attributes.
- **`LoweredCgpImpl::lower`** puts the provider in the place of `Self` and the context into the
  trait's arguments, and rewrites the bodies. `ItemCgpProvider` then adds the marker's impl and
  the struct.

**The header has two forms.** With a `for`, the type behind it is the context, and the path in
front is the provider trait. Without one, the whole header is the provider trait, although `syn`
reads it as the `Self` type of an inherent impl. The first stage then adds `__Context__` to the
parameters of the impl, so the second stage always finds a context.

**The attributes come first, while the block still says `self` and `Self`.** They add their bounds
to `Self`, and the rewrite turns these into bounds on the context with all the others. Their order
matters in these places:

- `#[handle_log]` before `#[handle_error]`, which rewrites the magic methods inside the arguments
  of a log call. [The magic calls](../asts/attributes/magic_calls.md#the-order-in-each-host) have
  the reason.
- Both before `#[use_type]`, which replaces the bare `Error` that `#[handle_error]` imports.
- `#[default_impl]` before `__Context__` joins the parameters. A registration copies the
  parameters of the impl, and one that its key does not name is an error. That is also why
  [a block with a name for the context cannot register](../../reference/attributes/default_impl.md#known-limitations).

`#[handle_error]` and `#[handle_log]` write paths that name the context, before the header is
resolved. `ItemCgpImpl::qualified_self` reads the context from the header for them.

**A source of an implicit argument cannot have a type that the block sets.** Its bound would stand
in the `where` clause of the impl that sets the type, so the clause would depend on the impl
(`E0275`). `reject_own_associated_types` refuses such a source, with the error on the type in its
declaration, which is the part to change.

**With `Self` as the provider, the second stage does nothing.** It returns the block with the
attributes applied, as an impl of the consumer trait. No snapshot shows this output.

## The rewrite of `self` and `Self`

Four visitors in `visitors/replace_self/` rewrite the block, in this order:

| Visitor | Rewrites | To |
| --- | --- | --- |
| `QualifySelfConstVisitor` | `Self::LIMIT`, for a const of the block | `<Provider as ProviderTrait<Context>>::LIMIT` |
| `ReplaceSelfTypeVisitor` | every other `Self`, but for an own type of the block | the context |
| `ReplaceSelfReceiverVisitor` | the receiver | the parameter `__context__`, with the reference, lifetime, and `mut` of the receiver |
| `ReplaceSelfValueVisitor` | the value `self` | `__context__` |

The first one has to run before the second, which would read `Self::LIMIT` as a const of the
context.

**A `Self` that a visitor misses can still compile.** After the rewrite, `Self` means the
provider, which is a type too and may have a function of the same name, as from a trait that every
type implements. Such a fault gives a wrong result without an error, so a change to these visitors
has to consider every form of a context:

- **The context is not always a path.** `Self::new()` becomes `App::new()` for a path, and
  `<(u8, u8)>::new()` for any other type. A path stays without the brackets, since it alone can
  name an enum, and Rust refuses `<Shape>::V { x: 1 }`.
- **A path can be hidden.** A type that a `macro_rules!` passes as `$t:ty` arrives in an invisible
  group, and a type can stand in parentheses. `ungrouped` takes both off.

[`self_path_for_each_context.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/basic_delegation/self_path_for_each_context.rs)
compares the result for each kind of context.

**Own items belong to the provider.** An own type stays `Self::Output`. An own const needs the
longer path. The impl that gives a context its consumer trait is written for every type, so it is
a candidate for the provider too, and `Self::LIMIT` is ambiguous between the two traits (`E0034`).

**Items inside a method keep their `self`.** A local `struct` or `impl` in a body has a `Self` of
its own, and Rust does not let it see the outer one. Each visitor therefore stops at an `Item`.
The methods and types of the block are of another kind in `syn`, so they are still visited, and so
are closures.

**In a macro call, the visitors work on tokens.** `syn` does not parse the arguments of a macro,
so each visitor has a second form for them, which knows less:

- It cannot see a nested item, and rewrites the `self` in one. This is
  [a limitation](../../reference/macros/cgp_impl.md#known-limitations), as is a `self` in a format
  string.
- It cannot tell an expression from a type. A context with arguments therefore gets a turbofish,
  as `Vec::<T>`, which Rust takes in both.
- It tells the value `self` from the module in `self::helper()` by the `::` behind it, which never
  follows a value.

[`#[cgp_component]`](cgp_component.md#the-provider-trait) runs the last three visitors over the
provider trait, for its signatures and default bodies. There an own const needs no path, since
`Self` in a trait has the trait's own const. `#[use_type]` and the getter macros use the type
visitor alone, for a `Self` in a type.

## Error spans

The generated impls start from the user's block, so their `impl`, their parameters, and their
bodies have the user's places. Two providers that conflict are reported at their blocks (`E0119`),
as two impls written by hand would be. What the macro adds gets its place as follows:

- **The `for` of the header** has the place of the user's `for`, or of the trait's path when the
  header has none. The marker's impl takes the same token.
- **The component's key** stands at the trait's name in the header, as
  [the document on `#[cgp_provider]`](cgp_provider.md#the-key) explains.
- **Each `__context__` in a body** stands at its `self`. A borrow or a move error therefore marks
  the uses in the method, and not the attribute.
- **The parameter `__context__`** stands at the receiver, with its `&` at the user's own. A label
  on the parameter then marks the receiver, and an edit that the compiler proposes reads
  `&mut self`.
- **The type behind the `&`** stands there too when it is `__Context__`. A context that the user
  wrote, as in `impl Greeter for App`, keeps its place in the header. At the `&`, a deprecation of
  `App` would be repeated for each method.
- **The impl of a `#[default_impl]`** consists of generated tokens alone.
  [`override_item_span`](delegate_components.md#error-spans) moves its first and last token to the
  key in the attribute.

[The document on spans](../spans.md) says what the editor needs beside the compiler.

Two mistakes give the class [conflicting wiring](../../errors/wiring/conflicting-wiring.md) and
show these places. Two blocks with `new Foo` declare the struct twice, and the `E0428` stands at
each `Foo`. Two registrations for one key give an `E0119` at the two keys. The fixtures
[`duplicate_provider_name.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_provider_name.rs)
and
[`duplicate_default_impl.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/conflicting-wiring/duplicate_default_impl.rs)
of `cargo-cgp` pin them.
