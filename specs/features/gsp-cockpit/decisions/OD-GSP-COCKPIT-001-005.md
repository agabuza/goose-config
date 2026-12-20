id: OD-GSP-COCKPIT-001-005
title: What may the refresh path do?
status: accepted
decided_by: owner (2026-12-02, the problem statement)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §5.9, FR-018
supersedes: none
enforced_by: tests/cockpit FR-018, a failing `gh` shim and no network
revisit_when: a fact the operator needs exists only behind a network
---
**revisit_when:** a fact the operator needs is found to exist only
behind a network call, with no local file holding it and no way to cache
it outside the refresh.

**The call, the owner's own.** No model call, no `gh` call and no
network in the refresh path. The cockpit reads local files only. PR
titles and states come from what `gsp` already caches; where absent the
field reads "unknown".

**What that fixes in mechanism.** A refresh runs at the frequency of a
keypress; a `gh` call there would rate-limit the account and make the
screen's latency depend on GitHub. FR-018 asserts it under a `gh` shim
that fails the suite on invocation.

**What it costs, measured.** §3.3 records that no file holds a PR title
or state: `pr_body_file` (`bin/gsp:pr_body_file`) fetches `--json body` only. So
both fields read `unknown` always, and the cockpit does not synthesise a
title from the body's first line.
