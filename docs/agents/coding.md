# Coding and preparing a PR: details for AGENTS.md

## One purpose per PR

Every file, line and test in a PR serves its stated fix or feature. Formatting
passes, a second fix and drive-by refactors go in their own PRs, so each can
be reviewed, bisected and reverted alone.

Accepted: a fix to the audio mixer that changes the mixer and the mixer's
tests.

Rejected: the same fix plus a rename in the shader translator, or its test
appended to another feature's test file because that file already runs in CI.

## Check everything a change reaches

A change to shared code is a change for every caller. List the callers and
check the new behaviour is right for each, including error and exit paths that
must stay fast. The same holds for commands: before a script closes, labels or
comments on many PRs or issues, or edits many files, print exactly what it
will touch, check that list, then run it on that list.

Accepted: a wait added at the one call site that needs it.

Rejected:

```rust
pub fn fatal(msg: &str) -> ! {
    std::thread::sleep(Duration::from_secs(5)); // every caller now waits
    ...
}
```

Accepted: `gh pr list --author <you> ...` printed, checked, then closed.

Rejected: a loop that closes every PR whose title matches a search.

## Replacing console behaviour

Code that reproduces what the console does (a shader replacement, an HLE
function, a format decoder) keeps the original's data types, view formats and
arithmetic. Where it deliberately differs, a comment and the PR say how and
why. A reviewer compares it with the original, not with itself.

Accepted:

```hlsl
Buffer<uint> list;          // the view is R32_UINT, read as uint like the original
uint k = list[i];           // unclamped, as in the original
```

Rejected:

```hlsl
Buffer<float4> list;        // a uint view read as floats
uint k = min(list[i].x, n); // a clamp the original lacks, not mentioned anywhere
```

## Gates

A change that helps every platform ships everywhere. Gate only when the change
would hurt somewhere else, measured or with a sourced reason, and gate on the
property that causes the problem, read where larp can read it. `on_wine()` and
`is_amd()` are for problems caused by Wine or by the vendor itself.

Accepted: a fallback taken when the device lacks the feature it needs, read
from the device.

Rejected: `if on_wine()` standing in for a driver property that native
drivers can share, or a vendor test written as a raw PCI id
(`vendor_id == 0x10DE`) instead of the shared vendor helper.

## Shared helpers, not copies

Two pieces of code that read the same thing their own way drift apart: one
gets a fix or a new case and the other doesn't. When a change needs logic
that already exists, call it; when it repeats logic, write the helper and
move the copies onto it in the same PR, or in one right after. A test that
asserts two copies are equal is not a substitute for one source.

The on/off switches are the worked example. A reader that treats presence as
"on" turns a switch on for `LARP_D3D12_DEBUG=0` (`=0` is still "set"), and
cmd's `set LARP_X=0 && ...` stores `"0 "`, which breaks an exact comparison.

Accepted:

```rust
// One reading for every switch (crates/larp-core/src/switch.rs):
// 1/on/true/yes on; 0/off/false/no/empty off; case and spaces ignored;
// anything else on, with a warning.
let dred = larp_core::switch::on("LARP_D3D12_DRED");
let named = larp_core::switch::on("LARP_NAME_OBJECTS");
```

Rejected:

```rust
// Presence is the switch: =0 turns it on, and every reader decides alone.
let dred = std::env::var_os("LARP_D3D12_DRED").is_some();
let named = std::env::var("LARP_NAME_OBJECTS").as_deref() == Ok("1");
```

A switch of another shape (default-on, opt-in only on an exact word, a
number) gets a new function in `switch.rs` beside `on`, not a local parser.

## Match the module

Inside an existing module, follow its conventions: where neighbours return
`Result<_, String>` or an HRESULT, so does new code. A new module may use its
own error types and stricter design.

Accepted: a new function in a module of `Result<_, String>` functions that
returns `Result<_, String>`.

Rejected: a one-off error enum for that one function.

## Comments and commit messages

Comments and docs state what the code can't show: a constraint, a contract,
the console's or a driver's behaviour. PR and issue numbers, people, dates,
measurements of one run and how the code came to be go in the commit message.
A commit message says what changed and why, for a reader of `git log`; it
carries no AI-attribution trailers (`Co-Authored-By:` an AI tool, "Generated
with ...") and no notes about the session that produced it.

Accepted: `// The title reads this slot after the fence signals, so it stays mapped.`

Rejected: `// Fixed in #NNNN after a crash report; this was 64 before.`

## New switches

A new `LARP_*` variable or `options.ini` switch is a cost every user and
reviewer carries. The PR names the event that makes it the default or removes
it; without one, the change ships without a switch.

Accepted: a switch that keeps the new path off until it has run on Windows
NVIDIA, Windows AMD and Linux, then becomes the default and is removed.

Rejected: a switch added in case someone needs it.

## Keeping a PR current

- Bring a PR up to date by merging `main` into its branch, never by
  force-pushing a rebase: reviewers' context and line comments survive, and
  the squash merge flattens the history anyway.
- Run checks against the commit the PR is based on, not `main` by name, which
  moves while you work.
- A PR that needs another unmerged PR says "builds on #N" in its description;
  it merges after that one, and until then its diff shows the base's commits.
- A push that dismisses a review: re-request that reviewer.

## Before / after evidence for shader and pipeline changes

- Build base and head, and run both on the same machine.
- Alternate the runs (base, head, base, head, ...) at least three times each
  to cancel machine drift; compare medians, and report the spread.
- `larp translate` needs the title's own shader files, given as an explicit
  path. Contributors without the game can't produce these numbers; say so.
- Report which programs' emitted DXIL changed (count and the largest byte
  deltas), and translation failures gained or lost. For a shader PR that's
  the PR's real reach, and it checks the cache-impact claim.
- For NVIDIA (wave32) and AMD (wave64) impact, run both host profiles.
