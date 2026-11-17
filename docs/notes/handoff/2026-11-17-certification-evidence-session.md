---
title: "Hand-off: certification evidence session"
---

Hand-off for the 2026-11-17 session on customs certification and purchase-time verification.
The user reviews the branch out-of-session and expects to merge and deploy manually; nothing in this note should be re-done by the next session.

## Accomplishments

Orientation found a clean rest state: no active changes, main in sync, both connectors drifted upstream (dhl-freight-sweden 71 commits, postnord 102 commits behind origin/main), and the docs-pages pending-enablement memory resolved and deleted.
The user raised open questions on EU signature compliance, which resolved into five assertions A1-A5 covering certification as the booking act, upstream QA living in the external LMS, absent purchase-time content verification, reproduced-signature acceptance, and stamp non-attestation.
Four parallel research lanes verified them: FedEx ETD as contrasting anchor, PostNord, DHL Freight Sweden, and the EU/UPU legal frame.
Commit `d7e43ed` records the full evidence base in [the research note](../research/2026-11-17-customs-certification-verification.md); commit `4f19832` lands the boundary in `docs/concepts/scope.md` (Compliance section, three added sentences).
Both commits sit on branch `customs-certification-evidence`, not merged.

## Verdict summary

A1 through A3 confirmed on every lane; A4 and A5 nuanced with the honest core that reproduced-signature acceptance has no affirmative legal blessing, only absent requirements plus digital channels, and the binding signature obligations are instrument-specific (origin certificates originals-only, EU-Korea manuscript, PEM template) binding at issuance, not booking.
The `customs.certify` field is karrio-universal but maps to no carrier in the advisor's lanes.

## Surprises

Below replanning threshold; the end state matched the plan.
Notable divergences, all reconciled within the session: `vendor/` is absent from the current connectors/postnord checkout while the connector's CLAUDE.md and code comments still cite it (0.2, belongs to connector-sync); the EU lane corrected the task's article-numbering premises (0.1); `customs.certify` reaches no carrier mapper (0.2).

## Documentation impact

`docs/concepts/scope.md` revised in place referencing the research; no demotions or promotions; the research note is excluded working material, not a promotion candidate.
Replanning: not needed.

## Confidence and buffer

Research-note claims carry per-source evidence classes; PostNord sandbox claims are test-mode; PostNord's 2026 fee names and amounts remain unverified (price-list PDFs WAF-blocked).
No active OpenSpec changes and no ambiguous next actions: the next session focus is the connector-sync pass (drift 71 and 102 commits, plus the vendor/ dangling citations), after confirming whether the user merged and deployed this branch.
Pending propagation: none; the connector hygiene item is folded into the connector-sync trigger recorded above.
