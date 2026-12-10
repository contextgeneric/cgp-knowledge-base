# Testing cgp-log-tracing

The crate's tests sit in its `tests/` directory, in three test crates, and its end-to-end tests in
the unpublished `cgp-log-tracing-tests` crate under `crates/tests/`. A callsite's cached interest
combines every live dispatcher's answer, so the integration tests' subscribers answer
`Interest::sometimes` for every callsite, and each check that needs the cache to decide runs in a test
binary of its own.

## What the tests pin

- [`tests/unit-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/tests/unit-tests.rs),
  over values and maps of the tests' own: the level law of `AsTracingLevel` for every level type;
  `wants_call` over every cached interest and both answers of `enabled`, and the round trip of the
  interest codes; `entry_in` making each address's value once, and once for eight threads racing on
  one address; `callsite_in` giving one callsite per site and level with one registration each,
  building the metadata from the site and the keys, giving each set of common keys its own callsite,
  and panicking in a debug build on a second key set at one site; and `CommonKeys` identities that
  follow the keys' content.
- [`tests/integration-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/tests/integration-tests.rs),
  running `#[handle_log]` functions under a recording subscriber: an event's level, target, file,
  line, message, and typed fields, a value behind `Any`, an absent value, and an owned `String`,
  which compiles through the crate's `alloc` feature; a 40-field call, and calls of 0, 4, 5, 8, 9,
  16, and 17 fields at each side of the buffer steps; two contexts sharing a
  site with their own common fields and callsites; a function without a receiver; runtime levels
  with a callsite per level; a rejected call that evaluates none of its fields or arguments;
  `LogToTracing<true>` dropping a direct call that the subscriber rejects; and contexts wired to
  `LogToTracingComponents`, whose default fields add none to calls with or without a receiver and
  whose `Fields` parameter adds the context's own. Routing the aggregate provider's fields to
  `NoCommonLogFields` fails the test of the `Fields` parameter, and dropping its `namespace` line
  leaves both contexts without their logging functions.
- [`tests/interest-cache-tests.rs`](https://github.com/contextgeneric/cgp-crates/blob/main/crates/log/cgp-log-tracing/tests/interest-cache-tests.rs),
  alone in its process under `tracing`'s real registry: each callsite registers once, and a cached
  `always` or `never` decides every call without the subscriber's `enabled`.
- [`cgp-log-tracing-tests`](https://github.com/contextgeneric/cgp-crates/tree/main/crates/tests/cgp-log-tracing-tests),
  one test binary per check under `tracing-subscriber`, with a context that joins `DefaultNamespace`
  and wires the backend by path: `EnvFilter`'s `[{status}]=debug` directive
  selects the calls whose callsite names `status`, a later subscriber rebuilds the interest of
  existing callsites, `EnvFilter` filters calls at runtime levels by their level, and `fmt` prints a
  call as it prints `tracing::info!`.

The integration and end-to-end tests also pass in a release build, which checks that one context's
common keys get one callsite whatever the constant's address.

## What nothing tests

- **`tracing`'s `max_level_*` features.** The filter checks `STATIC_MAX_LEVEL`, which the features
  set, but a test would need a build with a feature on.
- **The registration race.** Two threads storing one new callsite's metadata at once register it
  once because `OnceLock::set` succeeds for one caller, which reading the code establishes; a mutation
  that registered from every thread passed a sampled test, so none is kept.
- **The lock under load.** The cost of the map's read lock when many threads log at once is
  unmeasured.

**Public material derived from this:** None yet.
