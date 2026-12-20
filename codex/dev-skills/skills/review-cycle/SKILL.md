---
name: review-cycle
description: A change, worktree, or drafted document should be reviewed and fixed until it converges, before a PR exists. Trigger when the user asks to run the review cycle on a change, worktree, task file, or uncommitted edit, wants a local review pass before opening a PR, or runs review-cycle. The canonical fix-review-peer-review-fix loop; every finding is disposed explicitly and open questions feed resolve-open-questions. Not for addressing existing PR review threads (use address-review) or running a task batch (use address-tasks); those skills consume this cycle themselves.
---

Run one complete review cycle — fix → own fresh-eyes review → best-effort peer review → fix — on a single artifact.

**Arguments:** `[<target: worktree, branch, diff range, task/doc file, or nothing for the current change>] [artifact-type: code | prose | decision] [light] [peer-opinions=off] [max-rounds=N]`

Explicit Codex invocation uses `$review-cycle`; natural-language equivalents are fine.

This skill is two things at once.
It is the **canonical definition** of the review protocol the other dev-skills share — `address-review`, `address-reviews`, `address-tasks`, `address-tasks-serialized`, `resolve-open-questions`, and `write-tasks` reference this skill for the roles, gates, peer step, delegated rebase step, round cap, and disposition rule, and state only their own deltas — and it is a **drop-in**: invoked directly, it runs the full cycle on an ad-hoc change with no batch scaffolding.

## Roles

Three roles, freshly spawned every round.
Fix-ups and re-reviews always use a fresh subagent spawn — fixers as `worker` agents, reviewers as `explorer` agents, where the spawn takes a role — never `send_input`, or whichever follow-up tool the session offers, to continue a prior worker or reviewer; a reviewer with no attachment to the fix is the whole point.

**How each role works is its own brief file beside this one — `fixer-brief.md`, `reviewer-brief.md`, `peer-brief.md` — which the role reads rather than you restating it.**
A Fixer's or Reviewer's prompt opens with the boundary line below, then tells it to read `<path>/fixer-brief.md` or `<path>/reviewer-brief.md` in full and carry it out, then gives the facts of this run, which are all you compose:

- **Fixer** (the implementer on round 1).
  Its prompt carries the worktree and branch, the work item(s) verbatim, every previous-round finding verbatim as separately labeled blocks, the round's validation tier, the deviations that still stand, the open questions still live, the shape a new one takes — which is the path of `open-questions.md`, beside this file, for it to read in full before it escalates — and where output it redirects to a file goes — the all-roles rule under **Artifacts and hygiene** below, not something to compose per role.
  Do not give it your own or the reviewer's reasoning beyond the verbatim findings.
  Adopt the packet it returns only through the packet hard-check below, before review.
- **Reviewer** — a fresh-eyes verification of the committed state, spawned only after the fixer's commits have landed.
  Its prompt carries the work item(s) and any proposed dispositions verbatim, the effective review base and which range it is, the branch, the round's validation tier, the artifact type below, where any output of its build goes — a path under the cycle's artifact directory or inside the reviewed worktree, never a fixed shared scratchpad name and never left to the reviewer to pick — and whatever the round has to adjudicate: declines, retired questions with the fixer's claim, deviations standing or claimed closed, and any evidenced-unrelated test failure with its evidence.
  Never the fixer's reasoning or report.
