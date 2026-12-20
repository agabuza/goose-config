id: OD-GSP-ISO-001-006
title: What takes the host's configuration out of a claude-acp lane?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-12-17
scope: ENS-GSP-ISO-001 §5.1, FR-001 to FR-003
supersedes: none
enforced_by: ENS-GSP-ISO-001 FR-001, FR-002
revisit_when: the ACP adapter stops reading CLAUDE_CONFIG_DIR
---
**The call taken.** `CLAUDE_CONFIG_DIR`, exported to a gsp-owned
directory holding only a symlink to the host's `.credentials.json` and
a `settings.json` gsp writes.

**Why.** `gsp` passes no argv to `claude`, and the adapter hardcodes
`settingSources: ["user", "project", "local"]` before the caller's own
options (`dist/acp-agent.js:5311`), so the environment is the only
lever. Pointed at an empty directory, `claude doctor` wrote a fresh
`.claude.json` with zero projects and no `enabledPlugins` and reported
no sign-in; with the credential symlinked in and nothing else, it
authenticated on the owner's subscription (both measured 2026-12-17).
One export therefore removes 11 skills, the plugin tree, the
`PreToolUse` hook, the user settings and two memory files in one move,
and keeps the lane signed in.
