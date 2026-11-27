# 069a — Make `dc-enter` and `test-dc-helpers.sh` work under bash 3.2

## Why this task exists

Every bundled helper's contract is bash 3.2. CI checks that each one *parses* under 3.2 (the `bash32` job runs `scripts/check-bash32-syntax.sh` in the `bash:3.2` image), but nothing *runs* the helpers or their suites there.

While delivering task 069, PR #168 found that `scripts/test-dc-helpers.sh` does not pass under real bash 3.2, on `main` as well as on its branch, for two separate reasons the parse job cannot catch:

- **The suite's own code:** a `$(case … esac)` inside a command substitution in section (a), "stdout purity and the calling convention", is a parse error under 3.2. bash 3.2's `-n` does not parse the body of a double-quoted `"$(...)"`, so the check passes and the run fails.
- **The helper itself:** `dc-enter` exits 1 under 3.2 when the source path contains a single quote, which section (k) exercises ("clone-root hygiene: separators, absoluteness, newlines, and quoting"). That aborts the rest of the run.

The second is a defect in a shipped helper against its own contract, not only a test problem. `plugins/dev-skills/bin/dc-enter` is canonical in this repository and powbox bakes its copy from here (see task 069), so the fix belongs here. #168's description says both want a follow-up task. This is it.

## Scope

Included:

- `dc-enter` handles a source path containing a single quote under bash 3.2, with the same result it gives under a modern bash.
- `scripts/test-dc-helpers.sh` parses and passes under bash 3.2, every section, as well as under the runner's bash.
- The same 3.2-only construct, if a sweep finds it elsewhere in `dc-enter` or `dc-remove`.

Out of scope:

- Adding a CI job that runs suites under bash 3.2. That is a decision for all suites at once, not for one; mention in the PR what it would take.
- Changing what either helper accepts or refuses.

## Context and references

- `plugins/dev-skills/bin/dc-enter`, header and the "Path helpers", "Clone root" and "Arguments" sections. The single-quote failure is in whatever path handling section (k) drives. Find it by reproducing first, not by reading.
- `scripts/test-dc-helpers.sh`, sections (a) and (k), named above.
- PR #168's description, its "bash 3.2" paragraph: the original finding.
- `scripts/check-bash32-syntax.sh` and the `bash32` job in `.github/workflows/tests.yml`: what is checked today.
- Recipe for running a suite under 3.2: `docker run --rm -v "$PWD":/w -w /w docker.io/library/bash:3.2` with `apk add git jq coreutils findutils gawk procps` inside, and `ln -s /usr/local/bin/bash /usr/bin/bash` if the suite pins `PATH`. In powbox, `docker` is the `podman` shim and works unchanged.

## Target files or areas

`plugins/dev-skills/bin/dc-enter`, `scripts/test-dc-helpers.sh`, and `plugins/dev-skills/bin/dc-remove` only if the sweep finds the same construct there.

## Implementation notes

- Reproduce both failures under `bash:3.2` before changing anything, and record the exact failing line and message in the PR.
- Keep the scripts' existing discipline: no load-bearing pipe, paths captured without losing a trailing newline, and every refusal naming what it refused.
- The fix for the suite's `$(case … esac)` is the usual 3.2 one: give each `case` pattern its leading parenthesis, or move the `case` out of the command substitution into a function.

## Acceptance criteria

- `bash scripts/test-dc-helpers.sh` passes in the `bash:3.2` image, with all sections run, and still passes under the runner's bash.
- `dc-enter` given a source path containing a single quote behaves the same under 3.2 as under a modern bash, and a check in section (k) covers it.
- `scripts/check-bash32-syntax.sh --require 3.2` still passes.

## Validation

- Run the suite under `bash:3.2` and under the default bash, and run every other suite `tests.yml` runs, plus `shellcheck`.
- Undo the helper fix on a throwaway copy, after committing, and confirm the suite fails under 3.2.

## Review plan

Check that the fix is a 3.2 portability change and not a change of behavior: diff each helper's output under both shells for the single-quote case and for an ordinary path.
