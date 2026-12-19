---
name: write-tasks
description: A plan, design doc, or free-form description needs to become concrete, numbered task files. Trigger when the user asks to decompose work into committable task files, write tasks from a plan, produce a phased task list, or run write-tasks. Produces tasks an implementer can execute one at a time (address-tasks consumes them). Not for one-off implementation requests or general planning advice.
---

Write one or more actionable task files based on the input.

**Arguments:** `<plan-reference-or-description> [target-folder] [no-review] [peer-opinions=off]`

## Primary objective

Turn the source material into task files that are concrete, sequenceable, and easy for an implementer to execute without unnecessary clarification.

The output should help a worker understand what to build, why it matters, what constraints apply, and how completion will be verified.

## Version control — commit on the current branch, never branch or push

Writing the task files and committing them on the **current branch** is the entire working-tree and deliverable footprint of this skill.
Number allocation may query GitHub and fetch PR refs for read-only inspection, updating only Git metadata such as `FETCH_HEAD` or remote-tracking refs; it never changes another branch or adds another deliverable.
Whatever branch is checked out right now is where the task files land.

- **Never create a new branch** for the tasks — stay on the branch that is already checked out.
- Follow-up tasks recorded for in-flight work (review follow-ups, decision records) belong **on the branch that prompted them** — being on a PR or task branch when invoked is intended, not a mistake: merging that branch then also lands the record of its loose ends.
  Do not relocate such tasks to a fresh branch off `main`; they would only need manual re-homing onto the real branch later.
- **Never push.**
  Do not run `git push` for any reason, and most emphatically never push to `main` or the repository's default branch.
  Task files are local artifacts an implementer picks up later; publishing them is a separate, explicit decision the user makes, not part of this skill.
- If the checked-out branch happens to **be** `main` or the default branch, still commit locally only — committing task files onto a local `main` is fine, pushing them is not.
- Commit only the task files you wrote — a focused commit with a clear message; do not sweep unrelated working-tree changes into it.

## Decomposition strategy

If the input is a plan, break it down into **vertical slices** by default so work can proceed in a coherent order.
Prefer tasks that deliver a meaningful increment of behavior, infrastructure, or product capability.

Examples of good task boundaries:

- scaffold the app and baseline tooling
- add a specific API endpoint and its backing service logic
- build one page plus its required data loading and validation
- implement one migration or rollout step with verification

Avoid vague or oversized tasks such as:

- build the backend
- finish the frontend
- improve performance everywhere
- clean up the architecture

## Task sizing guidance

Aim for tasks that are large enough to be worthwhile but small enough to review and land confidently.
If a task would require the implementer to make too many architectural decisions on their own, split it further or strengthen the context.

Split when:

- the task spans multiple loosely related concerns
- dependencies are hard to explain cleanly
- the acceptance criteria cover unrelated outcomes
- one part can be completed safely without the rest

Keep work together when splitting would force brittle interfaces or excessive coordination.

## File naming and ordering

Honor any explicit target folder and/or numbering supplied by the user or invoking skill.
Otherwise, default to the repo's task folder (commonly `tasks/`), create it if missing, and follow the repo's documented numbering house style (for example, `tasks/AGENTS.md`) when continuing the sequence.

When the repo has no documented numbering style, number files as `{phase}-{taskNo}-{brief-kebab-name}.md` to make execution order obvious.
Examples: `A-01-scaffold-project.md`, `02-12-hook-keyboard-shortcuts.md`.

If there are existing task files in the target folder, continue the numbering sequence.
Use numbering to reflect intended order, even if some tasks could later be parallelized.

Before allocating a number, resolve the repository's task folder (commonly `tasks/`), then recursively inventory task filenames across that entire working-tree subtree, including its `done/`, `deferred/`, and any future nested folders, and across every open PR head.
`task-numbers.sh taken --repo <owner>/<repo>`, beside this file, does both in one read-only call (`--folder <dir>` where the folder is not `tasks/`): it prints a `taken=` line for every file standing in the working tree's folder, and for every one in the whole recursive tree of each open PR head, with its full task number (three or more digits and an optional letter suffix) or `-` where the name carries none (read the paths themselves under another numbering style), fetched through the repository's PR namespace at the exact commit the enumeration named.
`outcome=incomplete` (exit 3) means some head could not be read or the enumeration reached its bound of 200: report that allocation could not be checked completely, with its `skipped=` and `limit=` lines, instead of silently treating the missing heads as free.

