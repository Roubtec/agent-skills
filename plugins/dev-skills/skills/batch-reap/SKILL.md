---
name: batch-reap
description: Delivered tasks need to be found in repo history, since a given point or since the last task sweep, and handed to `reap-tasks` for verification and archival. Trigger when the user wants to align the task inventory with the current state of the codebase, batch-reap, or reap everything delivered since some commit, branch, tag, or merge. Not for reaping a list of tasks the user already names — invoke `reap-tasks` with it directly.
---

# batch-reap

Find the point in repo history to start reaping from, derive the task numbers delivered since then, prepare the branch the reap commits on, then hand the list to `reap-tasks`.

**Arguments:** `[a commit SHA, branch or tag name, merged PR number, or any clear indication of the point in repo history to start reaping from] [hands-off] [push] [pr]` — all optional, see *Automatic candidate identification*, *Hands-off mode*, and *Triggering the reap* for the two that publish.

Explicit Claude Code invocation uses `/dev-skills:batch-reap`; natural-language equivalents are fine.

## Assumptions and conventions

The point of this skill is to spare the user from identifying each reapable task by hand: it prepares the candidate list from repo history and feeds it to `reap-tasks`, which validates and archives each task in depth.
Preflight therefore need not reason hard about whether a task was fully delivered — include a task when unsure.

`reap-tasks` ships beside this skill in the same plugin and is invoked as `/dev-skills:reap-tasks` with a mixed list of task numbers, task-file paths, and globs.

The skill fits a repository that runs its task specs the way these skills do:

- Task specs live in the repository's task folder (`tasks/` below), and a reaped task moves into the `done/` subfolder beside it.
- A task number is the repository's documented numbering unit; where none is documented, it is three or more digits plus an optional lowercase letter suffix (`066`, `071b`), as `write-tasks` allocates it.
- A branch that implements a task carries the task's number in its name (`task/066-…`, `task/071b-…`), and a branch that implements several carries each of them.
- PRs land as merge commits, so a merge commit's subject (`Merge pull request #N from <owner>/task/066-…`) names the delivered task. The owner part changes with a fork or an organization move, so read the branch part only.

`main` below stands for the repository's default branch.

`task-sweep` is the recurring branch that collects non-code task-management changes: new task files, spec edits, archival and promotion file moves.
A sweep PR is rebased onto `main` before it merges, and `origin/task-sweep` is deleted once it has, so the next sweep cuts a fresh incarnation.
Where the repository documents another name for that branch, read it wherever this skill says `task-sweep`.

### Caveats

Leave a task number out when any of the following is easy to see:

1. A branch names a task number it brings in fresh: its merge adds the namesake task file under `tasks/` and delivers nothing. Not a candidate unless a later merge delivered that task.
2. A task may span several branches to keep review scope small, each shard citing the same number. If not all shards look merged yet, leave the task out; `reap-tasks` catches this too when it is not obvious.
3. (Unusual but possible:) a branch delivers a task, the task gets archived, and a later branch brings follow-up fixes citing the archived number. Its file already sits in `tasks/done/`, so drop it.
4. Not every merged branch is based on a task spec, and that is expected (`fix/…`, `docs/…`, the odd one-off). Ignore those unless the merge clearly delivered a task.

Whatever the cause, drop every number whose task file already sits in `tasks/done/`: `reap-tasks` never re-verifies a done task, and in an interactive run each one costs the user a confirmation prompt.

## Candidate identification from a point in repo history

Fetch first (`git fetch --prune origin`) so the scan sees the current `origin/main`, and so the deleted `origin/task-sweep` of a sweep that already merged does not linger locally and pass for an open one.
Resolve the user's starting point to a commit; confirm with the user when it reads two ways.

List the merges into `main` since that point and pull the task numbers from their subjects:

```sh
git log --merges --first-parent --format='%h %s' <start>..origin/main
```

`--first-parent` keeps the scan to merges into `main`; without it, every merge of `main` into a feature branch shows up too.
Apply the caveats above to the result.