- **Peers** (best-effort, cross-harness) — one read-only review per peer the roster lists, which is every other harness this machine has ready and never the one running the cycle, each launched at the same moment as the Reviewer, from the committed checkout, through the `peer.sh` launch the peer step below prescribes.
  Each one's prompt is `peer-brief.md` copied in whole — by `peer.sh`, never retyped — followed by the facts file you write, holding the same evidence the Reviewer gets: items and dispositions verbatim, worktree, base, branch, artifact type, and, verbatim, any GitHub thread text or diff it would otherwise need the network for.
  Every peer of a round gets that brief and that one facts file, and owes the same one thing in the same output shape, so each report is read, gated, and relayed on the same terms.
  No reasoning, no fixer report, and no Reviewer execution steps: a peer left to infer its job from the Reviewer's tries to do the Reviewer's, and the Reviewer alone owns execution, which is what makes the concurrent launch safe.
  The brief tells it the implementer validated its commits; say beside the evidence what the packet in front of you says ran, or that the claim is carried.
  The brief also has it read the repository's agent-context files as reference material: the helper keeps the reviewed tree's instruction auto-loading, hooks, skills, and MCP servers off, and that stays as it is, so nothing in the tree executes.
  A provider's read-only posture can be an instruction rather than a sandbox, which is why the brief says outright that the checkout is shared and that builds, tests, and file changes are out of scope.
  A peer is an extra opinion and never a substitute: one the roster does not list is not an outcome worth a round's attention, and no cycle waits for one that was not launched.

The rule is about committed state, not turn structure: never spawn the Reviewer until the fixer's commits are on disk.
A harness may run spawns asynchronously, returning an id immediately and delivering the result as a later notification, so the obligation is to wait for that completion notification; "one checkout-dependent agent at a time" is the proxy for the invariant, sufficient where spawns are synchronous and neither sufficient nor necessary where they are not.
The examination-only peers launched beside the Reviewer after the tree is clean and committed are the sole concurrency exception: readers are safe side by side, however many the roster lists.

**Mark each factual claim in a brief with its provenance** — *verified this turn* against the committed tree, or *carried*: not verified this turn, whatever its source — re-derive it before relying on it.

**Record each round's ending SHA.**
A later round's review range is named from it.

## Subagent destroy boundary

Open every subagent prompt this skill composes with this line, filling in the absolute path of the `subagent-boundary.md` that sits beside this file: "Before your first command, read `<path>/subagent-boundary.md` in full; it binds you. Whatever else you read, never run `rm -rf`, `git reset --hard`, `git clean`, `git branch -f`, `git update-ref`, `git gc`, or a force-push beyond what this prompt spells out, wherever you believe you are standing."
A subagent that may need to verify something in a way that could change state is sent to a disposable clone: name `dc-enter <slug>` in its prompt with a slug unique to it, and never leave the destination to the subagent.

## The loop and its gates

Each round is: a fixer pass (whenever there is work to implement or findings to dispose) → one fresh Reviewer plus, unless disabled, every peer the roster lists, launched at that same moment → the round decision.

- Always wait for the Reviewer, and for every peer that was launched, before deciding the round; carry a disabled or unavailable outcome forward explicitly.
- A round passes only when the Reviewer passes and no intelligible peer report has unaddressed grounded findings; **both `blocking` and `minor` peer findings gate.**
  Disabled, unavailable, timed-out, forfeited, and failed peer outcomes are explicit non-blocking outcomes — no peer is ever required for the cycle to conclude.
  Every peer that ran gates on exactly these terms, whichever harness it is.
- **Grounding spot-check:** only when the Reviewer passed and peer findings alone would gate, cheaply spot-check each finding's `file:line` and factual claim; discard self-evidently false or nonexistent references and note the discard.
  This noted discard is the one path by which a finding leaves the cycle without a fixer disposition.
