id: OD-GSP-FREEZE-001-006
title: What form does each override take, and what records it?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-19
scope: ENS-GSP-FREEZE-001 §5.6, FR-017, FR-018
supersedes: none
enforced_by: tests/freeze, FR-017 and FR-018's per-condition cases
revisit_when: an override is exercised and the record it left behind
---
**revisit_when:** an override is exercised and the record it left
behind turns out not to be enough to reconstruct who allowed what.

**The call taken: two forms, because there are two moments.**

**Guard 1 — `GSP_SPEC_FREEZE_OVERRIDE`, an operator direction with a
date, spent on one head sha.** The override that exists already is
ENS-WORKFLOW-001 §2.2's, and §2.2 says "Only the operator may waive
FR-002 … An agent MUST NOT invoke this override, infer it, or act as
though it had been given." An environment variable the operator types
is the available mechanism. Three rules make it honest: the value must
contain a `YYYY-MM-DD` date, because §2.2 requires the date; the spend
is written to the per-PR case file against the head sha, so a later
push needs a fresh direction; and one `spec-freeze-override` incident
is written per use.

**Why single-use.** agabuza/ensans-storefront#71 recorded its
deviation once, in its body, in §2.2's spirit though not its form, and
five further amendments then travelled under it across four rounds. An
override good for the whole pull request reproduces exactly that.

**Guard 2 — `GSP_SPEC_AGREED_OVERRIDE`, naming a merged decision
record.** `gsp build` runs before any pull request exists, so there is
no body in which to record a direction, and a free-text reason in a
variable is recorded nowhere. ENS-WORKFLOW-001 §4.5 already names the
artifact: the owner "may direct a unit to proceed ahead of a gate the
workflow would otherwise hold it behind — a §0.4 row, a sibling
amendment, an unagreed status line. The direction is recorded." So the
variable names a record, and the record must resolve on
`origin/<base>`, be `accepted`, be `decided_by` the owner, and name
the specification's id in its `scope:`.

**Why that cannot be forged.** Getting such a record onto the base
branch means opening a pull request and having the owner merge it
(constitution H-05), which is the approval the override represents.

**What neither override does.** Neither waives the other. Neither is
ever set by `gsp`, in any arm or any profile, and
`gate_env_mode()`'s `clean` mode already strips `GSP_*` before a gate
runs. Both are documented as having no default, because a default
would be `gsp` granting itself the gate.

**What reversing it changes.** FR-017 or FR-018 and their cases; the
two `gsp help` lines of FR-020.
