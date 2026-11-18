id: OD-GSP-METRICS-001-002
title: Thresholds are checked in, so changing one is a reviewed PR
status: accepted
decided_by: owner (2026-11-13, problem statement)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-019, FR-022
supersedes: none
enforced_by: tests/metrics (missing-file and unratified-marking cases)
revisit_when: a threshold has to differ per machine, which a …
---
**scope:** ENS-GSP-METRICS-001 FR-019, FR-022

**revisit_when:** a threshold has to differ per machine, which a
checked-in file cannot express and an environment override would

**Accepted, the owner's own words.** The thresholds live in a file
checked in to this repository and installed by the manifest, "so that
changing one is a reviewed PR". The initial values are proposals,
recorded as a delegated decision (OD-GSP-METRICS-001-003) for the
owner to ratify after two weekly snapshots.

The mechanism is the review, not the file format: an environment
variable that moved a limit would defeat the decision entirely, which
is why FR-019 provides no override and FR-020 refuses to pass when the
file cannot be read. FR-022 carries the second half — until the owner
ratifies, every line `check` prints says the limit is unratified, so
nobody mistakes a proposal for a measured bound.
