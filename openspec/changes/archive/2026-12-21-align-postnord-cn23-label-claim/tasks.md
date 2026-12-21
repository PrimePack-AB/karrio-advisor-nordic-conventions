# Tasks

## 1. Gate before apply

- [x] 1.1 Re-run the PostNord claim audit of `.claude/skills/connector-sync/SKILL.md` against karrio-postnord `origin/main` immediately before apply; if it has moved past 3d7ad71e413f97206b329e6d600adbb3be828849, diff `README.md`, `docs/development/index.md`, `karrio/providers/postnord/units.py`, `karrio/providers/postnord/stamping.py`, `karrio/providers/postnord/shipment/create.py`, and `karrio/mappers/postnord/proxy.py` from 3d7ad71 and update this change before any code edit.

## 2. Postpaket Utrikes message and source

- [x] 2.1 Test-first: change `POSTPAKET_CONNECTOR_NOTE` in `tests/advisor_nordic_conventions/test_postnord.py` to design.md's message and the expected README permalink to 3d7ad71, and add an assertion that `PN_CONNECTOR_INTERNATIONAL_PARCEL_CN23`'s statement quotes README L240; watch the tests fail.
- [x] 2.2 In `rules/postnord.py`, change the connector sentence to design.md's message; in `sources.py`, move `PN_CONNECTOR_README_URL` to 3d7ad71 (read 2026-12-21), re-locate the three PostNord connector sources as design.md's citation table gives, re-quote `PN_CONNECTOR_INTERNATIONAL_PARCEL_CN23`, and point the module docstring at 3d7ad71; verify the tests pass.
- [x] 2.3 In the same commit, update the `[^pn-connector-readme]` footnote in `docs/concepts/advisories.md` to repeat the new URL and date annotation verbatim, check the Postpaket Utrikes invoice row and the README matrix row "PostNord SE 91, commercial" against the new message, and run the four AGENTS.md verification commands.

## 3. Specification Purpose

- [x] 3.1 Edit the Purpose of `openspec/specs/plugins/advisor-nordic-conventions/spec.md` directly, re-pointing its karrio-postnord citations at 3e8fda4 to 3d7ad71 as design.md's table gives, after checking each cited line at 3d7ad71.

## 4. Connector sync

- [x] 4.1 Run the connector-sync skill for PostNord f9e1807..3d7ad71; with no stale claim it bumps `connectors/postnord` to 3d7ad71 and advances the `lanes.py` service-set comment to 3d7ad71 `units.py:202-216 and 480-496`.
- [x] 4.2 Run the full suite with both connectors at their gitlinks and verify that every test passes and no connector cross-check test skips; run the four AGENTS.md verification commands.

## 5. Validation and archive

- [x] 5.1 Run `openspec validate align-postnord-cn23-label-claim`; with `--strict` it reports only the warning that a requirement's text exceeds 500 characters, which the main specification's same requirements already raise, for the Postpaket Utrikes and invoice type requirements.
- [x] 5.2 Re-run the PostNord claim audit before archive; if karrio-postnord `origin/main` moved and a cited behaviour changed, update this change instead of archiving, otherwise archive it.

## Apply notes

Task 4.1, 2026-12-21: karrio-postnord `origin/main` is still 3d7ad71, the connector imports against the fork SDK at both commits, and the SDK capability check passes; with `connectors/postnord` at 3d7ad71 and `connectors/dhl-freight-sweden` at 419ecc6, pytest passes 268 tests and 278 subtests and `unittest discover -f tests` runs 268 tests with no failure and no skip.
The `lanes.py` service-set comment advances to 3d7ad71 `units.py:202-216 and 480-496`, whose content is identical to f9e1807 `units.py:155-169 and 319-335`.
Task 5.2, 2026-12-21: before archive karrio-postnord `origin/main` is still 3d7ad71, so no cited behaviour moved; the message's ZPL printout origin was dropped by the user's ruling of the same day and remains in `PN_CONNECTOR_INTERNATIONAL_PARCEL_CN23`'s statement.
