# Proposal

## Why

`advisor_nordic_conventions_postnord_se_postpaket_commercial_invoice` says the PostNord connector "checks PDF labels for it; production composition and ZPL labels are unverified", and its source `PN_CONNECTOR_INTERNATIONAL_PARCEL_CN23` quotes the connector README "a ZPL label skips the check, no ZPL CN23 printout having been captured" (karrio-postnord f9e1807, `README.md` L212, S).
Since karrio-postnord 321e9e1 ("feat: verify cn23 label content on zpl through the sdk classifier", committed 2026-10-26) the connector checks International Parcel (91) labels in both formats, recognising the CN23 on ZPL by the `^FX CN23_CUSTOMS_DECLARATION^FS` marker (karrio-postnord 3d7ad71, `README.md` L240 and L243, `shipment/create.py` L166-L213 and L249-L279, `stamping.py` L137-L148, S).
The connector-sync audit of f9e1807..3d7ad71 on 2026-12-21 reported the claim stale, so `connectors/postnord` cannot be bumped until the specification changes.

The specification's Purpose and three of its requirements still cite karrio-postnord at 3e8fda4, while `sources.py` cites f9e1807; once this change lands the advisor audits 3d7ad71, and those citations move there.

## What Changes

- The Postpaket Utrikes invoice advisory states that the connector checks PDF and ZPL labels for the CN23 markers and that production composition is unverified; the ZPL marker's printout origin, which the connector's development guide gives as the DHL API farm, stays in the source's statement and out of the message; the CN23 data, the opt-in standalone CN23, the test-mode composition, and the instruction to supply the invoice and check the printed CN23 are unchanged.
  The level, trigger, destinations, copy counts, and Norway routes are unchanged.
- The recorded gap on the printed CN23 for non-commercial International Parcel drops "or for ZPL labels" and states that the connector's ZPL check rests on that DHL API farm printout.
- `PN_CONNECTOR_README_URL` and its footnote move to karrio-postnord 3d7ad71 (read 2026-12-21), and the three PostNord connector sources re-quote and re-locate their README lines and code at that commit; `PN_CONNECTOR_INTERNATIONAL_PARCEL_CN23` quotes README L240 and L243 and the development guide's printout origin instead of the removed L212 sentences.
- The specification Purpose's karrio-postnord citations at 3e8fda4 (the connector commit, the parcel product definition, the letter set, and the ported live-verification note) and the citations at 3e8fda4 in the invoice type, Norway digital invoice, and contradicted attestations requirements move to 3d7ad71, each verified to hold there.
- Once the claims hold, the connector-sync skill bumps `connectors/postnord` from f9e1807 to 3d7ad71.

No advisory code, level, trigger, destination, or answering set changes; one advisory message changes wording, and one source's statement and several citations change.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `plugins/advisor-nordic-conventions`: modifies "PostNord Sweden commercial Postpaket Utrikes carries a commercial invoice" in substance and re-points the karrio-postnord citations of "The invoice type matches the content type", "PostNord Sweden to Norway invoices go digitally", and "Contradicted attestations are reported"; the Purpose section's connector citations are edited directly, because deltas do not cover `## Purpose`.

## Impact

`rules/postnord.py`, `sources.py`, `lanes.py` (comment only, at the bump), `tests/advisor_nordic_conventions/test_postnord.py`, `docs/concepts/advisories.md` (the `[^pn-connector-readme]` footnote), the main specification, and the `connectors/postnord` gitlink.
`README.md` needs no edit: the "PostNord SE 91, commercial" matrix cells, "(supply the invoice; check the printed CN23)", still match the message.
Advisory codes, levels, and attestations are public API and do not change.
