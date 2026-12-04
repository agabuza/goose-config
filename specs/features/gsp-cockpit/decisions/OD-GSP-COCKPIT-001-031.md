id: OD-GSP-COCKPIT-001-031
title: What is the one stated age format, and when does it switch to
  days?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §6.3, FR-023, FR-064 (new)
supersedes: none
enforced_by: tests/cockpit FR-064
revisit_when: a row width budget other than six columns is adopted
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found `153h33` beside `1h53m` and `45m27s` on
one screen. Verified against the code: `age_text()`
(`libexec/gsp-cockpit:2501-2509`) is internally consistent — `<60s`
reads `%ds`, `<3600s` reads `%dm%02ds`, else `%dh%02dm`, with no day
unit at any threshold — but `age_cell()` (line 4294-4300) then does
`age_text(seconds)[:AGE_WIDTH].rjust(AGE_WIDTH)` with `AGE_WIDTH = 6`
(line 3821): `"153h33m"` is seven characters and is sliced to
`"153h33"`, silently dropping its trailing unit letter, while the
shorter strings survive whole. This was never three format branches
disagreeing; it was one format's output being truncated by a fixed
column width without regard for whether the cut lands mid-unit.
Settled, one stated format, applied without truncation:

- `<60s` → `<n>s`
- `60s`-`<1h` → `<n>m<ss>s`
- `1h`-`<48h` → `<n>h<mm>m`
- `≥48h` → `<n>d<hh>h`

and the age column's own width is sized to the longest string this
format can produce at the precision shown (`999d23h`, 7 characters),
not to an arbitrary fixed six — a format MUST NOT be cut to fit a
column; the column fits the format.

**Why 48 hours and not 24.** `stall-suspected`'s own default-view
window (FR-051) is 24 hours; using the same number for the age
format's own day cutover would make "shown in the default view" and
"still shown in hours" the same boundary, which invites reading one as
implying the other. 48 hours keeps them visibly distinct.
