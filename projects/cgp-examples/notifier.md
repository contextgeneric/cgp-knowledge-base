# notifier: runs and changes

This document records what the crate `notifier` prints, and the change that its website page asks a
reader to make. The [configured notifier](../../examples/configured-notifier.md) says what the
program demonstrates, and describes its parts.

- **Crate**: `cgp-example-notifier`, in
  [`notifier/`](https://github.com/contextgeneric/cgp-examples/tree/main/notifier)
- **Context shape**: environmental; self-targeted

## The tests

`cargo test -p cgp-example-notifier` runs five tests, in two files:

```text
test a_new_value_in_the_field_changes_later_calls ... ok
test an_application_of_one_channel_uses_it ... ok
test an_error_passes_through_the_trait_object ... ok
test the_configuration_chooses_the_channel ... ok
test a_test_reads_what_the_application_sent ... ok
```

The first four are in `tests/channels.rs`, and the last is in `tests/recording.rs`. They compare the
line that each provider returns, such as `email via smtp.example.com to ada@example.com: deployed`
and `slack in #ops to @ada: deployed`. The email provider refuses the recipient `ada` with this
error:

```text
`ada` is not an email address
```

Nothing tests a configuration file itself, since `notifier_from_config` takes the name of the
channel.

## Try a change

**Wire `EmailApp` to `NotifyBySlack`.** Replace `NotifyByEmail` in the table and in the `use` line
of `src/contexts/email_app.rs`. `cargo cgp check` reports one error, at the check of the context:

```text
error[E0277]: [CGP-E001] missing field `slack_channel` on `EmailApp`
```

With the field `pub slack_channel: String` added, the library compiles. The test that builds an
`EmailApp` then fails to compile until it sets the field.

**Remove `slack_channel` from `App`.** `cargo cgp check` names the field at `NotifyBySlack` in the
second check, as `[CGP-E002]`. A second error comes before it, at the `AsDyn` conversion in
`notifier_from_config`, which names only the provider trait. The [configuration file
tutorial](../../website/tutorials/configuration-file.md) shows this change, and the page of the
crate does not.

**Public material derived from this:** the page
[`notifier`](https://contextgeneric.dev/docs/projects/cgp-examples/notifier/) of the website's
[cgp-examples section](../../website/projects/cgp-examples.md).
