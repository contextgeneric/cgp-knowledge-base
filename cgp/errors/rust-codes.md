# Rules behind rustc's codes

This document has the rules of Rust that several classes of the catalog share, and those that show
only when a program is compiled. For the class of an error, start from
[the table by code](README.md#the-classes-by-code). For what a code means in general, run
`rustc --explain E0277`. The messages here are those of stable `rustc`.

## Names that do not resolve

The place of an unknown name decides its code. Two codes share the headline "cannot find type `Db`
in this scope", so a search for one of them misses the other:

| Place of the name | Code | Example |
| --- | --- | --- |
| before a `::` | `E0433` | `Db::Row`, `db::connect()` |
| a type, a function, or a variable named alone | `E0425` | `-> Db`, `Vec<Db>`, `<Db as Default>` |
| the last segment of a path to a type | `E0425` | `inner::Db`, "in module `inner`" |
| a trait, in a bound, an impl header, or a full path | `E0405` | `T: Named`, `<u8 as Named>` |
| a struct before braces, in an expression or a pattern | `E0422` | `Amount { .. }` |
| one of the last two names of a path in a `use` | `E0432` | `use db::Row;` |
| an earlier name of such a path | `E0433` | `use db::types::Row;` |

A name that exists as something else gives another code. Where a trait is expected, it is an
`E0404`, and before braces an `E0574`, although rustc's index describes the latter case under
`E0422`.

A generic parameter is in scope only inside the item that declares it. A parameter of an impl is
therefore an unknown name in the trait that one macro generates beside that impl.

## Associated types that do not resolve

The form of the path decides the code for an associated type that the compiler cannot find:

| Form | Code | Example |
| --- | --- | --- |
| a short path on a type parameter whose bounds do not declare the type | `E0220` | `T::Row` |
| a binding that names a type the trait lacks | `E0220` | `Source<Missing = u8>` |
| a full path into a trait that lacks the item | `E0576` | `<T as Source>::Missing` |
| a short path on a concrete type | `E0223` | `Db::Row`, or `Self::Row` in a struct |

The last form fails even when a trait of the type declares `Row`, because only a full path names a
trait there. In the traits and impls that CGP's macros generate, `Self` or `__Context__` is a type
parameter. So a `Self::Error` without its import gives an `E0220` there, and an `E0223` in a struct.

## Errors before any bound is checked

Some errors come before the compiler looks at any bound, so they carry no `required for` notes. The
codes of the two sections above are among them, and so are these:

- **`E0107`:** an item is named with another number of generic arguments than it declares. A note
  points at the declaration and lists its parameters.
- **`E0726`:** a path leaves out a lifetime in an impl header or in the signature of an `async fn`.
  The signature of an ordinary function may leave it out.
- **`E0782`:** a trait stands where a type belongs. The `dyn` that the help offers is right only for
  a trait object.

Such an error is about a name, and not about an unmet dependency. Read the path at its caret, and
compare it with the item that it names.

## The orphan rule

`E0210` and `E0117` are two messages of one rule. A crate may implement a trait of another crate
only when one of the impl's types is its own, and no bare type parameter stands before that type.
The order starts with the type that gets the impl, and the arguments of the trait follow. A
parameter is bare when it stands alone, or in a `&T`, a `&mut T`, a `Box<T>`, or a `Pin<T>`:

- **`E0210` names a bare parameter:** "type parameter `T` must be used as an argument to some local
  type". When a type of the crate follows, the message says that `T` "must be covered by another
  type when it appears before the first local type".
- **`E0117` comes without one:** "only traits defined in the current crate can be implemented for
  types defined outside of the crate". The sentence ends with "primitive types" for a `u32`, and
  with "arbitrary types" for a trait object. A parameter inside a type of another crate, as in
  `Vec<Option<T>>`, gets this code too.

[RFC 2451](https://rust-lang.github.io/rfcs/2451-re-rebalancing-coherence.html) defines the rule,
and [the class on it](wiring/orphan-rule.md) has the mistakes in CGP code that break it.

## Parameters of an impl

Every type or const parameter of an impl has to follow from what the impl is for, or rustc rejects
it with an `E0207`. A lifetime has to as well when an associated type of the impl names it. Nobody
can name an impl to choose the parameter, as [RFC
447](https://github.com/rust-lang/rfcs/blob/master/text/0447-no-unused-impl-parameters.md)
explains. These places determine `T`:

- the arguments of the trait, as in `impl<T> Load<T> for App`
- the type that gets the impl, as in `impl<T> Named for List<T>`
- the right side of an equality, as in `where I: Iterator<Item = T>`, when `I` is determined itself

Other places do not determine it, although they name it: the value of the impl's own associated
type, an argument of a trait in a bound such as `I: Into<T>`, a bound on `T` itself, and a
projection such as `<T as Iterator>::Item` among the arguments of the trait.

## Associated types that differ

An `E0271` says that a trait is implemented, and that its associated type is another one than a
bound asks for. In CGP code, the field or the wiring entry therefore exists, and only its type is
wrong.

The note "expected this to be `f64`" points at what gives the actual type, and not at what asks for
the `f64`. It can stand on a field of the context, on the type in an impl, on the return type of a
function, or on the macro that wrote the impl. Look for the bound in the provider, or in the note
"required by a bound in".

## Overflows

An `E0275` says that the compiler cannot finish a requirement. Either the requirement leads back to
itself, or it passes the recursion limit, which is [128 by
default](https://doc.rust-lang.org/reference/attributes/limits.html). In the second case, a `help:`
advises to raise the limit. Some cycles pass it too, so the advice does not tell the kinds apart.
The requirements in the headline and the notes do:

- **A cycle** repeats one requirement. Break it.
- **A growing lookup** asks for a larger type at every step, which holds the one before it, as
  `CanShow<Vec<T>>` for `CanShow<T>`. It never ends either.
- **A long lookup** gets shorter at every step, as one that takes a type-level list apart item by
  item. It ends, so a higher limit clears the error. The advice is right for this kind alone.

## A missing `Sized`

An `E0277` has a message of its own when the bound is `Sized`: "the size for values of type `[u8]`
cannot be known at compilation time". The headline names the innermost type without a size, which is
`[u8]` for a `Path`, and `Sized` stands only in the `help:`. A type parameter has this bound unless
its declaration says `?Sized`, and the notes show the parameter that asks for it.

## Types that do not live long enough

An `E0477` says that a type "does not fulfill the required lifetime". rustc's index calls the code
no longer emitted, and stable Rust still prints it. In CGP code, a type that borrows meets a bound
that only a type without borrows can meet: `'static`, or a bound for every lifetime, as `for<'b>`.
In the body of a function, the same need gives an `E0597`, "does not live long enough", or an
`E0521`, "borrowed data escapes outside of function".

## Rules in a class document

These rules belong to one kind of mistake, and its class explains them:

- **Why an `E0599` hides the cause** of a call that fails:
  [Unsatisfied dependency (hidden)](hidden/unsatisfied-dependency.md#the-raw-diagnostic).
- **What the note on "downstream crates" means** under an `E0119`:
  [Conflicting wiring](wiring/conflicting-wiring.md#the-raw-diagnostic).
- **Why a type alias does not tell the compiler its context,** which gives an `E0284`: [Module
  type use](lowering/module-type-uses.md#a-type-without-its-context).
