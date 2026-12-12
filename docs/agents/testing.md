# Testing: details for AGENTS.md

## Where a test goes

A test goes in the test module or test file for the code it covers, named for
that subject, so a reader of either finds the other.

Accepted: a test of Proton selection in `linux/tests/proton-selection.sh`; a
test of a new subject in a new file named for it.

Rejected: a test of one subject appended to another subject's test file
because that file already runs in CI.

## Tests prove a contract

Expected values come from a source independent of the code under test: the
spec, the file or view format, the console's original, a value worked out by
hand. A test that records what the code does today locks in its bugs.

Accepted: `assert_eq!(decode(&[0x01, 0x00]), 1); // little-endian, per the format`

Rejected: an expected value copied from the code's current output, or a test
that asserts two copies of a table or parser are equal instead of making them
one.

- Show the test failing against the old code before the fix (a RED run).
- Idiomatic Rust test libraries are welcome: property tests (proptest),
  mocked boundaries, integration tests, benchmarks (criterion or divan). Keep
  slow and hardware suites out of the default `cargo test` run (`#[ignore]`,
  a bench target or a feature).

## Tests never flake

- Assert on the typed values a log line or report is built from, not on text
  captured from a shared logger: another test, or the first use of a
  process-wide resource, can log into the capture window.
- No timing-dependent assertions (sleeps, "finished within N ms").
- Tests that read process-wide counters or state either take one shared lock,
  or run alone in their own process (re-run the test binary for that test).
- Prefer existence checks when order doesn't matter, and pre-filter to the
  relevant items when order matters but the full list doesn't.

## Never gate on an exit code alone

A test binary that stops mid-run can still exit 0, for example under Wine
when a shared prefix's `wineserver` is killed by another run. Check that every
test binary printed its libtest `test result:` line. Running tests under Wine:
give each run its own prefix.
