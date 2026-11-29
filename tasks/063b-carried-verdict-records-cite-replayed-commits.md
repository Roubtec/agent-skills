# 063b — Records published beside a carried verdict cite the replayed commits

**Prerequisite:** task 063a (PR #191) must land first; everything this task touches arrives with it.

## Why this task exists

Task 063a lets both workflows carry a passing verdict across a rebase whose replay `review-cycle-rebase-facts after` answers `outcome=carry`, with no second review. The replay rewrites every commit the cycle made, so any SHA recorded before it names a commit the PR does not carry.

`wf-address-review.js` handles most of that. Its `publishPrompt` tells the publisher to cite each pre-replay commit by its counterpart in `<newBase>..<carriedTo>`. Two places still let a pre-replay SHA reach the maintainer:

- **`wf-address-tasks.js` → `prBodySections`.** The PR body renders `closeOut.range` and `recordOnly.range` as they were recorded, beside the carried-verdict section, with no remapping. The address-tasks carry record cannot support one either: `rebaseOntoAdvancedBase` gets `oldBase`/`newBase` back from `rebaseCarry` and drops them from the `carriedVerdict` it returns. The `closeOut.range` staleness already exists on `main`'s re-review path. `recordOnly.range` is blanked on re-review, and now survives a carry.
- **The flake and close-out sections in both workflows.** Each asks for its record's JSON to be quoted verbatim, and that JSON's `rangeCheck`/`diffCheck` text can name pre-replay SHAs. In `wf-address-review.js` → `publishPrompt` that contradicts the remap rule the carried section states for every range above it. `wf-address-tasks.js` → `prBodySections` quotes the same fields beside its carried section.

What it costs: a maintainer-facing section cites commits that are not on the PR. The verdict, the carry decision and the push are unaffected. What triggers it: an address-review run whose pre-push rebase carries, and whose cycle also ended on a close-out or a flake record. In address-tasks the same also needs a sibling merged mid-batch.

## Scope

Included:

- `wf-address-tasks.js`: keep `oldBase`/`newBase` on the `carriedVerdict` that `rebaseOntoAdvancedBase` returns. Have `prBodySections` apply address-review's counterpart rule to the ranges it renders beside a carried verdict.
- Both workflows: resolve the conflict between the verbatim-quoted flake and close-out JSON (`rangeCheck`/`diffCheck`) and the counterpart rule. Either remap the SHAs inside that JSON, or say where the quoted record stays as recorded and why. The maintainer must be able to tell a pre-replay SHA from a pushed one.
- `scripts/test-subagent-destroy-boundary.mjs`: the `publishPrompt (carried verdict)` fixture omits `oldBase`/`newBase`, so its rendered prompt cites `undefined..<carriedTo>` and `undefined..<renderedOn>`. Give it realistic values. Do the same for the `prPrompt (remote, verdict carried across the rebase)` fixture, whose `carriedVerdict` also lacks them, once address-tasks' record carries them.
- Driven checks in the suites that already drive these stages.

Out of scope:

- The carry decision itself, the facts reader, and what `outcome=carry` requires; task 063a settled them.
- The `closeOut.range` staleness on address-tasks' re-review path, which has no carry and no counterpart mapping to lean on. If the fix makes that path trivial to cover too, say so in the PR body; do not widen this task to cover it.

## Context and references

- `wf-address-review.js` → `publishPrompt`'s `carriedRecord`: the counterpart rule this task reuses (`git rev-list --reverse <oldBase>..<renderedOn>` paired one-for-one with `<newBase>..<carriedTo>`, `oldBase` standing for `newBase`).
- `wf-address-review.js` → `rebasePoint`, where `rebaseRecord.carriedVerdict` keeps `oldBase`/`newBase`; and `rebaseCarry` in both workflows, which returns them.
- `wf-address-tasks.js` → `rebaseOntoAdvancedBase`, `deliverTask` (which threads `carriedVerdict` through) and `prBodySections`.
- `scripts/test-address-review-reconcile.mjs` and `scripts/test-pipelined-batch.mjs`, which drive these stages and carry absolute check-count literals.

## Target files or areas

`plugins/dev-skills/workflows/wf-address-tasks.js`, `plugins/dev-skills/workflows/wf-address-review.js`, the three suites above, and `plugins/dev-skills/workflows/README.md` only where it describes these records.

## Implementation notes

- The `SHARED SECTION: rebase-facts-reader` block must stay byte-identical in both workflows. This task should not need to touch it.
- The carry guarantees the two commit lists pair one-for-one and in order. Without a carry there is no such pairing, so the existing re-review path keeps its present behavior.
- Within each workflow, state the counterpart rule once, in the carried section, and have the flake and close-out sections point at it rather than restating it.
- Repair the suites' check-count literals by delta arithmetic and verify by check names.

## Acceptance criteria

- An address-tasks PR body for a task delivered on a carried verdict, whose cycle also recorded a close-out or a flake record, cites no pre-replay SHA without marking it as one. Its ranges name the replayed commits.
- An address-review summary comment published on a carried verdict beside a flake or close-out record no longer contradicts its own remap rule.
- The boundary suite's carried-verdict fixtures render real `oldBase`/`newBase` values.
- The full test set passes, and `wf-check` passes on each workflow.

## Validation

- Run every suite `tests.yml` runs and `wf-check` on each `plugins/dev-skills/workflows/*.js`.
- Break each new driven check deliberately after committing and watch it fail.

## Review plan

Render both workflows' publication prompts for a carried verdict beside a close-out and beside a flake record. Check that every SHA a maintainer would read there is either on the pushed branch or explicitly marked as pre-replay. Then confirm the non-carry paths render exactly as before.
