id: OD-GSP-COCKPIT-001-015
title: The five choices this document leaves to the owner
status: proposed
decided_by: owner
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §0.4, FR-041
supersedes: none
enforced_by: FR-041 - no implementing PR closes one by choosing a default
revisit_when: the owner answers any of the five, each separately
---
**revisit_when:** the owner answers any of the five below. Each is
independent; answering one does not reopen another.

**1. Does `wake` ship at all?** It is the one action in this document
that starts a process. A read-only cockpit — the read model, the TUI,
`snapshot`, `inspect`, `events` and `ping` — is coherent and strictly
smaller, and would drop §7.2, FR-031 to FR-034, FR-036 and the launch
record's wake role, though not the record itself (§2.4 still needs it).
The default kept is that it ships, because the owner asked for it in
terms and specified its gate, its confirmation and its audit log.

**2. Is `timeout_for` the right stall threshold?** The default kept is
`OD-GSP-COCKPIT-001-012`: the per-role budget the call is actually
running under. The alternative is a number of this unit's own, which
would then disagree with the kill the lane is about to receive.

**3. Does `gsp clean` sweep the audit log and the launch records?**
The default kept is that neither is swept: an audit log that a janitor
prunes is not an audit log, and a launch record is the only thing that
ties a finished lane to its project. ENS-GSP-PROV-001 FR-012 owns `gsp
clean`, so answering this may mean amending that document.

**4. Is ENS-GSP-SKILL-001 FR-014 amended for the launch record, and in
which PR?** FR-014 says `launch` "writes two files"; §5.2 adds a third.
ENS-GSP-FREEZE-001 Guard 1 refuses an implementation PR that touches a
frozen path under `specs/`, so the amendment cannot ride the PR that
changes `launch`. The default kept is FR-040's sequencing: a
specification PR amends FR-014 first. The owner owns both documents and
may instead amend FR-014 in this same PR.

**5. May one cockpit read a second project's cache at all?** The
default kept is that it reads only the caches its streams' own launch
records name (`OD-GSP-COCKPIT-001-014`), which means a goose-config
lane's evidence is read from the goose-config cache even when the
cockpit was launched from a storefront shell. The stricter reading is
that a cockpit shows only the project it was launched against. H-06 is
not at stake either way: this reads how `gsp` ran, never what a round
was asked to do.
