# Wiring names

A name in a wiring entry or a provider header that does not resolve is reworded by the position it
holds in the wiring.

A wrong name in a wiring entry (the
[unresolved wiring name](../../../cgp/errors/wiring/unresolved-wiring-name.md) class) is hard
because of timing. Most shapes are an `E0425` from name resolution, before the HIR exists and before
any query that reads the crate is safe. The name's span also lacks any trace of
`delegate_components!`.

**So the emitter buffers those errors untouched, and the `after_expansion` hook reshapes them.** The
pass collects them under the output's lock and plans with the lock released, since a planning query
can emit a diagnostic that takes the same lock. It then takes the lock again, checks that the
candidates are where they were, and rewrites them. Planning reads each name's position back from the
HIR. A name inside any other larger type, such as a provider's type argument, is not an entry's key
or value, and stays as rustc wrote it. The session owns the emitter's context, so the pass plans and
words a name through [the compiler's context](../architecture.md#the-compilers-context), which has
the same [planners](README.md). The plan is a decision over facts, such as where in the wiring a
name is and which components exist. It carries one value through all of its names, which remembers
the answers that search the whole program and the types that a path has reported already.

| Position | Code | Reading |
| --- | --- | --- |
| A key naming one component marker | `CGP-E041` | A component not in scope, with its shortest public import path, or one that is private in its crate |
| A key whose name without `Component` names one consumer | `CGP-E042` | A guessed key |
| A key close to the name of a component | `CGP-E042` | A misspelled key |
| A value | `CGP-E043` | An undeclared provider, with a near miss among the component's providers |
| A `#[cgp_impl]` header's provider | `CGP-E038` | A provider never declared; a value naming it is dropped as the consequence |
| A provider header's trait name, whose trait is a provider trait | `CGP-E041` or `CGP-E070` | The derived component not in scope, or not in the module the header names, or private in its crate, or a derived name that is not the trait's component, or that lacks its lifetimes |
| A type in an `@`-path, found by its own span | `CGP-E041` or `CGP-E044` | A component not in scope or private in its crate, or a type not declared |

These points need care:

- **An undeclared name must be declared nowhere the crate could import from.** A type of that name
  in any module, or public in a direct dependency, means that the program did not import it. Its
  `E0425` then stays, and rustc's import suggestion is the fix.
- **An entry without its key or its value leaves a requirement unprovable,** which later overflows.
  The pass records it beside the buffer, and the emitter drops that `E0275` as the entry's
  consequence, in the consumer form for a call and the `CanUseComponent` form for a check. A name
  is found only where it is the whole key or value, or a type in an `@`-path. The overflow after
  `parts::GreetHallo` or `GreetTwice<GreetHallo>` therefore stays
  (`tests/ui/wiring/unresolved-wiring-name/names_out_of_reach_called.rs`).
- **A context with parameters stands for each of its instances,** so an entry of `App<T>` explains
  an overflow on `App<u32>`. Only the text of the overflow names the context, so its type is
  compared with the entry's as a text, by the comparison that a bound with parameters has
  ([trait misuse](trait-misuse.md)). An entry of `App<Vec<T>>` therefore leaves one on `App<u32>`
  (`tests/ui/wiring/unresolved-wiring-name/value_not_declared_context_shapes.rs`).
- **Another entry of the crate can wire the component for an instance,** and an overflow there can
  be a cycle of that entry. The context then stands for itself alone. Two contexts count as sharing
  an instance when the compiler's quick comparison cannot rule it out. A joined namespace counts for
  every key, since the reader does not ask whether it holds this one
  (`tests/ui/wiring/unresolved-wiring-name/names_on_generic_contexts_beside_cycles.rs`).
- **`CGP-E043` names the key as the source has it.** The macro gives the type of an `@`-path the
  span of its whole call, so a path is put together from its segments, which keep their own spans
  (`tests/ui/wiring/unresolved-wiring-name/value_not_declared_path_keys.rs`). A lowercase segment is
  a `Symbol`, and only its arguments have the span. Describing the key by its type would lower it,
  and the compiler would then report the other mistakes of the entry in the middle of the pass.
- **A component without an import path is not always private.** A crate that this one does not
  depend on directly can export it. The tool therefore calls a component private only when no public
  module of the crate that defines it holds it, at any depth, and else leaves the error. A key or a
  path segment can also stand for a type of the program with that name, whose import rustc then
  suggests, so that type is looked for first. Or the program forgot to declare a component, and a
  library hides one of the same name. The tool therefore asks that the crate exports the provider
  trait or the consumer trait, which the `help` then names
  (`tests/ui/wiring/unresolved-wiring-name/component_key_hidden_with_its_traits.rs`). A header names
  its trait, and so its component, for certain. It is private whatever name the header derives, and
  whatever struct of the program has that name, since an attribute that names the key would not
  resolve either
  (`tests/ui/wiring/unresolved-wiring-name/component_key_private.rs`,
  `tests/ui/wiring/unresolved-wiring-name/component_key_private_shapes.rs`,
  `tests/ui/wiring/unresolved-wiring-name/component_key_private_beside_own_type.rs`).
- **`CGP-E044` replaces only the header,** since the compiler's near-miss note is right for a type.
  Only the "missing a type parameter" suggestion is dropped, since a wiring entry never has generics
  to take it. The `help` stands only for a whole segment, since a type inside a segment's arguments
  has no lowercase form to become a symbol.
- **The requirement is recorded before the name is judged.** A value that is declared elsewhere, or
  that is a component to import, keeps its own report, and the overflow is dropped all the same
  (`tests/ui/wiring/unresolved-wiring-name/names_not_imported_used.rs`).
- **A key records the component that it means:** the one of its own name, or of the consumer trait
  that it was guessed from, or with the closest name
  (`tests/ui/wiring/unresolved-wiring-name/component_not_imported_called.rs`,
  `tests/ui/wiring/unresolved-wiring-name/component_key_misspelled.rs`). Every component that shares
  the key's name counts (`tests/ui/wiring/unresolved-wiring-name/component_keys_unclear_called.rs`).
  A component that the same context also wires by another entry records nothing, since its overflow
  can be a cycle of that entry
  (`tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_beside_wired.rs`). An entry that
  names the key by a type alias counts too
  (`tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_beside_alias.rs`). The stage
  that drops an overflow runs before the walk that finds a cycle, so the plan has to leave it out.
- **A misspelled key gets an edit where the edit repairs it,** which is where the component is in
  scope and no macro writes the key. Elsewhere, a `help` names the component. A key that is also the
  name of a type declared elsewhere is not misspelled, and keeps rustc's import
  (`tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_shapes.rs`).
- **A repeat at the same span is dropped,** while a diagnostic outside the entries stays, repeats
  included.
- **Entries that one macro of the program writes share a place,** so a name in them is worded as one
  entry's. The first entry counts for a key or a value, and the last for a type in a path. Every
  entry there records what it leaves unprovable
  (`tests/ui/wiring/unresolved-wiring-name/values_wired_by_one_macro.rs`,
  `tests/ui/wiring/unresolved-wiring-name/paths_wired_by_one_macro.rs`). An entry in a module where
  the name resolves is wired, so it records nothing and keeps its own errors
  (`tests/ui/wiring/unresolved-wiring-name/value_declared_in_one_module.rs`). A wrong value is
  reported for each call of the macro, since a repeat is known by its span, which holds the call.
- **`CGP-E041`'s import is a fix an editor applies,** not a `help` note. A check's fix appears in
  Rust Analyzer's menu only on the fix's own spans, and rustc's import sits on the module's first
  `use` line. The suggestion therefore inserts the `use` line there and keeps the name at the caret
  unchanged as a second part. The new line starts where the old one starts, with the same
  indentation. The terminal then shows a plain insertion, and applying the fix leaves both lines
  indented. A `use` item with an attribute is passed over, since the HIR keeps the attribute
  without a span. So is one that a macro wrote, and the line then goes to the start of the module.
  A `use` that shares its line with other code gets the import before it on that line, and a module
  that a macro wrote whole gets the plain `help`
  (`tests/ui/wiring/unresolved-wiring-name/component_import_places.rs`). The fix is
  machine-applicable only when one path imports the component into the module, counted through the
  crate's visible modules and the dependencies' public ones
  (`tests/ui/wiring/unresolved-wiring-name/component_import_fix.rs`). A name or an edit inside a
  macro's body gets the plain `help` instead
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_from_macro_rules.rs`).
- **An import path never goes through a `macro_prelude` module.** That module is public for the
  code that CGP's macros write, and a path through it can be the shortest one.
- **A component of the program has the path of its declaration, or none.** The module that needs
  the import has to see each part of that path, and the body of a function is on none. The tool
  does not search the crate for a re-export. Where it has no path, `rustc`'s error stays, which
  names a public re-export or says that the key is inaccessible
  (`tests/ui/wiring/unresolved-wiring-name/component_in_private_module.rs`). `[CGP-E070]` keeps its
  headline there, and has no `help` unless the key is in scope.
- **A provider header is read by its trait, never by the name.** The macro spans the derived key on
  the trait's last segment. The pass therefore finds the local impl whose trait path ends at the
  caret, and takes the component from that provider trait's delegation blanket. A trait that is not
  a provider trait is a [wrong component half](trait-misuse.md#a-wrong-component-half), whose stage
  drops the `E0425` later. Only this position takes rustc's ``in module `path` `` form, which is
  ``in crate `name` `` at the root of a crate, because a
  qualified name in a wiring entry is the program's own path. A header gets that form when it names
  the trait through a module that lacks the key.
- **A key with parameters fails later, as an `E0107`,** while the compiler lowers the generated
  `IsProviderFor` impl. A stage therefore recognizes it as it arrives. The caret is then a provider
  header's trait name, and the trait's component has the derived name and parameters of its own. Its
  `[CGP-E070]` fills the key's parameters with the header's arguments at the same positions of the
  provider trait.
- **A key with lifetimes fails earlier, as an `E0726`.** Name resolution reports a path without its
  lifetimes, so a second pass in the `after_expansion` hook takes these errors, with the same steps
  as the first. The caret is the whole path of the trait in the header, without its arguments
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_lifetime_key_shapes.rs`). The key that
  the macro wrote has to carry the derived name and take a lifetime. It is read from its path in the
  HIR, since lowering the impl's types would report its other missing arguments in the middle of the
  pass. An `E0726` on a lifetime of the provider trait is at another place, because the trait always
  has the context as an argument, and it stays
  ([left to rustc](../../issues/usability.md#left-to-rustc)). The pass
  records each header beside the buffer, and the stage drops the `E0107` or the `E0277` that the
  analysis reports on it. A lifetime that the header leaves out has no text, so the `help` keeps the
  key's own name for it.
- **A derived name can resolve to another struct.** The macro then writes the provider's
  `IsProviderFor` impl for that struct, so rustc reports the bound of the real key as unmet, with an
  `E0277` on the provider. When the struct takes parameters, an `E0107` on the trait's name comes
  too, and one that takes a lifetime gives the `E0726` first
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_names_a_struct_with_lifetime.rs`). The
  same stage takes the errors of the analysis. It reads the key of the marker impl at the place of
  the provider's impl, and claims an error only when that key has the derived name and is not the
  component's. It remembers the impl of each header that it reported, and drops the second error
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct.rs`,
  `tests/ui/wiring/unresolved-wiring-name/provider_header_names_a_plain_struct.rs`). It runs before
  the stage of [`CGP-E039`](trait-misuse.md). For a `#[cgp_provider]` impl, whose header the program
  writes, that stage would take the `E0277` for a provider without its macro.
- **The key goes by its path when that struct has the key's name,** since the header would else name
  one component as the wrong one and as the right one. A key that nothing imports has the path of
  its definition, as the compiler prints it. No attribute can name that key, so the report has no
  fix
  (`tests/ui/wiring/unresolved-wiring-name/component_key_of_indirect_dependency.rs`).
- **A check behind such a header fails for the same reason,** since the provider lacks the marker
  impl for the real key. The `E0277` on the provider names that impl. The stage records it in the
  collect pass, beside [the impls that a missing macro leaves out](trait-misuse.md), and a check that
  lacks it is dropped by the same rules
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_checked.rs`). A need
  of the provider that the context does not meet keeps its report
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_with_other_mistakes.rs`).
  A call gives an `E0599` instead, which stays with rustc's notes
  (`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_called.rs`).
