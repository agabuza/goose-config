id: OD-GSP-COCKPIT-001-008
title: How is a woken lane made reproducible, and in which PR?
status: accepted
decided_by: owner (by merge of PR #241)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §2.4, §5.2, §11, FR-003, FR-004
supersedes: none
enforced_by: tests/cockpit FR-003 and FR-004
revisit_when: the owner answers §0.4 item 4, or wake is dropped
---
**revisit_when:** the owner answers §0.4 item 4 (whether
ENS-GSP-SKILL-001 FR-014 is amended), or drops `wake` under item 1, in
which case the record is still needed for identity but not for wake.

**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 overnight-run instruction — "unblock yourself by making
decisions rather than waiting on me" — delegates this call, effective
on merge of PR #241. `scripts/launch` writes one more file,
`<lanes-root>/<tag>/launch.json`, mode 600, holding the resolved `gsp`
path, the argv as an array, the cwd, the start time and a `GSP_*`-only
environment map. It is written in the FIRST delivery PR, not the third.

**Why a file and not the line that exists.** The log's second header
line already carries `printf %q`-quoted argv, so it looks free. It is
shell quoting that only a shell can safely unquote, and it carries no
environment — which is the half that is actually missing. §8 lists that
alternative and rejects it on those two grounds.

**Why PR 1 and not PR 3.** §2.4 is the reason. The owner's first
identity level is "project, one per `GSP_CACHE` / `GSP_REPO`", and on
the owner's own disk two projects' lanes share one `$LAUNCH_DIR` while
their caches are separate (`references/env-goose-config.md:29`,
`references/env-storefront.md:32`). Without the record a lane cannot
name its project OR the cache its evidence lives in, so the read model
and every fixture in PR 1 depend on it. PR 3 adds only the gate that
reads it.

**Why it is best-effort.** A failed write prints nothing and starts the
lane anyway, the degradation `circuit` and `gsp_case` already use for a
missing module. A lane that does not start is strictly worse than a lane
that cannot be woken.

**What it deliberately does not capture.** Anything outside `GSP_*`,
`LAUNCH_DIR` and `LAUNCH_GSP`. `DASHSCOPE_API_KEY` and
`OPENAI_API_KEY` are the repository's only secret-bearing names (§3.3)
and neither is `GSP_*`. Mode 600 holds regardless.
