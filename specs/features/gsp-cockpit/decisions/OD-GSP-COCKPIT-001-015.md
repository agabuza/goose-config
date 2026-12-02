id: OD-GSP-COCKPIT-001-015
title: The five choices the owner delegated by the overnight-run
  instruction
status: accepted
decided_by: owner (by merge of PR #241)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §0.4, FR-041
supersedes: none
enforced_by: FR-041 - no implementing PR contradicts an answer below
revisit_when: the owner reverses any one of the five, independently,
  by a later record
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 instruction for this overnight run — "This is an overnight
run, so unblock yourself by making decisions rather than waiting on
me." — delegates the five choices below. Each takes effect on the
owner's merge of PR #241; the owner may still reverse any one,
independently, by not merging or by a later record.

**1. Does `wake` ship?** Yes, as drafted (§7.2, FR-031 to FR-034,
FR-036) — the owner asked for it in terms and specified its gate, its
confirmation and its audit log.

**2. Is `timeout_for` the stall threshold?** Yes, as drafted
(`OD-GSP-COCKPIT-001-012`): the per-role budget the call is actually
running under. No second number of this unit's own.

**3. Does `gsp clean` sweep the audit log and the launch records?**
Neither, as drafted. `ENS-GSP-PROV-001` is not amended.

**4. Is ENS-GSP-SKILL-001 FR-014 amended for the launch record, and in
which PR?** Amended in this same specification PR (§0.3): `launch`
writes a third file, `launch.json`, beside `log` and `status`. FR-040
is rewritten to match: the `scripts/launch` change lands in
implementation PR 1, opened only after this specification PR carries
the amendment.

**5. May one cockpit read a second project's cache at all?** Yes, as
drafted (`OD-GSP-COCKPIT-001-014`): it reads only the caches its
streams' own launch records name.
