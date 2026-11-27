# 074 — List README's on-demand skill files one per line

## Why this task exists

README → "Helpers bundled inside a skill" used to hold every bundled helper and shim in one paragraph, and every task that added a helper conflicted there on every rebase. PR #158 split the helpers and the shims into lists, one item per line.

The same section still keeps one growing list inside a single paragraph: the sentence that starts "A skill also keeps there the rules only some of its runs need". It now enumerates nine on-demand files, from `address-review/disposition-record.md` to `rebase-stack/delegated-unattended-mode.md`, in about 180 words on one line. In the merge train of 27 November 2026, three of the five PRs that conflicted (#161, #166, #162) did so in that one line, because each added its own file to it. Each needed a hand insertion. A list with one file per line makes such additions merge cleanly.

## Scope

Included:

- Rewrite that paragraph as a lead sentence ("A skill also keeps there the rules only some of its runs need, so the rest do not carry them:") followed by a list, one file per line, each with its existing parenthetical about when it is read. The closing clause ("each of which `SKILL.md` sends a run to read in full when its case arises") moves to the lead sentence or follows the list.
- The same split for the paragraph before it, "The same folder can carry prose that only a subagent reads…", which lists five files inline: `subagent-boundary.md`, `review-cycle/rebase-brief.md`, `review-cycle/fixer-brief.md`, `reviewer-brief.md` and `peer-brief.md`. Keep its lead clause and the closing sentence about how each brief is read. The three review briefs share one clause ("which hold each review role's own rules"), so they stay together on one list line with that clause, rather than repeating or rewording it.
- Removing the connectors that joined the entries in prose (the commas and "and"s between them), since a list needs none.

Out of scope:

- Changing what any entry says, beyond splitting and those connectors.
- Any other README section.

## Context and references

- `README.md` → "Helpers bundled inside a skill": the two lists PR #158 made ("One shim per line…" and "The scripts, likewise one per line:") are the model.
- `AGENTS.md`: one line per paragraph in Markdown.
- No suite reads `README.md` as of this task's writing. Re-check with `git grep -n README scripts/` when picking it up: the hits today are fixture strings only.

## Target files or areas

`README.md` only.

## Implementation notes

Keep every file name in backticks exactly as now, since readers grep for them. Keep the order, which groups the files by skill.

## Acceptance criteria

- Each file in both paragraphs sits on its own list line, except the three review briefs, which share one, with its parenthetical or `which` clause unchanged.
- No file name is lost: the backticked names in the section are the same set before and after.
- markdownlint and every suite `tests.yml` runs pass.

## Validation

`npx --yes markdownlint-cli2@0.23.2 "**/*.md"` and the Node suites. Compare the backticked names in the section before and after with a one-line `grep -o` over each version.

## Review plan

Diff the section word by word and confirm the change is only line breaks, list markers, the removed connectors and the moved closing clauses.
