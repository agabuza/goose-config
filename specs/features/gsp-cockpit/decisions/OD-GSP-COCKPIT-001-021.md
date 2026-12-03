id: OD-GSP-COCKPIT-001-021
title: Where is the rendered prompt read from, and what retains it?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-03
scope: ENS-GSP-COCKPIT-001 §5.13, §5.14, FR-049
supersedes: none
enforced_by: tests/cockpit FR-049
revisit_when: a recipe parameter this amendment did not anticipate
  needs its own recorded source
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
brief named two options and asked this amendment to settle where the
rendered prompt is read from and its retention: "recipe file + recorded
parameters, or a per-call prompt file `gsp` writes." Settled on the
first: the recipe's own file and `version:` (`recipe_file`,
`recipe_version`, `bin/gsp:887-906`), its already-resolved parameters
(max-turns cap and source, context limit, provider/model pin), and the
operator's own brief or focus text, read from the stream's recorded
argv or the file `gsp` already writes for a brief it hands through a
file rather than argv.

**Why not a new per-call prompt file.** The Skeptic ask (point 3)
flagged that a new per-call prompt artifact would duplicate ground the
provenance cache janitor already covers, and asked this amendment to
route any new artifact through the janitor's own pruning rather than
define a new retention rule. The cleaner resolution is that **no new
artifact is needed at all**: every piece a rendered prompt requires is
already recorded somewhere `bin/gsp` writes today. Rendering it is a
pure composition over existing evidence (§6.2), so there is nothing to
prune and nothing to ask the janitor to own.