Two aspects of allocation deliberately differ from the pre-PR guard.
In a repository with a documented digits-and-suffix convention, such as three digits, the allocator compares the **numeric slot** (the digits without the suffix), so a suffix such as `001a` occupies slot `001` when choosing the next primary; the guard compares full numbers and correctly allows `001` and `001a` to coexist.
For another documented numbering style, apply the same principle to that style's primary allocation unit rather than imposing three digits.
The allocator also reads every open head's **whole recursive task tree**, including inherited files, because it must avoid any number standing on that head; the guard reads a non-base head's additions only because it asks which numbers that head newly claims.
Do not normalize either difference.
The guard itself is the same script's `claims` command, which the batch skills run before opening a PR; `task-number-guard.md`, beside this file, is what they read when it answers a collision or an incomplete scan.

When a collision risk is visible, or multiple task-bearing PRs are in flight, prefer the next allocation unit clear across all of these trees.
If that requires skipping the otherwise-next number, record the deliberate skip and its collision reason in the task-writing commit message so the next allocator understands that the gap is intentional.

## Task file content

Each task file must include:

1. **Title** Use a clear imperative statement focused on the deliverable.

2. **Why this task exists** Briefly explain the goal and its place in the broader effort.

3. **Scope** State what is included.
   If useful, also state what is out of scope so the task stays bounded.

4. **Context and references** Provide enough background to start work confidently.
   Cite the relevant plan sections, design docs, tickets, or files instead of repeating large amounts of source material.

5. **Target files or areas** Point to the expected modules, pages, services, folders, or systems involved.
   This helps establish a practical ownership boundary.

6. **Implementation notes** Include important constraints, assumptions, dependencies, or interface expectations.
   If another task must land first, say so explicitly.

7. **Acceptance criteria** Define what done looks like in concrete, observable terms.
   Include both behavior and structural expectations when relevant.

8. **Validation** State how the implementer should verify the work.
   Prefer measurable goals such as:
   - build passes
   - relevant tests pass
   - the target flow works manually end to end
   - the output matches the referenced contract or design

9. **Review plan** Add a short sentence or checklist describing how a reviewer should inspect the completed work.

## Writing guidance

Keep each task self-contained enough that someone can pick it up, implement it, and commit without needing to read every other task first.
Point to supporting documents for detail instead of overwhelming the task with copied context.

Be explicit about:

- prerequisites and dependency order
- intended ownership boundary
- non-obvious constraints
- expected deliverables
- what not to change as part of this task

Avoid:

- hidden assumptions
- tasks that are mostly restatements of a whole plan section
- acceptance criteria that are too vague to review
- instructions that force the implementer to rediscover key decisions

**Anchor code references to named symbols.**
When a task cites existing code, name the symbol and the scope holding it — function, class, namespace, module, exported constant — within a named file or folder, and let the reader grep for it: the reference's job is to survive the code moving, and a line number rots on the next rebase or on any edit above it.
Where one file holds several same-named symbols, disambiguate the way that file's own language does (`v1::parseInput()`, `V1Api.prototype.parseInput`, an enclosing class or namespace path) rather than by position.
Cite a line number only when the thing referenced has no stable name — a data row, a region of a generated file, a specific literal — and then state that reason in the task and stamp the reference frame the numbers are as of (the commit, PR, or task that produced them), so a later reader knows to re-derive them.
This rule governs durable task files.
Ephemeral same-round artifacts — reviewer findings, the peer verdict's `file:line`, open-question artifact pointers, review replies — are read against the tip that produced them and stay maximally precise in their own formats.

## Quality guidance

Encourage:

- Clear separation of concerns
- Consistent naming and file organization
- Accessible and responsive UX where relevant
- Thoughtful implementation instead of quick patchwork
- Reviewable commits at meaningful milestones

## Review the drafted tasks (the verbiage cycle)

Once the task files are drafted, and before any review, run `task-citations.sh <task file>…`, beside this file (`--folder <dir>` where the folder is not `tasks/`): it lists the backticked paths and identifiers that resolve nowhere in `HEAD`, and decides nothing.
Fix a citation that is a slip; one that names a file the task asks for stays as it is.

By default, after the task files are drafted and committed, run the `review-cycle` skill on them with artifact type `prose` — a fresh-eyes self-review plus that skill's best-effort cross-harness peers — checking verbiage, scoping, self-containedness, code references anchored to named symbols rather than line numbers, and the repo's documented numbering house style against the sections this skill requires.
Findings follow the cycle's disposition rule; commit the fixes on the current branch so the reviewed text is what an implementer picks up.
Suppress the cycle per invocation in prose — `no-review`, or any clear request to skip it — and pass `peer-opinions=off` through to the cycle when given.
Skipping is the exception for throwaway drafts, not the default.

## Output expectations

The resulting task files should read like strong engineering briefs, not reminders.
An implementer should be able to begin meaningful work after reading one task file and the documents it directly references.

Any new code should pass build.
