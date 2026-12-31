# The magic calls: `#[handle_error]` and `#[handle_log]`

A *magic call* looks like a call of a method or a macro, and the attribute on the host replaces it
before the compiler sees it. `#[handle_error]` does so for `.raise_error()`, `.wrap_error("…")`,
`.raise_and_wrap_error("…")`, and `raise_error!`, and `#[handle_log]` for `log_trace!` to
`log_error!` and `log_any_level!`. This document covers how both find and replace their calls,
where the new tokens stand, and what each host does with the result. The references of
[`#[handle_error]`](../../../reference/attributes/handle_error.md) and
[`#[handle_log]`](../../../reference/attributes/handle_log.md) have the forms, the refused calls,
and the expansions.

Each attribute has a visitor in `cgp-macro-core/src/visitors/` that rewrites one function body and
returns the bounds that its calls need. A host starts them with `desugar_error_handlers` and
`desugar_log_handlers`. **The two visitors are separate copies of the same steps,** from skipping
nested items to joining the errors. A fix in one belongs in the other too.

## Finding a call

**A call is known by its name alone,** since a macro has no types. The visitors look at
expressions and statements, and these positions need a rule of their own:

- **A macro as a statement:** `syn` keeps `log_info!(…);` and a tail such as `raise_error!("…")`
  as a statement of its own kind. The visitor turns it into an expression first, so that one
  function replaces every call.
- **The body of another macro:** `syn` leaves it as tokens. The visitor searches them for a magic
  name at any depth. Without one, the body stays as it is, whatever its syntax. With one, the
  visitor parses the body as expressions with commas, rewrites them, and writes them back. A body
  with another syntax, as in `vec![…; 2]`, is refused with an error on the name. The search reads
  names and not meaning, so `stringify!(a.raise_error; b)` is refused as well.
- **A nested item:** it has a `Self` and a `self` of its own, so neither visitor enters it.
- **A path:** `log::info!` and `crate::raise_error!` name other macros, and stay as written.

