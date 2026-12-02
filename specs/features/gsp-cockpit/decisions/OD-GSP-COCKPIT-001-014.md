id: OD-GSP-COCKPIT-001-014
title: Does the cockpit derive its own state, reuse a report, or cache?
status: accepted
decided_by: owner (by merge of PR #241)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §2.5, §4, §5.1, §8, FR-005, FR-018
supersedes: none
enforced_by: tests/cockpit FR-005 and FR-018
revisit_when: a refresh over a real lanes root is measured too slow
---
**revisit_when:** a refresh over a real lanes root is measured too slow
to be interactive, which is the only thing a store would buy.

**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 overnight-run instruction — "unblock yourself by making
decisions rather than waiting on me" — delegates this call, effective
on merge of PR #241. Three parts, one subject. The cockpit
derives lifecycle, health and progress itself; it keeps no store of its
own; and it reads a stream's evidence from the cache the stream's own
launch record names, never from the cockpit process's inherited
`GSP_CACHE`.

**Why not reuse an existing report.** §2.5 records it against the code.
ENS-GSP-OWNER-001 is `Deprecated`, binds nothing, MUST NOT be
implemented, and classified open pull requests rather than lanes.
ENS-GSP-METRICS-001 owns a weekly window with thresholds and a diff;
`libexec/gsp-metrics` reads no path under the lanes root — the string
`gsp-lanes` appears in exactly one file in this repository — so it
cannot know a lane exists. Last week's rate cannot answer a question
about the last ninety seconds. `gsp usage`'s `usage_ledger` is Goose's
own table in Goose's own `sessions.db`, keyed by Goose session and
carrying tokens and cost; nothing builds a store over `run-*.ledger` or
`attempt-*.log`, so there is no existing parser of those files to read
progress off and no pair of readers to disagree (§2.5).

**Why no cache of its own.** Every question here is answerable from the
files on each refresh. A cache would be a third source of truth to keep
honest against the two that already exist, and §4 keeps it out.

**Why the record's cache and not the environment.** §2.4: two projects
share one `$LAUNCH_DIR` and have separate caches. A cockpit run from a
storefront shell must not read a goose-config lane's evidence out of the
wrong cache, and PR numbers from the two repositories can collide.
