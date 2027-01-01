# Wiring names

A name in a wiring entry or a provider header that does not resolve is reworded by the position it
holds in the wiring. The class document on the
[unresolved wiring name](../../../cgp/errors/wiring/unresolved-wiring-name.md) has the messages,
and this one has how the tool decides. The decisions are functions over facts in
`cargo-cgp-wiring-names`. `cargo-cgp-rustc-wiring-names` reads the positions from the compiler and
rewrites the errors. The fixtures cited here are under
[`tests/ui/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui).

| Position | Code | Reading |
| --- | --- | --- |
| A key naming one component marker | `CGP-E041` | A component not in scope, with its shortest public import path, or one that is private in its crate |
| A key whose name without `Component` names one consumer | `CGP-E042` | A guessed key |
| A key close to the name of a component | `CGP-E042` | A misspelled key |
| A key that names a consumer trait | `CGP-E040` | The trait in place of its component |
| The key of a `type` statement, when it does not resolve | `CGP-E041` or `CGP-E042` | An abstract type not in scope, or a misspelled one |
| The key of a `type` statement that resolves | `CGP-E063` | Another type, another component, or a trait |
| A value | `CGP-E043` | An undeclared provider, with a near miss among the component's providers |
| A `#[cgp_impl]` header's provider | `CGP-E038` | A provider never declared; a value naming it is dropped as the consequence |
| The context of a table | None | Left to rustc, whose error suggests a type with a similar name when one exists |
| A provider header's trait name, whose trait is a provider trait | `CGP-E041` or `CGP-E070` | The derived component not in scope, or not in the module the header names, or private in its crate, or a derived name that is not the trait's component, or that lacks its lifetimes |
| A type in an `@`-path, found by its own span | `CGP-E041` or `CGP-E044` | A component not in scope or private in its crate, or a type not declared |

A name inside any other larger type, such as a provider's type argument, is not an entry's key or
value, and stays as rustc wrote it.
[The limits on names](../../issues/usability.md#names-in-the-wiring) list what the tool does not
reach.

## When each error arrives

**Most shapes are an `E0425` from name resolution, which comes before any query that reads the
crate is safe.** The HIR does not exist yet, and the name's span lacks any trace of
`delegate_components!`. So the emitter buffers those errors untouched, and the `after_expansion`
hook reshapes them. The pass collects them under the output's lock and plans with the lock
released, since a planning query can emit a diagnostic that takes the same lock. It then takes the
lock again, checks that the candidates are where they were, and rewrites them. Planning reads each
name's position back from the HIR.

The session owns the emitter's context, so the pass plans and words a name through
[the compiler's context](../architecture.md#the-compilers-context), which has the same
[planners](README.md). The plan carries one value through all of its names, which remembers the
answers that search the whole program and the types that a path has reported already.

The other errors arrive at these times:

- **A key with lifetimes, as an `E0726`.** Name resolution reports a path without its lifetimes,
  so a second pass in the `after_expansion` hook takes these errors, with the same steps as the
  first.
- **A key with parameters, as an `E0107`,** while the compiler lowers the generated
  `IsProviderFor` impl. A stage recognizes it as it arrives.
- **A derived name that is another struct's, as an `E0277`,** in the analysis. The same stage
  takes it.
- **A consumer trait as a key, as an `E0782`,** while the compiler lowers the impl's header. A
  `TyCtxt` is in scope then, so a stage recognizes it as it arrives.
- **A wrong key in a `type` statement, as an `E0277`,** in the analysis, or as the `E0782` of a
  trait. [A stage of its own](#a-wrong-key-in-a-type-statement) takes both.

## What stays of rustc's error

The plan gives each error one of these actions:

- **Reworded whole,** for every code but `CGP-E044`: rustc's notes and suggestions go, and the
  tool's `help` or fix takes their place. A right suggestion of rustc's goes too, which is a loss
  [where the tool knows no fix](../../issues/usability.md#names-in-the-wiring).
- **The header alone,** for `CGP-E044`, since the compiler's near-miss note is right for a type.
  Only the "missing a type parameter" suggestion is dropped, since a wiring entry never has
  generics to take it. The tool's own `help` is added when nothing else is left, and only for a
  whole segment, since a type inside a segment's arguments has no lowercase form to become a
  symbol.
- **Dropped,** for a repeat and for a consequence. A repeat has the name and the span of an
  earlier error, or is a type in a path that another path has reported. The short name in a `type`
  statement is no such repeat, and is reported in each statement, since each module needs an
  import of its own. A consequence is a value that names a provider which a `#[cgp_impl]` header
  fails to declare.
- **Left as it is,** for a name that no rule explains, and for a diagnostic outside the entries
  and headers, repeats included.

## Names that are not declared, not imported, or private

**An undeclared name must be declared nowhere the crate could import from.** A type of that name
in any module, or public in a direct dependency, means that the program did not import it. Its
`E0425` then stays, and rustc's import suggestion is the fix. A misspelled key follows the same
rule: a key that is also the name of a type declared elsewhere is not misspelled, and keeps
rustc's import (`tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_shapes.rs`).

**An undeclared provider under a header is known by the context parameter** that `#[cgp_impl]`
inserts. A header that names its own context, or an impl under `#[cgp_provider]`, lacks it, so its
`E0425` stays. rustc reports a provider with arguments at its name alone, which is not the whole
type at that place.

**The context of a table is not such a provider,** although each entry writes an `IsProviderFor`
impl for it with the same parameter. An impl of `IsProviderFor` therefore never counts as a header,
and a header is found by the impl of its own trait. A misspelled context keeps rustc's error, and a
value of the same name keeps its `[CGP-E043]`
(`tests/ui/wiring/unresolved-wiring-name/misspelled_context.rs`).

**A component without an import path is not always private.** A crate that this one does not
depend on directly can export it. The tool therefore calls a component private only when no public
module of the crate that defines it holds it, at any depth, and else leaves the error. For a key
and a path segment, two more conditions hold:

- **No type of the program could be meant.** The name can stand for a type that is declared
  elsewhere, whose import rustc then suggests, so that type is looked for first.
- **The crate exports the provider trait or the consumer trait,** which the `help` then names.
  Otherwise the program may have forgotten to declare a component, while a library hides one of
  the same name
  (`tests/ui/wiring/unresolved-wiring-name/component_key_hidden_with_its_traits.rs`).

A header names its trait, and so its component, for certain. It is private whatever name the
header derives, and whatever struct of the program has that name, since an attribute that names
the key would not resolve either
(`tests/ui/wiring/unresolved-wiring-name/component_key_private.rs`,
`tests/ui/wiring/unresolved-wiring-name/component_key_private_shapes.rs`,
`tests/ui/wiring/unresolved-wiring-name/component_key_private_beside_own_type.rs`).

**`CGP-E043` names the key as the source has it.** The macro gives the type of an `@`-path the
span of its whole call, so a path is put together from its segments, which keep their own spans
(`tests/ui/wiring/unresolved-wiring-name/value_not_declared_path_keys.rs`). A lowercase segment is
a `Symbol`, and only its arguments have the span. Describing the key by its type would lower it,
and the compiler would then report the other mistakes of the entry in the middle of the pass.

## Keys of a `type` statement

A [`type`
statement](../../../cgp/reference/macros/delegate_components.md#binding-an-abstract-type-with-type)
names a key by its [short name](../typed-resolution/recognizers.md#a-components-traits), so its
errors speak of the abstract type. The macro writes the bound `TypeKey<Key>: Sized` on the impl,
which no `:` entry has. The tool knows a statement by that bound, and its key by the place of the
argument. In a path, the key is the first segment that is a type.

### A short name that does not resolve

**The plan looks among the short names before the components.** It lists the short name of each
abstract type that the statement's module has in scope or can import, whatever the module of the
key is called. Then it decides
(`tests/ui/wiring/unresolved-wiring-name/type_statement_not_imported.rs`):

- **One short name of that name** is `CGP-E041`, with the import as a fix.
- **Several of that name** keep rustc's error, which lists the import of each.
- **The closest name** is `CGP-E042`, by [the comparison of every near
  miss](../causes/README.md#the-fix-helps). It is an edit under the conditions of [a misspelled
  key](#fixes).
- **None** leaves the name to the rules for components, so a full key reads as it does in a `:`
  entry.

A type of that name elsewhere in the program does not count here, although it does for a `:` entry.
The statement can bind a key alone, so rustc's import of such a type would lead to the next error.

### A wrong key in a `type` statement

**`CGP-E063` is read from the bound that fails.** For a type, it is the `E0277` with the text that
`IsTypeComponent` sets, and for a trait the `E0782`. The component of a consumer trait gets a
sentence of its own (`tests/ui/wiring/unresolved-wiring-name/type_statement_other_type.rs`,
`tests/ui/wiring/unresolved-wiring-name/type_statement_component.rs`,
`tests/ui/wiring/unresolved-wiring-name/type_statement_trait.rs`).

**Another `E0277` on the same key is dropped,** such as that of the check in
`delegate_and_check_components!`, since the compiler always reports the bound
(`tests/ui/wiring/unresolved-wiring-name/type_statement_wrong_key_checked.rs`). Only the message
tells the two apart, because both stand on the key.

One macro of the program can write several statements at one place. The error is then dropped only
when each of them has a wrong key, since a right key can fail for a reason of its own.

**The stage comes before two others that would take these errors.** Those of the check tables know
an error by its place alone. That of `CGP-E040` takes an `E0782` on a consumer trait, and its
`help` names the full key.

**The `help` finds a key by the ending of its path.** It searches the program and its direct
dependencies for the name that the statement has, in a module that `#[cgp_type]` names by default,
as `error_type_provider`. The compiler is asked only about the items whose path fits. The short
name of a provider trait with a name of its own is therefore not found
(`tests/ui/wiring/unresolved-wiring-name/type_statement_user_type.rs`).

## What an entry leaves open

**An entry without its key or its value leaves a requirement unprovable,** which later overflows.
The pass records it beside the buffer, and the emitter drops that `E0275` as the entry's
consequence, in the consumer form for a call and the `CanUseComponent` form for a check. The
requirement is recorded before the name is judged. A value that is declared elsewhere, or that is
a component to import, keeps its own report, and the overflow is dropped all the same
(`tests/ui/wiring/unresolved-wiring-name/names_not_imported_used.rs`).

**The walk drops the overflows that the pass does not record.** At a method call and at a check,
[the walk behind an overflow](../typed-resolution/endless-lookups.md#an-overflow-at-a-caret) ends at
the unresolved type, which shows that the overflow follows from the name. These are the cases:

- **A component whose provider requires that of the key**
  (`tests/ui/wiring/unresolved-wiring-name/required_component_key_misspelled.rs`).
- **A name that is not the whole key or value, nor a type in an `@`-path,** as `parts::GreetHallo`
  or `GreetTwice<GreetHallo>`
  (`tests/ui/wiring/unresolved-wiring-name/names_out_of_reach_called.rs`).
- **An entry keyed by a type or by an `@`-path**
  (`tests/ui/wiring/unresolved-wiring-name/value_not_declared_key_shapes.rs`).

At any other use, [such an overflow stays](../../issues/usability.md#names-in-the-wiring).

**A key records the component that it means:** the one of its own name, or of the consumer trait
that it was guessed from, or with the closest name
(`tests/ui/wiring/unresolved-wiring-name/component_not_imported_called.rs`,
`tests/ui/wiring/unresolved-wiring-name/component_key_misspelled.rs`). Every component that shares
the key's name counts (`tests/ui/wiring/unresolved-wiring-name/component_keys_unclear_called.rs`).

**A context with parameters stands for each of its instances,** so an entry of `App<T>` explains
an overflow on `App<u32>`. Only the text of the overflow names the context, so its type is
compared with the entry's as a text, by the comparison that a bound with parameters has
([trait misuse](trait-misuse.md)). An entry of `App<Vec<T>>` therefore does not explain one
on `App<u32>` (`tests/ui/wiring/unresolved-wiring-name/value_not_declared_context_shapes.rs`).

**Another entry of the context can wire the same component,** and an overflow can then be a cycle
of that entry. The stage that drops an overflow runs before the walk that finds a cycle, so the
plan has to leave it out:

- **For the same type,** a wrong key records nothing
  (`tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_beside_wired.rs`). An entry
  that names the key by a type alias counts too
  (`tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_beside_alias.rs`).
- **For some instances,** the context stands for itself alone, as the entry writes it. The walk
  drops the overflow on another instance, as `Shop<u8>` beside an entry of `Shop<u32>`
  (`tests/ui/wiring/unresolved-wiring-name/name_on_generic_context_beside_entry.rs`). Two
  contexts count as sharing an instance when the compiler's quick comparison cannot rule it out. A
  joined namespace counts for every key, since the reader does not ask whether it holds this one
  (`tests/ui/wiring/unresolved-wiring-name/names_on_generic_contexts_beside_cycles.rs`).

## Provider headers

**A provider header is read by its trait, never by the name.** The macro spans the derived key on
the trait's last segment. The pass therefore finds the local impl whose trait path ends at the
caret, and takes the component from that provider trait's delegation blanket. A trait that is not
a provider trait is a [wrong component half](trait-misuse.md#a-wrong-component-half), whose stage
drops the `E0425` later.

**Only this position takes rustc's ``in module `path` `` form,** which is ``in crate `name` `` at
the root of a dependency, because a qualified name in a wiring entry is the program's own path. A
header gets that form when it names the trait through a module that lacks the key. The form for
the program's own root, "in the crate root", is not read, so `impl crate::Greeter` keeps rustc's
error. No fixture shows that one.

### A key with parameters or lifetimes

**The `E0107` of a key with parameters** has its caret on a provider header's trait name, and the
trait's component has the derived name and parameters of its own. Its `[CGP-E070]` fills the key's
parameters with the header's arguments at the same positions of the provider trait.

**The `E0726` of a key with lifetimes** has its caret on the whole path of the trait in the
header, without its arguments
(`tests/ui/wiring/unresolved-wiring-name/provider_header_lifetime_key_shapes.rs`). The key that
the macro wrote has to carry the derived name and take a lifetime. It is read from its path in the
HIR, since lowering the impl's types would report its other missing arguments in the middle of the
pass. An `E0726` on a lifetime of the provider trait is at another place, because the trait always
has the context as an argument, and it stays
([left to rustc](../../issues/usability.md#left-to-rustc)). The pass records each header beside
the buffer, and the stage drops the `E0107` or the `E0277` that the analysis reports on it. A
lifetime that the header leaves out has no text, so the `help` keeps the key's own name for it.

### A derived name that is another struct's

**The macro writes the provider's `IsProviderFor` impl for that struct,** so rustc reports the
bound of the real key as unmet, with an `E0277` on the provider. When the struct takes parameters,
an `E0107` on the trait's name comes too, and one that takes a lifetime gives the `E0726` first
(`tests/ui/wiring/unresolved-wiring-name/provider_header_names_a_struct_with_lifetime.rs`). The
stage reads the key of the marker impl at the place of the provider's impl, and claims an error
only when that key has the derived name and is not the component's. It remembers the impl of each
header that it reported, and drops the second error
(`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct.rs`,
`tests/ui/wiring/unresolved-wiring-name/provider_header_names_a_plain_struct.rs`). It runs before
the stage of [`CGP-E039`](trait-misuse.md). For a `#[cgp_provider]` impl, whose header the program
writes, that stage would take the `E0277` for a provider without its macro.

**The key goes by its path when that struct has the key's name,** since the header would else name
one component as the wrong one and as the right one. A key that nothing imports has the path of
its definition, as the compiler prints it. No attribute can name that key, so the report has no
fix (`tests/ui/wiring/unresolved-wiring-name/component_key_of_indirect_dependency.rs`).

**A check behind such a header fails for the same reason,** since the provider lacks the marker
impl for the real key. The `E0277` on the provider names that impl. The stage records it in the
collect pass, beside [the impls that a missing macro leaves out](trait-misuse.md), and a check
that lacks it is dropped by the same rules
(`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_checked.rs`). A need
of the provider that the context does not meet keeps its report
(`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_with_other_mistakes.rs`).
A call gives an `E0599` instead, which stays with rustc's notes
(`tests/ui/wiring/unresolved-wiring-name/provider_header_names_another_struct_called.rs`).

### The attribute in the help

**`CGP-E070`'s attribute is a `help` and no fix.** It writes the header's attribute with the key
after the `#[cgp_impl]` provider, or as the provider attribute's argument. The attribute is found
in the source text above the impl, since the macro consumed it and the HIR does not hold it.
`attribute_naming` makes that search over the text alone. The search [can be
misled](../../issues/usability.md#keys-of-a-provider-header), and an edit would then change the
attribute of another item. These rules guide it:

- **The attribute of this impl:** one counts only when nothing but attributes and comments stands
  between it and the impl. The search therefore passes over the attribute of an earlier impl and
  one spelled in a comment
  (`tests/ui/wiring/unresolved-wiring-name/derived_component_earlier_attribute.rs`,
  `tests/ui/wiring/unresolved-wiring-name/derived_component_commented_attribute.rs`). A raw string
  with a quote or a backslash in such an attribute can mislead it, since it reads strings as
  ordinary ones. So can the character `'"'`, whose quote it takes for the start of a string.
- **No attribute found:** where the search finds no provider attribute, as for a `#[cgp_provider]`
  inside `cfg_attr`, the `help` writes a plain `#[cgp_provider]`
  (`tests/ui/wiring/unresolved-wiring-name/derived_component_conditional_attribute.rs`). The
  search takes a `cgp_impl` there for the attribute itself, and [cuts it
  short](../../issues/usability.md#keys-of-a-provider-header).
- **A provider from a macro's call:** a macro can pass the provider to the attribute, as in
  `#[cgp_impl(new $provider)]`. The provider then stands at the call, and the attribute above the
  impl in the macro. The attribute holds the provider only when the provider comes before the impl
  in the same expansion. In every other case, the search above the impl takes a `#[cgp_impl]` as
  well as a provider attribute
  (`tests/ui/wiring/unresolved-wiring-name/unresolved_provider_header_by_macro_call.rs`).
- **The name of the key:** it is bare when the key is in scope at the header, by name, inside a
  `use` list, or through a glob, and a path otherwise
  (`tests/ui/wiring/unresolved-wiring-name/derived_component_fix.rs`). Without a path, the `help`
  is left out. A key that an import or a re-export renames is not in scope, since its own name
  does not resolve (`tests/ui/wiring/unresolved-wiring-name/provider_header_key_in_scope.rs`).

## Fixes

**`CGP-E041`'s import is a fix an editor applies,** not a `help` note. A check's fix appears in
Rust Analyzer's menu only on the fix's own spans, and rustc's import sits on the module's first
`use` line. The suggestion therefore inserts the `use` line there and keeps the name at the caret
unchanged as a second part.

**The line goes where rustc would put it**
(`tests/ui/wiring/unresolved-wiring-name/component_import_places.rs`):

- It starts where the old line starts, with the same indentation. The terminal then shows a plain
  insertion, and applying the fix leaves both lines indented.
- A `use` item with an attribute is passed over, since the HIR keeps the attribute without a span.
  So is one that a macro wrote, and the line then goes to the start of the module.
- A `use` that shares its line with other code gets the import before it on that line.
- A module that a macro wrote whole gets the plain `help`, and so does a name or an edit inside a
  macro's body (`tests/ui/wiring/unresolved-wiring-name/provider_header_from_macro_rules.rs`).

**The path is one that the module can write:**

- **A component of a dependency** has the shortest public path. It never goes through a
  `macro_prelude` module, which is public for the code that CGP's macros write, although a path
  through it can be the shortest one.
- **A component of the program** has the path of its declaration, or none. The module that needs
  the import has to see each part of that path, and the body of a function is on none. The tool
  does not search the crate for a re-export. Where it has no path, rustc's error stays, which
  names a public re-export or says that the key is inaccessible
  (`tests/ui/wiring/unresolved-wiring-name/component_in_private_module.rs`). `[CGP-E070]` keeps
  its headline there, and has no `help` unless the key is in scope.
- **The short name of a key** has the path through its public module, which no message
  [shortens](../path-strips.md#what-a-strip-keeps-of-a-path).
- **The key of an abstract type in the program** has the path beside its trait, and its short name
  the path through the public module there. The tool never proposes a path through [the private
  module](../typed-resolution/recognizers.md#a-components-traits) in which `#[cgp_type]` declares
  both (`tests/ui/wiring/unresolved-wiring-name/key_import_beside_trait.rs`).

**The fix is machine-applicable only when one path imports the component into the module,**
counted through the crate's visible modules and the dependencies' public ones
(`tests/ui/wiring/unresolved-wiring-name/component_import_fix.rs`). The private module that
`#[cgp_type]` writes around a key adds no path to the key or to its short name, also in the
trait's own module, which sees it. Each error has its own fix, also where two lack one import.
`cargo fix` then inserts that line once.

**A misspelled key gets an edit where the edit repairs it,** which is where the component is in
scope, no macro writes the key, and no other entry of the same type has the component's key.
Beside such an entry, the edit would wire the component twice
(`tests/ui/wiring/unresolved-wiring-name/component_key_misspelled_beside_right_key.rs`).
Elsewhere, a `help` names the component. [The edit can still
fail](../../issues/usability.md#names-in-the-wiring) in two cases. The scope is read from the
module alone, so a declaration can hide a glob's name. An entry for only some of a generic table's
types does not count either, and the edit conflicts with it.

## Entries that one macro writes

**Entries that one macro of the program writes share a place,** so a name in them is worded as one
entry's. The first entry counts for a key or a value, and the last for a type in a path. Every
entry there records what it leaves unprovable
(`tests/ui/wiring/unresolved-wiring-name/values_wired_by_one_macro.rs`,
`tests/ui/wiring/unresolved-wiring-name/paths_wired_by_one_macro.rs`). An entry in a module where
the name resolves is wired, so it records nothing and keeps its own errors
(`tests/ui/wiring/unresolved-wiring-name/value_declared_in_one_module.rs`). A wrong value is
reported for each call of the macro, since a repeat is known by its span, which holds the call.

**The calls of one macro write their headers at one place.** The header of an error is the one
whose place has the expansion of the caret, and the marker impl beside it is the one with the same
tokens as its provider. Otherwise the error of the second call would read as a repeat of the first
one's, and its mistake would be lost
(`tests/ui/wiring/unresolved-wiring-name/provider_headers_by_macro_calls.rs`).