A repository that squash- or rebase-merges leaves no branch name in its history, so read the branch names from the merged PRs instead: `gh pr list --state merged --base main --search 'merged:>=<the start commit's committer date>' --json number,headRefName,mergedAt --limit 200`, keeping the PRs merged after the starting point and raising the limit when the listing fills it.

## Automatic candidate identification

With no starting point supplied, scan from the penultimate merge of `task-sweep` into `main` (the same `git log` as above over `origin/main`, filtered to subjects ending in `/task-sweep`, which matches whichever owner the head came from; or, in a squash- or rebase-merging repository, the penultimate merged PR whose `headRefName` is `task-sweep`).
The most recent sweep merge is not a safe start: a sweep PR is often opened early, and tasks delivered while it waited, before it was rebased and merged, would be missed.
Sweep incarnations are assumed never to cross in merge history.
The `tasks/done/` filter above then removes whatever the last sweep already archived.

Confirm with the user if there is any ambiguity.

## Preparing the branch

An empty candidate list ends the run here: report that nothing delivered since the starting point is left to reap, and stop without touching a branch or publishing one, whatever `push` or `pr` asked for.
`reap-tasks` invoked with no argument sweeps the whole active task inventory, so an empty list must never reach the handoff.

`reap-tasks` commits on the currently checked-out branch and verifies against the checked-out tree, so the sweep branch has to be checked out and current before the handoff.

- If `origin/task-sweep` exists, check out a local `task-sweep` that carries everything on it — a new tracking branch, or an existing local one brought up with `git merge --ff-only origin/task-sweep`, which keeps unpushed local commits and refuses a diverged branch — and only then rebase it onto `origin/main`. A stale sweep branch verifies stale code and may lack task files that landed on `main` after it was cut, and one that lacks what another session pushed overwrites that work at the next push. Stop and ask if the local branch has diverged from `origin/task-sweep` or the rebase conflicts.
  The push will need `--force-with-lease=task-sweep:<the origin/task-sweep tip this run built on>`: pinned to that tip, the push is refused when anything landed on the remote branch in the meantime, which a bare lease no longer notices once a later fetch has moved the tracking ref.
  Tell the user so, or, where this run was given `push` or `pr`, record that tip for the handoff.
- If it does not exist, ask the user where to commit the reap, offering to cut a new `task-sweep` off `origin/main`, and check out the result.

Those cases are the happy path.
Whatever else the branches turn up — a local `task-sweep` left over from a merged incarnation, uncommitted changes in the checkout — is the user's call: ask, and never reset, delete, or force a branch to get past it.

## Hands-off mode

Interactive is the default, and the expected way to run this skill.
When the user passes `hands-off`, or the invoking runtime cannot accept mid-run input, nothing above may wait on the user: take the earlier of two plausible starting points (the `tasks/done/` filter absorbs the overlap), cut a new `task-sweep` off `origin/main` without asking when none exists locally or on the remote, and wherever preparing the branch would stop and ask — a diverged local branch, a rebase conflict (abort the rebase first), anything unnamed — stop with a report instead of resolving it.
Carry every such decision into the summary, and pass the mode through to `reap-tasks`, which has a hands-off policy of its own.

## Triggering the reap

Emit the prepared candidate list to the user for information and transparency.

Invoke `/dev-skills:reap-tasks` with the candidate list (task numbers or task-file paths) as its argument, passing `hands-off` through when this run is hands-off.
Pass `push` or `pr` through too when this run was given one, together with the `origin/task-sweep` tip *Preparing the branch* recorded where the branch was built on one, which is the lease `reap-tasks` pushes with.
`reap-tasks` may reach out to the user for answers or confirmations, so hand off to it interactively (unless this run is hands-off).

The job of `batch-reap` is done once `reap-tasks` has been triggered.
Without `push` or `pr`, both skills stop at the commit, and pushing the sweep branch and opening or updating its PR stays with the user; with either, that is `reap-tasks`' *Publishing the result*.