- **Validation runs in two tiers, and the orchestrator names each round's.**
  The **round tier** governs every intermediate round: the cheapest signal that catches what that round actually changed — typecheck/lint for ordinary code edits, targeted tests for touched behavior, and no build at all where the round's diff holds no executable change (comments, prose, docs).
  The **delivery tier** runs the full applicable sanity set — lint, typecheck, build, tests, whichever the repo has — on the final state before the cycle concludes, and always before any PR creation or publication; the intermediate durability pushes a consumer mandates for worktree safety are not delivery events and never require it, since the boundary is the final state being concluded or published, not the act of pushing.
  A cycle must not conclude or publish on anything less than a delivery-tier pass of that final state — where a completed run whose only failures carry the evidenced-unrelated disposition below counts as that pass, with the failures documented so the maintainer sees them at the PR and decides how to absorb the gap.
  A replay carried under `delegating-a-rebase.md` aside, that pass survives exactly one post-run change: the diagnosis-only follow-up commit the flake policy requires (the new task file, and any PR-body or summary note recording what the delivery run itself surfaced).
  Surviving it means what it says, so that commit buys no reviewer round either: confirm on the diff — never on the pass's own account of it — that the range holds nothing but that record, exactly as the close-out check below is judged, and let anything else in it forfeit the tolerance for the normal round.
  The pass's own record of what the run surfaced is the other half of that licence, since the tolerance is granted so the failure reaches the maintainer: a pass that committed the record but reported none of it has nothing to publish and buys the normal round too.
  Nothing broader — prose here carries behavior (a skill's prompt text, a config or contract expressed as text), and no further check follows this gate to catch what a wider tolerance would admit, so any other post-run change voids the pass and reruns the delivery tier.
  State the round's tier in the fixer and reviewer briefs: a reviewer told "round tier: typecheck only" knows not to block on an unrun suite, and one told nothing runs the delivery tier.
  When in doubt about blast radius, run more, not less — and a round touching build configuration, dependencies, or generated contracts always builds.
- **An unrelated flaky test is deferred, not stabilized.**
  When a test fails in an area the branch did not touch, establish unrelatedness cheaply and with evidence first: the failure must reproduce on the base, or on an equivalently controlled comparison that holds the branch's own changes out, with at most one rerun to confirm intermittence.
  That reproduction is the proof and nothing else substitutes for it — a failure confined to code paths the branch never edited is a supporting signal only, because a branch that changes a shared utility, a dependency, an environment setting, or a generated input can break a test whose whole execution stays in untouched code.
  Once it is evidenced, do **not** iterate on stabilizing it in this branch: queue a follow-up task carrying only the diagnosis already in hand (no further investigation) under the `write-tasks` conventions, committed on the current branch, note the flake in the PR body or batch summary so the maintainer can judge, and proceed to delivery with the failure documented — and where the delivery run itself surfaced it, commit that task after the run without rerunning the suite, the record-only commit the gate above names as the one thing a completed pass survives.
  The Reviewer treats a documented, evidenced unrelated failure as non-blocking: the automatic-blocker rule is build/typecheck-specific and this extends its spirit to tests, so any failure the branch plausibly caused stays blocking.
  The third outcome is named too, and for an intermittent failure it is the common one: a reproduction attempt that neither confirms nor refutes within the one-rerun bound is recorded as **inconclusive**, and inconclusive is not unrelated — the failure stays blocking for the Reviewer, but the branch does not go into stabilizing it either; that task stops short of delivery and escalates to the maintainer with the failure, what the attempt showed, and any supporting signal, for a defer-or-stabilize decision, leaving siblings in a batch unaffected.
- **Duplicate flake tasks are acceptable; bound them where they are created.**
  Name the failing suite or test in the task title, which makes a sibling copy greppable, and grep the task folder for an existing task on that suite before writing one: an **active** match means the queue entry already exists, so cite it and carry the new evidence in the PR body or batch summary rather than editing the task file — a base-landed file edited from several sibling branches at once turns cheap duplicate cleanup into merge conflicts at every merge — while a match only in `done/` or `deferred/` is context to cite beside a new schedulable queue entry.
  Say what that grep can see, so the step is not read as a dedup promise it cannot keep: it catches an already-landed task and one this same branch wrote, but a concurrent sibling implementer's flake task lives on that sibling's branch and is invisible from this worktree — and the concurrent case is the motivating one.
  Cross-branch consolidation stays the maintainer's next reaping sweep by design; the greppable title is what makes it cheap.
- **Packet hard-check.**
  Adopt a returned fix/implementation packet only from a worktree that is both clean and idle: `git -C <worktree> status --porcelain` empty (every intended change committed, as the packet contract already requires) **and** no Git operation in progress — check `git -C <worktree> rev-parse --git-path rebase-merge` and `rebase-apply` for an existing path, plus `MERGE_HEAD`, `CHERRY_PICK_HEAD`, `REVERT_HEAD`, `BISECT_LOG`.
  Either condition failing means redrive or resume that pass, never silent adoption.
- **No latched flags.**
  Any per-round condition that reaches the cycle's result — a deviation, a peer outcome, a caveat — is re-evaluated every round: the result describes the **final** state, and the round-by-round values are kept separately and named as history.
- **Round cap:** allow at most **12 reviewer rounds total**, including the initial review; every fix-up round counts regardless of which reviewer triggered it.
  The cap is a runaway-loop guard against arcane token bloat, not a quality dial.
  An invoker may lower the cap for a bounded context, never raise it.
- **Later rounds are read on demand.**
  Once the first reviewer round has not ended the cycle — it did not pass, or the pass after it fixed or disputed something — read `later-rounds.md`, beside this file, in full before composing the next prompt or the result.
  It holds the verbatim relay of a round's findings to the next fixer, what becomes of a decline a peer raises again, which range a re-review is given, what to do when consecutive rounds stop converging, and what a cycle does on reaching the round cap.
  Those rules are part of this section and bind wherever it is said to bind; a cycle that converges in one round never reads the file.

## Disposing findings — how the cycle ends

Every reviewer and peer finding is dispatched to a fixer that explicitly disposes each item: **fixed**, **declined** (with a reason — a decline is verified by the next fresh Reviewer, never final on the fixer's say-so), or **escalated** to an open question (**Escalation: open questions** below).
The cycle ends only when the Reviewer passes **and** the fixer's last pass disposed nothing new: after a passing round, hand the passing fresh Reviewer report — its pass-notes and stray remarks included — to one final fixer pass so those remarks get considered by an agent with full context rather than dropped by the orchestrator; if that pass disposes nothing new, the cycle is done, and anything it fixes or disputes goes through another reviewer round first.
The peers' advisory notes are excluded: they remain human-summary-only under **Compact pass-note consumption** and never enter a fixer or final-confirmation prompt.
**`light` mode**, at the invoker's explicit choice for small mechanical changes, skips that final no-op fixer pass and ends the cycle at the passing round, recording any undisposed remarks as such — it skips that pass, never the delivery-tier gate, so under `light` the last fixer pass is the one that owes it.
**The convergence judgement** is the orchestrator's at every round decision: nits are acted on, and a further round is requested only while it brings real value.
When a round's findings are all immaterial — wording, grammar, typos, comment phrasing, formatting; nothing touching behavior, logic, or the meaning of an acceptance criterion — the last ones are fixed where applicable and the cycle concludes, because a fix of that kind does not buy another reviewer-plus-peer round.
That conclusion is the **trivial-round close-out**, the ordinary course rather than an exception, and a different thing from `light`, which skips the final no-op fixer pass rather than a re-review: it amends the rule above for non-semantic fixes only, anything semantic still buys the normal round, and every finding still receives an explicit disposition.
The fixer lists only those non-semantic edits in `closeOutEdits`; ordinarily they are the whole pass diff.
**Fixed** is the only disposition a close-out survives: a finding **declined** or **escalated** on that pass forfeits it and buys the normal round, because that claim is the next fresh Reviewer's to adjudicate and — unlike a fix — leaves nothing in the diff for the close-out check to see.
The license is judged on the diff, not the findings list: before concluding, the orchestrator reads the close-out diff itself and confirms the fixes portion holds only the listed non-semantic edits — any executable or behavioral change in that portion, however it got there, forfeits the close-out and buys a normal reviewer round.
That read runs in both directions: the same check also confirms the fixes portion is non-empty and actually carries the pass's whole claim — every edit it listed **and** a change answering every finding it disposed **fixed** — so a claimed edit the range does not hold, or a fix the range never received, forfeits the close-out just as a semantic change does.
One exact suffix is the sole exception to the ordinary whole-diff rule: when the delivery run appends the flake policy's diagnosis-only record as the final commit, the fixer reports it in `flakeRecord` but does not list it in `closeOutEdits`, and may still offer the close-out.
That report merely accounts for the suffix and cannot certify or broaden it: the same read-only check independently identifies and names the suffix from its commit diff, applies the non-semantic and completeness questions to everything before it, and leaves any invalid candidate in the fixes portion where it forfeits the exit; the cycle independently resolves the committed HEAD and its actual parent and accepts only that exact parent-to-tip suffix, so the checker cannot substitute a valid-looking whole-pass range.
Any other semantic content anywhere in the pass diff forfeits the close-out regardless of how `flakeRecord` describes it.
It skips the re-review, never the delivery gate: those fixes are a post-run change, so the concluding pass reruns the delivery tier over them.
Ordinarily the result records the close-out and lists the edits that shipped unreviewed; when that run appended the tolerated record, it also carries a `recordOnly` record naming the exact unreviewed suffix and the pass's note of the flake for the PR body or batch summary, so both kinds of unreviewed content reach the maintainer.
It is no license to repeat, either — consecutive rounds of trivial findings in the same section remain the structural signal `later-rounds.md` names, not an invitation to close out again.

When a fixer delivers something other than a decision the maintainer locked, it reports what it delivered instead and the constraint that forced it; the cycle records the deviation prominently in its result — at the top of any PR comment or summary it produces — and leaves ratify-or-conform to the human.
Report, don't correct: the loop never conforms a deviation away before the maintainer has seen it.
The Reviewer supplies what that decision needs — whether an in-spec route existed, and a recommendation that is one of the two verdicts, ratify or conform — a hedge fills the field without making the call, and counts as no recommendation at all — one per deviation that still stands and recorded as its own item rather than left to prose, so a round does not pass while one of them is unassessed — and grades completeness, tests, and regressions exactly as strictly, since a deviation is no license for unfinished work.
Each later pass restates the deviations that still stand, **verbatim** — the cycle matches them by exact text, so a reworded restatement reads as a drop plus a brand-new deviation — and the result names the ones live at the end rather than every one ever raised.
Leaving one out is a **claim**, not an effect: like a retirement it holds until a round passes with the claim in view — the Reviewer is shown it beside what still stands, and raises one it does not accept as an issue.
Any move the final confirmation pass makes to that set — dropping one, or first stating one — earns one more round rather than ending the cycle undecided, so no deviation vanishes with the loop's last turn, none outlives the round that accepted it was closed, and none reaches the maintainer carrying only the implementer's half of this protocol.

## The peer step

The mechanics of a peer review — the roster, the probe, the prompt file, the launch, the wait, the teardown, and the classified result — are `peer.sh`, beside this file: run it by path, and read `peer.sh --help` only when an answer surprises you.
It answers in `key=value` lines with `outcome=` first, and exits 0 for every outcome a cycle continues past.

**Ask the roster once per run**, unless `peer-opinions=off`, which asks nothing and launches nobody: `peer.sh roster`.
A new run always asks again: nothing a run learned about a peer carries into another run, one the same orchestrator starts later in the same session included.
The roster answers with the peers of this run: every harness the script knows except the one running the cycle, which it reads from its own process ancestry and names as `self`, each one probed.
A `peer=` line is a peer to launch every round, and carries the provider's id, what its probe answered, and its launch note.
`available` and `deferred` both mean launch: `deferred` is a probe that could not tell (an API key set beside a failed login probe, or a CLI too old to have the probe's subcommand), and changes nothing a run does.
The launch note is what a launch of that provider has to be told beside the command, `-` where there is nothing: hold to it for every launch of that provider, and copy it into the prompt of the role that makes the launch.
An `unusable=` line is no such peer this run; record its reason for one final-summary note.
An `absent=` line is a harness this machine does not carry, and a run says nothing about it.
`outcome=none` is a run with no peer to launch.
A roster call that fails, outlasts its tool wait, or prints no `outcome=` line is a run with no peer too, said once with what it did print.
Where the answer says `self=unknown` and lists the harness you are, leave your own line out of the run: a harness is never its own peer.
A batch orchestrator asks once for the whole batch and never again inside entries.

**The first launch decides, for every peer.**
Where a peer's first real launch of the run answers an auth/usage `unavailable`, the roster was wrong about that peer: it is out for the rest of the run, stated once.
An auth/usage `unavailable` from any later launch is that round's outcome and no more: the next round launches the peer again.
This holds for every peer alike, whatever its roster line said.
A batch is one run, so a peer's first real launch of the run is its first across the batch.
Where a peer's first real launches of the run go out together, as a batch's do when several entries reach review at once, they decide as one: the peer is out where any of them answers an auth/usage `unavailable` and none of them comes back `passed` or `issues`.

**What a peer is told is a facts file and nothing else.**
Write the evidence the Peers role above lists to a file of its own, and never the implementer's reasoning: the script builds the prompt from `peer-brief.md` and that file alone.
Write that file with a quoted heredoc (`<<'FACTS'`) or a file-writing tool, never through shell interpolation: review text can hold `$(…)` and backticks, and a shell that interpolates it runs them.
Set `artifact_root` to this cycle's artifact directory, outside the reviewed worktree: the script makes every launch a directory of its own under it and answers that path as `artifact_dir`.

**The launch has one form; read this paragraph before a run's first peer launch.**
Each peer is a role of its own: a tool invocation issued in the same batch as the Reviewer's spawn, which is what makes them concurrent, one per `peer=` line, and which collects a direct launch to an answer other than `pending` before it returns.
That role runs `peer.sh run --provider "$provider" --worktree "$worktree" --artifact-root "$artifact_root" --facts "$facts_file" --base "$effective_base" --round "$round"`, with the id of its roster line, exactly once, in the foreground.
Set the caller-side tool wait to at least 570 seconds but strictly below its roughly 600-second cap, and do not background, poll, retry, or externally signal the call: where `peer-review-run` is on PATH the script runs it, and that helper owns timeout, transient-only retry, and provider-tree reaping inside that wait.
`outcome=launched` means the script started the provider directly instead, because the helper is absent or predates that provider, `jq` is not there to read its result, or its verdict named no review file this cycle could relay; `fallback_reason` says which, and a run states it once rather than every round.
Then run `peer.sh collect --artifact-dir "$artifact_dir"`, with the `artifact_dir` that answer carries, under the same wait, again for as long as it answers `pending`.
A direct launch gets a loose 12 minutes per attempt; pass `--deadline <seconds>` to `run` where visible progress or review size justifies waiting longer.
Every peer's result lands in the outcome vocabulary below and feeds the gate, the grounding spot-check, the verbatim relay, and the pass-note consumption on the same terms, under its own provider's name.

**The base is one flag, and the script decides what a provider needs of it.**
`--base` is the already-selected effective review base, for every provider.
A provider that reads the diff itself has it measured and nothing more.
One whose read-only tools cannot run git has the log and diff of that base against `HEAD` embedded in its prompt and is asked to prove it read them, and its answer carries `evidence=`.
A `passed` whose proof is missing or wrong comes back `forfeited` with reason exactly `diff evidence unreadable or proof absent`; an `issues` keeps its outcome and every finding verbatim, and you attach that reason and an evidence-failure note (`evidence=unproved`) instead of dropping grounded findings.
A base the script cannot resolve forfeits such a launch rather than handing the peer partial evidence.
The script fits the wait to the review: prompt and diff above 150000 bytes together, the diff embedded or measured, get one long attempt instead of two short ones, which a provider whose reviews run long gets at any size; the answer's `budget` says which, so a `timeout` is read against it, and `--budget short` or `--budget long` forces either.

**Review strength is pinned per invocation.**
The script reviews at an explicit medium effort and names the model its table holds for the provider, where it holds one.
For codex it holds none: codex exposes no stable non-dated alias to pin and naming a concrete id is barred by the never-dated-model-IDs rule, so there the model is the peer's configured high-capability default (the root `model` of `${CODEX_HOME:-~/.codex}/config.toml` — that configuration is what "configured high-capability model" means wherever these skills say it).
Where the table holds none, the helper is given no model to name, while a direct launch may still ask for one stronger than the provider's default, and does without it where the provider refuses: the answer's `model` line is what that launch named, and is missing where it named none.
The pin never writes back to the saved configuration.
`--effort <level>` raises it for that one call, on the invoker's request or where you can name the risk in the change that warrants it.
Record each peer's reported `model` and `effort` as its strength note for the round, and say in it where `strength_pin=differs`: the helper then reviewed at another strength than the one pinned.
`model=null` is that note and never a reason to launch again.

**Reading the result.**
For `passed` or `issues`, `review_file` is the peer's full review as plain text: read that file in full before applying verdict logic and relay every finding from it verbatim.
Never look for the review anywhere else, guess a filename, or parse a provider-specific envelope.
On `passed`, `basis=unstated` means the review does not say what it checked: still a pass, and said in that peer's entry for the round.

**The one stop is exit status 3.**
It means a provider the script launched could not be proved dead (`teardown=survivor`, with its `pid`): stop the cycle and escalate for operator intervention, with no retry, next entry, or publication.
Any other non-zero exit is the script's own failure, never a verdict: record that peer as `failed` for the round, with the script's stderr line, and continue.

**The round's record.**
Before deciding a round, read what was launched for it: `peer.sh record --artifact-root "$artifact_root" --round "$round"`.
It prints each launch's last answer, or `outcome=not-launched`.
Each answer names its `provider`, and `--provider <id>` narrows the read to one peer.
Write a peer with no launch in the round up as one that was not launched, never as an unavailable one; `outcome=started` is a launch cut off before it answered, and is said as that.

**Compact pass-note consumption.**
Read the review at `review_file` and copy only the bounded bullets below its exact `NOTES (advisory; not necessarily fixes)` heading into the structured peer `notes`; do not import the verification line, issue prose, reasoning, or any text outside that section.
The workflow consumer revalidates the structured value independently: preserve at most three exact `- path:line — note` bullets whose note is at most 15 words, discard every malformed, over-budget, or surplus bullet, and return an empty value when none survive — and drop the value whole for any outcome other than `passed`/`issues`, since a peer that reached no verdict wrote no NOTES section, so bullets arriving beside `unavailable`, `timeout`, `failed` or `forfeited` (which is also where an unrecognized outcome lands) are a misparse of output the stage judged unusable rather than advice.
Surface the surviving bullets under that peer's entry for the round in the cycle result; the standalone summary logs those bullets compactly, the batch summary returns them in each task's `peerRounds`, and a clean pass remains only the usual one-line outcome.
The extraction reads that file and nothing else.
Pass-notes remain advisory human-facing output in every mode: never include them in a fixer or final-confirmation prompt, and never let them open a fix round or cause edits.

**Outcome vocabulary.**
Whichever path launched the peer, `peer.sh` reports one vocabulary: `passed` and `issues` feed the gate; `unavailable` (missing binary, logged out, auth/usage exhaustion), `timeout` (after the one retry), `forfeited` (empty or unintelligible output), and `failed` (provider crash or exhausted retry) are explicit non-blocking round outcomes.
Carry its `reason` exactly, an empty one included, and never invent or paraphrase one: that exact value is what the batch throttle reads.
Anything that is not `passed` or `issues` is non-blocking — normalize an unrecognized outcome the same way rather than letting it fall through.

**Batch concurrency is an optimistic session-local adaptive throttle.**
Start with no cap.
A `timeout` or `failed` outcome is trouble.
A `forfeited` outcome is trouble only when its exact retained reason maps to empty/garbled output: the script's own literals `empty output` and `garbled output`, or the helper literals `provider exited 0 with an empty final message` and `provider exited 0 but produced a malformed/unparseable response`.
Do not substring-match or paraphrase reasons; in particular, `provider exited 0 but emitted no recognizable VERDICT token`, other forfeitures, and auth/usage `unavailable` outcomes are not throttle events.
On the first trouble, cap new launches at `max(2, min(8, current in-flight))`; never kill calls already in flight, and queue launches beyond the cap.
Each later trouble cluster halves the cap as `max(2, floor(cap / 2))`: a cluster is one cap generation, so only trouble from a call launched under the current cap can step it down and results from calls already in flight at the prior step cannot collapse it again.
The floor of 2 applies whichever rule produced the cap.
The counter is shared by every peer launch in this orchestration session, has no cross-container coordination, resets next session, and every step-down is surfaced in the run summary.

## The delegated rebase step

Bringing one entry's branch onto its freshest base — its own base ref, or its parent's new tip within a stack — is a **delegated** step with a single brief, defined here and referenced rather than restated by the skills that rebase: `address-review` and `address-reviews` name the points they run it at and the argument that opts out, and neither respecifies what the step does.
A workflow brief handed to a subagent that has read no skill renders this step inline instead — the one sanctioned exception, and it may not restate it anywhere else.
The caller **never runs the rebase in its own turn**: it spawns a fresh subagent for it, exactly as it does for a fixer.

The step is two files beside this one.
`rebase-brief.md` is how it is carried out, and the rebaser reads it rather than you restating it.
`delegating-a-rebase.md` is the caller's half: the facts `rebase-facts.sh` reads before a point and after a replay and what each answer decides, what the rebaser's prompt has to carry, how ranges are named after a rebase, the parent-first order of a stack, and what to do with a no-op, a halt, and a replayed tree.
Read `delegating-a-rebase.md` in full when a rebase point is reached, and not before: a cycle whose caller rebases nothing never reads it.

## Escalation: open questions

An `escalated` disposition raises an open question for the human.
The format a question is recorded in, the checks on its `id` and on the disposition that names it, how a later pass retires a superseded question, and how questions surface in the cycle's result are `open-questions.md`, beside this file.
Read it in full the first time the cycle holds an open question — a pass returned an `escalated` disposition, a delegated rebase halted, or the invoker handed one in — before adopting or relaying anything that names one; a cycle in which nothing is escalated never reads it.
Until then a prompt needs only the file's path: a Fixer is told that a new question takes the shape that file gives, and reads it itself before it escalates.

## Artifact types

The cycle reviews more than code; the invoker names the type, the Reviewer's prompt and the peer's evidence carry it, and their briefs say what each is checked for:

- **code** (default) — a committed diff, built or typechecked first at the round's stated tier.
- **prose** — a drafted task file or document; there is no build to run.
- **decision** — an applied decision's diff, held to exactly the locked option.

## Artifacts and hygiene

Every cycle uses its own unique artifact directory outside the worktree — suffix the cycle slug, reduced first to a single path segment, or create it with `mktemp -d` — never a fixed shared filename: parallel cycles share one scratchpad, and fixed names have crossed review streams between concurrent runs before.
A slug is routinely a branch name, and the `/` in one splits the suffix into a parent directory: `mktemp` refuses that outright, and a `mkdir -p` path takes it silently, nesting the round history where nobody will look for it.
The full round history (reviewer reports, peer output, fixer packets) lives there, as does any build or validation output a role redirects to a file; the cycle's result carries the pointer, not the prose.

## Running it as a drop-in

Invoked directly, resolve the target first: an explicit worktree, branch, diff range, or file set — else the current checkout's uncommitted change or unpushed branch.
Round 1's fixer is the implementer: for an uncommitted ad-hoc change it commits the change as given (no rewriting) so review runs against committed state; for a drafted task or doc it is the drafting itself.
Then run the loop to its verdict.

Report at the end: the verdict and rounds used (and whether the cap was hit), every finding with its disposition, open questions in the format of `open-questions.md`, any deviation from a locked decision, peer participation (note an unavailable/disabled/forfeited peer once with its reason, plus any discarded ungrounded findings), and the artifact directory.
