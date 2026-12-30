# A Repository of Agent Skills

Roubtec's shared agent skills, distributed as a [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugin-marketplaces). This repo is the single home for every skill flavor; each AI harness consumes it through its own channel.

## Layout

```text
.claude-plugin/marketplace.json   # the marketplace manifest (marketplace name: roubtec — "agent-skills" is CLI-reserved for anthropics repos)
plugins/
  dev-skills/                     # Claude Code plugin: software development workflow skills
    .claude-plugin/plugin.json
    bin/gh-review-threads          # hardened review-thread helper added to the plugin PATH
    bin/dc-enter                   # makes a disposable clone to verify claims in, printing only its path
    bin/dc-remove                  # drops one, and can reach nothing else
    bin/address-review-pr-branch   # a name on PATH for skills/address-review/pr-branch.sh, for workflow agents
    bin/address-review-record      # the same for skills/address-review/record.sh
    bin/address-review-ping        # the same for skills/address-review/ping.sh
    bin/address-review-reviews     # the same for skills/address-review/reviews.sh
    bin/address-review-publish     # the same for skills/address-review/publish.sh
    bin/review-cycle-peer          # the same for skills/review-cycle/peer.sh
    bin/review-cycle-rebase-facts  # the same for skills/review-cycle/rebase-facts.sh
    bin/review-cycle-perturb       # the same for skills/review-cycle/perturb.sh
    bin/address-tasks-overlap      # the same for skills/address-tasks/overlap.sh
    bin/write-tasks-task-numbers   # the same for skills/write-tasks/task-numbers.sh
    bin/write-tasks-task-citations # the same for skills/write-tasks/task-citations.sh
    skills/<name>/SKILL.md
    workflows/wf-*.js              # Claude dynamic workflows
codex/
  dev-skills/                     # Codex flavors of the same skills (SKILL.md + agents/openai.yaml)
    skills/<name>/...
scripts/
  lib/logical-lines.mjs                 # shared Markdown paragraph-rejoining reader for the suites that pin skill prose by its words rather than its wrapping
  test-gh-review-threads.sh             # hermetic contract coverage for the review-thread helper
  test-dc-helpers.sh                    # hermetic contract coverage for the disposable-clone helpers
  test-prune-branches.sh                # hermetic coverage for the prune-branches helper
  test-address-review-pr-branch.sh      # hermetic coverage for the address-review branch helper (head, reconcile, base pin, publication push) and its `bin/` shim
  test-rebase-stack.sh                  # hermetic coverage for the rebase-stack helper (preflight and its sweep, detect, segments, qualify, snapshot, verify, restore)
  test-merge-train.sh                   # hermetic coverage for the merge-train helper (check, survey, forecast, rebase, push, merge, the watch and its state file)
  test-address-review-ci.sh             # hermetic coverage for the address-review CI helper (failing lanes of a PR head or a commit, a failed job's log, re-run)
  test-address-tasks-overlap.sh         # hermetic coverage for the address-tasks overlap helper (trial merges of every pair of delivered branches and of each into the base) and its `bin/` shim, and for the added-files helper beside it (paths and basenames more than one branch adds)
  test-address-tasks-bootstrap.sh       # hermetic coverage for the address-tasks bootstrap helper (the worktree base, its ignore rule from a primary checkout, a subdirectory and a linked worktree, the `wt-bootstrap` and plain-git paths, every stop) and its `bin/` shim
  test-address-reviews-targets.sh       # hermetic coverage for the address-reviews targets helper (entry pairing, the stack and its parent-first order, target pinning, the re-pin)
  test-write-tasks-task-numbers.sh      # hermetic coverage for the write-tasks task-number helper (a branch's claims against the base and every open PR head, relocation pairing, the allocator's inventory, the sweep's duplicates, the open PRs that change a named task file), and for the citation helper beside it (the backticked paths and identifiers a task cites that a commit's tree lacks)
  test-review-cycle-peer.sh             # hermetic coverage for the review-cycle peer helper (roster, preflight, prompt and evidence, both launch paths, every outcome, teardown) and its `bin/` shim
  test-review-cycle-rebase-facts.sh     # hermetic coverage for the review-cycle rebase-facts helper (the no-op proof, the stale parent tip, shared paths, the patch-identical replay that carries a verdict) and its `bin/` shim
  test-review-cycle-perturb.sh          # hermetic coverage for the review-cycle perturbation helper (every outcome, the refusals, a command stopped by a timeout or a signal or leaving a process behind, a file that cannot be put back, a second control at once and one that was killed, the lock's other states, a lock or a copy taken from under a running control) and its `bin/` shim
  test-address-review-ping.sh           # hermetic coverage for the address-review ping helper (comment pings, the Copilot request and its timeline confirmation) and its `bin/` shim
  test-address-review-reviews.sh        # hermetic coverage for the address-review review-listing helper (the listing, the suppressed-comment block in each shape and unrecognised, the scope check, paging, the comparison with a head) and its `bin/` shim
  test-address-review-record.sh         # hermetic coverage for the address-review disposition-record helper (find, render, post, spend)
  test-address-review-publish.sh        # hermetic coverage for the address-review publication helper (thread replies, resolves, the Summary comment, the re-run that repeats nothing, the thread that is not this PR's) and its `bin/` shim
  test-declare-shadows-probe.sh         # hermetic coverage for the read-only probe behind declare-shadows and enable-worktrees (the override test, malformed lists, candidates and their guard, mount health, and that nothing is written)
  test-checkout-cleanliness-report.mjs  # regression coverage for the batch workflow's checkout report
  test-review-cycle-retirement.mjs      # behavior coverage for the review cycle's claim lifecycles, terminal gates, and packet measurement
  test-storage-probe-target.mjs         # regression coverage for the batch workflow's df-probe targeting and throttle retention
  test-collision-discovery.mjs          # behavior coverage for the batch workflow's discovery-stage collision partition
  test-collision-dispatch.mjs           # behavior coverage for the batch workflow's pre-PR collision dispatch
  test-subagent-destroy-boundary.mjs    # asserts the destroy boundary and the output-destination rule over every rendered subagent brief, guards the destination rule where it ships as skill prose and the disposable-clone bullet in the subagent-boundary.md file beside each brief, and holds that file to byte-identical copies each brief names
  test-unreviewed-close-carriage.mjs    # asserts each consumer carries a cycle that concluded with no fresh reviewer through to the maintainer
  test-address-review-reconcile.mjs     # behavior coverage for the review-addressing workflow's reconciliation and location gates, delegated rebase points, publication guard, and disposition record
  test-skill-worktree-base-exclude.mjs  # asserts the skill steps and workflow briefs that make the worktree base ignored do it through the bootstrap helper and state no recipe of their own
  test-identify-tasks-contract.mjs      # pins the shared task-pointer packet, consumer policies, mirror parity, and workflow hands-off exclusions
  test-skill-mirror-parity.mjs          # asserts the two skill mirrors agree in structure — skill presence, heading sequence, per-section list-item counts — with legitimate deltas pinned in skill-mirror-parity-allowlist.json
  skill-mirror-parity-allowlist.json    # the pinned structural deltas the parity suite excuses, one harness reason each
  test-skill-bundled-files.mjs          # asserts every file a skill ships beside its SKILL.md is mirrored, committed with the right mode, named by the skill, and that every file a skill or workflow names exists; and that no Claude-mirror SKILL.md holds a positional argument placeholder
  test-batch-overlap.mjs                # behavior coverage for the batch workflow's end-of-batch overlap report: mergeable predicate, merge order, the deputy's brief, the output parser (fed the real overlap.sh), and the never-clean-on-failure control flow
  check-bash32-syntax.sh                # `bash -n` on every bundled helper and `bin/` shim under the bash that runs it; CI runs it in the `bash:3.2` image
  verify-014-peer-strength-pin.md       # harness-neutral prompt: observe the peer step's pinned review strength (task 014)
  verify-015-peer-review-run.md         # harness-neutral prompt: exercise the peer-review-run primary launch, its reviewFile relay, the stub-helper degradation route, strength, and evidence (tasks 015, 050)
```

### `plugins/`

Holds the Claude Code plugins. Each subdirectory is one independently installable plugin, and a new domain gets a sibling directory here plus an entry in `marketplace.json`.

`dev-skills` carries the cross-repo software development skills, two of which the others build on: `review-cycle`, the canonical fix → fresh-eyes review → best-effort cross-harness peer review → fix protocol, and `identify-tasks`, the shared task-number/path/glob resolver. Its `bin/` executables are on the Bash tool's PATH while the plugin is enabled, and its `workflows/` are Claude dynamic workflows.

