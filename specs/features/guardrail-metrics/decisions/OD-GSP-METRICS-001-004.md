id: OD-GSP-METRICS-001-004
title: The thresholds file lives in libexec/, not at the repo root
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 FR-019, FR-021; amends INSTALL-001 FR-001
supersedes: none
enforced_by: tests/install (the mode rule); sync-goose-config --check
revisit_when: a second checked-in configuration file wants the repo …
---
**scope:** ENS-GSP-METRICS-001 FR-019 and FR-021; amends
ENS-GSP-INSTALL-001 FR-001's mode rule

**revisit_when:** a second checked-in configuration file wants the
repo root, at which point a fifth destination family earns its keep

**Proposed: `libexec/metrics-thresholds.yaml`.** The problem statement
suggested "e.g. `metrics-thresholds.yaml` at repo root, installed by
the manifest", and the two halves of that sentence are in tension:
ENS-GSP-INSTALL-001 FR-001's destination mapping is mechanical and
reaches `bin/gsp`, `libexec/<name>`, `skills/<name>/<rest>` and
`recipes/<rest>`. A repo-root data file has no destination at all, so
"installed by the manifest" would need a fifth destination family —
the shape of change ENS-GSP-SPECQ-001 FR-007..FR-009 had to make for
`recipes/`, and a disproportionate cost for one file.

`libexec/` needs none of that. `libexec/models.json` is already a
checked-in data file the helpers read, already in the manifest,
already installed. The thresholds file sits beside it.

What it does cost is one clause. `manifest_mode()`
(`sync-goose-config:manifest_mode`) installs 644 for `*.md` and `*.json` and
755 for everything else, so a `.yaml` would land executable. FR-021
adds `*.yaml` to the 644 class and amends ENS-GSP-INSTALL-001 FR-001
and `install-manifest.txt`'s header to match. That is a one-line
amendment against a five-line alternative.

The format stays YAML rather than JSON, which would have dodged the
amendment entirely: a thresholds file exists to be argued with in a
PR, and JSON cannot carry the `why:` comment that makes a limit
reviewable.

If the owner answers the other way, FR-019's path changes, FR-021
disappears and is replaced by a fifth-family amendment to
ENS-GSP-INSTALL-001 FR-001 and FR-008, and nothing else in §5 or §8
moves.