- **The calls of one macro write their headers at one place.** The header of an error is the one
  whose place has the expansion of the caret, and the marker impl beside it is the one with the same
  tokens as its provider. Otherwise the error of the second call would read as a repeat of the first
  one's, and its mistake would be lost
  (`tests/ui/wiring/unresolved-wiring-name/provider_headers_by_macro_calls.rs`).
- **A macro can pass the provider to the attribute,** as in `#[cgp_impl(new $provider)]`. The
  provider then stands at the call, and the attribute above the impl in the macro. The attribute
  holds the provider only when the provider comes before the impl in the same expansion. In every
  other case, the search above the impl takes a `#[cgp_impl]` as well as a provider attribute
  (`tests/ui/wiring/unresolved-wiring-name/unresolved_provider_header_by_macro_call.rs`).
- **`CGP-E070`'s attribute is a `help` and no fix.** It writes the header's attribute with the key
  after the `#[cgp_impl]` provider, or as the provider attribute's argument. The attribute is found
  in the source text above the impl, since the macro consumed it and the HIR does not hold it.
  `attribute_naming` makes that search over the text alone. The search can be misled, as below, and
  an edit would then change the attribute of another item. A key is named bare when it is in scope
  at the header, by name, inside a `use` list, or through a glob, and by its path otherwise
  (`tests/ui/wiring/unresolved-wiring-name/derived_component_fix.rs`). Without a path, the `help`
  is left out. A key that an import or a re-export renames is not in scope, since its own name does
  not resolve (`tests/ui/wiring/unresolved-wiring-name/provider_header_key_in_scope.rs`). Where the
  search finds no provider attribute, as for one inside `cfg_attr`, the `help` writes a plain
  `#[cgp_provider]`
  (`tests/ui/wiring/unresolved-wiring-name/derived_component_conditional_attribute.rs`). An
  attribute counts only when nothing but attributes and comments stands between it and the impl.
  The search therefore passes over the attribute of an earlier impl and one spelled in a comment
  (`tests/ui/wiring/unresolved-wiring-name/derived_component_earlier_attribute.rs`,
  `tests/ui/wiring/unresolved-wiring-name/derived_component_commented_attribute.rs`). A raw string
  with a quote or a backslash in such an attribute can mislead it, since it reads strings as
  ordinary ones. So can the character `'"'`, whose quote it takes for the start of a string.