### `plugins/dev-skills/bin/dc-enter` and `dc-remove`

These give empirical verification somewhere safe to happen. `dc-enter <slug> [<ref>]` prints the absolute path of a disposable clone of the invoking repository, and `dc-remove <slug>` drops it however wrecked it is while being unable to reach anything it did not create.

It is a real clone, so deleting refs, committing, rewriting history, or running `gc` inside it cannot reach the repository you are working in. A worktree is not a substitute: it isolates the working tree but shares `.git`, so `branch -f`, `reset`, `update-ref`, and `gc` all reach every sibling worktree.

The only thing `dc-enter` writes to stdout is that path, so `DC="$(dc-enter probe)"` yields either a usable path or an empty string plus a non-zero status — guard it with `[ -n "$DC" ] && [ -d "$DC/.git" ] || exit 1` before using it. Clear `GIT_DIR` and its relatives in your own shell first as well: they override `git -C`, and the helper can only drop them from its own process.

A slug that already has a clone is refused rather than reused, because concurrent sibling subagents derive the same path; `dc-remove <slug>` frees it, and `dc-enter --replace <slug>` re-derives it pristine.

A clone's location is derived from the clone root, the agent name and the invoking worktree, and a worktree plus an agent name is one scope, so `dc-remove <slug>` reaches it directly only from the scope that made it. Run from any other scope it looks for the slug in the rest of the scopes under the same root, and removes a clone it finds only when that is the single clone of the slug there and its marker names one of the repository's registered worktrees as its source. Any other clone of the slug it finds is named and left alone with a non-zero exit, so "nothing to remove" with exit 0 means no clone of that slug exists under the root it names — the one thing it cannot see is a clone made under a different root. Removing on a single match means an unconditional `dc-remove <slug>` (a cleanup trap, or removing the slug before a `dc-enter`) acts on the slug under the root rather than on the caller's own clone: a caller with no clone in its own scope removes the one another scope holds under the same slug, even one `dc-enter` is still creating.

`DC_ROOT` is the placement interface: a container image or a caller that wants the clones somewhere particular says so by setting it. The root is `$DC_ROOT` when that is set, else `$TMPDIR` when that is set, else `/tmp`, and it must be an absolute, newline-free path. Because the default root is a directory every account on the machine can walk into, the directories `dc-enter` creates there are made `0700` rather than left to the umask: the clone is a copy of the invoking repository and keeps its privacy.

`dc-enter` also refuses rather than handing back a clone whose isolation the surrounding environment would weaken — one whose caller-side git configuration defines a remote or a push destination outside the clone, where no local write can remove it — and refuses a **partial clone** it cannot copy faithfully. A **shallow** source is bounded rather than refused, so its clone cannot answer "was this unreferenced object still there?". Each of those refusals names the configuration it decided by.

Why each of those is drawn where it is, and what bounds it, is documented in the helper's own header comment in `plugins/dev-skills/bin/dc-enter`; `scripts/test-dc-helpers.sh` pins the behavior.

### Helpers bundled inside a skill

A skill whose procedure is deterministic ships it as a script in its own folder and calls it by path, so the script arrives, updates, and is removed with the skill on every install route: Claude's plugin, powbox's seeding of either mirror, or a hand copy of the folder. Nothing has to be on `PATH`.

A workflow agent holds a brief rather than a skill folder, so where a workflow needs one of these scripts the plugin's `bin/` carries a small shim that runs the copy beside it: Claude's plugin runtime puts that directory on the Bash tool's PATH, nothing is installed on the user's machine, and the Codex tree, which has no workflows, needs none. One shim per line, so that adding one touches one line:

- `address-review-pr-branch`
- `address-review-record`
- `address-review-ping`
- `address-review-reviews`
- `address-review-publish`
- `address-review-ci`
- `address-tasks-overlap`
- `address-tasks-bootstrap`
- `write-tasks-task-numbers`
- `write-tasks-task-citations`
- `review-cycle-peer`
- `review-cycle-rebase-facts`
- `review-cycle-perturb`

The scripts, likewise one per line:

