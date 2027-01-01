# Payment import

A service imports a file of payments each night, with one amount on a line. It refuses the file at
the first bad line, and leaves a log that an operator can follow. Two demands shape the code: an
error has to name the batch and the line, and a test has to read the log. The program fits any job
that reads records and reports on them.

The contexts are **environmental contexts** and the import is **self-targeted**: `NightlyImport` and
the application of the tests stand for the service, and importing a file is something that the
service does. See the [modularity hierarchy](../cgp/concepts/modularity-hierarchy.md).

## The program

The crate
[`payment-import`](https://github.com/contextgeneric/cgp-examples/tree/main/payment-import) holds
the program. `cargo test -p cgp-example-payment-import` imports good and bad files, and compares the
report, the errors, and the log. No binary reads a file: `import` takes the text.

A bad second line in the batch `b7` gives this error under `{:#}`, where `wrap_error` in the import
adds the line and a provider adds the batch:

```text
line 2: 11 is above the limit of 10 (batch b7)
```

## What it demonstrates

1. **The import as plain functions.**
   [`plain.rs`](https://github.com/contextgeneric/cgp-examples/blob/main/payment-import/src/plain.rs)
   fixes the types, the error, and the log. The functions that parse and check a line take the
   batch only for their messages, and a test cannot read what `println!` writes.
2. **A module over the application's types.**
   [`#[cgp_module]`](../cgp/reference/macros/cgp_module.md) gives
   [the same functions](https://github.com/contextgeneric/cgp-examples/blob/main/payment-import/src/import.rs)
   one trait, `Payments`. `Amount` holds the abstract currency and quantity without type parameters
   of its own. The functions parse both from text, so
   [their traits](https://github.com/contextgeneric/cgp-examples/tree/main/payment-import/src/components)
   have `FromStr` as a bound.
3. **Errors without a type or a batch.**
   [`#[handle_error]`](../cgp/reference/attributes/handle_error.md) on the module lets each function
   raise a message with `raise_error!`, and lets the import add the line with `.wrap_error(…)`. The
   module names no error library.
4. **A log without a logger.** [`#[handle_log]`](../cgp/reference/attributes/handle_log.md) does the
   same for `log_debug!` and `log_info!`. The batch does not stand in any call.
5. **The batch from the context.**
   [`WithBatch`](https://github.com/contextgeneric/cgp-examples/blob/main/payment-import/src/providers/with_batch.rs)
   is a raiser that adds the batch to a message and gives the message to another raiser, as
   [the concept page](../cgp/concepts/modular-error-handling.md#details-from-the-context) explains.
   [`BatchField`](https://github.com/contextgeneric/cgp-examples/blob/main/payment-import/src/providers/batch_field.rs)
   is a [common log field](../cgp/reference/components/has_common_log_fields.md), which each log
   line gets.
6. **The nightly wiring.**
   [`NightlyImport`](https://github.com/contextgeneric/cgp-examples/blob/main/payment-import/src/contexts/nightly_import.rs)
   chooses its currencies, and the [`anyhow`](../projects/error/README.md) and
   [`tracing`](../projects/log/README.md) backends. It wires the filter of the DEBUG level to
   [`IgnoreLog`](../cgp/reference/providers/log_providers.md), so no subscriber can turn on the
   call that the import makes for each line that it reads. The [test of its
   log](https://github.com/contextgeneric/cgp-examples/blob/main/payment-import/tests/nightly_log.rs)
   stands in a file of its own, for [a
   reason](../projects/log/guides/choosing-a-backend.md#testing-the-log-under-tracing) that lies
   in `tracing`.
7. **A log that a test reads.** The
   [application of the tests](https://github.com/contextgeneric/cgp-examples/blob/main/payment-import/tests/recording.rs)
   has the same import, with any word as a currency and a logger that writes each call into a field.
   It lets the DEBUG calls through, so its log also has the line that failed.
8. **An amount outside the module.**
   [`write_amount`](https://github.com/contextgeneric/cgp-examples/blob/main/payment-import/src/functions.rs)
   reads the fields of an `Amount` through an
   [open import](../cgp/reference/attributes/use_type_open.md). A plain import leaves the type
   opaque there. Code that names its application needs no import, and writes
   `Amount::<TestImport> { … }`.

`Payments` is a [blanket trait](../cgp/reference/macros/cgp_module.md) and not a component, so
`check_components!` cannot name it. An entry or a field that an application lacks is reported at the
first call of `import`, which is in the tests here, while the library builds without an error.
`cargo cgp check --tests` names what is missing.

The [runs of the crate](../projects/cgp-examples/payment-import.md), and its log after two changes
of the wiring, are recorded apart.