- **Each fix stands alone,** since an editor applies one at a time and checks again. Two fixes of
  `CGP-E041` in one module therefore overlap when they insert the same `use` line, for two headers
  or keys missing one component. `cargo fix` drops a suggestion that overlaps one it applied, so it
  needs a second run for the other.

**A consumer trait as a key differs in kind** (`[CGP-E040]`). Its `E0782` arises while the compiler
lowers the impl's header, with a `TyCtxt` in scope, so the emitter recognizes it as it arrives.

## Tests

The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui). These tests cover this document:

- [`cargo-cgp-wiring-names/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring-names/tests):
  each mistake's wording, when it has a note or a `help`, the texts of the fixes, and the rustc
  phrasings about a wrong name. The plans, the decisions on a header and on a key, the fixes,
  and the stages run over a program given as lists. The search for an attribute and the overflows
  that count as an entry's consequence run over text.
- [`cargo-cgp-rustc-wiring-names/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-names/tests):
  what the compiler answers about a name, over programs whose names do not all resolve.
- [`cargo-cgp-rustc-import-paths/tests/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-import-paths/tests):
  the path that an import fix writes, for an item of the program and of another crate, and whether
  the item has another path.
- `tests/ui/wiring/unresolved-wiring-name/`: each position, end to end.

## Source

- [`cargo-cgp-rustc-wiring-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-wiring-names):
  the readers that answer the decisions' facts, and the passes after name resolution, in
  `name_resolution.rs` and `elided_lifetimes.rs`.
- [`cargo-cgp-rustc-import-paths`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/rustc/cargo-cgp-rustc-import-paths):
  the search for the path of an import.
- [`cargo-cgp-wiring-names`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/domain/cargo-cgp-wiring-names):
  the classes, their wording, their codes, the choice of an action for each name, the fixes, the
  stages, and what reads rustc's messages about a name.
