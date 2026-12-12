# Reviewing: details for AGENTS.md

## Reviewing a PR

- Read every existing review and comment first, and review the PR's exact
  head commit.
- A reviewer may lack context the author has. Authors answer a finding with
  the reason instead of silently changing course, in a new comment rather than
  an edit, so other people's agents see the reply.
- After a full first round, later rounds review only what changed since the
  last reviewed commit.

## Check the rules, not only for bugs

A diff can be correct line by line and still break a rule in
`docs/agents/coding.md` or `docs/agents/testing.md`. For each, read past the
hunk:

- What it reaches: the callers of every changed shared function.
- Gates: what property each new gate stands for, and whether the code tests
  that property.
- Replacements: compared with the console's original (types, formats,
  arithmetic), not with themselves.
- Tests: where the expected values come from, and whether the test fails on
  the old code.
- Copies: logic that already exists elsewhere, and tests that keep copies
  equal.

A finding names a concrete failure (the input or state, then the wrong result)
or the rule it breaks.

Accepted: "`fatal()` now sleeps 5 s; its callers in `<files>` include the
device-removed path, which must exit at once."

Rejected: "This might cause issues on some systems."

## Approving fork CI runs

A fork PR's `pull_request` CI run gets a read-only `GITHUB_TOKEN` and no
repository secrets. The realistic harm of approving one is wasted runner time,
unless a privileged job consumes what it produces.

### Before approving

- Only approve runs for a PR's current head: runs queued for commits a later
  push replaced test code nobody will merge.
- Inspect changes to anything that changes what CI executes:
  `.github/workflows/`, `**/build.rs`, `**/Cargo.toml`, `Cargo.lock` (new
  crates and their build scripts), `.cargo/config.toml`, `rust-toolchain.toml`.
- Scan the PR's added Rust lines for things a larp change has no reason to do
  in CI: network access, spawning processes, reading tokens or the
  environment wholesale, encoded blobs.

### Invariant for privileged workflows

Jobs triggered by `workflow_run` or `pull_request_target` run with the base
repository's permissions. They must never check out PR code or read artifacts
from a PR's run; reading the PR's metadata through the API (files, labels,
line counts) is safe.
