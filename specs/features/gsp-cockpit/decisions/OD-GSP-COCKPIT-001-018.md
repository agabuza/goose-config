id: OD-GSP-COCKPIT-001-018
title: Where do a PR group's title, state and finish time come from?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-03
scope: ENS-GSP-COCKPIT-001 §5.12, §7.4, FR-048, FR-056
supersedes: none
enforced_by: tests/cockpit FR-048, FR-056
revisit_when: ENS-GSP-PROV-001's `gsp receipts` widens its own
  population beyond PRs carrying both marker lines
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
brief named two options and asked this amendment to decide: "gsp
recording them into the cache at the points where it already calls
`gh` for that PR, and/or an explicit operator command." Both: `bin/gsp`
opportunistically stores the title/state it already fetched at its
existing `gh`-calling sites for a PR, and `gsp cockpit sync` makes one
additional, bounded `gh pr list` call per repo, confirmed and audited
as a third action beside `ping` and `wake`.

**Why not extend `gsp receipts` instead.** The Skeptic ask (point 2)
recommended extending `gsp receipts`' own gh-refresh rather than adding
a second command. `ENS-GSP-PROV-001` FR-005 is read in full: its one
batched call fetches no `title`, and only ever returns a PR whose body
already carries **both** of two marker lines — a PR still mid review,
which is exactly the population this amendment's default view needs,
is excluded from that population by construction. Extending `gsp
receipts` cannot supply what the default view needs; `gsp cockpit
sync` borrows its one-batched-call shape instead, over a different,
cockpit-owned set of PR numbers.

**Finish time.** A PR group's `finished` is its last recorded step's
own end time (`inferred`) until a sync result reports the PR merged or
closed, at which point the synced `mergedAt`/`closedAt` supersedes it
(`reported`).