- `prune-branches/prune-branches.sh` is the first; the brief keeps only what needs judgement (reading the user's guidance, the confirmation, relaying the report).
- `address-review/pr-branch.sh` carries that skill's branch mechanics: the clean-and-idle check, reconciling the branch with the PR head, pinning a review base, and the publication push with its read-back; `address-reviews` runs its `check` command from the orchestrator's tree and reaches `head` and `pin-base` through its own `targets.sh`, and `wf-address-review.js` publishes through its `push`.
- `address-review/record.sh` words the disposition record's header for each publish state and makes its one write: finding a prior record by its marker, writing over the run's own, or spending the one it replayed.
- `address-review/ci.sh` reads the status rollup of a PR's head, or of a commit, into failing lanes with their identities, reads a failed job's own log up to its last error line (available as soon as that job has finished, with escape sequences removed), and re-runs a completed run's failed jobs unless its branch has moved past the run's commit, taking the repository and the run from the lane's own URL.
- `address-review/ping.sh` summons the next review round, one reviewer per action: a dedicated `@codex review` or `@claude review` comment, and for Copilot a reviewer request that it confirms from the PR's timeline by the id of an event that was not there before.
- `address-review/reviews.sh` lists a PR's submitted reviews for the gather, each with its author, the commit it was written against, the inline comments it authored, the top-level comments that cite it, and the entries of a suppressed-comment block in its body, and with `--head` says whether each entry's file changed since the review's commit; like the thread fetcher it pages by hand and lists nothing where an object belongs to another pull request.
- `address-review/publish.sh` makes a publication's other PR writes from a dispositions file and a Summary file: one reply per triaged thread, the resolve where the line asks for one, then the Summary comment; it takes the threads from `gh-review-threads.sh` beside it and refuses, before any write, a thread id that list does not hold, and it posts no reply or Summary that is already there, so a run that stopped part-way is finished by running it again.
- `address-review/gh-review-threads.sh` is a byte-identical copy of `bin/gh-review-threads`, there so the skill has the scope-checked thread fetcher on every install route and carries no hand-run query; the `bin/` file stays the original because powbox bakes it by copying that one file.
- `rebase-stack/stack.sh` does that skill's ref arithmetic: the preflight, chain detection by the effective frontier, splitting a chain into runs, deciding whether a run may be replayed once with `--update-refs`, the pre-rebase snapshots, the post-replay verification, and the guarded restore; the rebases themselves, and every conflict, stay with the agent.
- `address-tasks/overlap.sh` forecasts how a batch's delivered branches will meet, by trial-merging each into the base and every pair with `git merge-tree`, touching no ref, index or working tree; it is the default end of a batch in the skill and the workflow, and the skill's full local review stack is built only on request.
- `address-tasks/added-files.sh` is that skill's pre-PR scan: which newly added paths and basenames more than one of the named branches holds, each branch read against its own base; what counts as a collision stays with the orchestrator, and the workflow's guard brief lists each branch's additions itself, so it has no shim.
- `address-tasks/bootstrap.sh` is the session bootstrap `address-tasks` and `address-reviews` open with: it settles the worktree base, makes it ignored in the repo-local exclude file, prunes stale worktree state, probes push access and measures free space, through powbox's `wt-bootstrap` where that is on PATH (which establishes no ignore rule) and through plain git where it is not, which reports a host-shared filesystem under the base rather than refusing it and enforces none of the powbox layout the helper checks; its `ignore` command is the ignore rule alone, which `address-review` and `wf-address-review.js` run before attaching one worktree, and `wf-address-tasks.js` runs the whole of it with `--require-helper`.
- `address-reviews/targets.sh` plans a review batch in one call: it reads each entry's PR, pairs a branch entry to its one open PR, fetches each head, finds the stack and a parent-first order, and pins every rebase target to an exact commit (the entry's own base, a target the request named, resolved once in the orchestrator's checkout, or its parent), with `repin` reading a default target again before each rebase; it calls `address-review`'s `pr-branch.sh` (`head`, `pin-base`) from the folder beside its own.
- `write-tasks/task-numbers.sh` reads which task numbers a branch newly claims and who else holds them (the fetched base's whole task tree, and what every open PR head adds), which is the batch skills' pre-PR guard, lists every number standing in the working tree and on open heads for the allocator, and names every file whose full number stands twice in the working tree, without a remote read, for the `reap-tasks` sweep; its `touching` command lists every open PR whose own changes reach a named task file, read against where the head left its own base, which the batch skills run before dispatch; it matches the remote through `address-review`'s `pr-branch.sh`, and the rules for a collision or an incomplete scan sit in `task-number-guard.md` beside it, read only then.
- `write-tasks/task-citations.sh` lists the paths and identifiers a task file cites in backticks that resolve nowhere in the tree of a named commit, by the recognition rules its header states; `write-tasks` runs it on what it drafted and the batch skills on the tasks they are about to dispatch, and it reports without deciding, since a task names files it asks for.
- `merge-train/train.sh` reads a PR's standing for the train (open, on the default branch, review items, the rollup, a lane of the last full run that this head's finished workflow runs did not bring, comments since the last look), surveys a list of PRs for stacks and shared files, forecasts which of them would conflict with each other or with the default branch before any merges, rebases a PR onto the default branch's freshly fetched tip with the files that landed since it forked, and merges on an exact head after checking all of that again; its `watch` is the train's long-running half, one bounded command that polls the entries of a list file the orchestrator edits, prints a line only when an entry's outcome changes, and keeps the train's memory (heads, outcomes, the lanes of each full green run, merges with their basis, notes) in an append-only state file the caller names; it calls `address-review`'s `pr-branch.sh` and `ci.sh` and `address-tasks`' `overlap.sh` from the folders beside its own rather than carry a second copy of the reconcile, the leased push, the rollup reading or the trial merges.
- `review-cycle/peer.sh` is the peer review's mechanics for any harness, the provider being an argument: the once-per-run roster, which answers the peers of a run as every provider in the script's one table except the harness running the cycle (named by `--self`, else read from the script's own process ancestry, since the environment is inherited and cannot say), each with its preflight answer and what a launch of it has to be told; the prompt file built from `peer-brief.md` and the facts file it is handed, the launch through powbox's `peer-review-run` where that is on PATH and a detached direct launch of the provider where it is not or, for `muse`, predates it (`agy`, Google's Antigravity CLI and an experimental peer, is never launched directly and is `unavailable` there), that launch's deadline and its teardown by a PID whose start time is checked before every signal, and one outcome vocabulary whichever path ran; a provider it cannot prove dead is its one stop. `--base` names the review's base for every provider, and the table decides whether the diff is embedded in the prompt, for a provider whose read-only tools cannot run git, or only measured. It also fits the attempt budget to the size of the review, the prompt plus the diff it measures where the prompt does not embed one (one long attempt above a threshold its header states and explains), takes the review's effort as an argument, says whether a passing review named what it checked, and keeps a record per attempt that `peer.sh record` reads by round, which tells a launch that returned nothing from one never made.
- `review-cycle/rebase-facts.sh` answers a rebase point from objects alone, for every skill that delegates one: `before` says whether the point is a no-op, how many commits would replay, whether a merge is in range, whether a stacked child's recorded parent tip is its ancestor, and which files changed on both sides; `after` says whether a replay was patch-identical over disjoint paths, which is what carries a review verdict across it.
- `review-cycle/perturb.sh` runs one control a Fixer or Reviewer has already decided to run, and is no gate of its own: it changes one committed file by one exact string, runs a command that is expected to fail, and puts the file back from a copy of its own, never through git; it tells a change that did not apply, a command that passed anyway and one that could not run apart from the failure the control was run to see, stops what the command left running before the file goes back, and refuses a file that differs from its commit; a signal is ignored while it makes its checks and, once they are done, from just before the write on, stops the command where it has started and is answered `interrupted` with the file as it was; one control runs in a repository at a time, the lock being a `perturb.lock` symbolic link in the git directory to the control's own directory there, made only once that directory is complete, so a second control never waits and never judges a lock half made: it is refused as locked with the facts the lock records (its holder, whether a process with that number is running here, where the prior bytes are) and told what is safe in each case, never simply to remove it; a control puts its file back from its own copy whatever became of the lock, and one whose copy was removed leaves the file as it stands, never empty, and says so.
- `declare-shadows/probe.sh` gathers, in one read-only call, the facts that skill and `enable-worktrees` decide on, and `enable-worktrees` runs it from the folder beside its own: whether a `.powbox.local.yml` override replaces the committed shadow list, by powbox's own two-part test; a `shadow:` value that is not a list of paths, which stops the run; each ignored directory and each declared path as a literal candidate, with whether a committed rule ignores it, whether anything in it is tracked, the first ownership check it fails, and what is mounted on or under it; and for the three worktree roots, where each is declared, ignored and tracked and whether its mount is healthy. It writes no file, not even a temporary one, and never calls `shadow-refresh.sh` or `wt-bootstrap`; what to shadow, what to write and what to tell the user stay in the two briefs.

The same folder can carry prose that only a subagent reads, so the orchestrator does not hold it in context:

- `subagent-boundary.md` in each skill that spawns one
- `review-cycle/rebase-brief.md`, which is how the delegated rebase step is carried out and which the rebaser is told to read in full
- `review-cycle/fixer-brief.md`, `reviewer-brief.md` and `peer-brief.md`, which hold each review role's own rules

A Fixer or Reviewer is told to read its brief, and the peer's is copied into its prompt file by `peer.sh`.

A skill also keeps there the rules only some of its runs need, so the rest do not carry them, each of which `SKILL.md` sends a run to read in full when its case arises:

- `address-review/disposition-record.md` (posting, replaying and spending the durable disposition record)
- `address-review/misfired-findings.md` (findings a bot posted outside its threads)
- `address-tasks/review-stack.md` (the local review stack, read only when a batch is asked for one)
- `address-reviews/rebase-arguments.md` (a named rebase target, `no-rebase` and an entry kept out of rebasing, read only by a batch whose invocation carries one)
- `review-cycle/later-rounds.md` (relaying findings, re-review ranges, stalls and the round cap, read once a first round has not ended the cycle)
- `review-cycle/open-questions.md` (the open-question format, id checks and retirement, read once a cycle holds a question)
- `review-cycle/delegating-a-rebase.md` (the caller's half of the delegated rebase step, read when a rebase is about to be delegated)
- `rebase-stack/conflict-handling.md` (classifying and resolving a conflict, read the first time a rebase stops on one)
- `rebase-stack/delegated-unattended-mode.md` (what a run another skill invoked without a user does instead of asking, read only by such a run)

A role brief is shared across skills the same way: `address-tasks` and `address-tasks-serialized` send their implementers and reviewers to `review-cycle`'s `fixer-brief.md` and `reviewer-brief.md` in the folder beside their own, and add only their own facts to the prompt.

Such a script targets bash 3.2 and needs nothing beyond `git`, using `gh` and the powbox helpers only when present (`peer.sh` also needs `jq`, as `peer-review-run` does). That each one passes `bash -n` under bash 3.2 is what `scripts/check-bash32-syntax.sh` checks, in CI inside the `bash:3.2` image. Each mirror carries its own copy, held byte-identical by the script's test.

### `codex/`

Mirrors the plugin tree with the Codex CLI flavors of the same skills. The two flavors share most of their text but diverge deliberately where harness capabilities differ, so a verbiage change is one PR touching both files side by side; each Codex skill includes its `agents/openai.yaml` UI metadata.

This tree is *not* installed by Claude's plugin runtime — powbox refreshes it onto the Codex config volume at container start from the same marketplace clone. It carries no `bin/` and no runtime puts one on a Codex session's PATH, so that session gets the disposable-clone helpers from the container image or not at all. Powbox bakes `dc-enter` and `dc-remove` from this repository's `plugins/dev-skills/bin/` into `/usr/local/bin`, alongside `gh-review-threads` and through the same pipe, so a session on a current powbox image has them already.

A session off powbox, or on an image built before that bake, installs them itself: `mkdir -p ~/.local/bin && install -m 755 plugins/dev-skills/bin/dc-enter plugins/dev-skills/bin/dc-remove ~/.local/bin/`. The `mkdir` is not decoration — `install`'s multiple-source form copies into an *existing* directory, so on a fresh account without `~/.local/bin` the command alone fails and leaves neither helper installed. That install step is the remedy the precondition under Consumers names.

## Installing (Claude Code Users)

```sh
claude plugin marketplace add Roubtec/agent-skills
claude plugin install dev-skills@roubtec
```

Or from within Claude Code: `/plugin` → search for the `roubtec` marketplace. Skills and workflows then appear namespaced, e.g. `/dev-skills:address-review` and `/dev-skills:wf-address-tasks`.

The workflow names changed when ownership moved from powbox's config-volume seed to this plugin: the old bare `/wf-address-review` and `/wf-address-tasks` commands are now `/dev-skills:wf-address-review` and `/dev-skills:wf-address-tasks`. Existing seeded copies continue to answer the old names until powbox's `agent-update-skills --prune` retires them.

Repos that use these skills carry a pointer in `.claude/settings.json` so collaborators are prompted to install on first trust:

```json
{
  "extraKnownMarketplaces": {
    "roubtec": {
      "source": { "source": "github", "repo": "Roubtec/agent-skills" }
    }
  },
  "enabledPlugins": {
    "dev-skills@roubtec": true
  }
}
```

## Updates & releases

Merging to `main` **is** the release: the plugin manifests intentionally carry no `version` field, so Claude Code versions installs by git commit SHA and every merged commit is picked up as an update. Only curated (PR → review → merge) changes propagate.

To stay current, either enable auto-update for this marketplace (`/plugin` → Marketplaces → `roubtec` → Enable auto-update; updates apply at session start) or refresh manually:

```sh
claude plugin marketplace update roubtec
```

## Safety posture

The safety helpers these skills drive — the `wt-*` worktree helpers, the `dc-enter`/`dc-remove` disposable clones, and the isolation rules the batch skills impose — exist to contain accidents, not attackers. The failure they are built against is a typo or a model hallucination irreversibly losing or clobbering work. A git remote is the real backstop there: work that has been pushed survives nearly anything a local mistake can do, which is why these skills commit and push rather than trusting a working tree. The helpers are the local guardrail beside it, keeping a mistake inside the worktree that made it.

That makes them a quasi-sandbox for parallel agent work under happy-path conditions: best effort, low walls, deliberately. A skill in this repo is Markdown that someone installed on purpose, run by an agent that is itself trying to deliver a good result. It is a collaborative setting driven by a shared goal, not an adversarial one, and treating it as adversarial buys very little at a steep price in complexity.

So weight a hardening change by whether an accident can reach it. A divergence an ordinary run can hit is worth fixing. One that needs hand-authored git internals no git command ever writes, plus a deliberately adversarial name, is a finger someone had to work hard to bump — record it and move on rather than spending a review round on it. Where a fix is warranted, prefer the one that deletes complexity over the one that adds a case: letting git answer a question beats reimplementing git's answer carefully. A guarantee small enough to state exactly is worth more than a broad one hedged into uselessness.

This weights hardening findings; it is not licence to wave through defects. A commit landing on the wrong branch, a step reported as done that never ran, a helper claiming a guarantee it does not deliver — those *are* the accidents this posture is about, and they stay findings at full weight however small the diff that fixes them.

The same posture decides when a skill asks before it publishes. New commits on a branch and a new pull request are additive, and can be amended, rejected, closed or deleted afterwards; a rebased branch goes out under a `--force-with-lease` that the skill either pins to the remote commit it built on or pairs with `--force-if-includes`, and each refuses a push that would overwrite work the local branch has not seen. So once work has been decided and has passed the review its skill requires, a skill publishes it and reports what it published rather than closing on a confirmation question, and it asks about what the decision did not cover: a merge, a push to the default branch, deleting a branch or ref, and how to reconcile a remote branch the lease refused to overwrite, which a bare `--force` never answers. A skill whose contract is that it never pushes is not asking a question, and stays as it is.

We are in the business of making a hammer, not of making sure the hammer cannot bump a finger belonging to someone trying very hard to bump it.

## Contributing

Changes land through PRs, and every merge is a real merge commit: the repo enables merge commits only, with both *Squash and merge* and *Rebase and merge* disabled, so each branch's commits survive intact. What the repo does *not* enforce is that a PR be up to date with the latest `main` before merging, so we rebase each PR onto `main` ourselves and then merge — that convention, not a setting, is what keeps the history linear and each branch's commits readable in order.

Open PRs ready for review rather than as drafts. Agents in particular tend to open drafts conservatively, and here a draft only withholds the automated review round the PR would otherwise trigger; mark one as draft when withholding is the actual intent, not by default.

Open a PR against the ref its branch actually builds on, which for a stacked branch is its parent, not `main`. The base decides what diff the PR shows, so a dependent PR opened against `main` presents its parent's commits as its own work and collects the review comments its parent's PR should have had — and misdirected review is expensive, because the fixes it earns then land on the wrong branch. Assert it rather than assuming it: after `gh pr create` returns, read back the PR it printed (`gh pr view <pr-url> --json baseRefName`) and require the base you intended; on a mismatch repair it with `gh pr edit <pr-url> --base <intended-base>` and say which PR was repaired and from what, rather than fixing it silently.

Read the pre-merge check rollup by `__typename`, and test for the terminal values positively. In `gh pr view <PR#> --json headRefOid,statusCheckRollup`, a `CheckRun` has settled once its `.status` is `COMPLETED`, and its verdict is `.conclusion`; a `StatusContext` has settled once its `.state` is `SUCCESS`, `FAILURE`, or `ERROR`, and its verdict is that same `.state`. Naming the terminal values is what makes the poll correct: an in-progress `CheckRun` reports `conclusion: ""` rather than null, so a jq `//` fallback never fires, and a `StatusContext` carries no `status` field at all, so excluding `PENDING` alone wrongly settles an `EXPECTED` context — required, not yet reported. Bound the wait with an overall timeout and name whatever is still unsettled when it expires, and keep the `headRefOid` the rollup described — the merge below pins to it.

Settled is not green, so test the verdicts positively in the same spirit: merge only once every `CheckRun` conclusion is `SUCCESS`, `NEUTRAL`, or `SKIPPED` and every `StatusContext` state is `SUCCESS`, and stop on anything else — a `CheckRun` conclusion of `FAILURE`, `TIMED_OUT`, `CANCELLED`, `ACTION_REQUIRED`, `STARTUP_FAILURE` or `STALE`, and a `StatusContext` state of `FAILURE` or `ERROR`, all report as settled, so a poll that only waits for settlement happily lands a known-red head. Nothing downstream re-checks this for you: `--match-head-commit` pins the commit, not its verdicts, and branch protection blocks only the checks it has actually been configured to require.

Merge with `gh pr merge <PR#> --merge --match-head-commit <the polled headRefOid>`, so a head that advanced while you waited on the checks fails the merge instead of landing unchecked — an unpinned merge takes whatever the head is by then, which is not the commit whose rollup you read. Treat deleting the branch as its own step whenever a worktree still has it checked out: `--delete-branch` merges, deletes the remote branch, and only then fails the local delete with "used by worktree", so the non-zero exit says nothing about the merge, which already succeeded. Remove the worktree before merging, or omit the flag and delete the branch yourself afterwards; if you do meet that error, re-read the PR's merge state before retrying anything.

## Markdown formatting

Markdown style is owned by markdownlint: `.markdownlint.jsonc` pins the house rules (asterisk emphasis, compact tables, fenced code blocks), the nested config under each mirror's `skills/` directory relaxes the heading-title rules SKILL.md files deliberately break, and CI runs the same pinned `markdownlint-cli2` over every Markdown file.

The editor is wired to the identical answer: the committed `.vscode/settings.json` makes the markdownlint extension the Markdown formatter and fixes on save, and `.prettierignore` keeps Prettier — whose Markdown style (aligned tables, underscore emphasis) fights the house rules — away from Markdown entirely. So the IDE, the CLI, agents, and CI all produce the same bytes, and saving an already-clean file changes nothing.

Anywhere without the editor extension — agents, terminals, hooks — the same answer is one command, no repo dependencies needed: `npx --yes markdownlint-cli2@0.23.2 --fix "**/*.md"` (drop `--fix` to check without rewriting). The version is pinned to the one CI runs in `tests.yml`, which is also what the extension bundles; when the extension's bundled `markdownlint-cli2` moves on, bump the pin here and in `tests.yml` together — the extension leads, the pin follows. Not every rule is auto-fixable, so a fix pass can still leave violations that need a hand edit; CI names them.

One editor-side trap is worth knowing: VS Code's built-in prompt-file support opens `SKILL.md` (and `*.prompt.md`, `*.instructions.md`, `copilot-instructions.md`, `*.agent.md`, `*.chatmode.md`, and Markdown under `.claude/rules`, `.claude/agents`, `.github/agents`) in a language mode of its own rather than `markdown`, and the markdownlint extension formats only `markdown` documents — so without intervention those files silently get no formatting at all while CI still lints them. The committed `files.associations` in `.vscode/settings.json` pins them back to Markdown; the trade is VS Code's dedicated tooling for those files (frontmatter completions, the status-bar label), not highlighting.

## Focused tests

Each subsection leads with the command and the change that obliges you to run it. What a suite pins, and the measured trade-offs behind how each of its checks is drawn, live in that script's own comments.

### `test-gh-review-threads.sh`

Run `bash scripts/test-gh-review-threads.sh` after any behavior change to `plugins/dev-skills/bin/gh-review-threads`; the hermetic suite stubs `gh` and needs only Bash and `jq`.

### `test-dc-helpers.sh`

Run `bash scripts/test-dc-helpers.sh` after any behavior change to `plugins/dev-skills/bin/dc-enter` or `plugins/dev-skills/bin/dc-remove`; the hermetic suite builds throwaway repositories under one `mktemp -d` root, never touches this repository, and needs only Bash, git, and coreutils.

### `test-prune-branches.sh`

Run `bash scripts/test-prune-branches.sh` after any change to `prune-branches.sh` in either mirror's `prune-branches` skill folder; the hermetic suite builds throwaway origins and clones under one `mktemp -d` root, drives `gh` and `wt-remove` through fakes, and also holds the two mirrors' copies of the helper to the same bytes.

### `test-address-review-pr-branch.sh`

Run `bash scripts/test-address-review-pr-branch.sh` after any change to `pr-branch.sh` in either mirror's `address-review` skill folder or to `bin/address-review-pr-branch`; the hermetic suite builds a throwaway origin and two clones per case under one `mktemp -d` root, answers `gh pr view` from a fake, and also holds the two mirrors' copies of the helper to the same bytes and to the executable bit. `test-address-review-reconcile.mjs` reads the same helper's source where it used to pin the brief's git recipes.

### `test-rebase-stack.sh`

Run `bash scripts/test-rebase-stack.sh` after any change to `stack.sh` in either mirror's `rebase-stack` skill folder; the hermetic suite builds throwaway branch chains under one `mktemp -d` root, answers the helper's one `gh` question from a fake through real `jq`, carries out the replay the helper names with the real `git rebase`, and also holds the two mirrors' copies to the same bytes and to the executable bit.

### `test-merge-train.sh`

Run `bash scripts/test-merge-train.sh` after any change to `train.sh` in either mirror's `merge-train` skill folder, or to `address-review`'s `pr-branch.sh` or `ci.sh` or `address-tasks`' `overlap.sh`, which it calls; the hermetic suite answers every `gh` question from canned JSON run through real `jq` with the helper's own programs, runs the rebase, the push and the conflict forecast (a conflicting pair, a clean one, a PR the default branch already conflicts with, a stacked pair, the PRs it leaves out, a list too short to compare, and that no ref moves but the default branch's remote-tracking one) against throwaway repositories whose remote is a bare repository behind an `insteadOf` rewrite, drives the watch through sequences of outcomes with a `sleep` that returns at once and logs each wait, and also holds the two mirrors' copies to the same bytes and to the executable bit.

### `test-address-review-ci.sh`

Run `bash scripts/test-address-review-ci.sh` after any change to `ci.sh` in either mirror's `address-review` skill folder; the hermetic suite answers the rollup query, the run, its jobs and their logs from canned responses run through the real `jq` with the helper's own `--jq` programs, and also holds the two mirrors' copies to the same bytes and to the executable bit.

### `test-address-reviews-targets.sh`

Run `bash scripts/test-address-reviews-targets.sh` after any change to `targets.sh` in either mirror's `address-reviews` skill folder, or to `head` or `pin-base` in `address-review`'s `pr-branch.sh`, which it calls; the hermetic suite answers `gh` from canned JSON through real `jq`, uses real git against a throwaway bare origin, and covers entry classification and pairing, each per-entry skip, stack detection and order, the three kinds of target, `--no-rebase` and `--except`, the batch stops, and `repin`. `TARGETS_HELPER` points it at another copy of the script.

### `test-review-cycle-peer.sh`

Run `bash scripts/test-review-cycle-peer.sh` after any change to `peer.sh` in either mirror's `review-cycle` skill folder, to `peer-brief.md`, or to `bin/review-cycle-peer`; the hermetic suite puts stub `peer-review-run`, `codex`, `claude`, `muse` and `agy` binaries on a private PATH and covers each preflight answer (`agy`'s usage report among them: spent, partly spent and unreadable; a provider whose result could not be read without `jq`; and a probe that hangs, which is stopped and costs the roster that provider alone, or ends with the script where that is cancelled first), the roster (the harness named by `--self` or found in a fake process ancestry by its command name or its executable's, through `/proc` and through `ps`; a provider to launch, a deferred one, an unusable one and a quietly absent one), `--base` on every provider, the attempt directory the helper makes for itself under `--artifact-root` (never inside the reviewed worktree, never one two runs share), the prompt and the embedded evidence byte for byte, the exact helper call per provider, all six outcomes with their reasons on both launch paths, the one verdict rule read from the review text on both, and on the helper path from the peer's restate reply instead where the helper reports the verdict restated, the proof check, the budget chosen by the size of prompt and diff or forced, the effort argument, the basis field, the per-round record, and the direct launch as real detached processes (the handoff, `pending`, the deadline stop, the one retry), Muse's among them: started where the helper is absent or predates Muse, as one long attempt that names its stronger model, followed by one attempt that names none where Muse refuses that model, and classified from the lines Muse itself prints when a run fails; `agy` is run through the helper and never started by the script, which answers `unavailable` wherever another provider would be launched directly. It sources the helper beside a fake `kill` and a fake `/proc` for what a real process cannot show: a reused PID, a zombie, a malformed handoff, and the provider that survives KILL, which must exit 3; and with no `/proc` at all, for the identity read from `ps` instead, under which a real provider is launched, collected and stopped. `REVIEW_CYCLE_PEER_HELPER` points it at another copy of the script, with `peer-brief.md` beside it. Needs `jq`, `ps` and Linux `/proc`.

### `test-review-cycle-rebase-facts.sh`

Run `bash scripts/test-review-cycle-rebase-facts.sh` after any change to `rebase-facts.sh` in either mirror's `review-cycle` skill folder or to `bin/review-cycle-rebase-facts`; the hermetic suite builds a throwaway repository, checks each forecast against what `git rebase` then does there, and covers an unmoved base, a moved base that is disjoint and one that overlaps, a pure-join merge in range, a stacked child on an unmoved, a grown and a rewritten parent, replays that dropped, altered (if only in its whitespace), reworded or re-authored a commit, a rename on either side, a read that fails, that nothing is written, and every failure and usage exit. `REBASE_FACTS_HELPER` points it at another copy of the script.

### `test-review-cycle-perturb.sh`

Run `bash scripts/test-review-cycle-perturb.sh` after any change to `perturb.sh` in either mirror's `review-cycle` skill folder or to `bin/review-cycle-perturb`; the hermetic suite builds a throwaway repository with an uncommitted edit and an untracked file standing in it, and after every case compares each file's bytes and mode, the index and what git reports with what they were. It covers a command that fails and one that passes with the file changed, a string that is absent or stands twice, strings holding glob characters or spanning lines, every refusal (an unstaged or staged edit, an edit hidden by an assume-unchanged or skip-worktree index flag, an untracked file, a path outside the directory by each route, a symlink, the running script itself, a NUL byte, no repository), a command stopped by `--timeout` or by a signal to the helper together with the process it started, a command that killed itself, one that exits and leaves a process behind to write the file, one that ends with status 126 or 127, a file the command deleted, replaced with a directory or a symlink, or made read-only, where the kept backup is what puts it back, a second control started while one runs, the control after one that was killed outright, a linked worktree, the lock in the other states a second control can find it in (gone or in other hands by the time it is read, left by a process that is gone and kept no copy, recorded under a process number that is now another's, and a directory or a dangling link put at its name by hand), a signal sent during the checks, while the first command of a run is running, as the lock is made or as the last check ends, which is ignored, a lock removed or taken over under a running control, whose file is put back all the same, and a copy or the control's whole directory removed under it, before the change is written or after, where the file must be left as it stood. The checks on a prompt answer after a signal claim only a bounded wait where PID 1 reaps nothing. `PERTURB_HELPER` points it at another copy of the script.

### `test-write-tasks-task-numbers.sh`

Run `bash scripts/test-write-tasks-task-numbers.sh` after any change to `task-numbers.sh` or `task-citations.sh` in either mirror's `write-tasks` skill folder, to either one's `bin/` shim, or to `pin-base` in `address-review`'s `pr-branch.sh`, which it calls; the hermetic suite pushes pull request heads to a throwaway bare origin's `refs/pull/<N>/head`, answers the enumeration from canned JSON run through real `jq` with the helper's own `--jq`, and covers claims and relocation pairing, a base that moved or dropped a task since the fork, stacked and unreadable heads, the enumeration bound, run-local members, another task folder, the allocator's `taken` listing, the sweep's `duplicates` reading of the working tree, which asks GitHub nothing, and task numbers of more than three digits in all three commands; then `touching` (a head that edits, deletes or adds a named task file, one that only inherits it, a base that moved, every incomplete scan), and `task-citations.sh` (what is and is not read as a citation, how a path and an identifier resolve, the ref against the working tree, another task folder, every failure). `TASK_NUMBERS_HELPER` points it at another copy, which must sit beside an `address-review` folder, and `TASK_CITATIONS_HELPER` at another copy of the citation helper.

### `test-address-review-ping.sh`

Run `bash scripts/test-address-review-ping.sh` after any change to `ping.sh` in either mirror's `address-review` skill folder or to `bin/address-review-ping`; the hermetic suite logs every `gh` call a fake receives, answers the timeline from canned JSON run through real `jq` with the helper's own program, and also holds the two mirrors' copies to the same bytes and to the executable bit.

### `test-address-review-reviews.sh`

Run `bash scripts/test-address-review-reviews.sh` after any change to `reviews.sh` in either mirror's `address-review` skill folder or to `bin/address-review-reviews`; the hermetic suite answers the three REST listings from canned JSON behind a fake `gh`, a page at a time, and covers both shapes Copilot's reviews gave the suppressed-comment block, a block the parser does not recognise, the last entry's text cut short at a rule, a labelled bullet or a heading while the block still reads as parsed (a limit the helper's header records, pinned as it stands), a review, inline comment or top-level comment of another pull request, and the comparison with a head in a throwaway repository. It also holds the two mirrors' copies to the same bytes and to the executable bit. `REVIEWS_HELPER` points it at another copy.

### `test-address-review-publish.sh`

Run `bash scripts/test-address-review-publish.sh` after any change to `publish.sh` in either mirror's `address-review` skill folder, to `bin/address-review-publish`, or to `gh-review-threads.sh`, which it calls for the thread list; the hermetic suite keeps one PR's threads and comments in a JSON file behind a fake `gh` that applies every reply, resolve and comment to it, so a second run meets what the first left, and runs the helper's own `--jq` programs through the real `jq`. It covers a comment of another pull request in the Summary read, which is never taken for this PR's Summary. It also holds the two mirrors' copies to the same bytes and to the executable bit.

### `test-address-review-record.sh`

Run `bash scripts/test-address-review-record.sh` after any change to `record.sh` in either mirror's `address-review` skill folder or to `bin/address-review-record`; the hermetic suite keeps a PR's comments in one JSON file behind a fake `gh` that runs the helper's own `--jq` expressions through the real `jq`, and also holds the two mirrors' copies to the same bytes and to the executable bit. `test-address-review-reconcile.mjs` runs the same helper's `render` where it used to compare the skill's wording of a record state with the workflow's record brief, so that suite needs Bash too.

### `test-declare-shadows-probe.sh`

Run `bash scripts/test-declare-shadows-probe.sh` after any change to `probe.sh` in either mirror's `declare-shadows` skill folder, which `enable-worktrees` calls too; the hermetic suite builds throwaway repositories under one `mktemp -d` root, uses real git and the real `yq` (it passes with the jq-wrapper `yq` and with mikefarah's v4, and needs one of them on `PATH`), answers `findmnt`, `mountpoint` and `detect-shadows.sh` from fakes so each case states its own mount table, puts a never-ending `find` and a refusing `git` in front of the real ones for the scan bound and the failure paths, and compares every byte, mode and timestamp of a repository, `.git` included, before and after a run. It also holds the two mirrors' copies to the same bytes and to the executable bit. `PROBE_HELPER` points it at another copy of the script.

### `test-checkout-cleanliness-report.mjs`

Run `node scripts/test-checkout-cleanliness-report.mjs` after changing the batch workflow's checkout-report behavior.

### `test-storage-probe-target.mjs`

Run `node scripts/test-storage-probe-target.mjs` after changing where the batch workflow points its `df` storage probes or what it does with a reading.

### `test-collision-discovery.mjs`

Run `node scripts/test-collision-discovery.mjs` after changing how the batch workflow's pre-delivery guard partitions its scan before collision resolution; it drives the shipped discovery helper with scripted scan packets.

### `test-collision-dispatch.mjs`

Run `node scripts/test-collision-dispatch.mjs` after changing how the batch workflow settles a branch its guard held after the collision resolver has run.

The property the stage exists for is that a held branch delivers only where a second read-only scan of the refs no longer names it. Which degraded paths are covered, and what the check costs a guard step that collided with nothing, are enumerated in the script's own header comment.

### `test-review-cycle-retirement.mjs`

Run `node scripts/test-review-cycle-retirement.mjs` after changing how the review cycle raises, retires, or serves open questions, how it carries a locked-decision deviation — the two things a pass can claim off the maintainer's list, plus the one it can put ON that list on its way out — or any gate that ends a cycle without a fresh reviewer seeing the result: the trivial-round close-out and its record-only suffix, the standalone record-only close over the delivery gate's one tolerated post-run commit, the light-mode conclusion, and the validation tier a reviewer's brief states.

Run it after changing the packet hard-check's measuring half too — the independent reading of a fixer's worktree that decides whether the cycle adopts its packet at all, which every one of those gates sits behind — and after changing the peer roster (which providers a round asks, each one's independent stage, and what an absent, unavailable, or broken provider costs the round) or the providers' table in `peer.sh` (the suite holds the workflows' roster to what `peer.sh roster --self claude` lists), which peer findings gate a round the reviewer passed (the grounding spot-check's discard, and its setting aside of a decline a peer raises again), the shared peer preflight, the peer prompt's launch through `review-cycle-peer` or the peer step's prose in either mirror (neither may hold a launch command again, and the literals they share with `peer.sh` are pinned here; what that script does is `test-review-cycle-peer.sh`'s), the adaptive throttle's forfeiture-reason mapping, or how `wf-review-cycle.js` parses the invoker's grant of the close-out.

It drives the shipped `review-cycle-core` section of both workflows through scripted rounds. Why each check is drawn where it is lives in the script's own comments beside the scenario it governs — including why a parentless HEAD is read as a definitive empty rather than a failed reading, which is what keeps an ordinary depth-1 checkout from refusing every packet, and why a branch named `feature/close-out-ui` grants no close-out.

### `test-subagent-destroy-boundary.mjs`

Run `node scripts/test-subagent-destroy-boundary.mjs` after changing any workflow prompt, any skill brief that tells a subagent where its build or validation output goes, or the `subagent-boundary.md` file that carries the destroy boundary's disposable-clone bullet beside each skill that sends subagents to it.

It renders every brief the three workflows hand a spawned subagent — discovering the set from their own `agent()` call sites — and fails when a render is missing the destroy boundary, when a new prompt builder has no rendered case, when the cut-marker map and the workflows on disk disagree in either direction, when the three out-of-section boundary constants have drifted apart, or when a workflow's deputy copy of the finish-in-turn rule has drifted from the review cycle's, is interpolated without a declaration the check can read, or has stopped existing anywhere in the directory.

Over those same renders it carries task 017's other rule — a brief that orders a build or validation must name a destination for output redirected to a file — and it deletion-guards that rule, which ships as `SKILL.md` prose in both skill mirrors and has nothing to render, alongside the destroy boundary's own disposable-clone bullet, which now ships in a `subagent-boundary.md` file beside each `SKILL.md` that sends subagents to it and which the census reads as part of the brief. A census over every skill in either mirror sorts the shipped clauses into the four categories that reconcile the counts.

It also holds the boundary file itself to the three things that census cannot see: every shipped copy is byte-identical across both mirrors, and a brief names `subagent-boundary.md` exactly when it ships one — neither a brief that names the file without shipping it, nor a file shipped beside a brief that never names it. The third is content: the file's rules on a role's own probe directory, on discarding uncommitted work, on system-wide installs and on stopping a process, and the sentence naming its only exemptions, are each pinned verbatim, as they are clause by clause in the five workflow boundary constants.

Read the prose half as a deletion guard rather than as parity with the rendered checks: a call is syntax, so a new builder is discovered, while a new prose brief that orders a build and names no destination has nothing to be discovered by. The script's header states each check's premise, every accepted miss, and what every empty collection does — including the cases that reported a pass until they were demonstrated.

### `test-unreviewed-close-carriage.mjs`

Run `node scripts/test-unreviewed-close-carriage.mjs` after changing what a review-cycle consumer does with a cycle that concluded without a fresh reviewer seeing the final content — the trivial-round close-out, and the record of a delivery run that failed on the evidenced-unrelated flake disposition — or after changing the per-pass flake history and the packet measurement log that ride the same carriers.

The delivery gate admits a failed delivery run only on the promise that the failures reach the maintainer, so the suite drives the shipped result carriers and PR-body/summary-comment briefs of `wf-address-tasks.js` and `wf-address-review.js` and fails when either drops, stops rendering, or over-claims that record. It also covers the one consumer stage that can falsify part of the record — the pre-PR collision guard's fresh re-review of a renamed branch, which sees the very commit the record says no fresh reviewer saw — on both halves: what it must correct, and what it must leave alone.

Which routes reach the record's no-commit shape, and why the measurement log is named in the refusal message that sends a reader to it, are in the script's own comments.

### `test-address-review-reconcile.mjs`

Run `node scripts/test-address-review-reconcile.mjs` after changing `wf-address-review.js`'s branch-reconciliation gate, working-location rules, delegated rebase points and the `review-cycle-rebase-facts` answers they start from, zero-item exits, publication guard, or disposition record — or the rebase-facts reader both workflows ship between `SHARED SECTION: rebase-facts-reader` markers, which the suite holds to the same bytes in both and runs the real helper's output through on a throwaway repository (so it needs `git` too), or the paragraphs of the `address-review`/`address-reviews` skill mirrors, `address-reviews/rebase-arguments.md` among them, that state those same rules in prose, which the suite reads beside the workflow so neither can drift alone, or the sentences of `review-cycle`'s `SKILL.md` that send a run to its on-demand files (`later-rounds.md`, `open-questions.md`, `delegating-a-rebase.md`) and the rules those files hold. The record and spend briefs are read by carrying out the `address-review-record` command they order against the shipped `record.sh`, and the publish brief's `address-review-publish` command is carried to the shipped `publish.sh` as far as its argument parse, so the suite also needs `bash` and `jq`.

It evaluates the shipped script with the runtime globals stubbed and drives scripted packets through it, so the gates are exercised as running code. The prose checks are phrase pins that catch a clause reworded, moved out of its step, or dropped, but cannot hold polarity — a rule reversed around a surviving phrase passes — so polarity stays the reviewer's to hold.

It also covers the two item kinds task 049 carried from the `address-review` skill's step 3 onto the workflow: a `ci-failure` item per lane failing on the reconciled head — identified by its lane, never by the details URL that names one head's run, and disposed of by cause, with `flake-rerun` the one kind only a lane may take and `push-back` and `deferred-to-task` the two it may not — and a bot's findings misfired into a top-level review summary or issue comment as `standalone` items where fresh and applicable, identified by the comment's permalink plus the finding's `N of M` ordinal. Scripted packets carry both kinds through the gather's identity guards and the coverage and publishability gates (a packet gathering one identity twice, or a misfired finding whose ordinal is not the exact `N of M` form, stops at the gather rather than collapsing onto the last item; an entry for one finding covers no other finding sharing its url; a lane keyed twice conflicts; every cross-kind naming — read trimmed on both sides, the way coverage keys it — and every re-run ordered on a lane the head no longer shows failing is rejected, as is `already-addressed` on a lane the head still shows failing; the record carries each misfired finding's text beside its ordinal as a one-line JSON string literal, for the replay's edit check; an accepted flake re-run is recorded per run id, so a later turn orders only the runs still owed, and a lane counts as re-run only where the accepted ids cover every run it names), and the phrases the rules ride on — "CI on the PR head" and "fresh and applicable" among them — are pinned in both skill mirrors beside the workflow's own gather brief, so a reword of either surface alone fails. The rationale for each check, and every measured trade-off behind the accepted misses, lives in the suite's own comments beside the reads they govern, not here.

And what task 070 added to that gather: the brief lists the PR's reviews through `address-review-reviews` and fails closed where the listing does, a finding written against a superseded head is taken only where the file it cites is unchanged since and no earlier round disposed it, an entry of a suppressed-comment block is one finding of its review, and a bot review that claimed findings and delivered none is never an item but is named in a terminal no-op's detail, in every result, and in the Summary comment — with both skill mirrors held to the same rules in `SKILL.md` and `misfired-findings.md`.

### `test-skill-worktree-base-exclude.mjs`

Run `node scripts/test-skill-worktree-base-exclude.mjs` after changing how any SKILL.md or workflow brief gets the worktree base ignored, or adding any recipe to `address-reviews` that `cd`s into a path built out of `$WT_BASE` — the suite refuses one that is not guarded against an empty base.

The ignore rule is established by `address-tasks/bootstrap.sh` (task 057), and the recipe's own clauses — the exclude file asked of Git from inside the main checkout, the trailing-slash probe, the second probe and its stop — are behaviour that `test-address-tasks-bootstrap.sh` runs. This suite pins what is left in prose on the five surfaces that used to state the recipe, three skill steps in two hand-edited mirrors each and two workflow briefs: that each step's two mirrors are byte-identical, that each surface orders the script exactly once (the skills by name beside its owner, the workflows through the `address-tasks-bootstrap` shim), and that none of them states a hand recipe beside the call — no `check-ignore` probe, no exclude file named as a path, no append instruction — since a second spelling is how the drift tasks 018a, 047 and 047a repaired began. It also pins the judgement each surface keeps: the two bootstrap steps make a stop a blocker, take the reported base and no other, and say on the line that runs the script that `wt-bootstrap` establishes no ignore rule; `wf-address-tasks.js` says the same, returns a stop as final, and keeps a missing `wt-bootstrap` a stop; and the claim task 047a retired, that the helper "performs the whole Session Bootstrap", stays ABSENT.

Two exclusions are pinned as decisions rather than left to a later audit, each asserted in the direction a later round would actually move it: `address-review`'s step is asserted NOT to make the script's stop a blocker (it attaches all the same and reports, the standing difference from the batch skills), and `declare-shadows` is asserted to name the exclude exactly ONCE, under its framing as a rule source that does not reach teammates. Why each is drawn that way, and why the second is a count rather than a search, is in the script's own comments beside those checks.

### `test-identify-tasks-contract.mjs`

Run `node scripts/test-identify-tasks-contract.mjs` after changing `identify-tasks`, any task consumer's pointer preflight, or `wf-address-tasks`' resolve stage (its exact-plan gate also fails a wave entry closed whose `slug`/`branch` identity is missing or duplicated, rather than letting the pipeline drop it).

### `test-skill-mirror-parity.mjs`

Run `node scripts/test-skill-mirror-parity.mjs` after adding, removing, or editing any `SKILL.md` in either mirror — `plugins/dev-skills/skills/` or `codex/dev-skills/skills/` — or after editing `scripts/skill-mirror-parity-allowlist.json`.

The mirrors are hand-edited in lockstep and legitimately differ in prose, so this suite compares structure only: every skill exists in both trees, the ordered sequence of ATX headings (level and text, fenced blocks excluded) matches, and each shared section holds the same number of ordered-list items and top-level bullets. It replaces the divergence count a PR summary used to recite, which no check ever depended on. A legitimate structural difference is pinned in the allowlist as an exact delta — the skill, the heading, and the one-sided heading or both mirrors' counts — with a one-line harness reason; an unlisted divergence, a divergence that drifted from its entry, and an entry whose divergence has vanished all fail, and a failure names the skill, the heading, the element, and the side. Each entry excuses exactly one divergence, so a pinned one-sided heading duplicated within its mirror fails, and a one-sided section's list items are counted against an empty counterpart, so the heading entry excuses the heading alone and each item beneath it is a delta of its own. The three clause-scoped suites above keep pinning what they pin; this one only notices a whole step, bullet, or section arriving on one side.

### `test-skill-bundled-files.mjs`

Run `node scripts/test-skill-bundled-files.mjs` after adding, renaming, or removing any file beside a `SKILL.md` — a helper script or a brief — in either mirror, after adding a `bin/` shim that forwards into a skill folder, or after naming such a file in a skill or workflow.

A skill folder is copied whole to wherever its harness installs it, so a sentence like "read `reviewer-brief.md`, beside this file" works only when the file is really there, in both mirrors, with the mode the sentence assumes; nothing else fails when one is forgotten. The suite asserts each bundled file is byte-identical across the mirrors, committed `100755` when it is a `*.sh` and `100644` otherwise, and named by its own skill; that every bare `name.sh` or `name.md` a skill or workflow mentions is bundled where the text says it is; that each forwarding shim's target exists; and that a bundled file listed in the suite's `COPIES` is byte-identical to the `bin/` script it copies. A file another skill owns must be introduced once, on a line naming that skill. A script that deliberately lives outside the skill folders goes in the suite's `EXTERNAL` list with the reason, and an entry nothing names any more fails. Adding a bundled file needs no edit to the suite: put it in both mirrors and name it in the `SKILL.md`.

It also fails, naming the file and line, on a positional argument placeholder (`$0`, `$1`, `$ARGUMENTS[0]`) anywhere in a Claude-mirror `SKILL.md`. Claude Code replaces those with the invocation's arguments before the model reads the skill, inside fenced code blocks too, so a shell or awk snippet that uses a positional parameter belongs in a bundled script, which is read from disk untouched. The suite's header records what the harness was observed to replace and what it leaves alone.

### `test-batch-overlap.mjs`

Run `node scripts/test-batch-overlap.mjs` after changing `wf-address-tasks.js`'s end-of-batch overlap report: the mergeable predicate, the recommended merge order, `overlapPrompt`, `parseOverlapOutput`, `runOverlapCheck`, or the Summary stage and abort catch that place it. It also runs the real `overlap.sh` on a throwaway repository through the `bin/` shim and feeds its output to the parser, so a change to the script's output contract fails here. The workflow builds no review stack: that is an opt-in of the `address-tasks` skill alone.

### `test-address-tasks-overlap.sh`

Run `bash scripts/test-address-tasks-overlap.sh` after any change to `overlap.sh` or `added-files.sh` in either mirror's `address-tasks` skill folder or to `bin/address-tasks-overlap`; the hermetic suite builds a throwaway repository and covers the three outcomes, stacked pairs, two children of one parent, a base that moved between fork points, a branch the base already contains, that no ref, index or working tree is touched, and every refusal. For `added-files.sh` it covers a path and a basename more than one branch adds, agreement with the scan the skill's body used to print, a stacked branch read against its own base, and its refusals. `OVERLAP_HELPER` and `ADDED_FILES_HELPER` point it at another copy of either script.

### `test-address-tasks-bootstrap.sh`

Run `bash scripts/test-address-tasks-bootstrap.sh` after any change to `bootstrap.sh` in either mirror's `address-tasks` skill folder, to `bin/address-tasks-bootstrap`, or to the command either workflow's brief gives that shim; the hermetic suite builds throwaway repositories and a PATH of its own, on which `wt-bootstrap`, `findmnt`, `df` and `jq` are present, absent or faked as each case needs. It covers the ignore rule from a primary checkout, a subdirectory and a linked worktree (asking `git check-ignore` from all three afterwards), a rule already tracked with no directory on disk, an exclude file with no final newline or no `info/` directory, a tracked negation that keeps the base un-ignored, the plain-git path's leftovers, remote probe, free space and host-share report (never a stop), a repository entered through a symlink, the translation of every `wt-bootstrap` answer including the ones that break its contract, that nothing is written on a stop reached before the rule, and that neither a tracked `.gitignore` nor the user's git configuration is touched. It also runs each `address-tasks-bootstrap` command the two workflows name, as written. `BOOTSTRAP_HELPER` points it at another copy of the script.

### `test-pipelined-batch.mjs`

Run `node scripts/test-pipelined-batch.mjs` after changing the batch workflow's per-task pipeline (task 033): how a task waits for its prerequisites, the serialized first-ready-wins guard and the reservation it holds through delivery, the rebase onto a base a merged sibling advanced (chased through merged ancestors, adopted only with its recovery proof, and started from its `review-cycle-rebase-facts` answers — a proved no-op spawns no rebaser, a carried review is re-reviewed nowhere, and every other answer is delegated and re-reviewed as before, a carry the run's own reading does not confirm validated first), the storage-derived slot gate and the slot a worktree left in place keeps (a reclaim waits for the task's settled, delivered state — which releases the task's dependents before the reclaim, a merge observed mid-reclaim still landing on the result), the numbers a held branch's result names, the in-pipeline reconciliation of pushed branches left without a PR and the PR body its retry carries, or the terminal-state census the summary reads.

It drives the shipped pipeline with scripted agents, some deferred so the suite can observe order rather than only outcomes. A live multi-task workflow run is outside what a script can do; what it establishes, and the perturbations it was checked against, are in `plugins/dev-skills/workflows/README.md`'s Validation section.

### `check-bash32-syntax.sh`

Run `podman run --rm -v "$PWD":/w:ro -w /w docker.io/library/bash:3.2 bash scripts/check-bash32-syntax.sh --require 3.2` (or the same with `docker`) after any change to a `*.sh` in a skill folder of either mirror or to a file in `plugins/dev-skills/bin/`. It is a parse check, not a suite: `bash -n` on every bundled helper and shim, which it finds by glob, under the bash that runs it. bash 3.2's `-n` does not parse the body of a double-quoted `"$(...)"`, so an unparenthesised `case` pattern there passes the check and fails only when run: parenthesise patterns inside substitutions. Run plainly as `bash scripts/check-bash32-syntax.sh` it reports the version it used and establishes nothing about bash 3.2 unless that is the bash on hand; `--require 3.2` turns any other version into a failure. CI runs it as its own `bash32` job, and runs no suite under bash 3.2.

### Dynamic workflow parse check

Parse-check any changed dynamic workflow under `plugins/dev-skills/workflows/`. That check is not a `scripts/` suite: the command, and what a pass does and does not establish, live in `plugins/dev-skills/workflows/README.md`'s Validation section rather than here.

## Consumers

| Consumer | Channel |
| --------------------------------- | ----------------------------------------------------------------------- |
| Claude Code users (any machine) | plugin install from this marketplace |
| powbox containers (Claude) | same plugin channel, pre-installed at image build |
| powbox containers (Codex) | `codex/` tree synced at start from the marketplace clone |

The `enable-worktrees`, `declare-shadows`, and `session-learnings` skills intentionally describe powbox facilities but live here so both harness flavors refresh through the shared plugin channel. Container implementation details such as helper binaries, mount setup, and skill-sync machinery remain in the `Roubtec/powbox` repo.

`session-learnings` leaves out friction that a known-limitations document already records, so an environment or a project that wants an accepted limitation to stop being filed provides one: a Markdown file with one short titled entry per limitation, named by the `AGENT_KNOWN_LIMITATIONS` environment variable or kept as `KNOWN-LIMITATIONS.md` at the repository root or under `docs/`. The skill's "Set aside known limitations" step is the convention's one definition; this repository ships no such document.

**`dc-enter` and `dc-remove` are a precondition of these skills, not a branch inside them, and this is the one place that says so.** Wherever a skill or workflow in either tree names the disposable clone — seven skills per mirror, and the five boundary constants the three workflows declare — it names it unconditionally; none carries a no-helper fallback any more, because a fallback is a second destination and the whole point of the rule is that there is only one. All three consumers above are covered without anyone doing anything: Claude's plugin runtime puts `plugins/dev-skills/bin/` on PATH on any machine, and powbox bakes both helpers from that same directory into `/usr/local/bin` alongside `gh-review-threads`, which covers its Codex containers too. A fourth population the table does not list — a Codex session off powbox, or one on an image built before that bake — installs them itself with the command the `codex/` section under Layout gives; it is absent from the table because the table is keyed on distribution channel, and that population has none. Where that step was skipped, a run stops rather than degrades: `DC="$(dc-enter <slug>)"` yields nothing, and the guarded `cd -- "${DC:?…}"` every brief carries aborts before the first command that writes — never a hand-rolled path outside the repository, which is what the retired fallback used to license. The remedy is stated twice because neither placement covers both cases: the brief names it at the invocation, which is the half that survives `set -e` (an absent helper exits the assignment 127, so the shell dies before the `cd` expands anything), and the stop's own message repeats it for a run that got that far. That message points at the error `dc-enter` printed rather than asserting absence, because absence is not its commonest cause — the helper refusing a reused slug exits non-zero with empty stdout too, and there it is installed and its own stderr already names the fix. Both are pointers rather than second copies of the step: the command that installs the helpers is written once, in the `codex/` section under Layout.

## GitHub Automation

This repo runs focused tests and Claude automation against its own PRs via three workflows in `.github/workflows/`. The two Claude workflows require a `CLAUDE_CODE_OAUTH_TOKEN` repo secret.

- **`tests.yml`** — runs the regression suites in `scripts/` (see Focused tests above for what each one covers) on every PR.
- **`claude.yml`** — a mention bot. Comment `@claude ...` on an issue or PR (or in a PR review) to summon it; only OWNER/MEMBER/COLLABORATOR authors can trigger it, since the job runs with write permissions.
- **`claude-code-review.yml`** — runs Anthropic's `code-review` plugin automatically when a PR is opened (or reopened / marked ready for review) and posts inline review comments; later pushes are not auto-reviewed — ask for a re-review with an `@claude` mention. Skipped on PRs from forks, which don't receive the secret.
