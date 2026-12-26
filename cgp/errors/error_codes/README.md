# Rust error-code reference

This directory is a compact reference for the handful of `rustc` error codes CGP's post-codegen
failures surface under, so a reader who has an error code in hand can look up what it means in plain
Rust (the message `rustc` prints, the language rule behind it, and the RFC or issue that defines
that rule) before turning to the CGP-specific class that produced it. It is the *forward* index
(error code → meaning → the CGP classes that emit it) that complements the
[catalog's class documents](../README.md), which run the other way (a CGP mistake → the diagnostic
it produces).

## Why this exists

The per-class documents in the catalog each explain one CGP failure, and several of them lean on the
same underlying Rust rule: coherence, the orphan rule, the trait-solver recursion limit. Rather than
restate that rule in every class that touches it, each code has one entry here that states it once,
grounded in the official Rust documentation and the RFCs and issues that define it, and the class
documents link to that entry. This keeps the Rust-language facts in one verified place and the
CGP-specific anatomy in the class docs, so neither drifts and neither repeats the other.

Each entry records the same four things: the message `rustc` prints, when the compiler emits it in
ordinary Rust, the rule it enforces and where that rule is defined, and which CGP error classes
produce it. The facts here are verified against the official
[error index](https://doc.rust-lang.org/error_codes/), the
[Rust reference](https://doc.rust-lang.org/reference/), and the linked RFCs and `rust-lang/rust`
issues, not against memory; the class documents remain the source of truth for the *exact*
diagnostic a CGP mistake produces, pinned by their
[`cargo-cgp` UI fixtures](https://github.com/contextgeneric/cargo-cgp/blob/main/tests/README.md).

## The codes

The catalog surfaces twenty-five codes, split by the kind of rule they enforce. Three are
**coherence and orphan** rules: the compiler refusing overlapping or foreign impls:

- [`E0119`](e0119.md): conflicting implementations of a trait for a type.
- [`E0210`](e0210.md): orphan rule: an uncovered type parameter in a foreign-trait impl.
- [`E0117`](e0117.md): orphan rule: a foreign trait implemented for a foreign (arbitrary) type.

Eight are **well-formedness** rules on generic parameters, arguments, types, and lifetimes:

- [`E0207`](e0207.md): an unconstrained type parameter on an impl.
- [`E0107`](e0107.md): an item named with more or fewer generic arguments than it declares.
- [`E0726`](e0726.md): a path that leaves out a lifetime where Rust needs it written.
- [`E0782`](e0782.md): a trait written bare where a type belongs.
- [`E0477`](e0477.md): a type does not outlive a lifetime a bound requires of it.
- [`E0309`](e0309.md): a type parameter or an associated-type projection may not live long enough
  for a lifetime it must outlive.
- [`E0392`](e0392.md): a struct's or enum's type or lifetime parameter is never used.
- [`E0091`](e0091.md): a type alias's type parameter is never used.
- [`E0038`](e0038.md): a trait named as a dyn type is not dyn compatible.

Five are **type-checking and trait-solving** outcomes: an expression of the wrong type, a type that
stays open, or the solver failing to satisfy, project, or terminate a bound:

- [`E0277`](e0277.md): a trait bound is not satisfied (including the `Sized` special case).
- [`E0271`](e0271.md): a type mismatch resolving an associated-type projection: the trait *is*
  implemented and only the projected type disagrees.
- [`E0275`](e0275.md): overflow evaluating a requirement (a recursion-limit or cycle failure).
- [`E0308`](e0308.md): an expression's type differs from the type its position expects.
- [`E0284`](e0284.md): a type known only through a projection of it cannot be inferred.

Nine are **name-resolution and method-probe** diagnostics:

- [`E0428`](e0428.md): a name is defined more than once in one scope.
- [`E0576`](e0576.md): an associated item is named that the trait or type does not declare.
- [`E0220`](e0220.md): an associated type is named that the type parameter's bounds, or the trait
  in a binding, do not declare.
- [`E0599`](e0599.md): a method exists but its trait bounds are not satisfied.
- [`E0433`](e0433.md): a path's leading segment names an undeclared type, crate, or module.
- [`E0425`](e0425.md): an identifier is not found in this scope; the same "cannot find type"
  headline as `E0433` under a different code, so the two must be searched for separately.
- [`E0404`](e0404.md): a trait was expected in a bound position, but the name resolved to something
  else.
- [`E0405`](e0405.md): a trait name is not found in this scope.
- [`E0422`](e0422.md): a struct expression's or pattern's name is not found in this scope; the
  struct-expression sibling of `E0425`.

Beyond the `rustc` codes, `cargo-cgp` stamps its own `[CGP-Exxx]` codes on a message it rewrites
into a recognized CGP class. Those are `cargo-cgp`'s, not CGP's, so they are cataloged in one
pointer entry rather than mixed in above:

- [cargo-cgp-codes.md](cargo-cgp-codes.md): a pointer to `cargo-cgp`'s `[CGP-Exxx]` codes, with their
  families and the classes that cite them.

## Relationship to the rest of the catalog

These entries are a supporting reference, not a class of error: they describe Rust, and the
[class documents](../README.md) describe CGP. A code entry's "Where CGP produces it" section links
out to every class that emits it, and each class links back to the code entry in place of the raw
`doc.rust-lang.org` URL, so the official links live here and the classes cite this directory. The
rules for keeping these entries accurate (verifying wording against a real compilation and the
official docs rather than memory) are in the catalog's
[writing guide](../writing-guide.md#code-entries).
