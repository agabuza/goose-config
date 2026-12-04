id: OD-GSP-COCKPIT-001-023
title: Which lines may a cache be inferred from, and must the path be
  canonical before it is compared?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §5.1, FR-045
supersedes: none
enforced_by: tests/cockpit FR-045
revisit_when: a new gsp-printed line shape needs its own cache-path
  suffix added to CACHE_HINTS
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found `unknown+gsp-goose-config~1` (cache
`/.cache/gsp-goose-config`) and `unknown+outbox` (cache `/outbox`) both
read out of the `launch: args=` header line — an operator brief
quoting `~/.cache/gsp-goose-config/pr168-round3…` — or out of a
reviewer's echoed path, not out of a line `gsp` itself printed.
Verified against the code: `cache_hint()` (`libexec/gsp-cockpit:354-363`)
scans every line of the log for `CACHE_HINTS`'s three suffix patterns
(`/pr<N>-round<N>.md`, `/case/pr<N>.json`, `/specloop-pr<N>.state`) with
no check on which line carries the match — so a path quoted inside the
`launch: args=` header, or echoed back by a reviewer's own output
captured in the same log, matches exactly as readily as a line `gsp`'s
own `note()` calls print (`bin/gsp:7445`, `:4610`, prefixed `"gsp: "`).
Settled: a cache is inferred only from a line that itself begins with
the `gsp: ` prefix `note()` writes **and** carries one of the three
suffixes — never from `launch: args=`, never from a bare substring
elsewhere in the log — and the matched path is canonicalized
(`os.path.abspath` after `os.path.expanduser`) before it is compared
against any other cache, including the one a real launch record names
(OD-GSP-COCKPIT-001-022).

**Why anchor on the prefix instead of widening the suffix set.** The
suffix alone is not the operator's defect: the suffix shapes are
already specific. The gap is that nothing requires the match to come
from a line `gsp` printed rather than one captured verbatim from
something else that happened to quote the same shape — exactly the
risk §9's "a coincidental path substring is read as a cache" row
already named and the fix this record closes.
