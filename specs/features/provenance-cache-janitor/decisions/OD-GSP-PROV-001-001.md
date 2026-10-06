id: OD-GSP-PROV-001-001
title: Does `roadmap_pr`/`roadmap_section` need its own PR-body line so it …
status: accepted
decided_by: owner
date: 2026-10-06
scope: ENS-GSP-PROV-001 FR-007
supersedes: none
enforced_by: none
revisit_when: a roadmap link is lost to cache deletion
---
**title:** Does `roadmap_pr`/`roadmap_section` need its own PR-body line
so it survives cache deletion too?

no — no third PR-body line; roadmap attribution stays local-only in
`$CACHE/build-pr<N>.receipt` (the interim default)

No longer blocks MERGE of the implementing PR (#77, merged 2026-10-06).

## Background (moved from ENS-GSP-PROV-001 §0.1)

FR-004's rebuild makes the spec-PR -> impl-PR -> status chain fully
recoverable from GitHub alone, per the problem statement's own words: "the
local file is a cache that can be deleted." `gsp receipts link`'s
`roadmap_pr`/`roadmap_section` fields (bin/gsp:2394-2403) are the one
exception — nothing on GitHub records them, so FR-007's merge step can only
carry them forward from a `build-pr<N>.receipt` file that still exists on
disk; deleting the cache loses them permanently, same as today. A stricter
design would add a third body line (e.g. `Roadmap: #<pr> <section>`) so this
one field is cache-deletable too. **Interim default (FR-007): no third line
in this unit** — `roadmap_pr`/`roadmap_section` stay local-only and
non-recoverable-after-deletion, an explicitly named gap rather than a silent
one; everything else §6's metric measures (the spec/impl/status chain) is
fully recoverable. This is OD-GSP-PROV-001-001, accepted by the owner on
2026-10-06.
