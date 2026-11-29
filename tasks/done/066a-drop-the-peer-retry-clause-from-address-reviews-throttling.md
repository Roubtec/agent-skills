# 066a — Drop the peer-retry clause from `address-reviews`' throttling, and widen the sweep that should have caught it

## Why this task exists

Task 066 made "The peer step" in `review-cycle/SKILL.md` the only place that describes how a peer is launched, and the sweep that holds it there only looks for the word `background`.
One sentence older than that task still describes peer launch behaviour, and contradicts the peer step.

`address-reviews/SKILL.md` → "Adaptive throttling (width from real constraints)" says that repeated peer-side rate, transient usage or capacity failures are a signal to reduce the next fan-out "(and retry each affected invocation at most once)".
The peer step says the opposite: the caller does not "background, poll, retry, or externally signal the call", because `peer-review-run` and `peer.sh` own transient-only retry inside the one call.
The peer step also holds the only batch throttle, "Batch concurrency is an optimistic session-local adaptive throttle", which sets its cap from the exact `timeout`, `failed` and `forfeited` reasons.
So a batch orchestrator that reads `address-reviews` and meets a peer `timeout` or `failed` has a written licence to run `peer.sh` a second time and a second throttle rule to apply, both of which the peer step forbids.

The reaping sweep for task 066 found this.
The rest of that task was delivered as specified.

## Scope

Included:

- **Delete the peer clause from that sentence in both mirrors** (`plugins/dev-skills/skills/address-reviews/SKILL.md` and `codex/dev-skills/skills/address-reviews/SKILL.md`).
  The paragraph keeps what only a batch of PR entries adds: each entry starts one peer process, so the peer's launches count toward the peer step's batch throttle, and a definitive auth or usage exhaustion marks the peer unavailable without blocking own-harness review.
  Point at the peer step's throttle instead of restating it; prefer deleting a sentence to rewording it, as task 066's notes asked.
- **Widen the retirement sweep** in `scripts/test-review-cycle-retirement.mjs`, the check that builds `backgrounded` and `unsent`, so it also reports a consumer line that pairs `retry` with a peer launch or invocation outside the peer step's own "do not background, poll, retry, or externally signal the call" line.
  Watch it fail on today's text before the deletion.
- **Re-check the other consumers** (`address-review`, `address-tasks`, `address-tasks-serialized`, both mirrors) for the same thing with the widened sweep, and remove anything it finds.

Out of scope:

- The peer step itself, its throttle, and `peer.sh`.
- Provider `429`/`529` pressure on the orchestrator's own subagents, which `address-tasks` → "Adaptive throttling" governs and `address-reviews` inherits.

## Context and references

- `plugins/dev-skills/skills/review-cycle/SKILL.md` → "The peer step", the sentence that sets the caller-side wait and forbids a retry, and the paragraph beginning "Batch concurrency is an optimistic session-local adaptive throttle".
- `plugins/dev-skills/skills/address-reviews/SKILL.md` → "Adaptive throttling (width from real constraints)", the sentence beginning "Because concurrent entries each invoke the peer".
- `scripts/test-review-cycle-retirement.mjs`, the check whose detail is `JSON.stringify({ backgrounded, unsent })`.
- `scripts/skill-mirror-parity-allowlist.json`, if the edit moves a structural difference between the mirrors.

## Acceptance criteria

- No skill in either mirror tells an orchestrator to retry a peer invocation, and the `address-reviews` throttling paragraph sends its reader to the peer step's batch throttle.
- The retirement sweep fails on the sentence as it stands today and passes after the deletion.
- The full test set passes.

## Validation

- Run every suite `tests.yml` runs and `markdownlint-cli2`.
- Restore the deleted clause in a scratch copy and watch the widened sweep name it.
