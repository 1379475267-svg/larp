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

A diff can be correct line by line and still break a rule. Read past the hunk
for each of these (`docs/agents/coding.md` and `docs/agents/testing.md`):

- Changing shared code: the callers of every changed shared function.
- Gates: the property each new gate stands for.
- Replacing console behaviour: the original, not the replacement itself.
- Tests prove a contract: where the expected values come from.
- Shared helpers: logic that already exists elsewhere.

A finding names a concrete failure (the input or state, then the wrong result)
or the rule it breaks.

Accepted: "The new sleep in `<function>` runs on all its callers; `<caller>`
is on the device-removed path and must exit at once."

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
