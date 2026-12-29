# `#[handle_error]`

`#[handle_error]` lets a [`#[cgp_fn]`](../macros/cgp_fn.md) function, a
[`#[cgp_impl]`](../macros/cgp_impl.md) provider, or a [`#[cgp_module]`](../macros/cgp_module.md)
raise and wrap its context's abstract error through *magic methods*, which the macro rewrites into
calls of the [error components](../components/can_raise_error.md), adding the bounds those calls
need: of `CanRaiseErrorWithContext` and `CanWrapErrorWithContext` in a function with a receiver,
and of `CanRaiseError` and `CanWrapError` in one without.

## Purpose

`#[handle_error]` removes the repeated error-handling code from a fallible function. Without it, a
function that fails imports the abstract error with
[`#[use_type(HasErrorType.Error)]`](use_type.md), lists every raised source type in
[`#[uses(...)]`](uses.md), and writes `.map_err(Self::raise_error)` at every fallible call. With it,
the function writes `Error` in its signature and one short call per failure, and the macro supplies
the import and the bounds.

A *magic method* is an expression that only looks like a method or macro call: the enclosing macro
rewrites it before the compiler sees it, as it does an [`#[implicit]`](implicit.md) argument. The
magic methods take these forms:

- **`raise_error!("fmt", args…)`** raises a formatted message as the function's error.
- **`expr.raise_error()`** and **`expr.raise_error::<E>()`** raise the error of a `Result` as the
  function's error, the second naming its source type `E`.
- **`expr.wrap_error("fmt", args…)`** adds a formatted message to a `Result` whose error is already
  the function's abstract error, such as the result of another CGP method.
- **`expr.raise_and_wrap_error::<E>("fmt", args…)`** raises a `Result`'s error as `E`, then wraps
  it with the message.

The receiver decides which components the magic methods call. In a function with a receiver, every
magic method raises and wraps through `CanRaiseErrorWithContext` and `CanWrapErrorWithContext`,
which pass the context to the provider. A raiser can then add details the context holds, such as a
session ID. In a function without one, every magic method goes through `CanRaiseError` and
`CanWrapError`. A context whose raisers do not read the context wires the two components with a
context to `RaiseErrorWithoutContext` and `WrapErrorWithoutContext`, which forward each call to the
plain components. The raisers and wrappers of `cgp::extra::error` and of the [error
backends](../../../projects/error/README.md) forward in the same way, so such a context can name
one of them for both kinds of call.

A formatted message is a [`FormattedArguments`](../types/formatted_arguments.md) in both kinds of
function. It is raised and wrapped like any other source error, so the context's wiring decides how
a message becomes its error. Each backend's standard-error provider, such as `RaiseAnyhowError`,
raises and wraps it as its text, and the in-tree [`DisplayError`](../providers/error_providers.md)
formats it for a context whose error is a `String`.

## Syntax

`#[handle_error]` is written beneath `#[cgp_fn]`, `#[cgp_impl]`, or `#[cgp_module]`, bare or with
a list of source error types:

```rust
#[cgp_fn]
#[handle_error(io::Error, ParseIntError)]
pub fn load_level(&self, path: &str) -> Result<u32, Error> {
    let text = std::fs::read_to_string(path).raise_error()?;
    let level = text.trim().parse::<u32>().raise_error()?;
    if level > 3 {
        return Err(raise_error!("{path} sets level {level}"));
    }
    Ok(level)
}
```

