| 1.3.4 | 2026-11-30 | Reviewer amendment (PR #217, round 3, |
| | | Skeptic SLIMMER, taken under the owner's 2026-11-29 |
| | | delegation): FR-033 no longer runs a bespoke fallback walk. |
| | | `skeptic` gains its own `ladder_for` case naming every other |
| | | checking role's pinned and fallback model, and the one |
| | | `goose_run skeptic` call — fallback enabled — already walks |
| | | it, skips a spent rung, never repeats one, and partitions for |
| | | independence, exactly as any other recipe's call does; FR-021 |
| | | writes `answered: implicit-unavailable` directly, with no |
| | | separate resolution step. That outcome is now terminal for |
| | | the head — only `GSP_FORCE=1` or a new READY head runs the |
| | | arm against it again — and still charges nothing against |
| | | FR-019's cap (unchanged). `OD-GSP-SKEPTIC-001-020`, whose own |
| | | content was the one-retry design this replaces, is removed; |
| | | `OD-GSP-SKEPTIC-001-032` and `-033` are reworded to match, |
| | | `-033` item 5 reversed from "re-enters" to "terminal". Net |
| | | smaller than v1.3.3. |
