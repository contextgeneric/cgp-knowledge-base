# Spans

Each token that a macro writes has a span, the place in the source that it claims to come from.
Two readers use it: the compiler marks an error there, and an editor finds a definition by it. By
default a token claims the whole call of the macro, which misleads both. This document says what
each reader needs, which tokens a macro may move, and which helper moves them.

## The default place

`quote!` and `parse_internal!` give every token that they write the call site, whose range is the
whole call or attribute. A token that comes from the input keeps its own place. `quote_spanned!`
gives a place to the tokens that its template spells out, and to nothing that is put into it.

## What the compiler reads

**The place of an item runs from its first token to its last.** For an impl, these are the word
`impl` and the braces of the body. With both at the call site, a conflict (`E0119`) underlines the
whole table and does not say which entry to fix. With both on the entry, the error stands there.

An error on a part of an item reads the place of that part in the same way, such as a bound in a
`where` clause. One generated token at its end is enough to widen the place to the whole call.

## What an editor reads

**rust-analyzer finds the generated token for a word of the author's by its range alone.** Every
generated token on the same range counts as that word. So a name that a macro moves onto a key
makes go-to-definition on the key offer the name's definition too. The compiler does not mind, and
no test shows it.

The server of rust-analyzer gives no span a source text. The helpers that ask whether a token is
generated compare that text, so they move nothing there. A place that a macro sets directly holds
in both.

## Which tokens may move

Follow these rules for each place that a macro sets:

- **Move the ends of an item, and leave what lies between.** A keyword and a pair of braces have
  no definition, so the editor is not misled. A name such as `IsProviderFor` between them stays at
  the call site, where its range matches no word of the author's.
- **Leave each token of the author's where it is.** A wired provider then keeps its definition,
  and an unconstrained parameter (`E0207`) is marked where the author declared it.
- **Move a generated name only onto a token without a definition,** such as an arrow, a dot, or a
  `!`. The expansions of `->`, `#[handle_error]`, and `#[handle_log]` do so.
- **Carry a place that the tokens have lost.** A path in a table becomes a nest of generated
  types, so its entry has a field `span` with the place of the path.

### The places around a token

**Generated tokens can stand at the empty places right before and right behind the author's.** The
bound of a `type` statement is `TypeKey<Error>: ::core::marker::Sized`, and the compiler reports a
wrong key at the path `::core::marker::Sized`. The first token of the path stands before `Error`,
and the last one behind it. The path then has the span of `Error`, which the error marks alone. An
empty place holds no word that an editor could look up. At the place of `Error` itself,
go-to-definition on the key would offer the generated names too.

`place_before` and `place_after` give these places. They call the compiler's own `Span::start` and
`Span::end`, so `cgp-macro-core` links `proc_macro`. Outside a macro, as in the unit tests, the
functions return the fallback that their caller names.

### A derived name

**A name made from the author's takes the place of the original,** as `GreeterComponent` takes
that of `Greeter`. With the call site, the range of the definition would contain the macro's own
name in the attribute, and go-to-definition on a key would offer the macro as well. That shows
only from another crate, where the editor reads the recorded definition. The functions of
[`names`](framework.md#derived-names) set the place.

### A name that replaces a token

A name that stands for a word of the author's takes the word's place and keeps the macro's
resolution. Rust decides by the resolution which definition the name means:

- **Each `self` in a body** becomes a `__context__` at that `self`, through `ident_in_place`. An
  error on the value then points at the use.
- **The parameter `__context__`** stands at the `self` of the receiver. At the call site, an
  editor would answer go-to-definition on a `self` with the attribute.
- **The `&` of the receiver** has the macro's resolution too. With the author's, the compiler
  joins its place with that of a context in the header, and proposes `&mut self` as an edit to the
  header.

[`#[cgp_impl]`](entrypoints/cgp_impl.md#error-spans) has the other places of a provider.

**A pass that rebuilds a group gives it its place back.** `Group::new` sets the call site. Without
the correction, the place of `self.name(1)` in the arguments of a macro runs from the `self` to
the attribute.

## The helpers

The helpers are in
[`override_span.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/override_span.rs),
and their docs have the exact contracts:

| Helper | Moves | Used for |
| --- | --- | --- |
| `override_item_span` | the first and the last token, when they are generated | an impl, onto the entry, the field, or the name that it comes from |
| `override_synthesized_span` | each generated token outside a group | a bound or a type that an error reads, onto the arrow of a `->` entry |
| `override_synthesized_span_deep` | each generated token at any depth | the calls in the expansions of `#[handle_error]` and `#[handle_log]`, onto the `.` or the `!` |
| `override_span` | each token outside a group, the author's included | the context of `check_components!`, onto each component in turn |
| `respan_token_trees` | the tokens that a function chooses | code with a rule of its own |
| `place_before`, `place_after` | nothing. They return the place before or behind some tokens | the bound of a `type` statement |

A token counts as generated when its source text is that of the call site. For an attribute or a
call, that is the whole of it, which no token of the author's equals. For a derive it is the
derive's name, which a type of the author's can have too. The derives therefore use
`override_item_span` alone, whose two tokens are always generated.

## How to check a place

- **The place of an error** is pinned by the fixtures of `cargo-cgp`, whose `.rust.stderr` files
  have the line and the column. `mismatch_in_macro_call_in_provider_body` holds the place of a
  rebuilt group, and `mutable_call_on_shared_receiver_of_concrete_context` that of the receiver.
- **The line that a call reports** is tested in `cgp`, for [the magic
  calls](asts/attributes/magic_calls.md#spans) of errors and logs.
- **The helpers** have tests for the text and the order of the tokens alone. Outside a macro,
  `proc-macro2` gives every token the same span.
- **The editor** has no test. Try go-to-definition by hand, within the crate and from a second
  one.
