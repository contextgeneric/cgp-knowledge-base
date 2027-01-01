# `delegate_components!`: implementation

`delegate_components!` parses its input into a `DelegateTable`, and lowers every form of a table
to the same flat entry. The [reference](../../reference/macros/delegate_components.md) has the
syntax, the refused forms, and the impls. The types are in
`cgp-macro-core/src/types/delegate_component/`. [`cgp_namespace!`](cgp_namespace.md#cgp_namespace)
and [`delegate_and_check_components!`](check_components.md#entries-from-a-wiring-table) use them
as well.

## One flat entry

`DelegateTable::eval` turns the statements and then the entries into a list of
`EvaluatedDelegateEntry`. Each one has the parameters, one key, one value, and the places for
errors:

| Type | Written as | Gives |
| --- | --- | --- |
| `SingleDelegateKey`, `MultiDelegateKey`, `PathDelegateKey` | a type, a list, a path | one key for each type, element, or [path of the groups](../asts/path.md#keys-with-groups) |
| `NormalDelegateMapping` | `:` | the value as written |
| `DirectDelegateMapping` | `->` | a projection from the other table, and a bound that it has the entry |
| `RedirectDelegateMapping` | `=>` | a `RedirectLookup`, whose path [ends](../asts/path.md#the-end-of-a-path) as the key does |
| `TypeDelegateStatement` | `type Key = T;` | the value `UseType<T>`, and a guard on the key |
| `OpenDelegateStatement` | `open` | the same as `=>` to the component's own name |
| `NamespaceDelegateStatement`, `ForDelegateStatement` | `namespace`, `for` | an entry with a bound on a lookup trait, through `EvaluatedForEntry` |
| `DelegateValueWithInnerTable` | `UseDelegate<new Inner { .. }>` | the wrapper with the name of the inner table |

**Two renderers read the list.** A table writes `build_delegate_component_impl` and
`build_is_provider_for_impl` for each entry, and a namespace writes `build_namespace_impl`. So a
new form of entry works in both, once it lowers to the flat entry.

**The guard of a `type` statement is a field of the entry,** and not a bound in its generics,
since those go onto both impls of a table. With the bound on both, the compiler reports a wrong
key twice. `merge_guarded_generics` adds it to the impl that holds the `Delegate`, for a table and
for a namespace. The guard bounds the `component` of the evaluated key: the key itself, or the
first type of a path. Under `open`, the last segment is an argument of the trait, as `u32` in
`@Label.u32`. A path without a type has nothing to bound, so the macro refuses it.

**The guard is `TypeKey<Key>: Sized`, and not `Key: IsTypeComponent`.** Rust does not check a
bound of an impl that depends on its parameters. With the plain bound,
`type <T> Other<T> = Vec<T>;` would compile with a wrong key, and its impl would never apply. Rust
does check that each type in a bound is well formed, and `TypeKey<K>` requires the marker of `K`.

**A loop binds its value variable to what the source holds.** `EvaluatedForEntry` keeps the
variable and the value of the mapping apart. The variable alone stands in the bound, as
`Delegate = Provider`, so the mapping can wrap it or leave it out. With the mapping's value in the
bound, the loop would select the entries that have that shape.

**An inner table is lifted out of the values,** and evaluated as a table of its own.
`extract_inner_tables` also walks the loops, whose entries can hold one. The variables of the loop
are not in scope in the lifted table. A table that uses one declares it, as
`new Inner<Provider> { .. }`, and otherwise fails with `E0425`.

## The parameters of an impl

**`__Params__` is `?Sized`** in the `IsProviderFor` impl, as it is in the trait. A component with
an unsized type parameter can have an unsized list of parameters, such as `(Life<'a>, str)`. When
the context calls the component, the impl of the table has to hold for that list. A check alone
does not show a missing `?Sized`, because it asks the provider and not the table. So
[`unsized_parameter.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-tests/tests/generic_components/unsized_parameter.rs)
also calls the component.

**The parameters of the table and of the key are joined without a comparison.**
`<T> Table<T> { <T> Key<T>: P }` therefore declares `T` twice, and fails with `E0403` at the key.
The key can use the parameter of the table without a list.

**A declared struct gets the kind of a const in one of two ways,** because its name is written in
two forms:

- **A `new` target has arguments,** as `<const N: usize> new ArrayTable<N>`. An argument does not
  show its kind, so `eval` looks each one up among the consts of the list in front. It looks
  nothing else up, which causes
  [the issue on unsized parameters](../../reference/macros/delegate_components.md#known-issues).
- **An inner table has a list of parameters,** as `new ArrayTable<const N: usize>`, since it has
  no list in front. The outer entry then names the table by its arguments, `ArrayTable<N>`.

`EmptyStruct` leaves a const out of the `PhantomData` field, so a struct with consts alone has a
`PhantomData<()>`.

## Parsing

The parser accepts every operator with every kind of key, and leaves the meaning to the
evaluation. These decisions explain the messages in the reference's table of
[refused forms](../../reference/macros/delegate_components.md#refused-forms):

- **Statements are read until the first token that begins none.** From there on, `open` is read as
  the type of a key. `type` alone can have attributes in front, so `peek_statement` looks for it
  behind them on a fork. The statement adds them to the attributes of its key, and the later code
  reads one list.
- **A `<` in front of a key opens a list of parameters.** The parser skips the list to find a `@`
  or a bracket behind it. So it takes the beginning of `<Foo as Trait>::Key` for a list too.
- **A nested table is tried on a fork,** and its error is dropped when the attempt fails. The
  value is then read as a type, which stops at the name behind `new`.

`validate_attributes` runs after the parser, for this macro and `cgp_namespace!`, and also looks
into loops and inner tables. `DelegateTable::documents_struct` decides which doc comment passes,
for the check and for the evaluation alike.

A list may be empty everywhere. A test has the empty table alone.

## Error spans

[The document on spans](../spans.md) explains why a generated impl needs a place of its own, and
what the editor needs. Three rules hold for the entries of a table:

- **An impl stands on the key that the author wrote.** A conflict (`E0119`) then points at the
  entry, and not at the whole call.
- **Only the first and the last token move,** by `override_item_span`. The compiler takes the
  place of an item from these two. The names between them keep their places, so that an editor
  still finds each one, and an unconstrained parameter (`E0207`) is reported where it is declared.
- **The place is carried in the entry,** and not read from the key. A path is lowered to a nest of
  `PathCons`, whose tokens have no place in the source, so the entry takes the place of
  [the segments](../asts/path.md#segments). A `namespace` statement gives the name of the
  namespace, and a loop the key in its body.

**An entry with `->` has errors inside its impls,** when the other table lacks the key. Its bound
and its projection mix the names of the author with generated tokens, which would widen the error
to the whole call. Two more places settle that:

- **`delegate_span` is the arrow.** `override_synthesized_span` moves the generated tokens there,
  and the error then marks `-> Table`. No name stands at the arrow, so the editor is not misled.
- **`params_span` is the `-` alone,** for the parameters `__Context__` and `__Params__: ?Sized`.
  rustc reports a bound that can never hold at the first predicate whose place contains it, and a
  bound beside a parameter counts as one. At the place of the whole call, `?Sized` would claim the
  error. At the full arrow, it would claim the copy of the bound in the second impl. The `-`
  contains neither.

**A `type` statement has two places as well,** beside that of its impls:

- **The guard's own tokens** stand at the empty [places around the
  key](../spans.md#the-places-around-a-token). rustc reports a wrong key at the path
  `::core::marker::Sized`, which begins before the key and ends after it. The error therefore
  marks the key alone, also in a list and in a path.
- **`UseType` stands on the `=`.** An unsized type is therefore marked there. The span is set when
  the value is built, because a namespace does not read `delegate_span`.

The fixture `type_statement_other_type`, under `tests/ui/wiring/unresolved-wiring-name/` of
`cargo-cgp`, holds the first place, for a plain key, in a list, and in a path. No fixture holds
the second.

The fixtures of `cargo-cgp` hold the line and column of each error, so a change of a place shows
there: `duplicate_key_same_block`, `delegate_duplicate_path_key`, and `duplicate_open_key` under
`tests/ui/wiring/conflicting-wiring/`, and
[`direct_delegation_missing_key`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/checks/check-trait-failure/missing-wiring/direct_delegation_missing_key.rs)
for the arrow.

## Known issues

- **On stable Rust, a missing entry behind `->` is reported twice.** Severity: low. Confidence:
  confirmed. When `Table` lacks the key, `FooComponent -> Table` gives the same `E0277` at
  `-> Table` and at the `-`. Joining the two characters of the arrow needs a nightly, so on stable
  `delegate_span` is the `-` as well, and the parameter claims the second copy of the bound. The
  fixture runs on a nightly and does not show it. A fix starts at
  `DirectDelegateMapping::eval_entries`, which could take the second character for
  `delegate_span`.
