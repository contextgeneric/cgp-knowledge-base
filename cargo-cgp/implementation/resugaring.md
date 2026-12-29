# Resugaring

Resugaring reverses CGP's type-level expansions, so every construct that `cargo-cgp` shows is
spelled as the programmer wrote it. A programmer writes `Symbol!("height")`, and the compiler prints
`Symbol<6, Chars<'h', Chars<'e', …>>>`. Three implementations exist because there are three
different inputs, and this document is the one specification of all three. A change to what a
construct resugars to, or to what counts as an exact match, belongs in all three at once.

The expanded form hides the fact that the reader needs. A missing-field error exists to name the
field, and a `Chars` list makes that name hard to read. rustc may also leave out part of the list,
which is why the driver [injects `--verbose`](rustc-diagnostic-internals.md#the-suppression-points).

**Every transform matches exactly or declines, and a declined type stays raw.** Showing
`Symbol!("height")` is a claim about what the program wrote. A reader who is shown a construct that
was never in the source will look for it.

## The three approaches

Each approach reads the same construct in another representation, so no two can share a matcher:

| | Typed | Text | Syntax tree |
|---|---|---|---|
| **Input** | interned `Ty<'tcx>` | rendered diagnostic string | re-parsed printed source |
| **Identity available** | `DefId` (the defining crate) | name only | name only |
| **Structure available** | the type itself | none; parsed by hand | the `syn` tree |
| **Output form** | a string | a string | a syntax node |
| **May live outside `rustc_private`** | no | yes | yes |

All three read the names of CGP's types from
[`cargo-cgp-item-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-item-names).

### The typed approach

[`render_ty`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-render)
and
[`decode_symbol`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-spine)
serve every label and leaf the [typed resolver](typed-resolution/overview.md) produces. **This
approach alone can check identity.** It checks every cell by `DefId` against the crate that defines
it, so a type that is only spelled `Cons` elsewhere is never resugared, and the rules need only
describe the shape. It also reads a `Symbol!` character from the const argument's valtree, and sees
a placeholder as such. It must link the compiler, so its coverage comes from UI fixtures and
from [tests on the compiler](testing/README.md#tests-on-the-compiler).

### The text approach

The passes of
[`cargo-cgp-resugar-text`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-resugar-text)
run in the [post-processing](post-processing.md) of each diagnostic in a crate that uses CGP
([what it may change](post-processing.md#where-post-processing-sits-in-the-pipeline)). They exist
because **a message no longer has its types.** The compiler is still in the process, but rustc
records no mapping from a part of a message back to the `Ty` it was printed from.

So it must do two things that the typed pass need not:

- **Parse the structure by hand:** balance the nesting to find a cell's head and tail, skip string
  literals, and allow rustc's line breaks.
- **Check that a name stands alone:** without a `DefId`, the list pass would read the `Cons<` at the
  end of `PathCons<` as a list cell. So `find_opening`, in
  [`cargo-cgp-syntax`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-syntax),
  finds a name with its `<` and takes the check as an argument. The `Symbol!` and `Path!` passes do
  not ask for it, so they also fold a program's own type whose name ends in `Symbol` or `PathCons`.

rustc also
[splits a message into styled fragments](post-processing.md#how-the-driver-applies-the-transforms),
a problem that this approach alone has. In return, each transform is a pure function, so the whole
catalog of cases runs as library tests.

### The syntax-tree approach

[`cargo-cgp-expand`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-expand)
resugars a whole printed crate for
[`cargo cgp expand`](expand-command.md#the-rustc-free-resugaring). It cannot reuse the typed pass,
since the expanded AST is pre-resolution, with no `DefId`s or `Ty`s.

**It cannot reuse the text pass either, as a test on printed source showed.** The text matchers
depend on formatting. `prettyplease` breaks a long generic list and ends it with a trailing comma
before the `>`, which the `Symbol!` matcher's final check rejects. On a rectangle example they
resugar `width` and leave `height` raw, only because the longer name wraps.

These demands are specific to it:

- **Its output is a syntax node,** a macro-call type the printer formats.
- **The path and list passes fold a list outermost-first,** then recurse into the elements they
  collected. A visitor recurses innermost-first, and folding an inner cell first leaves
  `Cons<A, Product![B]>`. The `Symbol!` pass may recurse first, since a `Symbol` is folded whole and
  its `Chars` cells never are.
- **It ends with a narrow text pass over printing.** The printer lays a macro body out token by
  token, so it prints `Product![Multiply < Symbol!("foo") >]`, and breaks each brace body onto
  lines. That pass changes only the whitespace inside the bodies of the macros the crate emits. It
  joins a brace body onto one line and keeps the space after a `Struct!` field's `:`, so it cannot
  alter meaning.

## Resugaring rules

**Match exactly or decline.** An inference placeholder mid-list, a wrong terminator, or a same-named
foreign type all leave the raw type. Declining is a normal outcome.

**The order is fixed, because the transforms read each other's output:** the module strip, then
`Symbol!`, whose output `Path!` reads as a segment and the list pass reads as a `Field`'s tag, then
`Path!`, then the lists.

**`Nil` terminates three different lists, so the passes stay separate.** It ends a `Symbol`'s
characters, a `PathCons` path, and a `Cons` list. A pass that rewrites a bare `Nil` before it reads
the enclosing construct breaks the match. One combined visitor, for example, turns a `Symbol`'s
terminator into `Product![]`, and every field name stays raw without a warning. So no implementation
may combine them into one traversal.

**Every form shown is one the programmer could have written,** in a diagnostic and in source alike.
The hard case is an **open-ended path**, which ends in a generic "rest of path" parameter instead of
`Nil`. Every `@`-path key ends that way, through the reserved `__Wildcard__`. No `Path!` spelling
names that type, since `Path!(@foo.bar)` is the closed path. So the `Path!(…)` form declines on an
open tail, and the list stays raw with its segments resugared. A message the tool rewrites names a
key rather than a type, so there the tail is left out, as the entry wrote it.

**An empty list is written `Product![]` only where its type is known.** The typed pass writes a
standalone CGP `Nil` as `Product![]` and `Void` as `Sum![]`, leaving the `Nil` that ends a spine or
a variant's unit payload, so a `Struct!` field of an empty list reads `Product![]` there. The others
see only the name, which a program may give its own type, so a bare `Nil` stays, and their folds
need a first cell.

## The resugarings

Each construct below is one transform in each implementation that owns it.

### `Symbol!`

`Symbol!` encodes a string as a type so it can key a trait, which is how every CGP field name
travels ([`Symbol!` reference](../../cgp/reference/macros/symbol.md)). A getter declares the fields
it reads:

```rust
#[cgp_auto_getter]
pub trait HasRectangleFields {
    fn width(&self) -> f64;
    fn height(&self) -> f64;
}
```

Its generated blanket impl requires `HasField<Symbol!("height")>` on the context. The compiler holds
and prints the expansion, a byte length and a right-folded character list closed by `Nil`:

```text
Symbol<6, Chars<'h', Chars<'e', Chars<'i', Chars<'g', Chars<'h', Chars<'t', Nil>>>>>>>
```

Resugaring reverses it to `Symbol!("height")`, and in a message the tool constructs itself the name
is usually unwrapped further into prose (`` missing field `height` on `Rectangle` ``), since a
root-cause lead reads better naming the field than the tag type.

The match must be exact in these ways, and the type stays raw when any of them fails:

- **The name `Symbol` stands alone,** which only the text pass has to check. A program's own type
  such as `MySymbol<0, Nil>` is no string.
- **The declared length equals the decoded string's byte length,** because `Symbol!` writes
  `str::len()` and not a count of characters.
- **The list is `Chars` all the way down to `Nil`,** with nothing else in it.
- **Each `Chars` head is a single character.** The text pass alone reads a literal that rustc
  rendered, so it declines an escaped one (`'\''`). The other two read the character itself.

The empty string matches too: `Symbol<0, Nil>` resugars to `Symbol!("")`.

The typed implementation is `decode_symbol`, which additionally checks `Symbol`, `Chars`, and `Nil`
by `DefId` against `cgp-base-types` and reads each character out of the const argument's valtree;
the text implementation is
[`resugar_symbol`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/text/cargo-cgp-resugar-text/src/resugar_symbol.rs).

### `Path!`

`Path!` encodes a routing path as a type-level list, which is what a namespace or an `open`
statement dispatches on ([`Path!` reference](../../cgp/reference/macros/path.md)). A context that
dispatches one component per encoded type writes:

```rust
delegate_components! {
    App {
        open ItemEncoderComponent;

        @ItemEncoderComponent.Vec<u8>: EncodeHex,
    }
}
```

The wiring key that entry generates is a `PathCons` chain, which shows up in a coherence
conflict or a missing-wiring leaf:

```text
PathCons<ItemEncoderComponent, PathCons<Vec<u8>, Nil>>
```

Resugaring reverses it to the path the programmer wrote, `@ItemEncoderComponent.Vec<u8>`. **The
caller chooses between two forms,** through `resugar_path`'s `wrap` parameter:

- **The bare `@…`** in a message the tool *constructs*, such as a coded header or a root-cause note,
  where it reads as a path that the sentence names.
- **The macro form `Path!(@ItemEncoderComponent.Vec<u8>)`** in a message the tool only *cleaned up*,
  where a raw type is shown back as source.

The name `PathCons` has to stand alone too, so a program's own `MyPathCons<u8, Nil>` stays as it is
(`tests/ui/checks/check-trait-failure/field-types/field_type_named_like_an_encoding.rs`).

Each segment is rendered by the rule by which `Path!` reads it, so the result parses back to the
same path. `Path!` turns a lowercase, non-primitive identifier into a `Symbol` and keeps every other
segment as a named type. Resugaring therefore writes a `Symbol!("app")` head as the bare segment
`app` only when `app` is such an identifier. It writes every other head as it stands: a capitalized
component marker, a primitive like `u32`, or a compound type that an `open` statement dispatches on
(`Vec<u8>`, `&Coord`, `DateTime<Utc>`). A namespace path then reads as written:

```text
PathCons<Symbol!("app"), PathCons<GreeterComponent, Nil>>   →   @app.GreeterComponent
```

A segment qualified only inside its arguments, such as `Wrap<a::Item>`, is an ordinary compound
type, and its head decides. A **module-qualified** segment stays qualified, since `Path!` parses
each segment as a type: `PathCons<ErrorRaiserComponent, PathCons<std::io::Error, Nil>>` reads
`@ErrorRaiserComponent.std::io::Error`. The [path strip](path-strips.md) runs first and keeps a
qualifier only where it tells two types apart, so dropping one here would make `std::io::Error` read
as any other `Error`. The exception is a key in a code that an `E0207` or `E0210` carries,
`CGP-E017`, `CGP-E018`, `CGP-E019`, or `CGP-E022`. Its types
[print by their own names](reshapes/entry-generics.md), so it reads `@ErrorRaiserComponent.Error`
(`tests/ui/wiring/unconstrained-generic/entry_generic_qualified_key.rs`).

These segments decline, which leaves the whole path raw:

- **A qualified segment that is no plain type path,** such as one with a lowercase tail or with
  generics. The typed pass holds the type itself, so it prints such a segment instead.
- **A bare lowercase identifier.** `Path!` would have encoded it as a `Symbol`, so one that arrives
  as a plain type is ambiguous.
- **A `Symbol!` that is not a lowercase, non-primitive identifier,** in all three passes, since no
  bare segment spells it.

One tail other than `Nil` has a rule of its own. An **open-ended path** ends in the macros' generic
"rest of path" parameter instead of `Nil`, which rustc prints as the inference placeholder `_`, the
shape that appears in the conflicting-wiring `E0119` blocks over a duplicated `@`-path key. The bare
form a rewritten message uses names the key, so it leaves the tail out, while the `Path!(…)` form
declines, since `Path!(@foo.bar)` would be the closed path:

```text
PathCons<Symbol!("foo"), PathCons<Symbol!("bar"), _>>   →   @foo.bar           (a rewritten message)
PathCons<Symbol!("foo"), PathCons<Symbol!("bar"), _>>   →   unchanged          (the `Path!(…)` form)
```

Only a bare `_` is an open tail, since `_` is never a concrete segment; any other non-`Nil` tail
declines in both forms.

The text implementation is
[`resugar_path`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/text/cargo-cgp-resugar-text/src/resugar_path.rs),
which follows the macro's own `is_primitive_type` rule (the real primitive names only) through
[`cargo-cgp-syntax`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-syntax),
as the expand crate does, so a segment classifies alike in a diagnostic and an expansion.

### `Product!` and `Sum!`

`Product!` and `Sum!` encode a type list and a type sum, the lists behind every field list, variant
list, and handler pipeline ([`Product!`](../../cgp/reference/macros/product.md),
[`Sum!`](../../cgp/reference/macros/sum.md)). A wiring table names one directly:

```rust
delegate_components! {
    App {
        ComputerComponent: PipeHandlers<Product![Multiply<Symbol!("foo")>, Add<Symbol!("bar")>]>,
    }
}
```

Both expand to right-nested lists, a product through `Cons` to `Nil` and a sum through `Either` to
`Void`, and resugaring folds each back to the flat list:

```text
Cons<u64, Cons<String, Nil>>        →   Product![u64, String]
Either<u64, Either<f64, Void>>      →   Sum![u64, f64]
```

This helps most in a dependency chain where a recursive provider walks a list one cell at a time.
Without resugaring, each hop repeats a slightly shorter raw list, and the reader must compare them
to see the progress.

These rules make the match exact:

- **The list closes on its own terminator,** `Nil` for a product and `Void` for a sum. An open-ended
  or wrongly terminated list stays raw.
- **A tail cell is the *whole* remaining tail,** with no token after it.
- **The arrow of a function type closes no bracket.** Only the text pass counts brackets, so it
  skips the `>` of `->`, in a path as well
  (`tests/ui/checks/check-trait-failure/field-types/field_type_list_of_functions.rs`).
- **The cell's name stands alone.** Only the text pass needs to check this, so that it does not take
  the `Cons<` at the end of `PathCons<` for a list cell. The typed pass checks the `DefId`, and the
  syntax-tree pass compares a whole path segment.

Elements are resugared recursively, so a `Sum!` inside a `Product!`, or a `Symbol!` inside an
element, folds in turn.

The typed implementation is `render_ty`'s `cgp_spine`; the text implementation is
[`resugar_lists`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/text/cargo-cgp-resugar-text/src/resugar_list.rs).

### `Struct!` and `Enum!`

When every element of a list is a `Field` cell, the list describes a record or a set of variants.
Resugaring then folds it one step further, to CGP's
[`Struct!`](../../cgp/reference/macros/struct.md) or [`Enum!`](../../cgp/reference/macros/enum.md)
shape. This is the shape `#[derive(HasFields)]` produces:

```rust
#[derive(HasFields)]
pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}
```

whose `Fields` associated type is a product of `Field` cells, each pairing a `Symbol!` name tag
(or, for a tuple struct, an `Index<N>` position tag) with the field's type. Each macro expands to
exactly the `Fields` the derive gives the same body, so the fold is the macro's expansion reversed:

```text
Cons<Field<Symbol!("width"), f64>, Cons<Field<Symbol!("height"), f64>, Nil>>
    →   Struct! { width: f64, height: f64 }

Cons<Field<Index<0>, u64>, Cons<Field<Index<1>, String>, Nil>>
    →   Struct!(u64, String)

Either<Field<Symbol!("Rect"), u64>, Either<Field<Symbol!("Circle"), f64>, Void>>
    →   Enum! { Rect(u64), Circle(f64) }
```

The list form is hard to read: a hop over a real record otherwise names several `Field` cells, where
`Struct! { message_id: u64, date: DateTime<Utc>, … }` says the same. The shapes are real macros, so
a reader can also copy one from a diagnostic or an expansion back into code.

**A shape is printed only when it has an exact spelling, since the output must parse back to the
same type.** A product folds to `Struct! { a: A, … }` when every tag is a name a struct body can
write, and to `Struct!(A, B, …)` when the tags are `Index<0>`, `Index<1>`, … in order with at least
two cells. Several lists have no such spelling and keep their `Product!` form:

- **A single `Index` cell:** the fold leaves out this one, although `Struct!(T)` spells it, so
  `Cons<Field<Index<0>, T>, Nil>` stays `Product![Field<Index<0>, T>]`.
- **Positions out of order or with a gap,** and a list that **mixes** name and position tags.
- **A name that is not an identifier,** such as a hand-written `Symbol!("foo bar")`. A keyword is
  writable raw, so a `Symbol!("type")` tag prints as `r#type`, which `Struct!` tags by its logical
  name; `self`, `Self`, `super`, `crate`, and `_` cannot be written even raw.
- **Any element that is not a `Field` cell,** since a half-record form would misrepresent the list.

A sum folds to `Enum!` when every tag is a writable name; a variant cannot be named by a position.

**Each variant takes the shortest of its equivalent spellings.** An `Enum!` variant's fields are
encoded by the `Struct!` rules, apart from a single unnamed field, so several spellings name the
same payload, and the fold picks the one a programmer would write. The payload is resugared first,
and then:

- **A `Nil` payload** is a unit variant, `Empty`, rather than `Empty(Nil)`.
- **A payload that folded to `Struct! { … }`** lends the variant its braces: `Rect { w: f64 }`.
- **A payload that folded to `Struct!(…)`** lends the variant its parentheses: `Pair(u8, u16)`.
- **Any other payload** is the single positional field: `Circle(f64)`, or
  `One(Product![Field<Index<0>, u8>])` for a one-element positional list.

Field values are resugared recursively, so a nested record folds in turn.

The rules are written once, in
[`cargo-cgp-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-shape),
which the text and typed passes both call: `render_struct_shape`, `render_enum_shape`, and
`render_variant` take names and already-rendered values, so the two diagnostic passes cannot
disagree on a spelling. The syntax-tree pass applies the same rules to `syn` nodes, and calls the
same writable-name check, `shape_name`.

## What is left unresugared

These are deliberate, so nobody adds them as a "missing" transform:

- **An open-ended path** stays raw in source output and an untransformed diagnostic, as above. An
  `open` statement's per-key entry keys on `PathCons<Component, PathCons<Key, __Wildcard__>>`.
- **An empty list** stays as its terminator in those same places, as above.
- **`Index<N>`** needs nothing, since it is the surface form.
- **A `Life<'a>` lift** is decoded rather than resugared: the resolver
  [reads the region back](typed-resolution/anchors.md#the-check-anchors), and the label shows the
  lifetime in its ordinary position.
- **A call-site placeholder** renders as `_`, a rendering decision rather than a resugaring, with a
  tuple rendered element by element so a nested one does too.

## Further reading

The CGP references define each expansion this document reverses, and are the ground truth for
checking a rule: [`Symbol!`](../../cgp/reference/macros/symbol.md),
[`Path!`](../../cgp/reference/macros/path.md), [`Product!`](../../cgp/reference/macros/product.md),
[`Sum!`](../../cgp/reference/macros/sum.md), [`Struct!`](../../cgp/reference/macros/struct.md),
[`Enum!`](../../cgp/reference/macros/enum.md), [`Field`](../../cgp/reference/types/field.md), and
[`HasFields`](../../cgp/reference/traits/has_fields.md).

## Tests

**What is not guarded:** the typed implementation needs the compiler, so no test compares it with
the other two directly, and its agreement rests on its own tests, the fixtures below, and this
document. A rule only it can break is its reading of a path segment, in
[`render_path`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-keys),
which `tests/ui/wiring/conflicting-wiring/qualified_path_segment.rs` pins for a qualifier.

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover
this document:

- [`cargo-cgp-resugar-text/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-resugar-text/tests):
  the text implementations, with every decline above.
- [`cargo-cgp-shape/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-shape/tests):
  the shared spelling rules.
- [`cargo-cgp-rustc-spine/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-spine/tests):
  the typed reading of a `Symbol!`, with its declines, on types that the compiler built.
- [`cargo-cgp-rustc-render/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-render/tests)
  and [`cargo-cgp-rustc-keys/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-keys/tests):
  the typed rendering of lists, tuples, and empty lists, and of a path.
- [`tests/expand/resugar.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-expand/tests/expand/resugar.rs):
  the syntax-tree implementation through the driver's whole pipeline, including both `Nil` overlap
  hazards.
- [`tests/expand/agreement.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-expand/tests/expand/agreement.rs):
  the text and syntax-tree implementations compared on the same constructs. They share spelling
  rules but walk different inputs, so only this test keeps their results in step: each case feeds
  one type to the text pass through the chain an untransformed diagnostic runs, which spells a path
  in its `Path!(@…)` form, and to the syntax-tree pass as a type alias's right-hand side.
- Each fixture's `.expand.rs` in the [UI suite](testing/harness.md#three-passes-per-fixture): the
  syntax-tree pass over real macro output, the widest coverage of the three.
- `tests/ui/checks/check-trait-failure/fields/base_area_1.rs`,
  `tests/ui/checks/check-trait-failure/missing-wiring/record_field_chain.rs`,
  `tests/ui/checks/check-trait-failure/missing-wiring/sum_variant_chain.rs`,
  `tests/ui/checks/check-trait-failure/missing-wiring/enum_variant_shapes_chain.rs`, and
  `tests/ui/checks/unregistered-namespace-path/`: the typed pass, construct by construct.
- `tests/ui/checks/check-trait-failure/resolution/fallback_shape_resugar.rs`: the text fold on
  rustc's own rendering.
- `tests/ui/ok/shape_macros.rs`: `Struct!` and `Enum!` by hand, against the forms the syntax-tree
  pass prints.

## Source

- [`cargo-cgp-rustc-render`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-render),
  [`cargo-cgp-rustc-spine`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-spine),
  [`cargo-cgp-rustc-keys`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-keys),
  and
  [`cargo-cgp-rustc-handle`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-handle):
  the typed pass, its symbol decode, the spelling of a path, and its `DefId` anchor.
- [`cargo-cgp-shape`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-shape):
  the shared `Struct!` and `Enum!` rules.
- [`cargo-cgp-resugar-text/src/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/text/cargo-cgp-resugar-text/src):
  the text passes, one module each.
- [`cargo-cgp-expand/src/resugar/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-expand/src/resugar):
  the syntax-tree passes, one module per construct, with `spacing/` for the post-print pass and
  `file.rs` for the order.
