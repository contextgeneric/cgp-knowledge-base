# Choosing a backend and routing errors

Pick the backend whose error type the application already uses, and route each source type to the
raise provider when it is a standard error or a formatted message of `#[handle_error]`, and to a
formatting provider otherwise. This guide covers that choice, the per-type routing, the wiring
forms, and how to check a downstream project against a local change to the crates. The design behind
it is in [../architecture.md](../architecture.md).

## Which backend

The three crates offer the same roles and differ in the error type, and the error type is the
decision that matters, because every fallible operation on the context returns it.

- **`cgp-error-anyhow`** suits an application that already reports errors with anyhow or wants
  context chaining with no setup. It is `no_std`, and it is what the ecosystem's projects use.
- **`cgp-error-eyre`** suits an application that wants eyre's customizable reports, such as
  `color-eyre`. It needs `std`, and a custom handler must be installed with `eyre::set_hook` before
  the first error is raised.
- **`cgp-error-std`** suits a library or a `no_std` context that wants an open-ended error type
  without an extra dependency. Its errors are plain `Box<dyn core::error::Error + Send + Sync>`
  values that any caller can inspect with `source()` and `downcast_ref`.

A backend is not always needed. A context that only raises standard errors and never wraps them gets
the same result from the generic `UseType<anyhow::Error>` and `RaiseFrom`, as
[../architecture.md](../architecture.md#what-a-backend-adds-over-the-generic-providers) explains. A
context whose errors form a closed set is often better served by its own error enum with
`UseType<AppError>` and `RaiseFrom`, which keeps every variant matchable; the backends trade that
for accepting any error at all.

## Routing each source type

A context usually raises several unrelated source types, and each belongs with the provider that
keeps the most information about it. The table applies to every backend, with the crate's own
provider names:

| Source or detail | Raise with | Wrap with | Why |
|---|---|---|---|
| A standard error: `std::io::Error`, `ParseIntError`, `serde_json::Error` | `Raise…` | — | kept intact, so `downcast_ref` and the chain still reach it |
| A formatted message of `#[handle_error]`: `FormattedArguments` | `Raise…` | `Raise…` | raised and wrapped as its text; `Display…` rejects it, since it does not implement `Display` |
| `String`, `&'static str`, or another message | `Display…` | `Display…` or `Raise…` | not a standard error; `{}` prints it without quotes |
| A type with only `Debug`, such as a `#[derive(Debug)]` struct | `Debug…` | `Debug…` | the only trait it has |
| A borrowed detail such as a `&'a str` | — | `Display…` or `Debug…` | the `Raise…` wrapper needs `'static` in anyhow and eyre |
| The context's own error, raised again | the generic `RaiseFrom` or `ReturnError` | — | the backend's own type is not a standard error, so `Raise…` rejects it |

`Debug…` applied to a string quotes it: raising `"bad input"` produces the message `"bad input"`,
quotation marks included. Prefer `Display…` for anything that is already a message.

## The wiring forms

A context can wire a backend in any of the forms `delegate_components!` accepts, and the providers
are the same structs in each. The simplest form forwards every error component under
`@cgp.core.error` to the backend's aggregate provider, which a context in `DefaultNamespace` writes
in one entry. It serves standard errors and formatted messages, raised and wrapped with a receiver
or without one:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error: UseAnyhowError,
    }
}
```

A context outside a namespace names the aggregate under each key instead:

```rust
delegate_components! {
    App {
        [
            ErrorTypeProviderComponent,
            ErrorRaiserComponent,
            ErrorWrapperComponent,
            ErrorRaiserWithContextComponent,
            ErrorWrapperWithContextComponent,
        ]: UseAnyhowError,
    }
}
```

The `open` statement dispatches per source or detail type. It is the usual form once a context
raises a source that the aggregate's raise provider rejects, such as a `String`. The context then
names the aggregate only under the keys it does not route per type. The aggregate still sets the
error type and forwards the calls with a receiver to the context's own raiser and wrapper:

```rust
delegate_components! {
    App {
        open ErrorRaiserComponent;

        [
            ErrorTypeProviderComponent,
            ErrorRaiserWithContextComponent,
            ErrorWrapperWithContextComponent,
        ]: UseAnyhowError,
        @ErrorRaiserComponent.std::io::Error: RaiseAnyhowError,
        @ErrorRaiserComponent.String: DisplayAnyhowError,
        @ErrorRaiserComponent.<'a> FormattedArguments<'a>: RaiseAnyhowError,
        ErrorWrapperComponent: RaiseAnyhowError,
    }
}
```

An opened raiser looks up every source type in the table, so a context whose code uses
`#[handle_error]` gives the formatted message an entry of its own, as the last raiser entry above
does. Without it, a call of a function that raises a message fails with `E0599`, naming the bounds
its context does not satisfy. A context that wires the providers by key without the aggregate also
wires the components with a context, because a `#[handle_error]` function with a receiver raises
through them. Any raiser or wrapper of the backend serves them, such as `RaiseAnyhowError`, and
[forwards the call](../architecture.md#the-four-roles) to the entry for the plain component.

A context that joins `DefaultNamespace` can wire each role by its path, such as to wrap with
another provider than it raises with. One entry for a role serves the calls with a receiver and
those without one:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error.ErrorTypeProviderComponent: UseAnyhowErrorType,
        @cgp.core.error.raiser: RaiseAnyhowError,
        @cgp.core.error.wrapper: DebugAnyhowError,
    }
}
```

A context in `DefaultNamespace` that routes per type names the component and the source type below
the path of the role. An entry overlaps every path beneath its own and fails with `E0119` beside
one of them, so this context leaves out `@cgp.core.error: UseAnyhowError` and an entry for
`@cgp.core.error.raiser`:

```rust
delegate_components! {
    App {
        namespace DefaultNamespace;

        @cgp.core.error.ErrorTypeProviderComponent: UseAnyhowErrorType,
        @cgp.core.error.raiser.ErrorRaiserComponent.std::io::Error: RaiseAnyhowError,
        @cgp.core.error.raiser.ErrorRaiserComponent.String: DisplayAnyhowError,
        @cgp.core.error.raiser.ErrorRaiserComponent.<'a> FormattedArguments<'a>: RaiseAnyhowError,
        @cgp.core.error.raiser.ErrorRaiserWithContextComponent: RaiseAnyhowError,
        @cgp.core.error.wrapper: RaiseAnyhowError,
    }
}
```

Hypershell's namespace wires its raiser by path in the same way, without the aggregate, adding a
whole list of source types to one path with a bracket group. Older code builds a `UseDelegate` table
under `ErrorRaiserComponent` instead; it still works, and
[dispatching per type](../../../cgp/guides/dispatching-per-type.md) explains why `open` replaces it.

The wiring keys come from `cgp::core::error` and the providers from the backend crate. A check block
lists the source types the context must accept, which catches a type routed to the wrong provider at
the wiring site:

```rust
check_components! {
    App {
        ErrorRaiserComponent: [std::io::Error, String],
        ErrorWrapperComponent: &'static str,
    }
}
```

## Testing a downstream project against a local change

A project that uses a backend from crates.io is tested against a local change to the crates through
its workspace's `[patch.crates-io]` section, never by rewriting its dependency lines. Override `cgp`
together with the backend, because the backend's `cgp` must be the same copy the project's `cgp`
uses. Patching the backend alone leaves two copies of the CGP crates in the graph, and a probe
that did so failed with `E0599` on `raise_error`, with rustc noting "there are multiple different
versions of crate `cgp_error` in the dependency graph":

```toml
[patch.crates-io]
cgp              = { path = "../cgp/crates/main/cgp" }
cgp-error-anyhow = { path = "../cgp-crates/crates/error/cgp-error-anyhow" }
```

Use local paths while the change is being tested and switch the same entries to the `cgp` and
`cgp-crates` git repositories when the change is committed. When the change raises a minimum dependency version, the
project's lockfile may pin an older one and fail to resolve until `cargo update -p <crate>` moves
it.

**Public material derived from this:** the `/cgp` skill's
[error backends](https://github.com/contextgeneric/cgp-skills/blob/main/cgp/references/error-backends.md)
reference, and the `guides/choosing-a-backend` page of the planned
[error backends project section](../../../website/projects/error-backends.md).
