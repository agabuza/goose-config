| 1.1.0 | 2026-11-27 | §5.1/FR-002: `evil-merge` fires only when the |
| | | range has an implementation boundary; boundary `none` (every |
| | | commit under `specs/`) reports no `evil-merge`, so a spec-only |
| | | PR's merge-from-main with a hand resolution under `specs/` |
| | | passes clean, no override needed (OD-GSP-FREEZE-001-009, |
| | | accepted, owner, 2026-11-27; resolves #197). `-009` supersedes |
| | | OD-GSP-FREEZE-001-001, carrying its whole call — the range, |
| | | the boundary, the three classes — with only `evil-merge` |
| | | narrowed; `mixed`/`late` unchanged. The #192 row in the |
| | | real-branches table now reads clean. New FR-027 (§8.8): when |
| | | the commits since the last reviewed head include a merge |
| | | commit, the next spec review round reads the PR's net diff |
| | | against its base instead of `<prev-sha>..HEAD`, closing the |
| | | review gap the exemption leaves; implementing site is |
| | | `recipes/spec-review.yaml` step 3, a later, separate PR's work. |
