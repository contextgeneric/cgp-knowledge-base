# Wiring names

A name in a wiring entry or a provider header that does not resolve is reworded by the position it
holds in the wiring.

A wrong name in a wiring entry (the
[unresolved wiring name](../../../cgp/errors/wiring/unresolved-wiring-name.md) class) is hard because
of timing. Most shapes are an `E0425` from name resolution, before the HIR exists and before any
query that reads the crate is safe, and the name's span carries no trace of `delegate_components!`.

**So the emitter buffers those errors untouched, and the `after_expansion` hook reshapes them.** The
pass collects them under the output's lock, plans with the lock released, since a planning query can
emit a diagnostic that takes the same lock, then rewrites them under the lock after checking the
candidates are where they were. Planning reads each name's position back from the HIR. A name inside
any other larger type, such as a provider's type argument, is no entry's key or value, and stays as
rustc wrote it.

| Position | Code | Reading |
| --- | --- | --- |
| A key naming one component marker | `CGP-E041` | A component not in scope, with its shortest public import path |
| A key whose name without `Component` names one consumer | `CGP-E042` | A guessed key |
| A value | `CGP-E043` | An undeclared provider, with a near miss among the component's providers |
| A `#[cgp_impl]` header's provider | `CGP-E038` | A provider never declared; a value naming it is dropped as the consequence |
| A provider header's trait name, whose trait is a provider trait | `CGP-E041` or `CGP-E070` | The derived component not in scope, or not in the module the header names, or a derived name that is not the trait's component |
| A type in an `@`-path, found by its own span | `CGP-E041` or `CGP-E044` | A component not in scope, or a type not declared |

These points need care:

- **An undeclared name must be declared nowhere the crate could import from.** A type of that name
  in any module, or public in a direct dependency, means the program did not import it, so its
  `E0425` stays and rustc's import suggestion is the fix.
- **A value leaves its requirement unprovable,** which later overflows. The pass records it beside
  the buffer, and the emitter drops that `E0275` as the entry's consequence, in the consumer form
  for a call and the `CanUseComponent` form for a check.
- **`CGP-E044` replaces only the header,** since the compiler's near-miss note is right for a type.
  Only the "missing a type parameter" suggestion goes, since no wiring entry has generics to take
  it.
- **A repeat at the same span is dropped,** while a diagnostic outside the entries stays, repeats
  included.
- **`CGP-E041`'s import is a fix an editor applies,** not a `help` note. A check's fix appears in
  Rust Analyzer's menu only on the fix's own spans, and rustc's import sits on the module's first
  `use` line, so the suggestion inserts the `use` line there and keeps the name at the caret
  unchanged as a second part. The line goes at the start of the line, indented like it, so the
  terminal shows a plain insertion and applying the fix leaves both lines indented. A `use` item
  with an attribute is passed over, since the HIR keeps the attribute without a span. The fix is
  machine-applicable only when one path imports the component into the module, counted through the
  crate's visible modules and the dependencies' public ones
  ([`component_import_fix`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/component_import_fix.rs)).
- **A provider header is read by its trait, never by the name.** The macro spans the derived key on
  the trait's last segment, so the pass finds the local impl whose trait path ends at the caret and
  takes the component from that provider trait's delegation blanket. A trait that is no provider
  trait is a [wrong component half](../driver/diagnostic-reshapes.md#reshaping-a-wrong-component-half), whose stage drops the
  `E0425` later. Only this position takes rustc's ``in module `path` `` form, which a header naming
  the trait through a module that lacks the key gets, since a qualified name in a wiring entry is
  the program's own path.
- **A key with parameters fails later, as an `E0107`,** while the compiler lowers the generated
  `IsProviderFor` impl, so a stage recognizes it as it arrives: the caret is a provider header's
  trait name, and the trait's component has the derived name and parameters of its own. Its
  `[CGP-E070]` fills the key's parameters with the header's arguments at the same positions of the
  provider trait.
- **`CGP-E070`'s attribute is a fix too,** built like `CGP-E041`'s: an insertion into the header's
  attribute, after the `#[cgp_impl]` provider or as the provider attribute's argument, and the
  trait's name unchanged. The attribute is found in the source text above the impl, since the macro
  consumed it and the HIR does not hold it. A key not in scope at the header, by name, inside a
  `use` list, or through a glob, gets `CGP-E041`'s `use` line in the same fix, so the attribute
  names it bare
  ([`derived_component_fix`](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/ui/wiring/unresolved-wiring-name/derived_component_fix.rs)).
- **Each fix stands alone,** since an editor applies one at a time and checks again. Two fixes in one
  module that insert the same `use` line, for two headers or keys missing one component, therefore
  overlap, and `cargo fix`, which drops a suggestion that overlaps one it applied, needs a second
  run for the other.

**A consumer trait as a key differs in kind** (`[CGP-E040]`). Its `E0782` arises while the compiler
lowers the impl's header, with a `TyCtxt` in scope, so the emitter recognizes it as it arrives
([`wiring/unresolved-wiring-name/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/unresolved-wiring-name)).

## Tests
- [`tests/driver/unresolved_overflow.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/tests/driver/unresolved_overflow.rs):
  which overflows count as a wiring entry's consequence.
- [`tests/ui/wiring/unresolved-wiring-name/`](https://github.com/contextgeneric/cargo-cgp/tree/main/tests/ui/wiring/unresolved-wiring-name):
  each position, end to end.

## Source

- [`emitter/name_resolution.rs`](https://github.com/contextgeneric/cargo-cgp/blob/main/crates/cargo-cgp-driver/src/emitter/name_resolution.rs):
  the pass after name resolution.
- [`detect/wiring_name/`](https://github.com/contextgeneric/cargo-cgp/tree/main/crates/cargo-cgp-driver/src/detect/wiring_name):
  the detectors and the planner.
