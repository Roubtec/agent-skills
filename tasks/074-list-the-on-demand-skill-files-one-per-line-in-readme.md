# 074 — List README's on-demand skill files one per line

## Why this task exists

README → "Helpers bundled inside a skill" used to hold every bundled helper and shim in one paragraph, and every task that added a helper conflicted there on every rebase. PR #158 split the helpers and the shims into lists, one item per line.

The same section still keeps one growing list inside a single paragraph: the sentence that starts "A skill also keeps there the rules only some of its runs need". It now enumerates nine on-demand files, from `address-review/disposition-record.md` to `rebase-stack/delegated-unattended-mode.md`, in about 180 words on one line. In the merge train of 27 November 2026, three of the five PRs that conflicted (#161, #166, #162) did so in that one line, because each added its own file to it. Each needed a hand insertion. A list with one file per line makes such additions merge cleanly.

## Scope

Included:

- Rewrite that paragraph as a lead sentence ("A skill also keeps there the rules only some of its runs need, so the rest do not carry them:") followed by a list, one file per line, each with its existing parenthetical about when it is read. The closing clause ("each of which `SKILL.md` sends a run to read in full when its case arises") moves to the lead sentence or follows the list.
- Do the same for any other paragraph in "Helpers bundled inside a skill" that enumerates files one after another, if one exists when this is picked up. Name it in the PR.

Out of scope:

- Changing what any entry says, beyond splitting.
- Any other README section.

## Context and references

- `README.md` → "Helpers bundled inside a skill": the two lists PR #158 made ("One shim per line…" and "The scripts, likewise one per line:") are the model.
- `AGENTS.md`: one line per paragraph in Markdown.
- `scripts/test-skill-bundled-files.mjs` and `scripts/test-address-review-reconcile.mjs` read README. Check that neither pins the old sentence.

## Target files or areas

`README.md` only, plus a suite only if it pins the sentence's current shape.

## Implementation notes

Keep every file name in backticks exactly as now, since suites and readers grep for them. Keep the order, which groups the files by skill.

## Acceptance criteria

- Each on-demand file README lists sits on its own line, with its parenthetical unchanged.
- No file name is lost: the backticked names in the section are the same set before and after.
- markdownlint and every suite `tests.yml` runs pass.

## Validation

`npx --yes markdownlint-cli2@0.23.2 "**/*.md"` and the Node suites. Compare the backticked names in the section before and after with a one-line `grep -o` over each version.

## Review plan

Diff the section word by word and confirm the change is only line breaks, list markers and the moved closing clause.
