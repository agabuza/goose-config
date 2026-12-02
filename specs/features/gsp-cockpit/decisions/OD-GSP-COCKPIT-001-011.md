id: OD-GSP-COCKPIT-001-011
title: Whose secret patterns does redaction use?
status: accepted
decided_by: owner (by merge of PR #241)
date: 2026-12-02
scope: ENS-GSP-COCKPIT-001 §3.3, §5.8, FR-016
supersedes: none
enforced_by: tests/cockpit FR-016, one fixture per named shape
revisit_when: the repository grows a redaction helper of its own
---
**revisit_when:** the repository grows a redaction or escape-stripping
helper of its own, which this unit should then call rather than hold a
second copy.

**The call taken (delegated; accepted on merge, H-07).** The owner's
2026-12-02 overnight-run instruction — "unblock yourself by making
decisions rather than waiting on me" — delegates this call, effective
on merge of PR #241. The pattern set is this document's own,
held once in `libexec/gsp-cockpit`.

**Why, and not reuse.** The brief asked for "the secret patterns the
repo already uses". §3.3 records the measurement: there are none. The
repository strips no terminal escape sequence anywhere and masks no
secret anywhere, and the only secret-bearing names present in it are
`DASHSCOPE_API_KEY` and `OPENAI_API_KEY`. Writing "reuse the existing
patterns" would have been a pointer to nothing.

**What the set covers.** §5.8 names it: escape sequences first (CSI,
OSC, DCS, single-shift, bare control bytes other than tab and newline),
then the assignment forms of the two names above, the GitHub token
prefixes, an `sk-`-prefixed vendor key, an `Authorization:` header
value, and any `*_API_KEY`, `*_TOKEN` or `*_SECRET` assignment. The mask
states what was masked and never how long it was.

**The need is not hypothetical.** The one live lane sampled on
2026-12-02 had a log tail of box-drawing characters and cursor escapes
(§3.3).
