# Money-transfer API

The program is a web service that answers two requests, for a balance and for a transfer. Its
endpoints share decoding, authentication, and encoding, and its backend can be replaced. It fits any
service of requests and responses with such shared concerns.

The contexts are **environmental contexts** and the components are mostly **self-targeted**:
transferring money is something that the application does. The API handler has a parameter that
names the endpoint, and selects a provider with it. See the
[modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The program

The crate [`transfer`](https://github.com/contextgeneric/cgp-examples/tree/main/transfer) holds the
program, on `cgp` 0.8.0. `cargo run -p cgp-example-transfer --bin server` starts it, and
[`example.sh`](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/example.sh) sends
it requests. [Its section](../projects/cgp-examples/transfer/README.md) documents every item, and
[traces one request](../projects/cgp-examples/transfer/architecture/request-lifecycle.md) through
all layers. The crate's own
[README](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/README.md) teaches the
constructs.

## What it demonstrates

1. **Abstract domain types.** Users, currencies, and amounts are
   [abstract types](../cgp/concepts/abstract-types.md) in
   [`types.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/src/interfaces/types.rs),
   so a handler serves every choice of them.
2. **Errors with a status.** Handlers raise through
   [`CanRaiseHttpError`](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/src/interfaces/error.rs),
   a component of the application with a marker for the status. The mapping from a failure to a
   status code is in one place. [Modular error handling](../cgp/concepts/modular-error-handling.md)
   has the pattern behind it.
3. **One component for all endpoints.**
   [`CanHandleApi<Api>`](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/src/interfaces/api.rs)
   has the request and the response as associated types, and each endpoint is an entry of its own.
4. **Shared concerns as wrappers.** Decoding, authentication, and JSON encoding are
   [higher-order providers](../cgp/concepts/higher-order-providers.md) in
   [`api_handlers/`](https://github.com/contextgeneric/cgp-examples/tree/main/transfer/src/providers/api_handlers)
   and
   [`axum/`](https://github.com/contextgeneric/cgp-examples/tree/main/transfer/src/providers/axum).
   They nest around an endpoint that knows none of them. `NoTransferToSelf` in
   [`finance.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/src/providers/finance.rs)
   wraps a business operation in the same way.
5. **A backend in memory.**
   [`UseMockedApp`](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/src/providers/mocked.rs)
   reads its maps from the context's fields. A provider over a database would replace it, without a
   change to the endpoints. The lock on the balances is the asynchronous one of `futures`, since it
   is awaited.
6. **Wiring in a namespace.** The providers
   [register themselves](../cgp/reference/attributes/default_impl.md) in
   [`MockNamespace`](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/src/namespaces/mock.rs),
   whose body holds what has no impl to register. The endpoints are
   [a table of their own](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/src/namespaces/api_handlers.rs).
   [`MockApp`](https://github.com/contextgeneric/cgp-examples/blob/main/transfer/src/contexts/app.rs)
   joins the first, loops over the second, and wires one path itself. It can do so because the
   namespace leaves that path open.
7. **Futures for a server.** Axum needs futures that are `Send`, which the component does not
   promise. `CanHandleApiSend` promises it, by an impl for the concrete application and endpoint.
   [Recovering `Send` bounds](../cgp/concepts/send-bounds.md) explains why no generic impl can.