**The new expression takes the attributes of the old one,** through `replace_expr`, after its
spans are set. Rust then judges each attribute as on a plain call, and the macro needs no rule for
a `#[cfg]`. `syn` has no accessor for the attributes of every form, so the function lists the
forms that the visitors read and write. A form that is missing there panics on each use, also
without an attribute, so a new visitor cannot lose the attributes in silence. The bound of a call
under a `#[cfg]` [stays](../../../reference/attributes/handle_error.md#known-limitations).

### Refused calls

**A visitor goes on after a refused call,** and joins the errors of a body into one. The two
differ in a call inside a call. `#[handle_error]` rewrites the receiver and the arguments first,
so it reports a fault in both. `#[handle_log]` has to parse its call before it can reach the
expressions inside, so a malformed log call hides the faults of the calls in it.

## Building the expansion

These parts of the expansions have a reason that the code does not show in full:

- **A `match` in place of a closure:** the message stands inside the author's function, so
  `.await` and `?` work in it, and it runs only on an error.
- **`Borrow::<Context>::borrow(&self)`:** one expression lends the context for a receiver by
  reference, by value, and in a `Box`, an `Rc`, or an `Arc`. It fails for
  [a receiver without the impl](../../../reference/attributes/handle_error.md#known-issues).
- **The names `'__message` and `'__log` in the bounds:** the impl declares the lifetime of a
  `&'a self` receiver, and a `for<'a>` in the bound could not use that name again (`E0496`).
- **The receiver of a method call is put into a finished `match`:** the visitor parses the `match`
  with a placeholder and then replaces it. `syn` prints the parentheses that a struct literal
  needs there, which a template would leave out.
- **A `static` for the place of a log call:** it uses no parameter of the function, so Rust
  accepts it in a generic one. All contexts share it.

**The bounds are in the order of the calls, each once.** A call follows the calls in its receiver
and its arguments, so the `where` clause is the same on every run. The comparison ignores spans,
so a repeated bound keeps the place of the first call.

## Spans

The generated tokens stand on the call and not on the host's attribute, which would otherwise be
the place of every error and location. [The document on spans](../../spans.md) explains the rules
behind these choices:

- **The `.` or the `!` of the call** takes all generated tokens but those below, through
  `override_synthesized_span_deep`. No name resolves to such a token, so an editor is not misled.
  The `#[track_caller]` location of an error and the line of a log call come from there. The
  tokens of a bound go to the first call that needs it, where the compiler then marks an unmet
  bound.
- **The name of a magic method, or of `raise_error!`,** takes the name of the generated method and
  the type of the context in front of it. A missing bound inside the function is then reported on
  that name. In an editor, the word stands for both, so go-to-definition offers the error trait's
  method and the definition of the context's type.
- **The author's tokens** keep their places, so hover and go-to-definition work in the receiver,
  the turbofish, the fields, and the message.

`.raise_and_wrap_error` makes two calls. The wrap takes the name, and the raise goes to the `.`. A
log call has nothing on its name, so an editor shows nothing for `log_info`.

## The arguments of a log call

`LogMacroArgs::parse` reads the tokens of a log call. **It splits them once, at the first `;`
outside a group,** before it parses anything. The part in front has the target, the level, and the
fields, and the part behind has the message. A `;` in a block, a closure, or a string therefore
belongs to its field. The key of a field loses its `r#` before it is compared and recorded.

The message and the target have to be bare literals here, as `check_message` asks in both
visitors. A literal that a `macro_rules!` macro passes as `$message:literal` arrives in a group
without delimiters, which no check looks through. The references have [the way
around](../../../reference/attributes/handle_error.md#known-limitations).

## The order in each host

**The log calls come first, then the error calls, and then the imports.** Each step depends on the
one before it, whatever the order of the attributes in the source:

1. **`#[handle_log]`** replaces its calls. The fields and the messages are then ordinary
   expressions, which may have magic methods in them. In the other order, `#[handle_error]` would
   find a name in the body of a `log_info!` with fields, which is no list of expressions, and
   refuse it.
2. **`#[handle_error]`** adds the import of `Error` and replaces its calls. `add_error_import`
   leaves the import out when the item has one of its own.
3. **[`#[use_type]`](use_type.md#usetypeattributes-and-the-three-step-transform)** replaces the
   bare `Error`, also in the new bounds. A turbofish can name an import for the same reason.

The three hosts run the same functions, and differ in the rest:

| | [`#[cgp_fn]`](../../entrypoints/cgp_fn.md) | [`#[cgp_impl]`](../../entrypoints/cgp_impl.md) | [`#[cgp_module]`](../../entrypoints/cgp_module.md) |
| --- | --- | --- | --- |
| Bodies | one | each method | each function |
| Receiver | that of the function | that of each method, so one block can need both kinds of bound | that of each function |
| Name of the context | `Self` | the type after `for`, or `__Context__`; `Self` for `#[cgp_impl(Self)]` | `Self` |
| Import of `Error` | with the calls | with the calls | once, before the functions, so that the check for name collisions sees it |
| Bounds | on the impl | those of all methods, on the impl | those of all functions, on both impls |
| Refused calls | all | all, in every method | those of the first function that has one |

- **The pass on logs ends the macro when it refuses a call.** With both attributes, a malformed
  log call therefore hides every malformed magic method, in each host.
- **`#[cgp_impl]` names the type of the context for the spans alone.** It passes the type as a
  `QualifiedSelf`. The rewrite of the provider would turn a `Self` into the same type, but with
  the span of that type in place of the call's. The text of the expansion is equal, so only the
  unit test
  [`qualified_self.rs`](https://github.com/contextgeneric/cgp/blob/main/crates/tests/cgp-macro-tests/tests/error_handling_desugar/qualified_self.rs)
  can tell the two apart.
- **The expansions need neither `std` nor `alloc`.** `cgp-no-std-tests` builds a function of each
  attribute for a target without `std`, with and without `alloc`.

The trait macros and `#[cgp_builder]` refuse both attributes,
[each with a message of its own](README.md#which-host-takes-which-modifier).

## Known issues

- **`#[cgp_module]` reports the refused calls of one function at a time.** Severity: low.
  Confidence: confirmed. With a malformed call in each of two functions, only the first is
  reported. `LoweredFunctions::lower` runs for one function after the other, and its first error
  ends the macro. `desugar_impl_items` joins them for `#[cgp_impl]`, and a fix would do the same
  here.
