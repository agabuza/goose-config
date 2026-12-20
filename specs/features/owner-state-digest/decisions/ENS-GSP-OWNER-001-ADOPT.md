id: ENS-GSP-OWNER-001-ADOPT
title: Adopt ENS-GSP-OWNER-001 (owner state and the gsp waiting digest)
status: accepted
decided_by: owner (2026-12-16, orchestrator landscape review)
date: 2026-10-09
scope: ENS-GSP-OWNER-001 §0.4, §9, §10
supersedes: none
enforced_by: ENS-GSP-OWNER-001 §9 item 1 (implementation start)
revisit_when: an amendment changes what §5-§7 or §10 specify
---
**Owner decision, 2026-12-16: accepted.** On the orchestrator landscape
review of 2026-12-16 the owner decided ADOPT, naming
ENS-GSP-OWNER-001 by id and directing the owner-notification unit
(§10) to be added there. This supersedes the 2026-11-18 deprecation
below, kept as history (ENS-GSP-OWNER-001 §0.7 records why).

**Owner decision, 2026-11-18: deprecated, not adopted.** The owner
retired ENS-GSP-OWNER-001 (its §0.7 records why). This status
superseded the text below it at the time, which records how the
record was drafted, not its standing then.

The adoption gate for ENS-GSP-OWNER-001. While this record is `proposed`
the specification binds nothing and implementation MUST NOT begin.

Adoption was blocked until OD-GSP-OWNER-001-001 supplied the
owner-state predicate table, the managed-label names, the current-wait
clock, the missing-evidence policy, any accepted success metric, and
the ruling on ENS-GSP-CORPUS-001's counted acceptance. That record is
now `accepted` (its own file). Accepting this record releases
implementation of §5.1, §6, §7 (FR-004-FR-006 excepted) and §10
only; §5.2's label projection stays retired on §0.7's own cost basis,
this ADOPT decision's release narrowed to the notification unit by
OD-GSP-OWNER-001-002 (accepted on merge of PR #272, H-07). The owner
still performs the separate
human merge that constitution H-05 requires for both this
specification's PR and the implementing PR.

Neither silence, nor an owner-state label appearing on a PR, nor
`gsp waiting` producing output, was ever acceptance; this explicit
2026-12-16 decision is.
