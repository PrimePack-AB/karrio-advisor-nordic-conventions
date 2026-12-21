# Design

## Context

`connectors/postnord` pins karrio-postnord f9e1807314a46a3a02ea3d9e538e3913b6e42d2f, the commit last audited against the advisor.
The connector-sync audit on 2026-12-21 targeted karrio-postnord `origin/main`, 3d7ad71e413f97206b329e6d600adbb3be828849 (committed 2026-12-15, 158 first-parent commits past f9e1807), and found one stale claim, the ZPL clause of the Postpaket Utrikes message.
All connector evidence below is tagged S and cited by permalink, abbreviated as follows.

- PN-old: `https://github.com/PrimePack-AB/karrio-postnord/blob/f9e1807314a46a3a02ea3d9e538e3913b6e42d2f/`
- PN: `https://github.com/PrimePack-AB/karrio-postnord/blob/3d7ad71e413f97206b329e6d600adbb3be828849/`
- PN-3e8: `https://github.com/PrimePack-AB/karrio-postnord/blob/3e8fda4339526e58fd1142f955625886626d0617/`

## The stale clause

At f9e1807 `_label_composition_message` returned early for a ZPL label (PN-old `karrio/providers/postnord/shipment/create.py#L144`), and the README said "International Parcel (91) labels are verified on PDF against the CN23 page-text markers seeded from that capture, read from the classifier's matched kinds because its composition vocabulary is closed to the CN22; a ZPL label skips the check, no ZPL CN23 printout having been captured." (PN-old `README.md#L212`).
karrio-postnord 4cf8b6f ("feat(stamping): add label_cn23 zpl seed and section marker", 2026-10-23) added the ZPL cn23 section marker, and 321e9e1 ("feat: verify cn23 label content on zpl through the sdk classifier", 2026-10-26) removed the ZPL skip.

At 3d7ad71 the README states: "Labels are verified in both formats: a letter (CN22) label must classify as `label_cn22` and an International Parcel (91) label as `label_cn23`, recognized on PDF by the CN23 page-text markers seeded from that capture and on ZPL by the CN23 marker described below." (PN `README.md#L240`).
It describes the marker: "the ZPL geometry on a locally held ZPL printout composing the parcel label format with a CN23 format opened by the `^FX CN23_CUSTOMS_DECLARATION^FS` comment, which is also the ZPL cn23 section marker (origin and digest in [docs/development/index.md](docs/development/index.md); the printout itself is not distributed)" (PN `README.md#L243`).
The development guide gives that printout's origin: "International Parcel (91) label format followed by a CN23 format, from the DHL API farm, added 2026-10-23" (PN `docs/development/index.md#L59`).
The code agrees: `_label_composition_message` dispatches the CN23 branch in both formats (PN `karrio/providers/postnord/shipment/create.py#L195-L213`), `_cn23_label_composition_message` passes a label that classifies as `label_cn23` and otherwise warns with `postnord_unexpected_label_composition` (`#L249-L279`), and `DOCUMENT_SECTIONS` declares the ZPL cn23 marker (PN `karrio/providers/postnord/stamping.py#L137-L148`).
The production caveat is unchanged: "test mode sends no EDI downstream, so production composition may differ." (PN `README.md#L237`).

The other International Parcel claims hold at 3d7ad71: the CN23 structure (`units.py#L663-L671`, `customs_structure`), the CN23 without invoice fields (`shipment/create.py#L715-L772`, `_customs_declaration_cn23`), the README sentences at L191-L193, and the opt-in standalone fetch (`README.md#L248`; `karrio/mappers/postnord/proxy.py#L186-L210`).

## Message

The connector sentence of `advisor_nordic_conventions_postnord_se_postpaket_commercial_invoice` becomes, for both the Norway and the other destinations text:

> The connector currently sends CN23 declaration data and no invoice for International Parcel; it returns the CN23 as a separate document only when postnord_standalone_customs_documents is set. In a test-mode booking PostNord composed the CN23 onto the label, and the connector checks PDF and ZPL labels for the CN23 markers, the ZPL marker measured on a printout from the DHL API farm; production composition is unverified, so supply the invoice yourself and check that the printed CN23 travels with the parcel.

