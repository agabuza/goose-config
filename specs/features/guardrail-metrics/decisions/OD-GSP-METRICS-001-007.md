id: OD-GSP-METRICS-001-007
title: The correlation key is used when present and never required
status: accepted
decided_by: owner (2026-11-13, problem statement)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-012; reads against ENS-GSP-TELE-001
supersedes: none
enforced_by: tests/metrics (the no-key fixture: B8 null with a reason)
revisit_when: the ENS-GSP-TELE-001 amendment lands and B8 is still …
---
**scope:** ENS-GSP-METRICS-001 FR-012; reads against
ENS-GSP-TELE-001 and its parallel correlation-key amendment

**revisit_when:** the ENS-GSP-TELE-001 amendment lands and `B8` is
still `null`, which would mean the key's shape is not the one assumed

**Accepted, the owner's own words.** Per-PR and per-round cost
attribution depends on the correlation key from the parallel
ENS-GSP-TELE-001 amendment, and is specified as "used when present,
never required".

Checked 2026-11-13: that amendment is not in this repository.
`gh pr list --repo agabuza/goose-config --state open` returns `[]`,
and ENS-GSP-TELE-001 stands at v1.0.4 with no such requirement. So the
key is absent today, `B8` is `null` with the reason `no correlation
key`, and the snapshot's coverage says so. Nothing in §5 waits on it.

The same clause settles the token basis. ENS-GSP-TELE-001 FR-013 today
calls it the *effective* token count — `total_tokens` when it strictly
exceeds `input_tokens + output_tokens`, else that sum
(`libexec/gsp-usage:24-30`). The problem statement names the amended
label `total_incl_cache`. FR-014 stamps whatever TELE-001 names, so
the rename costs one string and no clause here.
