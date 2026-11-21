<!-- ENS-GSP-FREEZE-001 FR-025: the five agabuza/ensans-storefront
     status blocks of §5.5's second table, and the one record they
     resolve through, captured VERBATIM from `dev` on 2026-11-20.
     Read by tests/freeze. Each document starts at a `=== <path>`
     line; every other line is the document's own, byte for byte.
     A captured line past 80 columns is carried as several source
     lines, each but the last ending in a single `\`, which
     tests/freeze joins back with NOTHING between them - the bytes
     are the measured ones, and no source line in this file passes
     80 columns. This file claims no H-01 exemption: the only one
     is the `gsp state write` generator header, and that is
     OD-GSP-INDEP-001-008, not a fixture. No captured line ends in
     a backslash, so the continuation marker is unambiguous. -->

=== specs/features/conv/CONV_SPECIFICATION.md
# Conversion Tracking

**Specification ID:** ENS-CONV-001
**Status:** Proposed — **not implementation-ready.** Open gates: **OQ-2**\
 (Data Manager API migration sizing), **OQ-7** (conversion authenticity —\
 blocks U5/U6), **OQ-3** (studio retargeting), **OQ-5** (Meta IP/UA\
 forwarding), **OQ-6** (studio accepts measured undercount), **R1** (counsel\
 confirms §7), and the FR-025 tagging prerequisite. **OQ-8 is resolved**\
 (v1.5.0): the Data Manager API accepts `userData`-only uploads, and\
 `ad_user_data='GRANTED'` (from FR-015) enables EEA matching — the\
 API-capability question is closed; the empirical match-rate question remains\
 for U0/E-M2. **OQ-1** and **V8** are **resolved**; §4.5 records the design\
 OQ-1 eliminated
**Version:** 1.5.0

=== specs/features/pdp/PDP_SPECIFICATION.md
# Gown Product Detail Page

**Document ID:** ENS-PDP-001  
**Status:** Proposed — implementation authorized only after the open studio\
 decisions in §16 are answered  
**Version:** 1.0.0

=== specs/features/rev/REV_SPECIFICATION.md
# Google Reviews

**Specification ID:** ENS-REVIEWS-001
**Status:** `Adopted` for the API-backed review display, with live data gated\
 by **OD-REV-ACCOUNT**. The owner reversed the 2026-09-02 link-out-only\
 outcome on 2026-09-03: real Google reviews will be displayed, with\
 five-star-only selection disclosed to visitors. REV-2 (transport) and REV-3\
 (the section) are reinstated; REV-5 (aggregate) and REV-6 (`/contact`) remain\
 withdrawn. The code may be built, tested and merged against the deterministic\
 mock before credentials exist, but nothing reaches a visitor until\
 OD-REV-ACCOUNT closes and its real-call verifications pass. Browser-dependent\
 presentation acceptance is V-6 manual verification because this repository\
 has no executable browser/component-test path today. REV-4 remains separate;\
 its analytics row is reopened for the Analytics owner. The 2026-09-04\
 owner/exec resolution records that a review with an API-supplied author\
 display name but no avatar/photo URI remains displayable with a fixed,\
 site-controlled generic placeholder graphic; only a missing display name\
 omits it. **OD-REVIEWS-ADOPT** still records the independent adoption of\
 §6.9.2 and does not authorize implementation of this API route.
**Version:** 1.0.0

=== specs/features/bkg/BKG_SPECIFICATION.md
# Dedicated Booking Journey

**Specification ID:** ENS-BKG-001  
**Status:** Proposed — v1.4.0 implementation authorised after spec review and\
 merge; production activation/adoption outstanding (OD-BKG-ADOPT)  
**Version:** 1.4.0

=== specs/features/bk2/BK2_SPECIFICATION.md
# Dedicated Booking Journey, the §0.3 shape

**Specification ID:** ENS-BOOKING-002
**Status:** Proposed — implementation-ready; adoption required before\
 implementation (OD-BKG-ADOPT)
**Version:** 1.0.0

=== specs/features/bk2/decisions/OD-BKG-ADOPT.md
id: OD-BKG-ADOPT
title: Ratify the dedicated booking journey
status: proposed
decided_by: owner
date: 2026-09-12
scope: ENS-BOOKING-002 §0.4
supersedes: none
enforced_by: tests/freeze
revisit_when: the owner ratifies
---
Ratification, separate from building.

