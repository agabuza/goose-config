id: OD-GSP-TELE-001-003
title: Bound the retro report to 20000 bytes before the model reads it
status: accepted
decided_by: owner (by merge of PR #238)
date: 2026-12-01
scope: ENS-GSP-TELE-001 FR-024
supersedes: none
enforced_by: ENS-GSP-TELE-001 FR-024
revisit_when: granite-agent's served `num_ctx` changes, or a report …
---
**revisit_when:** granite-agent's served `num_ctx` changes from
16384, or a 20000-byte report still returns empty

**The call taken: cap the report at 20000 bytes.** Issue #230:
`gsp retro 720` on this host produced a 166228-byte report and
returned the empty text Goose prints when a provider has nothing to
say. `ollama show granite-agent` reports `num_ctx 16384`; a 4000-byte
sample of that same report cost 1204 prompt tokens on this model
(about 3.3 bytes/token), so the full report asked for roughly 50000
tokens against a 16384-token window - triple the budget before the
system prompt, the recipe's own instructions, or any output are
counted.

Why 20000 and not the full 16384-token budget. The recipe's prompt
and instructions, Goose's own system prompt, and the model's answer
all share the same window; leaving most of it free keeps the report
near 6000 tokens, comfortably inside the measured budget above, with
margin left for every other consumer of that window.

What this is not. Not a per-command retry budget, not a provider
timeout, and not a change to any other recipe's prompt or context
budget - FR-024 scopes the cap to the retro recipe alone.

What it costs if revisited upward. A report nearer the full window
leaves less margin for system and instruction tokens and risks the
same empty response FR-024 exists to stop; revisiting downward loses
detail from the deterministic report before a human or model sees
it.
