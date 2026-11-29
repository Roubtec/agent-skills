# 071b — `address-review` publication: tell "re-run once the run completes" from "the re-run was refused"

## Why this task exists

Task 071 taught `address-review/ci.sh rerun` to tell a run that has not completed from a permanent refusal.
It now answers `in-progress` when GitHub would re-run nothing because the run is still going, `superseded` when the run's commit is no longer its branch's tip, and only `accepted` is a re-run under way.
`address-review/SKILL.md`'s triage step for CI failures was updated to say so, in the paragraph on an evidenced flake.

The publication step, which places the re-run, was not updated.
`address-review/SKILL.md` → "Publication", step 3 "Re-read unresolved threads after the push", still says to report which run ids' `gh run rerun` was accepted, and that "where one was rejected or failed the publication has not completed — stop before the replies".
It names neither new outcome, so an agent following the triage step's `ci.sh rerun` reads its exit 3 for `in-progress` as a failure and stops publication before the replies.
`wf-address-review.js` does not call `ci.sh` at all: its publish brief re-runs each run id with a raw `gh run rerun <run-id> --repo <owner>/<repo> --failed`, and its `rerun`/`rerunAccepted` report fields count any request that did not exit 0 as rejected.
In both paths, a flaky job that failed while sibling jobs of its run are still going stops a no-op publication partway.
That is the "ask again when the run completes" versus "this will never work" confusion task 071 was written to remove, and task 071's notes asked the implementer to check `address-review`'s text and workflow for it.

The reaping sweep for task 071 found this.
The rest of that task was delivered as specified.

## Scope

Included:

- **Publication step 3 in both mirrors of `address-review/SKILL.md` routes every `ci.sh rerun` outcome**: `accepted` as today; `in-progress` as a re-run still owed, recorded as owed in the disposition record so the next turn asks again once the run completes, and not a publication failure; `superseded` as nothing to re-run on this head; `rejected`, or a failed call, stopping publication as today.
- **The step names `ci.sh rerun --url <details-url>` as the call**, the form the triage step already gives, instead of a raw `gh run rerun`.
- **`wf-address-review.js` takes the same answers.** Either its publish brief re-runs through `address-review`'s `ci.sh rerun` (reached by a `bin/` shim if one is needed, the way `address-review-publish` reaches `publish.sh`) and reports its outcome per run id, or the brief and the skill say why the workflow keeps a raw call and how it tells a run in progress from a refusal.
  The report schema (`rerun`, `rerunAccepted`) gains whatever it needs to carry an owed-because-in-progress id apart from a refused one, and the caller's completion check accepts the first and refuses the second.
- **Driven checks** for the in-progress and superseded routes in `scripts/test-address-review-reconcile.mjs`, which already drives the publish stage.

Out of scope:

- `ci.sh` itself, which task 071 delivered and `scripts/test-address-review-ci.sh` covers.
- When a lane counts as a flake, and whether to wait for a run to complete before publishing.
- `merge-train`, whose red-lane step already reads the new outcomes.

## Context and references

- `plugins/dev-skills/skills/address-review/ci.sh`: the header's `rerun` outcomes and its "What GitHub does mid-run" block; `cmd_rerun`.
- `plugins/dev-skills/skills/address-review/SKILL.md`: the CI-failure bullet of the triage step (the sentences beginning "An evidenced flake is re-run rather than fixed" and "`rerun` asks nothing of a run that has not completed"), and "Publication" step 3, the sentence beginning "Each re-run request is part of the publication's success contract".
- `plugins/dev-skills/workflows/wf-address-review.js`: the publish brief's step 3, the `rerun` and `rerunAccepted` fields of its report schema, and the completion check that refuses a `flake-rerun` lane reported `false`.
- `scripts/test-address-review-reconcile.mjs`, which carries absolute check-count literals: repair them by delta arithmetic and verify by check names.

## Acceptance criteria

- In both the skill and the workflow, a flake re-run that GitHub cannot accept yet because its run is still going leaves the re-run recorded as owed and does not stop publication.
- A refused or failed re-run still stops publication exactly as today.
- A superseded run is reported and re-runs nothing.
- Both mirrors agree, and the full test set passes, with `wf-check` passing on `wf-address-review.js`.

## Validation

- Run every suite `tests.yml` runs, `shellcheck` on any new shim, and `wf-check` on `wf-address-review.js`.
- Break each new driven check deliberately after committing and watch it fail.
