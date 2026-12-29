# Type-level paths: implementation

The types in `types/path/` parse and print every path that CGP's macros take: `Path!`, the keys and
redirects of the wiring tables, `#[prefix]`, and `#[default_impl]`. The rule on segments and the
grammar are in the [reference on `Path!`](../../reference/macros/path.md). `Path!` itself parses a
`UniPath` and prints it.

The types differ in what a path may hold and in how it ends:

| Type | Holds | Used for |
| --- | --- | --- |
| `PathElement` | one segment, a string or a type | all others |
| `UniPath` | segments, ending in `Nil` | `Path!`, the value of a `=>` redirect, `#[prefix]` |
| `UniPathOrType` | a `UniPath` or a type, told apart by the `@` | the key of `#[default_impl]` |
| `PathHead` | a tree of segments, groups, and generic parameters | an `@` key of a table |
| `PrefixPath` | segments, ending in a given type | a table's keys, and the redirects from them |

## Segments

`PathElement` parses a segment as a `Type` first, and then asks whether the type is one name that is
a string. The order lets `Vec<T>` and `u32` through as types. It also has a cost: a keyword or a
number fails in the parser of `syn`, whose message lists what a type can begin with. No test covers
a raw name, a name that begins with `_`, or a refused segment.

Its `span` is the place that the author wrote. A string needs it stored apart, because it prints as
`Chars` tokens that have no place in the source. `UniPath::span` joins the spans of the segments, so
that an [error on a key](../entrypoints/delegate_components.md#error-spans) stands on the path. On
stable Rust, the last segment stands for the path.

## Keys with groups

`PathHead` parses the key of a table entry. `into_paths` gives each path that its groups stand
for, with the generic parameters that its segments declare. The grammar and the rules on groups
are in the [reference on
`delegate_components!`](../../reference/macros/delegate_components.md#keys).

## The end of a path

A `UniPath` ends in `Nil`. `to_prefix` turns it into a `PrefixPath`, and both uses pass the reserved
parameter `__Wildcard__` as the end:

- **An `@` key:** `@app.Foo: P` has the key `PathCons<Symbol!("app"), PathCons<Foo, __Wildcard__>>`,
  which covers every longer path.
- **A redirect from an `@` key:** in `@cgp.core.error => @app`, the target ends in the same
  parameter, so the rest of the path that is looked up carries over. The redirect of a plain key, as
  in `C => @C`, keeps the `UniPath`.

`#[default_impl]` prints its key as a `UniPath`. So its path answers no longer one, unlike an entry
in a table.

Two more places build a path from its parts. `#[prefix]` adds the component's marker with
`append_type`, and the impl of `RedirectLookup` collects the trait's type parameters into a
`UniPath`, which `ConcatPath` adds to the route.

## Known issues

- **`PathHeadOrType` is never used.** Severity: low. Confidence: confirmed. Nothing parses or builds
  this type, in `path_head_or_type.rs`. It can be removed.
