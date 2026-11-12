id: OD-GSP-INDEP-001-001
title: At what granularity is a "model family" compared?
status: accepted
decided_by: owner (2026-11-10, in session)
date: 2026-11-10
scope: ENS-GSP-INDEP-001 FR-001, FR-002, FR-009
supersedes: none
enforced_by: tests/independence (§7 item 1 cases 8 and 10)
revisit_when: a provider serves another vendor's weights under a name the …
---
**Owner decision, 2026-11-10: accepted as proposed** (the owner, in
session, ratifying the overnight run's decisions log). This status
supersedes the drafting text below: where it calls this record
`proposed`, a delegated call or awaiting the owner, it records how the
record was drafted, not its standing now.

**revisit_when:** a provider serves another vendor's weights under a
name the explicit table does not already cover, which is the situation
`dashscope` serving DeepSeek, Zhipu and Alibaba weights already is

**Proposed: the weight vendor, written explicitly per entry.** The
family of a rung is who trained the weights, not who serves them.
Adopted from the owner's 2026-11-09 list: `openai`
(`chatgpt_codex/*`), `anthropic` (`claude-acp/*`), `deepseek`,
`alibaba` (`qwen*`), `zhipu` (`glm-*`), `ibm` (`ollama granite-*`). A
model with no registry entry has as its family its own exact
`provider/model` string, so it fails closed: it matches no registered
family and only ever itself.

Why the provider is the wrong granularity: `dashscope` serves DeepSeek,
Zhipu and Alibaba weights from one provider name — nine, one and seven
of the registry's 25 entries. Grouping by provider would call a GLM
review of a DeepSeek draft self-review, which it is not, and would
remove the only three-vendor reviewer pool `ladder_for` has.

Why the model is the wrong granularity too: `deepseek-v4-pro` reviewing
`deepseek-v4-pro-0813`'s work is a sibling checking a sibling, and the
blind spots that make independence worth having are properties of the
weights, not of the point release.

**Three extensions beyond the owner's words, flagged for
ratification.** The list does not reach three of the 25 entries, and
FR-001 writes an explicit `family` per entry rather than a glob so that
no pattern has to be right:

- `ollama/granite4.1:8b` → `ibm`. The list said `granite-*`; this name
  has no hyphen. Same weights, same vendor.
- `ollama/qwen2.5-coder:14b` and `ollama/qwen3.5:9b` → `alibaba`.
  Alibaba weights served locally; the list's `qwen*` rule reaches them
  only by reading the model half rather than the provider, which is
  exactly the ambiguity an explicit field removes.
- `ollama/ornith:9b` → its own `provider/model` string. It matches no
  pattern in the list. Rather than guess a vendor, it fails closed: it
  is never grouped with weights it may not share, and it is correctly
  refused as its own reviewer. If the owner knows its provenance, the
  fix is one string in `libexec/models.json`.

Retuning is one field per entry and nothing else in the unit depends on
a value: FR-009 compares strings, and `tests/independence`'s cases drive
families as inputs. The rejected alternative — infer the family from
the model name by pattern at runtime — is how `gsp usage` rendered the
paid `qwen3.8-max` as LOCAL before ENS-GSP-TELE-001 replaced a
`"qwen" in model` substring guess with this registry (issue #27). A
guess that was wrong about a price would here be wrong about who may
review, which is a worse failure for the same reason.
