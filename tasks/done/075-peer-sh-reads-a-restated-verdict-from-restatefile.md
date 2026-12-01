# 075 — `peer.sh` reads a restated verdict from `restateFile`

**Relates to:** 015 (`peer.sh` adopting `peer-review-run`), and powbox task 087a (Roubtec/powbox PR #216), which added the restate request this task consumes.

## Why this task exists

powbox's `peer-review-run` now makes one extra attempt when a peer wrote a full review but no `VERDICT` line it recognizes. It asks the same peer to restate its verdict. When the reply carries a recognized `VERDICT` line, the helper reports `outcome: passed` or `issues` with `verdictRestated: true`. The original review stays the record, in `reviewFile`/`proseFile`, and the reply goes in a new `restateFile`. Both fields are additive within `powbox.peer-review-run/v1`. The helper never infers a verdict from prose.

`peer.sh` does not trust a helper's `passed` on its own. In `review-cycle/peer.sh`, the helper-result reader re-reads the verdict from the review text with `verdict_of`, which its header documents ("A review with no such line is forfeited (`garbled output` …), also where the helper called it a pass"). A restated pass therefore arrives with a `reviewFile` that has, by construction, no deciding `VERDICT` line. `peer.sh` turns it into `forfeited 'garbled output'`. A restated `issues` is relayed correctly, because an `issues` result is kept whatever the text says.

The outcome is worse than before the helper change, not merely unchanged. Before it, that review was forfeited with the helper's "no recognizable VERDICT token" reason, which the review cycle's batch throttle ignores. `garbled output` is one of the exact literals the throttle counts as trouble (review-cycle `SKILL.md` → "Batch concurrency is an optimistic session-local adaptive throttle"). So every restated pass now spends a second launch, still forfeits, and can step the batch's peer concurrency down. This is live once a powbox image with PR #216 runs against a plugin without this task.

## Goal

When a helper result carries `verdictRestated: true`, `peer.sh` takes the verdict from `restateFile` by the same rule `verdict_of` applies, and relays `reviewFile` as the review. A restated pass reaches the cycle as `passed`, and a restated issues verdict as `issues`. Every other path is unchanged, including results from a helper that predates the field. Nothing infers a verdict from the review prose.

## Scope

Included:

- The helper-result reader in `review-cycle/peer.sh`, in both mirrors (`plugins/dev-skills/skills/` and `codex/dev-skills/skills/`).
- The `peer.sh` header text that says a pass needs a verdict line in the review text, and any line of review-cycle `SKILL.md` "Reading the result" that the change makes untrue.
- Cases in `scripts/test-review-cycle-peer.sh` for:
  - a restated pass;
  - a restated issues verdict;
  - `verdictRestated: true` with `restateFile` missing, unreadable or carrying no deciding line, which keeps today's forfeit;
  - a result without the field, which is unchanged.

Out of scope:

- Any change to `peer-review-run` itself. It lives in powbox and its contract is settled.
- The direct-launch path (`path=manual`). It never restates.

## Landmines

- The other checks that read the review text must keep reading the original review, not the restate reply: the empty-file check, `basis_of`'s `CHECKED:` line, and the Claude evidence proof (`EVIDENCE_*` lines, `PROOF_ABSENT`). Only the verdict comes from `restateFile`.
- `restateFile` is also set when the reply carried no verdict. In that case the helper already reports `forfeited`, so the new branch is reached only on `passed`/`issues`. It should still re-read the reply rather than trust the flag alone.
- Decide whether the answer should say the verdict was restated. An additive key or a `reason` the cycle can relay are both acceptable. Whatever is chosen, the throttle's trouble literals must not change.
- The workflows (`wf-address-tasks.js`, `wf-review-cycle.js`) describe the peer result's fields. Check whether either needs a note.

## Acceptance criteria

- A `peer-review-run` result with `outcome: passed`, `verdictRestated: true` and a `restateFile` holding `VERDICT: PASS` yields `outcome=passed` with `review_file=` the original review.
- The same with `VERDICT: ISSUES` in the reply yields `outcome=issues`.
- The cases listed in Scope keep today's outcomes, and no restated case yields `garbled output`.
- Both mirrors match, `node scripts/test-skill-mirror-parity.mjs` passes, and so do the suites and markdownlint.

## Validation

`bash scripts/test-review-cycle-peer.sh`, `node scripts/test-skill-mirror-parity.mjs`, the Node suites, and `npx --yes markdownlint-cli2@0.23.2 "**/*.md"`. The helper's result can be stubbed the way the suite already stubs `peer-review-run`. No real provider is needed.
