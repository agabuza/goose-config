# Specs

The specification corpus for `agabuza/goose-config`. Read through
`libexec/gsp-spec-index` (`gsp spec ...` / `gsp reading ...`), never by
scanning line ranges by hand.

**Reading order:** `constitution.md`, then only the specification and the
decision records a task names. Nothing else is loaded by default.

## 1. What this is

This repository is the shareable Goose configuration: `bin/gsp`, recipes,
`config.yaml`, and the sync tooling that keeps an installed
`~/.config/goose` and this repo in step. It is not the storefront project
that `bin/gsp` orchestrates against — that project's specifications live
in `agabuza/ensans-storefront` under ENS-WORKFLOW-001, and this corpus does
not feed `bin/gsp`'s `constitution_text()` (which reads `$GSP_MAIN`, the
storefront checkout, by default). This corpus governs changes to the
orchestrator's own code.

## 2. Document map

Run `gsp spec map`. Each document carries its own one-sentence map as a
`**Map:**` header line, and the renderer assembles them from the corpus
sorted by document id; the gate run on a push to main carries the same
render in its job summary, beside the decisions register
(ENS-GSP-CFREE-001 FR-016). A hand-kept entry per document lived here
until 2026-12-20 and was shared by 17 of the 139 independent PR pairs of
that run, which is what FR-015 forbids.

## 3. House rules

See `constitution.md` (H-01–H-06).

## 4. Decisions and state

One file per decision under `**/decisions/`, generated into
`state/decisions.md` by `gsp state write`, which also writes
`state/queue.md`. Neither state file is edited by hand.
