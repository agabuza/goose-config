id: OD-GSP-COCKPIT-001-024
title: What further evidence ties an otherwise-unattributed run, and
  what residue honestly stays unattributed?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-04
scope: ENS-GSP-COCKPIT-001 §5.1, FR-057 (new)
supersedes: none
enforced_by: tests/cockpit FR-057
revisit_when: a lane gains a local record of its own run id before its
  pid file is removed
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-04 measurement found 86 of the operator's 525 streams still
`unattributed` after the two prior records in this round, and
suggested the operator's own further evidence: the run id
`<date>-<time>-<pid>` reconstructed from
`gsp: starting command '<cmd>' (pid N)` (`bin/gsp:6471`, the pid half)
plus the stream's own `launch: started=` header line (the timestamp
half), joined to `$GSP_CACHE/incidents.log` and `retro/ledger.tsv` rows
carrying that run id. Verified against the code: `GSP_RUN_ID` is built
as `$(date +%Y%m%d-%H%M%S)-$$` (`bin/gsp:95`) in the same `gsp` process
`launch` already `exec`s, so reformatting `started` to that pattern and
appending the pid the starting-command line names reconstructs the
exact id the ledger and incident rows already carry; no such
reconstruction exists today — `cache_hint()`
(`OD-GSP-COCKPIT-001-023`) is the only attribution path a recordless
stream has. Settled: where a stream's
log carries both lines, the reconstructed run id selects the
`incidents.log` and `retro/ledger.tsv` rows whose own run id matches,
and the project and run resolve from the PR or spec column those rows
carry — graded `inferred`, one level less certain than FR-045's own
cache-path inference because the join crosses two files by a
reconstructed key instead of reading one line directly.

**The honest residue.** A stream with no `gsp: starting command` line
(a lane killed before that line printed), or whose parsed run id
matches no row in either file (the row has since been archived or
swept), stays `unattributed` — carrying no run grouping and reading no
cache, exactly as FR-005 already states, and counted separately in the
snapshot from the newly-attributed class so the two are never
conflated.

**Why this is additive, not a revision of FR-045.** FR-045's cache-path
inference reads one line and is `inferred` with high confidence; this
join reads two files by a parsed key and is correctly a step weaker.
Keeping them as separate requirements lets a reader tell which
confidence a given attributed stream actually carries.
