# 060a — Number the workflow's follow-up task files through `task-numbers.sh taken`

## Why this task exists

Task 060 moved every skill that allocates a task number onto `task-numbers.sh taken --repo <owner>/<repo>`, which inventories the working tree's whole task subtree and every open PR head in one read-only call. `address-review`'s `SKILL.md` now numbers a deferred-to-task follow-up "by the allocation rule in that skill's 'File naming and ordering'", naming that call.

The workflow form of the same skill was not a target of 060 and still allocates by hand. Its fixer brief tells a fixer that writes a `deferred-to-task` follow-up to "number it to continue the existing sequence". That is the hand inventory 060 removed from the skill. It sees only the fixer's own worktree, so it misses numbers that stand only on another open PR head, which is exactly the collision `taken` exists to catch. The reap sweep of 27 November 2026 found it.

## Scope

Included:

- The `deferred-to-task` disposition in the fixer brief of `plugins/dev-skills/workflows/wf-address-review.js` (the brief `fixInstructions()` builds) allocates the follow-up's number through the `write-tasks-task-numbers` shim's `taken` command, with the same rules the skill states: the numeric slot, the deliberate-skip note, and `outcome=incomplete` reported rather than treated as free.
- Any other prompt in the three workflows that tells an agent to number a new task file. A sweep found only this one on `158c9fdb`; re-run it.
- A pin for the new clause in the suite that pins the workflow's prose. It does not pin the old wording today, so nothing there needs removing.

Out of scope:

- The pre-PR collision guard (`task-numbers.sh claims`), which the batch workflows already run.
- The Codex mirror, which has no workflows.
- Any change to `task-numbers.sh` itself.

## Context and references

- `plugins/dev-skills/skills/address-review/SKILL.md`, the step that writes a deferred-to-task follow-up (search for "Number each file to continue the folder's existing sequence"): the wording to align with.
- `plugins/dev-skills/skills/write-tasks/SKILL.md` → "File naming and ordering": the allocation rule. `task-numbers.sh`'s header is the contract for `taken`.
- `plugins/dev-skills/bin/write-tasks-task-numbers`: the shim a workflow agent calls, since it holds a brief rather than a skill folder. README → "Helpers bundled inside a skill" explains the shims.
- `plugins/dev-skills/workflows/wf-address-tasks.js`: an existing workflow use of the same helper family (the pre-PR checks), for the invocation shape.
- `scripts/test-address-review-reconcile.mjs`: pins clauses of `wf-address-review.js`'s briefs.

## Target files or areas

`plugins/dev-skills/workflows/wf-address-review.js` (`fixInstructions()`), `scripts/test-address-review-reconcile.mjs`, and `plugins/dev-skills/workflows/README.md` only if it describes the fixer's allocation.

## Implementation notes

- Keep the brief's other instructions for the follow-up file intact: the task folder and its deferred subfolder, restating the concern, linking the PR thread, and anchoring code references to named symbols.
- The fixer runs inside the PR's worktree, so `taken`'s working-tree read is that worktree's. That is what the skill does too; say nothing beyond what the skill says.
- `fixInstructions()` hands the fixer no repository slug. Take `--repo` from the PR's own URL (`${packet.pr.url}`) by the rule of the workflow's existing "WHICH REPOSITORY …" paragraphs (in the publication briefs): `<owner>/<repo>`, or `<host>/<owner>/<repo>` off github.com, and never from `gh repo view`. Pass `--folder <dir>` where the repository's task folder is not `tasks/`, since the brief already allows another layout.
- If the reconcile suite gains a pin for the new clause, bump its `EXPECTED_CHECKS` deliberately, as its header asks.

## Acceptance criteria

- No prompt in `plugins/dev-skills/workflows/*.js` tells an agent to number a task file by continuing the sequence by hand.
- The `deferred-to-task` instruction names the `write-tasks-task-numbers` shim's `taken` command, and says how to report `outcome=incomplete`.
- A suite fails if that instruction loses the `taken` call.
- Every suite `tests.yml` runs passes.

## Validation

- `node scripts/test-address-review-reconcile.mjs`, `node scripts/test-subagent-destroy-boundary.mjs` and `wf-check` on the three workflows, then the full `tests.yml` command set.
- Delete the new clause on a throwaway copy, after committing, and confirm the suite fails.

## Review plan

Read the new instruction as the fixer would, with only its worktree and the shim, and check that it can allocate a number without consulting the skill.
