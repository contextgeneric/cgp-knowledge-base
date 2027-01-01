# payment-import: runs and changes

This document records what the crate `payment-import` prints, and the changes that its website page
asks a reader to make. The [payment import](../../examples/payment-import.md) says what the program
demonstrates, and describes its parts.

- **Crate**: `cgp-example-payment-import`, in
  [`payment-import/`](https://github.com/contextgeneric/cgp-examples/tree/main/payment-import)
- **Context shape**: environmental; self-targeted

## The tests

`cargo test -p cgp-example-payment-import` runs six tests, in three files:

```text
test each_error_names_the_batch_and_the_line ... ok
test the_plain_import_gives_the_same_errors ... ok
test the_nightly_import_logs_accepted_lines_alone ... ok
test an_amount_survives_its_text_form ... ok
test an_import_reports_and_logs_each_accepted_line ... ok
test an_import_stops_at_the_first_bad_line ... ok
```

The nightly application has the batch `b7` and a limit of 10. Its import of `3 EUR` and `10 USD`
gives this log, under a subscriber that accepts every level and leaves out the time:

```text
 INFO cgp_example_payment_import::import::payments: accepted batch="b7" line=1 quantity=3 currency=EUR
 INFO cgp_example_payment_import::import::payments: accepted batch="b7" line=2 quantity=10 currency=USD
```

In the application of the tests, an import that fails at the line `11 EUR` ends its log with
``LevelDebug reading `11 EUR` batch=b7 line=2``, and its error prints with `{:#}` as `line 2: 11 is
above the limit of 10 (batch b7)`.

## Try a change

Each change is in `src/contexts/nightly_import.rs`, and makes `tests/nightly_log.rs` fail, which
prints the new log.

**Record the debug calls.** With `LogToTracing` in place of `IgnoreLog` for `LevelDebug`:

```text
DEBUG cgp_example_payment_import::import::payments: reading `3 EUR` batch="b7" line=1
 INFO cgp_example_payment_import::import::payments: accepted batch="b7" line=1 quantity=3 currency=EUR
DEBUG cgp_example_payment_import::import::payments: reading `10 USD` batch="b7" line=2
 INFO cgp_example_payment_import::import::payments: accepted batch="b7" line=2 quantity=10 currency=USD
```

**Leave out the batch.** With `NoCommonLogFields` in place of `BatchField`:

```text
 INFO cgp_example_payment_import::import::payments: accepted line=1 quantity=3 currency=EUR
 INFO cgp_example_payment_import::import::payments: accepted line=2 quantity=10 currency=USD
```

These two changes do not compile, and the page leaves them out:

- **`RaiseAnyhowError` in place of `WithBatch<RaiseAnyhowError>`.** The provider hands the call to
  the raiser under the plain key, which this context does not wire, so `import` fails with `E0599`.
  An application without the batch wires `@cgp.core.error: UseAnyhowError` instead.
- **No entry for `LevelDebug`.** The library still builds, because nothing in it calls `import` on
  `NightlyImport`. The tests fail, and `cargo cgp check --tests` names the missing entry of the
  filter.

**Public material derived from this:** the page
[`payment-import`](https://contextgeneric.dev/docs/projects/cgp-examples/payment-import/) of the
website's [cgp-examples section](../../website/projects/cgp-examples.md).
