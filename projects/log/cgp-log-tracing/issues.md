# cgp-log-tracing issues

The crate has no open defects. These items are known limitations of its design:

- **A field named `message`.** The backend names an event's message field `message`, so a call with
  a field of that name gives its callsite two fields named `message`, as `tracing`'s own macros do
  for the same call. A subscriber that looks a field up by name may conflate them.
- **Leaked callsites.** Each log site leaks one entry per set of common keys that reaches it,
  holding a callsite for each level, the field names, and the callsite's name, for the rest of the
  program.
- **The map on every call.** Each call takes the map's read lock and a lookup in the filter, and an
  accepted call another in the logger, so the backend costs more per call than `tracing`'s macros.
- **An undocumented interface.** The events are built through `tracing-core`'s
  `FieldSet::value_set_all`, which is hidden from its documentation, so a minor release could change
  it; the project README's [confirmed gaps](../README.md#confirmed-gaps) record it.

**Public material derived from this:** None yet.
