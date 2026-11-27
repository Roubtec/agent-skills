# 071a — `merge-train`: forecast the conflicts in the preflight, and check each resolution against the PR's own diff

## Prerequisite

Task 071 (scripting the long-running half of `merge-train`) must merge first. It rewrites `merge-train/SKILL.md`'s loop, ground rules and finishing sections and grows `train.sh`. This task edits the same files, so it starts from 071's merged result and does not repeat what 071 delivers (the state file, the watch, lanes a finished run did not bring).

## Why this task exists

The merge train of 27 November 2026 merged twelve PRs (#158–#169). Five of the eleven rebases stopped on a conflict, every one of them mechanical, and the train got through by two practices the skill does not name.

1. **A conflict forecast before the first merge.** `train.sh survey` prints a `shared=` line for each file two or more listed PRs touch, but not which pairs actually *conflict*. A pairwise `git merge-tree --write-tree --name-only` over the PR heads, touching no ref or working tree, predicted every conflict the train met: a README cluster, a test-suite counter, and a `SKILL.md` paragraph one PR deleted while another reworded it. That let the conflict-free PRs go first and the resolutions be planned before the user left. `address-tasks/overlap.sh` already does exactly this trial merge for a batch's branches.
2. **A diff-stat parity check after every resolved conflict.** Comparing the per-file `git diff --stat <new base> HEAD` of the rebased range with the PR's original `<old base>..<old head>` caught both resolution mistakes of the run:
   - A whole-file `git checkout --ours`/`--theirs` silently dropped hunks the merge had already applied cleanly from the other side.
   - A test counter (`EXPECTED_CHECKS` in `scripts/test-address-review-reconcile.mjs`) that `main` and the PR had raised identically, 288 → 290, merged with *no conflict* to a value two short. The stat showed that test file one line short of the PR's own change, and running the suite confirmed the count.

   The stat also explains every legitimate difference: a one-line paragraph rewrite that became a one-line list insertion shows as one fewer deletion.

`rebase-stack`'s `conflict-handling.md` already says whole-file `--ours`/`--theirs` is safe only after checking for cleanly auto-merged content. `merge-train` resolves its own conflicts and says nothing of the kind.

## Scope

Included:

- **Preflight conflict forecast:** `merge-train`'s preflight reports, for the listed PRs that would rebase onto `main`, which pairs conflict and in which files. Use `train.sh survey` (a new line kind), a call to `address-tasks`' `overlap.sh` from the folder beside it, or a new `train.sh` command; choose and say why in the PR. The preflight paragraph says how the forecast feeds the order.
- **Resolution check:** after a conflict is resolved and the rebase continued, compare the rebased range's per-file stat with the PR's original. Either `train.sh` prints both stats, or the differing paths, when a rebase that stopped is continued; or the skill names the comparison. The skill says that a difference not explained by the resolution means stopping to look.
- **Per-hunk resolution:** one sentence in the ground rules on mechanical conflicts: resolve per hunk (`git checkout -m <path>` to restart a file), never by taking a whole side without checking for cleanly merged content. Point at `rebase-stack/conflict-handling.md` rather than restating it.
- **A clean merge of a counter can be wrong:** one clause where *Merge now or wait* names the counter tests an overlap could break. A counter both sides bumped identically merges without conflict and is still wrong, so a rebase whose `overlap=` lines include a test file runs that suite, conflict or not.

Out of scope:

- Anything task 071 delivers.
- Resolving conflicts automatically. The conflicts stay the agent's.
- `rebase-stack` itself.

## Context and references

- `plugins/dev-skills/skills/merge-train/SKILL.md` (as of 071's merge): "Preflight, before the user leaves", "Ground rules" (the "Leave the user's calls to the user" bullet on mechanical conflicts), *Merge now or wait*.
- `plugins/dev-skills/skills/merge-train/train.sh`: `survey` and `rebase`, and what `rebase` prints (`landed=`, `overlap=`, `before=`).
- `plugins/dev-skills/skills/address-tasks/overlap.sh`: the trial-merge forecast, and how it touches no ref.
- `plugins/dev-skills/skills/rebase-stack/conflict-handling.md`: the whole-file `--ours`/`--theirs` rule.
- The run itself is recorded on the maintainer's local notes branch `notes/skill-run-observations`, section "`merge-train` on #158–#169". It is not needed to implement this task.

## Target files or areas

Both mirrors of `merge-train/SKILL.md` and `merge-train/train.sh`, `scripts/test-merge-train.sh`, and README's `train.sh` paragraph if a command or line kind is added.

## Implementation notes

- The forecast is advice for ordering, never a stop. A PR that conflicts with every other one still goes in some order.
- A stacked PR is forecast against its parent's post-merge position only if that is cheap. Otherwise say it is left out.
- Keep any new `train.sh` output in its `key=value` vocabulary, with the header as the contract, and run read-only where the forecast runs.
- Compare stats per file. A total hides a dropped hunk behind an unrelated growth.

## Acceptance criteria

- The preflight names the conflicting pairs and files before any merge, and a test covers a two-PR conflict and a clean pair.
- After a resolved conflict, the run has the rebased and original per-file stats side by side (from `train.sh` or a command the skill names), and the skill says what a difference not explained by the resolution means.
- The skill states the per-hunk rule and the clean-counter clause in one place each.
- Both mirrors stay in parity, and every suite `tests.yml` runs passes.

## Validation

- `bash scripts/test-merge-train.sh`, `node scripts/test-skill-mirror-parity.mjs`, `shellcheck`, then the full `tests.yml` command set.
- Exercise the forecast read-only against two real open PRs that touch the same file, and quote its output in the PR.

## Review plan

Check that nothing new can stop a train that would have merged, and that the stat comparison flags a dropped hunk but stays quiet for a paragraph rewrite that became a list line.
