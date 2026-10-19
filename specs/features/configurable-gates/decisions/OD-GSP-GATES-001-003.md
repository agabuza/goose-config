id: OD-GSP-GATES-001-003
title: Is the GSP_*-stripped gate environment scoped to the repo or to …
status: accepted
decided_by: owner (delegated to Claude, overnight run 2026-10-18; …
date: 2026-10-19
scope: ENS-GSP-GATES-001 FR-004
supersedes: none
enforced_by: tests/gates (FR-004 gate environment)
revisit_when: a second repository needs a hermetic gate environment
---
**title:** Is the GSP_*-stripped gate environment scoped to the repo or
to the source of the gate list?

**decided_by:** owner (delegated to Claude, overnight run 2026-10-18;
revocable by reverting this PR)

Accepted at the interim default §0.4 already records:
"**OD-GSP-GATES-001-003** — the GSP_*-stripped gate environment is
scoped to the repository, not to where the list came from." The default
is unchanged; it is now binding.

**Background:** the owner delegated this overnight run's business
decisions to Claude on 2026-10-18 ("make necessary business decisions
… to unblock yourself"; config and permission overrides excluded).

To the repository. The problem statement asks for `bash tests/run` to
run "with GSP_* unset" as part of the goose-config default, which would
scope the stripping to that default. Scoping it to `GSP_REPO` instead
closes a trap: an operator who writes `GSP_GATES='bash tests/run'` by
hand in this repository would otherwise get the same command with a
non-hermetic environment, and the same commit would pass or fail
depending on whose shell ran it — which is precisely what #91 fixed
inside `tests/run` on 2026-10-18.

The storefront keeps the inherited environment, because its five pnpm
gates read no `GSP_*` variable and "unchanged for the storefront" is the
problem statement's own constraint. `GSP_GATES_ENV=clean|inherit`
overrides the default in either direction, for the operator who needs
the other behaviour in either repository.
