id: OD-GSP-ISO-001-005
title: Which sandbox mechanism does phase 2 use?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-12-17
scope: ENS-GSP-ISO-001 §5.2, FR-005
supersedes: none
enforced_by: ENS-GSP-ISO-001 FR-005
revisit_when: a container runtime is installed on the host
---
**The call taken.** Bubblewrap. The owner's brief delegated it — "the
spec picks one and says why" — so this is a drafter's call the owner
may reverse.

**Why.** `bwrap` 0.11.1 is at `/usr/bin/bwrap` and an unprivileged
`--unshare-pid --unshare-net` wrap succeeds under this WSL2 kernel
(measured 2026-12-17). It needs no daemon and no root, and wrapping
`goose run` wraps goose, the ACP adapter, `claude` and every command
the lane's Bash runs. No `docker` or `podman` is installed, so a
container means a new runtime for one host. Anthropic's sandbox-runtime
covers the Bash tool path the owner's own constraint rules out as
insufficient.
