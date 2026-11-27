# 070a — Scope `publish.sh`'s Summary read to its PR, and record `reviews.sh`'s parser limit in its contract

## Why this task exists

Two small loose ends in `address-review`'s helpers, found in the reap sweep of 27 November 2026. The maintainer decided both the same day (see the decisions below):

1. **`publish.sh` (task 053) reads the PR's issue comments unscoped.** Before posting the Summary comment, its "the Summary" section reads `repos/<repo>/issues/<N>/comments` with `gh api --paginate` and checks whether the same user has already posted the same body. Nothing checks that the comments came from this PR. Its neighbours, `gh-review-threads.sh` and `reviews.sh`, avoid unchecked `--paginate` for exactly this reason: run concurrently with other `gh` calls, a response has once carried another PR's objects. Here the worst case is a skipped Summary (another PR's identical body matched) or a duplicate one. That is rare, but it is the one read in the family without the check.
2. **`reviews.sh` (task 070) has a known limit recorded only in PR #165's description.** A `---` rule or a `- **Label:** …` bullet inside the text of the *last* entry of a suppressed-comment block cuts that entry's text short, while `parsed` stays true. The entry keeps its file, line and leading text, and the review's full body is in the same listing line. None of the 16 real entries had such a line. The script's header is its contract and does not mention this, and no test pins today's behavior.

Decisions (maintainer, 27 November 2026): item 1 gets the narrow filter, not full manual paging. Item 2 gets documented and pinned, not fixed. Host support, which also differs between the two scripts (`publish.sh` takes github.com only, because its thread fetcher reads no other host), stays as it is.

## Scope

Included:

- In `publish.sh`'s Summary read, keep only comments whose `html_url` belongs to this PR, matched the way `reviews.sh`'s `outside()` matches: lower-cased, the URL equal to `https://github.com/<owner>/<repo>/pull/<N>` or continuing it with `#`, `/` or `?`.
- A paragraph in `reviews.sh`'s header, next to what it says about the suppressed-comment block, stating the limit and what survives it.
- Test rows: a foreign comment carrying the same body does not make the Summary read `present`; a last entry holding a `---` line is cut at it, with `parsed:true` (pinning today's behavior, so a change becomes visible).
- Both mirrors' copies, which the suites hold byte-identical.

Out of scope:

- Replacing `--paginate` with manual paging, and making the read fail closed.
- Fixing the parser limit (#165 sketched two approaches).
- Host support in `publish.sh` or `gh-review-threads.sh`.

## Context and references

- `plugins/dev-skills/skills/address-review/publish.sh`, section "the Summary": the `gh api --paginate` read and the `jq` filter that sets `prior`.
- `plugins/dev-skills/skills/address-review/reviews.sh`: the header's description of `suppressed`, and `outside()` for the URL match.
- `scripts/test-address-review-publish.sh` (its "a second run posts nothing twice" section) and `scripts/test-address-review-reviews.sh`: where the rows go.
- PR #165's description, the limitation bullet. PR #153's description, the Summary de-duplication.
- README → "Safety posture": accident guardrails, not a security boundary. Prefer the narrow fix.

## Target files or areas

Both mirrors of `address-review/publish.sh` and `address-review/reviews.sh`, `scripts/test-address-review-publish.sh`, `scripts/test-address-review-reviews.sh`, and the README paragraphs for those suites if what they cover is listed there.

## Implementation notes

- `publish.sh` already knows `$REPO` and `$PR`, and accepts github.com only, so the URL prefix is fixed. Build it once, lower-cased.
- The filter only narrows what can match. A comment it drops cannot make the Summary read `present`, so the change cannot cause a missing Summary.
- Two existing rows in `test-address-review-publish.sh`'s section 2, "another user's equal comment is not this run's Summary" and "nor is a different comment of the authenticated user", build their comment with `html_url: "u"`. Once the filter is in, those comments are dropped for their URL, and both rows would pass even with the author or body check deleted. Give them an in-PR `html_url` (for example `https://github.com/acme/widgets/pull/7#issuecomment-2`, with the suite's own repository and PR number) so each keeps pinning its own check.
- Keep the header paragraph to what a caller needs: the shape that triggers the limit, what is lost, what is kept, and that `parsed` does not signal it.

## Acceptance criteria

- With a comment from another PR carrying the same author and body in the listing, `publish.sh` posts the Summary rather than reporting `summary=present`, and a test shows it.
- The section 2 rows for another user's equal comment and the user's different comment carry in-PR URLs, and each fails when its own check (author, body) is removed.
- `reviews.sh`'s header states the last-entry limit, and a test pins the cut-short text with `parsed:true`.
- The two mirrors of each script stay byte-identical, and every suite `tests.yml` runs passes.

## Validation

- `bash scripts/test-address-review-publish.sh`, `bash scripts/test-address-review-reviews.sh`, `shellcheck` on both scripts, then the full `tests.yml` command set.
- Drop the new filter on a throwaway copy, after committing, and confirm the publish suite fails.

## Review plan

Confirm the filter can only make `present` rarer, never a write that skips a check, and read the header paragraph as a caller deciding whether to trust an entry's text.
