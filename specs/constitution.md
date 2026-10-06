# goose-config Constitution

**Version:** 1.0.0
**Status:** Proposed — ENS-GSP-CORPUS-001 FR-002.
**Load:** every role `gsp` runs in this repository loads this file first.

## Rules

1. **H-01 Gate.** The gate is `bash tests/run`. In addition, every recipe
   under `recipes/` must parse as YAML, no line added or modified by a
   change may exceed 80 columns, and no file's execute mode may change
   unless the change explicitly adds a new executable script. There is
   no pnpm and no Node project here, and `gsp gates` (which targets pnpm
   in the separate `GSP_MAIN` checkout) does not apply to this repo.
2. **H-02 Language.** Bash stays `set -euo pipefail`-clean. New logic
   that needs real data structures (parsing, comparison, anything beyond
   string/line plumbing) goes into Python under `libexec/`, with a test
   for it under `tests/`.
3. **H-03 Recipe versions.** Every recipe a change touches bumps its own
   `version:` field.
4. **H-04 Secrets.** No secrets, keys or tokens are committed. The
   `.gitignore` rules stand; extend them if a new local-only path
   appears, never narrow them.
5. **H-05 Merging.** Nothing merges without the owner. ENS-WORKFLOW-001
   §5 (the reviewer/fixer merge gate) applies here exactly as it does in
   the storefront repo: this corpus produces PRs to be read and merged
   by a human, never by an agent.
6. **H-06 Boundary.** Behaviour visible to the storefront workflow
   (ENS-WORKFLOW-001, in `agabuza/ensans-storefront`) is out of scope
   for specifications in this repository. A change here may harden how
   `gsp` runs that workflow; it may not redefine the workflow itself.
7. **P-01 Precedence.** This constitution > an accepted decision record >
   the governing specification > `specs/README.md`.
8. **M-01 Merging.** See H-05 and ENS-WORKFLOW-001 §5 — never merge or
   enable auto-merge.
