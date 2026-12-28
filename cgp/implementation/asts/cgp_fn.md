# The `cgp_fn` AST stack

The `cgp_fn` stack is the short sequence of AST types that `#[cgp_fn]` parses into and transforms
through: the raw `ItemCgpFn` and the `PreprocessedItemCgpFn` it normalizes into. Data flows in one
direction: an optional trait-name `Ident` plus a `syn::ItemFn` become `ItemCgpFn`, which
`preprocess`es into `PreprocessedItemCgpFn`, whose `to_items` renders the trait and blanket impl to
a `Vec<syn::Item>`. The [entrypoint document](../entrypoints/cgp_fn.md) covers what each stage
produces; this document covers the types and the implicit-argument helpers they lean on.

## `ItemCgpFn`

`ItemCgpFn` is the raw input stage: the parsed attribute identifier and function before any
normalization. Its only field beyond the function is the optional trait-name `Ident`, left `None`
when the user wrote `#[cgp_fn]` with no argument.

Its `preprocess` step does all the up-front work that the emit stage assumes is already done. It
resolves the trait name (the attribute identifier, or the function name in PascalCase from
[`pascal_case_ident`](../functions/derive/idents.md)), moves the function's visibility aside so the
trait can carry it, extracts the `#[implicit]` arguments and prepends their field-reading `let`
bindings to the body, parses the companion attributes into a `FunctionAttributes` record, lowers
[`#[handle_log]`](attributes/handle_log.md#what-the-host-injects) when present, which rewrites the
body's magic macros, then [`#[handle_error]`](attributes/handle_error.md#what-the-host-injects) when
present, which adds its error import to the record and rewrites the body's magic methods, and takes
the function's generics out into a separate field. Everything it produces is packaged into
`PreprocessedItemCgpFn`.

## `PreprocessedItemCgpFn`

`PreprocessedItemCgpFn` owns the emit stage. It holds the resolved trait name, the normalized
`ItemFn` (implicit arguments already removed, body bindings already prepended), the `ImplicitBound`s
of the implicit arguments, the `FunctionAttributes`, the bounds `#[handle_error]` needs in
`error_bounds` and those `#[handle_log]` needs in `log_bounds`, the saved visibility, and the saved
generics. Its `to_builder` fills a `BlanketTraitBuilder` with the function as its one method, and
`to_items` produces the two output items by calling the builder's `to_item_trait` and
`to_item_impl`. With [`#[builder]`](../../reference/attributes/builder.md), `to_items` then appends
the builder step's trait and impl from `to_builder_items`, as
[entrypoints/cgp_fn.md](../entrypoints/cgp_fn.md#builder-steps) describes.

`to_builder` decides what belongs to the function alone: the function's doc comment, or a generated
line naming the operation, goes on the method, and the other raw attributes and a generated line
naming the trait go on the trait. The raw attributes, doc comment included, also go on the impl. It
passes no associated types, no extra supertraits, and no extra predicates.

`BlanketTraitBuilder` builds one trait and its blanket impl from a list of methods and a list of
associated types. `to_item_trait` builds the trait: it declares the associated types and then each
method's signature as a `TraitItemFn` with no body, applies the saved generics (dropping the `where`
clause, which is impl-side only), extends the supertraits with the builder's own supertraits and
then the `#[extend(...)]` bounds, adds any `#[extend_where(...)]` predicates to the trait's own
`where` clause, runs the `#[use_type]` transform, attaches the trait's attributes, and sets the
saved visibility. `to_item_impl` builds the blanket impl: it emits
`impl #ident #type_generics for __Context__` with each associated type's value and each method's
full body, inserts `__Context__` as the leading generic parameter, appends any
`#[impl_generics(...)]` parameters, then layers the `where` clause after the function's own: one
`Self: …` predicate carrying the `#[extend]` bounds followed by the `#[uses]` bounds, then the
`#[extend_where]` predicates, then one `Self: …` predicate carrying `error_bounds` when it is not
empty, then one carrying `log_bounds` when it is not empty, then the implicit arguments' predicates,
which `add_implicit_bounds` groups by the type that has the field, then the predicates the
`#[use_type]` and `#[use_provider]` transforms add, and last the builder's extra predicates.

The `#[use_provider]` bounds and the extra predicates go through
[`UseTypeAttributes::add_late_predicates`](attributes/use_type.md#usetypeattributes-and-the-three-step-transform),
which names each imported type in them through its trait. They need this step because they join the
impl after the `#[use_type]` transform has rewritten it. The extra predicates that may name an
import by its alias are a builder step's insertion, a composite's step arguments, and a module
type's `#[bounds]`.

The ordering is what the snapshots pin: user-declared dependencies come before field requirements,
and the imported abstract types and higher-order providers come after both.

## `ImplicitArgFields` and `ImplicitArgField`

The implicit-argument types are shared building blocks that `#[cgp_fn]` and `#[cgp_impl]` both use,
so they live under `types/implicits/` rather than in the `cgp_fn` module. An `ImplicitArgField`
records one extracted argument as its `ImplicitSource`, its `FieldRead`, and the original argument
type. The `FieldRead` holds the field name, the field type to require, the field mutability (set
from a `&mut` in the argument's own type, whether the outer reference of `&mut T` or `&mut [T]` or
the inner one of `Option<&mut T>`), the field mode (the conversion to apply), and its
`ImplicitRead`. `ImplicitArgFields` is the collected list of one function.

The extraction is driven by `extract_and_parse_implicit_args`, which pulls every
`#[implicit]`-marked argument out of a signature's inputs and parses each attribute into an
`ImplicitAttr`, an optional getter and an optional source. It rejects the inputs it cannot lower: a
`mut` pattern, a malformed attribute, a source that cannot be found or bounded, a mutable read from
a source, and the reads that `check_context_reads` refuses. `ImplicitRead` is decided by
`implicit_read` in `types/implicits/read.rs`: `Field` for a bare reference, `Value(G)` for an owned
argument (with `CopyField` when bare), and `Borrow(G)` for a `&T` with a named getter.
`implicit_read` returns a `GetterRejection` for a getter on an unsupported form. `ImplicitArgField`
then contributes in two directions. `bound` gives an `ImplicitBound`, the type that has the field
with the `FieldRead`, and `to_statement` produces the `let #name: #arg_type = <read>;` binding that
`prepend_to_block` splices onto the front of the body. The hosts keep only the bounds once the
bindings are in the body, so their `where` clause does not depend on how an argument is read. The
conversion of a bare reference is chosen by `parse_field_type`, the same field-mode logic the getter
macros use; the receiver's mutability enters only to validate that a `&mut T` argument is paired
with a `&mut self` receiver.

```rust
// for `#[implicit] name: &str` on `&self`, to_statement produces:
let name: &str = ::core::convert::AsRef::as_ref(self.get_field(PhantomData::<Symbol!("name")>));
```

`#[cgp_impl]` uses `lower_implicit_args_in_impl_items`, which prepends the bindings of each method
of a provider impl and returns the bounds of all of them; `#[cgp_fn]` uses only the single-function
`extract_and_parse_implicit_args` path.

`add_implicit_bounds` writes the bounds into a `where` clause in the order of `group_by_owner`,
which joins them by the type that has the field. `Self` comes first when it has a bound, and the
other types follow in the order of first use. Each distinct bound stands once, so a field that two
methods read yields one predicate. A group's `HasField` bounds of `Field` reads form one joined
predicate, from `to_has_field_bound`, and each getter read adds a `ValueGetter` or `FieldGetter`
predicate, from `to_getter_predicate`.

## `ImplicitSource` and the parts that decide it

`ImplicitSource` says what a field is read from: `Context`, or an `Argument` with its name, the type
that has the field, and a `SourceBorrow`. Its `owner` gives the type for the bound and its
`receiver` the expression for the read, so the two cannot name different sources. The name is the
one in the attribute, so an error on the read and an editor's jump to the definition start there.
Three functions decide the source, each over plain values and with an error enum that holds its
messages:

- **`find_source`** takes a name, the names that each argument binds as `ArgBinding`s, and a
  position. It gives the nearest earlier argument of the name, and rejects a later one, the argument
  itself, an unknown name, and a name inside a pattern.
- **`owner_of`** takes the source's declared type, and gives the type that has the field with the
  borrow: `AsIs` for a `&T`, `Ref` for a `T`, and `Reborrow` for a `&mut T`. It rejects the types
  without fields and the ones that a `where` clause cannot name.
- **`check_context_reads`** takes whether the function has a receiver and how each argument uses the
  context, as a `ContextRead`. It holds the two rules on reads from the context.

A regular and an implicit source need no distinction, because the binding of an implicit source has
the type that its argument declares. A chain therefore needs no support of its own.

## Tests

- The stage transforms are exercised end to end by the expansion snapshots indexed in the
  [entrypoint document's Snapshots section](../entrypoints/cgp_fn.md).
- The rejections enforced during implicit-argument extraction (a read from the context without a
  `self` receiver, a `mut` binding pattern on an implicit argument, a `&mut` implicit beside another
  read from the context, a malformed `#[implicit]` attribute, a mutable slice or option under
  `&self`, each getter rejection, and each rejected source) are pinned by
  [parser_rejections/cgp_fn.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/parser_rejections/cgp_fn.rs).
- The read decision's exhaustive table is in
  [implicit_read/mod.rs](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/implicit_read/mod.rs).
- The functions that decide a source and order the bounds are unit-tested by the
  [`implicit_source` target](https://github.com/contextgeneric/cgp/tree/main/crates/tests/cgp-macro-tests/tests/implicit_source/),
  which the [entrypoint document's Tests section](../entrypoints/cgp_fn.md#tests) indexes.

## Source

- The stack lives in
  [cgp-macro-core/src/types/cgp_fn/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/cgp_fn/):
  `ItemCgpFn` and its `preprocess` in `item.rs`, `PreprocessedItemCgpFn` and its `to_builder` in
  `preprocessed.rs`.
- `BlanketTraitBuilder`, with its `to_item_trait` and `to_item_impl`, is in
  [cgp-macro-core/src/types/blanket_trait/builder.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/blanket_trait/builder.rs).
- The implicit-argument types are in
  [cgp-macro-core/src/types/implicits/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/types/implicits/)
  and their extraction in
  [cgp-macro-core/src/functions/implicits/](https://github.com/contextgeneric/cgp/tree/main/crates/macros/cgp-macro-core/src/functions/implicits/);
  the field-mode conversion (`parse_field_type`) is in
  [cgp-macro-core/src/functions/field/parse.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/functions/field/parse.rs),
  shared with the getter stack in [asts/cgp_getter.md](cgp_getter.md).
- Companion-attribute parsing is in
  [cgp-macro-core/src/types/attributes/function.rs](https://github.com/contextgeneric/cgp/blob/main/crates/macros/cgp-macro-core/src/types/attributes/function.rs).