The DHL API farm clause states only what the connector's own documents state, the printout's origin, and draws no conclusion about it; the user's ruling of 2026-12-21 keeps the caveat only on that condition.
"Production composition is unverified" restates PN `README.md#L237`, as the f9e1807 wording did.

## Citations

`PN_CONNECTOR_README_URL` moves to PN `README.md` (read 2026-12-21), and with it the `[^pn-connector-readme]` footnote and the `sources.py` module docstring.

| Source | Locator at f9e1807 | Locator at 3d7ad71 |
|---|---|---|
| `PN_CONNECTOR_PARCEL_CUSTOMS_INVOICE` | README L158, L162; `units.py` L499-L507 | README L187, L191; `units.py` L663-L671 |
| `PN_CONNECTOR_INTERNATIONAL_PARCEL_CN23` | README L162-L164, L208, L212, L219; `units.py` L499-L507; `shipment/create.py` L29-L38, L123-L148, L194-L240, L649-L702 | README L191-L193, L237, L240, L243, L248; `docs/development/index.md` L59; `units.py` L663-L671; `stamping.py` L137-L148; `shipment/create.py` L24-L31, L166-L213, L249-L279, L715-L772 |
| `PN_CONNECTOR_COMMERCIAL_FLAG` | README L190; `shipment/create.py` L837-L841 | README L219; `shipment/create.py` L914-L918 |

The quotations of the first and third sources are unchanged at 3d7ad71.
`PN_CONNECTOR_INTERNATIONAL_PARCEL_CN23` drops the L212 quotation and quotes L240, the marker sentence of L243, and the development guide's origin; the development guide is cited inline in the reference beside the code paths, as the code is, and gets no footnote of its own.

The specification's karrio-postnord citations at 3e8fda4 move to 3d7ad71:

| Where | At 3e8fda4 | At 3d7ad71 | Claim checked |
|---|---|---|---|
| Purpose, connector paragraph | the commit and its permalink | the commit and its permalink | — |
| Purpose, parcel products | README L160, `units.py` L431-L439 | README L191, `units.py` L663-L671 | every service outside `LETTER_SERVICES` and 91 takes `customsInvoice` |
| Purpose, letter set | `units.py` L157-L168 and L318-L331 | `units.py` L205-L216 and L480-L495 | the twelve letter codes are unchanged |
| Purpose, Norway-named letters | ported note `docs/notes/sandbox/customs-declaration-live-verification.md` L13 | the same line | the line is unchanged: UX478114854SE, an SE→PL export letter booked as `postnord_export_letter` |
| Invoice type, PostNord warning | README L187, `shipment/create.py` L706-L710 | README L219, `shipment/create.py` L914-L918 | `COMMERCIAL` when true, `PROFORMA` otherwise |
| Invoice type, dropped invoice fields gap | `units.py` L431-L439, `shipment/create.py` L518-L571 and L890-L903 | `units.py` L663-L671, `shipment/create.py` L715-L772 and L1177-L1190 | the CN22 and CN23 builders carry no invoice fields, and only the customs invoice branch reads them |
| Invoice type, Sources | README L187 | README L219 | the quoted mapping row is unchanged |
| Norway digital invoice, the booking route | README L157 and L160 | README L187 and L191 | a parcel product booked with customs commodities embeds `customsInvoice` |
| Contradicted attestations, the PostNord lane | README L157 and L160 | README L187 and L191 | the same |

The two requirements in the last rows carry the same citation and are re-pointed with the others, so that no karrio-postnord citation at 3e8fda4 remains in the specification.
The Purpose is edited directly, as `align-connector-claims` did, because deltas do not cover `## Purpose`.

## Gitlink bump

After the message, the source, and the specification change, the connector-sync skill re-audits f9e1807..3d7ad71 and, finding no stale claim, moves `connectors/postnord` to 3d7ad71 and advances the reading pins whose cited content is unchanged: the `lanes.py` service-set comment, from f9e1807 `units.py:155-169 and 319-335` to 3d7ad71 `units.py:202-216 and 480-496`.
If karrio-postnord `origin/main` has moved past 3d7ad71, the skill audits the newer commit, and a stale claim there returns to this change.

## Risks

The PostNord connector is under active development, and this clause has gone stale twice: at f9e1807 when the test-mode composition was captured, and in this range when the ZPL check arrived.
A production capture would change the "production composition is unverified" clause again; the connector-sync audit reports it against a named commit, as it did here.