> **Warning:** An attribute on a magic method is ignored, a `#[cfg]` included. The call then runs in every configuration, and nothing reports it. Put the attribute on a block around the call, as [Known limitations](#known-limitations) shows.

The attribute has these effects:

- **The error type:** it imports the context's abstract error as the bare `Error`, as
  `#[use_type(HasErrorType.Error)]` does, so the signature and body name it without `Self::`. The
  import [hides another type of that name](use_type.md#what-is-rewritten). With
  `use std::io::Error;` in the module, `Error::other("x")` fails with `E0599`, since `Error` is the
  abstract error there. Name such a type by its path, as `io::Error`, or import it under an alias. A
  function that imports the error type itself keeps its own import and does not get a second one: a
  plain `#[use_type(HasErrorType.Error)]`, a pinned `#[use_type(HasErrorType.{Error = AppError})]`,
  an aliased `#[use_type(HasErrorType.Error as AppError)]`, or another import already named `Error`.
  An import of another context's error, written with `in Context`, is not the function's own, so the
  attribute still adds its import beside it.
- **The listed types:** each type in its list adds a raise bound for that type,
  `CanRaiseErrorWithContext<Type>` on a method with a receiver and `CanRaiseError<Type>` on one
  without, which is how an untyped `.raise_error()` gets the bound for its source type. A
  `#[cgp_impl]` block that mixes both kinds of method gets both bounds.
- **The magic methods:** each magic method in the body is rewritten, and adds its own bound.

`.raise_error::<E>()` and `.raise_and_wrap_error::<E>(…)` name their source type in a turbofish,
which adds the raise bound for `E` without listing `E` in the attribute. Without the turbofish, the
source type is inferred from the `Result`, and its bound must come from the attribute's list or
another dependency; otherwise the compiler reports the missing raise bound on the magic method's
name.

A message is written as `format!` takes it: a string literal, then its arguments, with inline
captures such as `{path}` included. The message's arguments run only when the result is an error,
inside the function's own body, so an `.await` or a `?` among them behaves as it does anywhere else
in the function. `#[handle_error]` is accepted on `#[cgp_fn]` and `#[cgp_impl]`, and on
`#[cgp_module]` at the module level, where it rewrites every function and joins their bounds on both
impls; it may appear once. On a `#[cgp_impl]` block it applies to every method of the block, with or
without a receiver, and the block's bounds are those of all its methods, each listed once. The trait
macros, `#[cgp_component]`, `#[cgp_type]`, `#[cgp_getter]`, and `#[cgp_auto_getter]`, reject it with
a message on the attribute, since a trait definition lacks a body to rewrite.

The rewrite changes every magic method in the function's body, including those inside closures and
inside a macro call whose body parses as comma-separated expressions, such as `vec![…]` or
`println!(…)`. It does not change these:

- **Nested items:** a nested `fn`, `impl`, or other item has its own `Self` and `self`, so its magic
  methods stay as written.
- **Path calls:** a call through a path, such as `Wrapper::wrap_error(&w, "detail")`, and a
  `raise_error!` named by a path, such as `crate::raise_error!`, are not magic methods.

The macro rejects a magic method it cannot rewrite, with a message on the offending token. It
reports every such call in the function, or in every method of a `#[cgp_impl]` block, at once. In
a `#[cgp_module]`, it reports those of one function at a time. Beside `#[handle_log]`, a malformed
log call hides them all until it is fixed:

- a message passed to `.raise_error()`;
- a turbofish that is empty, holds more than one argument, holds a lifetime, or holds `_`, which
  cannot appear in a `where` bound;
- a turbofish on `.wrap_error()`;
- a missing message, or one that does not start with a string literal;
- a magic method inside a macro call whose body does not parse as expressions, such as
  `vec![x.raise_error()?; 2]`;
- a second `#[handle_error]` on the function or the `#[cgp_impl]` block.

## Syntax Grammar

The attribute's argument is an optional list of source error types:

```ebnf
HandleErrorArgs -> ( Type ( `,` Type )* `,`? )?
```

The magic methods are not part of the attribute's grammar: they are expressions in the function's
body, whose forms [Purpose](#purpose) lists.

## Expansion

Each magic method expands to an inline `match`, or for `raise_error!` to a direct call, on the error
traits. `MSG` stands for `FormattedArguments::new(format_args!(…))`. In a function with a receiver,
`RAISE(x)` is `<Self as CanRaiseErrorWithContext<_>>::raise_error_with_context(CTX, x)` and
`WRAP(e, d)` is `<Self as CanWrapErrorWithContext<_>>::wrap_error_with_context(CTX, e, d)`, where
`CTX` is `Borrow::<Self>::borrow(&self)`. In one without, `RAISE(x)` is
`<Self as CanRaiseError<_>>::raise_error(x)` and `WRAP(e, d)` is
`<Self as CanWrapError<_>>::wrap_error(e, d)`:

| Written | Expands to | Bound on `Self` |
| --- | --- | --- |
| `raise_error!("fmt", …)` | `RAISE(MSG)` | `for<'__message> CanRaiseErrorWithContext<FormattedArguments<'__message>>`, or `CanRaiseError` without a receiver |
| `expr.raise_error()` | `match expr { Ok(v) => Ok(v), Err(e) => Err(RAISE(e)) }` | none |
| `expr.raise_error::<E>()` | the same, raising through the trait for `E` | `CanRaiseErrorWithContext<E>`, or `CanRaiseError<E>` |
| `expr.wrap_error("fmt", …)` | the same `match`, with `Err(WRAP(e, MSG))` | `for<'__message> CanWrapErrorWithContext<FormattedArguments<'__message>>`, or `CanWrapError` |
| `expr.raise_and_wrap_error::<E>("fmt", …)` | the `wrap_error` `match`, with `RAISE(e)` as `E` in place of `e` | the raise bound for `E`, then the wrap bound |

`CTX` borrows the context through `Borrow<Self>`, which `&self`, `&'a self`, `&mut self`, `self`,
`mut self`, `self: &Self`, and an owned `Box<Self>`, `Rc<Self>`, or `Arc<Self>` all implement.
[Known issues](#known-issues) has the receivers that do not, and [Known
limitations](#known-limitations) the borrows that Rust refuses. Given this function:

```rust
#[cgp_fn]
#[handle_error]
pub fn parse_level(&self, text: &str) -> Result<u32, Error> {
    let level = text.parse::<u32>().raise_and_wrap_error::<ParseIntError>("parsing {text}")?;
    if level > 3 {
        return Err(raise_error!("level {level} is above 3"));
    }
    Ok(level)
}
```

the macro generates the trait with `HasErrorType` as a supertrait, and an impl whose `where` clause
holds the bounds in the order of the calls that need them, each once:

```rust
pub trait ParseLevel: HasErrorType {
    fn parse_level(&self, text: &str) -> Result<u32, <Self as HasErrorType>::Error>;
}

impl<__Context__> ParseLevel for __Context__
where
    Self: CanRaiseErrorWithContext<ParseIntError>
        + for<'__message> CanWrapErrorWithContext<FormattedArguments<'__message>>
        + for<'__message> CanRaiseErrorWithContext<FormattedArguments<'__message>>,
    Self: HasErrorType,
{
    fn parse_level(&self, text: &str) -> Result<u32, <Self as HasErrorType>::Error> {
        let level = match text.parse::<u32>() {
            Ok(__value__) => Ok(__value__),
            Err(__error__) => Err(<Self as CanWrapErrorWithContext<_>>::wrap_error_with_context(
                Borrow::<Self>::borrow(&self),
                <Self as CanRaiseErrorWithContext<ParseIntError>>::raise_error_with_context(
                    Borrow::<Self>::borrow(&self),
                    __error__,
                ),
                FormattedArguments::new(format_args!("parsing {text}")),
            )),
        }?;
        if level > 3 {
            return Err(<Self as CanRaiseErrorWithContext<_>>::raise_error_with_context(
                Borrow::<Self>::borrow(&self),
                FormattedArguments::new(format_args!("level {level} is above 3")),
            ));
        }
        Ok(level)
    }
}
```

The real expansion names every CGP item through `::cgp::macro_prelude` and every standard one
through `::core`, so it compiles without the prelude in scope. The bounds of the attribute's list
come first, then those of the body. The `where` clause places them after the `#[uses]` and
`#[extend_where]` predicates, as [`#[cgp_fn]`](../macros/cgp_fn.md#expansion) records.

The expansion keeps the user's line in its spans, so locations and errors point at the magic
method rather than at `#[cgp_fn]`:

- **Locations:** the four error methods are `#[track_caller]`, and every raise and wrap a magic
  method makes records the line of the magic method's call as its location, for both halves of
  `.raise_and_wrap_error`.
- **Missing bounds inside the body:** the generated call's method name and its `Self` carry the
  span of the magic method's name, so a bound the function lacks, such as an untyped `.raise_error()`
  whose source type nothing lists, is reported on that name.
- **Missing bounds at a call site:** each bound carries the span of the `.` or `!` of the first
  call that needs it, so the compiler's note "unsatisfied trait bound introduced here" points at
  that call when a context lacks a raiser.

**In a `#[cgp_impl]` provider**, the expansion names the provider's context type where the
`#[cgp_fn]` expansion names `Self`: the type after `for`, or the `__Context__` the macro inserts when
the header omits `for`. The provider rewrite then turns the receiver into the context argument,
and the bounds appear on the provider impl and its `IsProviderFor` impl alike. For this provider:

```rust
#[cgp_impl(new LoadLevel)]
#[handle_error]
impl LevelLoader {
    fn load_level(&self, path: &str) -> Result<u32, Error> {
        let text = read(path).raise_error::<io::Error>()?;
        Ok(text.len() as u32)
    }
}
```

the raise becomes
`<__Context__ as CanRaiseErrorWithContext<io::Error>>::raise_error_with_context(Borrow::<__Context__>::borrow(&__context__), __error__)`,
under the bound `__Context__: CanRaiseErrorWithContext<io::Error>`. The
[`#[cgp_impl(Self)]`](../macros/cgp_impl.md) form keeps `Self` as written, since its block is a
consumer impl on the context itself.

## Examples

A context wires a raiser and a wrapper for each source error its functions raise, and with a
receiver those are the components with a context, whose providers read the context. This context's
error is a `String`, and its providers prefix each message with the context's name:

```rust
use cgp::core::error::{
    ErrorRaiserWithContext, ErrorRaiserWithContextComponent, ErrorTypeProviderComponent,
    ErrorWrapperWithContext, ErrorWrapperWithContextComponent,
};
use cgp::prelude::*;

#[derive(HasField)]
pub struct App {
    pub name: String,
}

#[cgp_impl(new FormatMessage)]
impl<'a> ErrorRaiserWithContext<FormattedArguments<'a>> for App {
    fn raise_error_with_context(&self, message: FormattedArguments<'a>) -> String {
        format!("[{}] {}", self.name, message.arguments)
    }
}

#[cgp_impl(new WrapMessage)]
impl<'a> ErrorWrapperWithContext<FormattedArguments<'a>> for App {
    fn wrap_error_with_context(&self, error: String, detail: FormattedArguments<'a>) -> String {
        format!("[{}] {}: {error}", self.name, detail.arguments)
    }
}

delegate_components! {
    App {
        ErrorTypeProviderComponent: UseType<String>,
        ErrorRaiserWithContextComponent: FormatMessage,
        ErrorWrapperWithContextComponent: WrapMessage,
    }
}

#[cgp_fn]
#[handle_error]
pub fn check_code(&self, code: u32) -> Result<u32, Error> {
    if code == 0 {
        Ok(code)
    } else {
        Err(raise_error!("code {code}"))
    }
}

#[cgp_fn]
#[uses(CheckCode)]
#[handle_error]
pub fn check_twice(&self, code: u32) -> Result<u32, Error> {
    self.check_code(code).wrap_error("checking {code} twice")
}
```

`App { name: "app".to_owned() }.check_twice(7)` returns
`Err("[app] checking 7 twice: [app] code 7")`: `raise_error!` raises the message through
`FormatMessage`, which reads the context's name. `.wrap_error` then wraps the abstract error that
`check_code` returned, rather than raising it again. A context whose raisers ignore the context
wires `RaiseErrorWithoutContext` and `WrapErrorWithoutContext` instead, as
[`CanRaiseError`](../components/can_raise_error.md#examples) shows. The [payment
import](../../../examples/payment-import.md) has the attribute on a module, with `anyhow` as the
error.

## Known issues

- **Some receivers cannot lend the context.** Severity: low. Confidence: confirmed. `Pin<&mut Self>`
  and `&Arc<Self>` do not implement `Borrow<Self>`. Under such a receiver, every magic method fails
  with ``E0277 the trait bound `Pin<&mut __Context__>: Borrow<__Context__>` is not satisfied`` on
  its `.` or `!`. Rust reaches the context from both, so both should work. Until then, call the
  plain trait, as `.map_err(Self::raise_error)` under `#[uses(CanRaiseError<E>)]`. A fix would pass
  `&self` and let Rust dereference it.
- **A magic method in a fragment of a `macro_rules!` macro does not find `self`.** Severity:
  medium. Confidence: confirmed. The macro below writes the function, and its caller writes the
  magic method:

  ```rust
  macro_rules! checked {
      ($body:expr) => {
          #[cgp_fn]
          #[handle_error]
          pub fn check(&self) -> Result<u32, Error> { $body }
      };
  }

  checked!(read_count().raise_error::<ParseIntError>());
  ```

  This fails with ``E0424 expected value, found module `self` `` on the `.`, or on the `!` of a
  `raise_error!`. The expansion gives its `self` the place of the call, which belongs to the
  caller of the macro, while the receiver belongs to the macro. `#[cgp_module]` and
  `#[cgp_impl(Self)]` fail in the same way. A `#[cgp_impl]` provider works, and so does a function
  without a receiver. Until this is fixed, let the macro write the magic method, as
  `$result.raise_error::<ParseIntError>()`, or pass it the whole function. A fix would give the
  `self` the place of the receiver.

## Known limitations

- **A named source type must be in scope on the impl.** A type in the attribute's list or in a
  turbofish becomes a bound there, outside the function's body. A bound on the method would have to
  stand in the trait too, and show the dependency to every caller. So these types need another form:

  - A type that the body declares or imports fails with
    [`E0425`](../../errors/lowering/out-of-scope-generated-name.md#a-turbofish-type-declared-in-a-handle_error-body).
    Declare or import it at the module's level.
  - A type with `'_`, or a `&str`, fails with `E0637`. In a `#[cgp_fn]`, declare the lifetime and
    name it, as `.raise_error::<Misread<'a>>()`. For a literal, write `&'static str`.
  - A lifetime that a method of a `#[cgp_impl]` block declares fails with `E0261`. Write
    `#[uses(for<'a> CanRaiseErrorWithContext<Misread<'a>>)]`, and an untyped `.raise_error()`.
  - A type parameter of a method, in a `#[cgp_impl]` block or a `#[cgp_module]`, fails with `E0425`.
    Write `where Self: CanRaiseErrorWithContext<E>` on the method, and an untyped `.raise_error()`.

- **A message is a string literal.** `raise_error!(concat!("a", "b"))` is refused, although
  `format!` takes it. The compiler expands a macro in that place before `format!` reads it. A
  procedural macro cannot do so on stable Rust, and would have to pass on a message that it has not
  seen. Write the text as one literal. A `macro_rules!` macro that passes a message on takes it as
  `$message:tt`, because a `$message:literal` arrives as a group and is refused too.
- **A magic method is known by its name alone,** because a macro has no types. A type's own method
  named `wrap_error`, called with method syntax, becomes the error-handling `match`, and fails with
  ``E0308 mismatched types``. Call it through its path, as
  `Wrapper::wrap_error(&Wrapper, "detail")`. In the same way, a bare `raise_error!` never calls a
  `macro_rules!` macro of that name, except in a nested item.
- **A call that moves the context has none left to pass.** In a method that takes `self` by value,
  `self.into_code().raise_error::<String>()` fails with ``E0382 borrow of moved value: `self` ``.
  The context is needed after the receiver expression has run. Compute the value from a reference,
  or call the plain trait as above.
- **A message cannot borrow the context mutably.** In a `&mut self` method,
  `raise_error!("next {}", self.advance_id())` fails with `E0502`, because the expansion borrows the
  context before it builds the message. Bind the value first, as `let id = self.advance_id();`.
- **A `&mut self` method cannot return a borrow of `self` from a magic method.** The error arm
  borrows `self` for the context while the `Ok` value still borrows it. On stable Rust,
  `self.next_entry().raise_error()` as a `Result<&mut Entry, Error>` therefore fails with
  ``E0502 cannot borrow `self` as immutable because it is also borrowed as mutable``. The same call
  compiles when a `?` follows and the method uses the value itself. Otherwise call the plain trait
  as above, or stop returning the borrow.
- **An attribute directly on a magic method has no effect.** The macro replaces the call by new code
  and drops the attributes that stood on it, so the first call below runs without the feature. The
  same holds for an element of an array, for an argument, and for another attribute, such as
  `#[allow(unused_must_use)]`. A block keeps its attribute, and so do a `let` and a statement that
  ends in `?`:

  ```rust
  #[cfg(feature = "strict")]
  self.verify().raise_error::<VerifyError>(); // runs in every configuration

  #[cfg(feature = "strict")]
  {
      self.verify().raise_error::<VerifyError>()?; // removed without the feature
  }
  ```

  CGP's macros do not support `#[cfg]`, since a context chooses its providers by its wiring. The
  bound of a removed call also stays on the impl, because the macro reads the body before the
  compiler decides the condition. To leave out both the code and the bound, move the code into a
  provider that only some contexts wire. Support would have to carry the attributes over at every
  position that Rust allows one in.
