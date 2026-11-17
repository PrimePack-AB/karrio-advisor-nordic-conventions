---
title: "Customs certification and purchase-time verification: carrier and legal evidence"
---

Research note recording the evidence base for the advisor's scope boundary on customs certification, assembled 2026-11-17 from four parallel research lanes: the EU/UPU legal frame, PostNord, DHL Freight Sweden, and FedEx ETD.
FedEx is not an advisor carrier; it is included as the contrasting anchor because ETD is the canonical flow where the carrier handles customs documents electronically at booking.
Every web source was accessed 2026-11-17.
PostNord sandbox claims carry their evidence class, test-mode fixture or live-verified, per the connector's evidence regime.
This note is excluded working material; it backs a scope decision in `docs/concepts/scope.md` and is not published site content.

## Assertions under verification

- A1: certification is the booking act — the sender takes responsibility for correctness of customs data at purchase, and nothing downstream adds attestation.
- A2: pre-purchase document QA, signature and stamp auditing included, lives in the shipper's own systems; neither karrio nor the carrier keeps an audit log for it.
- A3: the carrier API performs no purchase-time content verification of the label or customs documents; faults pass through booking and surface afterward as fees or follow-up.
- A4: a reproduced signature is acceptable; certifiers need not physically sign every customs document.
- A5: a stamp on a digital signature does not itself attest certification; attestation is declarant identification plus lodging.

## Verdict matrix

| | EU/UPU frame | PostNord | DHL Freight Sweden | FedEx ETD |
|---|---|---|---|---|
| A1 | confirmed | confirmed | confirmed, framed as transport-instruction responsibility | nuanced: warranty by tender, no certify field |
| A2 | nuanced, QA duties bind only AEOs | confirmed | confirmed | confirmed |
| A3 | confirmed | confirmed, linkage not content | confirmed, with fee amounts | confirmed |
| A4 | nuanced, no general rule, instrument-specific exceptions | nuanced, identification not signature | nuanced, no signature requirement, copies prescribed | confirmed, with original-requiring destinations |
| A5 | confirmed as inference from silence | nuanced | confirmed | unverified, no source either way |

## The legal frame

### Declarations are lodged, not signed

The customs declaration is defined as an act, not a document: "the act whereby a person indicates, in the prescribed form and manner, a wish to place goods under a given customs procedure" — UCC Reg (EU) 952/2013, CELEX 32013R0952, art 5(12).
The declarant is "the person lodging a customs declaration" — art 5(15).
Lodging itself triggers responsibility: it "shall render the person concerned responsible for (a) the accuracy and completeness of the information given in the declaration; (b) the authenticity, accuracy and validity of any document supporting the declaration" — art 15(2).
Identification is registration-based, not signature-based: the EORI system under art 9 and IA Reg (EU) 2015/2447 art 7, "Only one EORI number shall be assigned in respect of each person."
The channel is electronic by construction: "All exchanges of information, such as declarations … shall be made using electronic data-processing techniques" — UCC art 6(1).
Authentication is channel-based: "Customs declarations shall be authenticated" — UCC art 170(4); the data requirement confirms "Signature/Authentication … Where paper-based declarations are concerned, the original of the handwritten signature of the person concerned must be given" — DA Reg (EU) 2015/2446, Annex B, Title I, item 1/8, the paper fallback only.
Negative finding: the words "signature" and "stamp" occur zero times in the entire UCC.

### No lodging-time content verification is the design

Controls are discretionary and risk-based: "The customs authorities may carry out any customs controls they deem necessary" — UCC art 46(1); "Customs controls, other than random checks, shall primarily be based on risk analysis" — art 46(2).
Compliant declarations are accepted immediately: UCC art 172(1).
Where not verified, release proceeds on the declared particulars: UCC art 191(2).
Verification is post-clearance: the customs authorities may verify "the accuracy and completeness of the information given in a customs declaration … after having released them" — art 48.
Correction is post-lodging amendment and invalidation: arts 173 and 174.

### Copies, signatures, and the exception instruments

The old general reproductions rule, CCC Implementing Regulation 2454/93 art 352, was not carried into the UCC package; no equivalent general text exists.
Copy acceptance today follows from the e-documents architecture — supporting documents on request, art 15(1), kept "by any means accessible by and acceptable to the customs authorities" for at least three years, art 51(1) — and from national practice.
The instruments that do demand originals or handwritten signatures: certificates of origin for special non-preferential arrangements, "The customs authorities in the Union shall accept as valid only the original of the certificate of origin" — IA Annex 22-14, intro note 2; transitional GSP proofs, "Invoice declarations shall bear the original handwritten signature of the exporter" — IA art 75(3), Form A signatures "shall be handwritten" — art 74; supplier's declarations, "shall bear a handwritten signature … However, where both the supplier's declaration and the invoice are drawn up by electronic means, these can be electronically authenticated" — IA art 63(3); EU-Korea FTA Protocol 3 art 3.15(5), "Origin declarations shall bear the original signature of the exporter in manuscript"; CETA Protocol 1 art 19.3, completed and signed "unless otherwise provided", with art 19.7 allowing electronic signature or identification code.
Tullverket practice matches: supporting documents are shown on request, digitally kept documents must be printable, retention five years, and origin certificates are listed as "ursprungsintyg i original" — Tullverket "Styrkande handlingar", accessed 2026-11-17.

### REX and signature-free origin statements

The REX system is established by IA 2015/2447 art 80(1); the statement on origin "may be made out on any commercial document allowing identification of the exporter concerned and the goods involved" — art 92(3) — and its template, Annex 22-07, carries the REX number and no signature field.
The shift is generation-dependent: EU-Korea still demands manuscript signatures and CETA defaults to signed.
Tullverket guidance is lane-specific: Japan and the United Kingdom need no signature on the origin statement; Canada needs none with a REX number; the PEM convention template retains "Exportörens underskrift och namnförtydligande" — Tullverket fakturadeklaration page, accessed 2026-11-17.

### eIDAS: seals are the operative mechanism

An electronic seal "means data in electronic form, which is attached to or logically associated with other data in electronic form to ensure the latter's origin and integrity" — eIDAS Reg (EU) 910/2014, CELEX 32014R0910, art 3(25); qualified seal art 3(27).
"A qualified electronic signature shall have the equivalent legal effect of a handwritten signature" — art 25(2); "A qualified electronic seal shall enjoy the presumption of integrity of the data and of the correctness of the origin of that data" — art 35(2); advanced-seal requirements are in art 36.
Nothing in eIDAS, the UCC, or its implementing acts assigns any legal effect to a stamp image; this is an inference from the definitional structure and the absence of any stamp rule, not a quotable prohibition.
Stamps are operative only inside specific issuance regimes: paper T2L/T2LF "shall be authenticated with the stamp of the customs office of departure" — IA art 207; the EUR.1 and Form A issuing-authority stamp and specimen regime — IA arts 71-72, 74.

### UPU: the sender alone is responsible

"Designated operators shall accept no liability for the customs declarations. Completion of customs declarations shall be the responsibility of the sender alone" — UPU Letter Post Regulations art 20-001.1, as quoted in the WCO-UPU Postal Customs Guide; the Universal Postal Convention art 23.3 is similar.
The CN23 signature field confirms liability rather than attesting anything further; the guide's annotation reads "(15) Your signature and the date confirm your liability for the item".
For CN22, certification "confirms the sender's liability … For commercial mailers with computer-printed CN 22s, the company name is acceptable" — that is, a printed name suffices, no handwritten signature.
The electronic advance data direction removes the paper signature entirely: CN22/23 data "transmitted electronically" per LPR art 20-001.2.2, and DA 2015/2446 recital 6 sets the EU postal-clearance frame "in accordance with the acts of the Universal Postal Union".
Caveat: UPU Acts full texts sit behind a registration wall; the Convention and Letter Post Regulations articles above are quoted via the joint WCO-UPU guide.

## PostNord

Evidence classes are named per the connector's regime; the sandbox probes are test-mode with committed fixtures under `connectors/postnord/tests/postnord/fixtures/sandbox/`.

A1 confirmed: no signature or certification field exists in any booking or declaration request schema; the only "certif" occurrence in the generated schemas is `QuarantineCommentType.certificateNumber`, a licence number — `karrio/schemas/postnord/shipment_request.py:89`, `customs_declaration_request.py:82`.
PostNord's pages state the certification act plainly: "Frakthandlingar som skapas via Företagsportalen eller annat utskriftssystem inkluderar en digital tulldeklaration" and "När du köper frakt via PostNords web eller i appen, fyller du även i tullinformationen digitalt" — postnord.se tulldokument page, accessed 2026-11-17.
The certification text is pre-printed on the CN23 PostNord composes; the sender completes date and sender identification — `docs/notes/sandbox/cn23-composition-sandbox-probe.md:46` and `tests/postnord/test_label_cn23_stamping.py:38,101-103`, test-mode.
Nothing downstream attests: "Karrio builds the wire envelope, parses the response, and reports — it does not reconcile, replace, or verify previously submitted declarations" — `karrio/providers/postnord/customs.py:13-15`.

A2 confirmed: "Correctness of the declaration content is the caller's responsibility" — `docs/notes/integration/customs-declaration-proxy.md:34-36`; the platform's only content checks are post-booking warning-level, "a mismatch is a `POSTNORD_UNEXPECTED_LABEL_COMPOSITION` warning, never a booking failure" — `shipment/create.py:26-28`; terms place completeness and correctness on the customer, PostNord Parcel särskilda villkor §7.2, 2019 version via LawInsider mirror.

A3 confirmed: "PostNord enforces customs linkage at booking time, never customs content — an inline declaration … or an application object vouching for an external declaration … each satisfies it, while a booking with neither customs data nor linkage is rejected" — probe note:73, test-mode.
What the API does check is presence and format: a registration gate "Customs CN22/CN23 should have either EORI, VOEC, IOSS", rejection `SACUS-BR-24062502`, live-verified 2026-09-21 — `docs/notes/sandbox/customs-declaration-live-verification.md:32`.
Faults surface afterward: "Om information saknas eller är felaktig kan en avgift tillkomma för att skapa eller komplettera uppgifterna. I vissa fall kan paketet också returneras" — tulldokument page; the 2019 terms name the fees, "ofullständig tullhandling" and "saknad, ej komplett eller felaktig tullfaktura via EDI" — §4, §3.1.
Exact 2026 fee names and amounts are unconfirmed; the current price-list PDFs are WAF-blocked.

A4 nuanced: the published requirement is identification, never a signature: "Tulldokument CN22, datum och avsändare anges alltid" and the CN23 equivalent — tulldokument page.
Invoices are "oftast underskrivna för hand", usually hand-signed — the hedge implies tolerance, not an affirmative rule.
The Norway flow needs no signature-bearing copies at all: "Vid export till Norge krävs inga fysiska exemplar om tullfakturan skickats in digitalt".
The integration design embodies the conclusion: the connector mechanically reproduces a signature image onto every composed form — `test_label_cn23_stamping.py:180-199`, synthetic PNG in tests.
No PostNord or customs-authority source affirmatively blesses facsimile signatures; acceptance rests on absence of a contrary requirement, the digital channels, and practice.

A5 nuanced: the second clause is well supported — the digital declaration channel carries no signature element at all; the builder sends identifiers, one branch, `updateIndicator`, and the envelope, and "passes through exactly as the caller built it" — `customs.py:48-110`; the gates are identification and linkage.
The first clause, that a stamp on a digital signature adds no attestation, is analytical; no fetched PostNord or UPU source states it either way.

## DHL Freight Sweden

Sources: DHL Freight (Sweden) AB Terms and price list, both valid 2026-05-01, and the Customs information Export guide, dhl.com SE freight PDFs, accessed 2026-11-17; Tullverket export-declaration page, updated 2026-06-15; connector source and sandbox findings.

A1 confirmed with framing nuance: DHL places responsibility on the customer for the transport instruction, Terms §6.5 and §12, and the export guide states the exporter or importer bears full responsibility; nothing between booking and lodging attests, DHL lodges as direct representative from customer data.

A2 confirmed: the connector and advisor have no signature, stamp, or audit functionality; the customs document schema `CustomsDocumentType` carries no signature fields — `transport_instruction_request.py:67-74`; attestations are unverified request-time booleans.

A3 confirmed with numbers: the booking API performs structural validation only; the sandbox accepted a made-up EORI `SE0000000000` and stored and echoed customs info — `sandbox-findings.md:130-142,183-184`, `booking-rules.md:182-184`.
"Booking confirmation only means DHL has received the booking" — Terms §6.1.
Faults surface as reminders and fees: Incorrect Customs Details 245 SEK, Incorrect Documents 390–650 SEK, and possible return at customer expense — price list 2026-05-01.

A4 nuanced: the invoice content requirements include no signature item anywhere; copies are the prescribed form, "Two copies of the invoice must be placed in a plastic pocket"; stamps appear only on EUR.1 and A.TR origin certificates and powers of attorney.
The literal claim that a reproduced signature is acceptable is unverified; it rests on the absence of any signature requirement.

A5 confirmed: Tullverket export declarations are digital, via EDI or e-services, with the declarant identified by EORI and representation by registered ombud; the only stamp role in DHL's catalogue is customs authorities stamping origin certificates, at 675 SEK.

The product manual v5.26 was deliberately not crawled, per the connector's CLAUDE.md convention.

## FedEx ETD

karrio evidence from the local checkout `~/projects/karrio` at snapshot `92605aa53` (2026-11-05); paths identical on github.com/karrioapi/karrio.
Web sources: FedEx Conditions of Carriage for Europe, effective 2026-01-15; the ETD marketing and API quick-guide pages; the vendored Upload API spec.

A1 nuanced: no certify checkbox or certification field exists in the FedEx Ship API.
karrio's unified `customs.certify` and `customs.signer` exist platform-side — `modules/sdk/karrio/core/models.py:109-110`, server help text "Indicate that signer certified confirmed all" — but map to nothing in the FedEx mapper: `create.py` uses only duty, invoice, incoterm, content type, and commodities, and `declarationStatementDetail` and both USMCA certification details are hardcoded `None`.
Certification is instead a contractual warranty attached to tender: "The Sender, by tendering a Shipment to FedEx, agrees to the Conditions in force at that time" — CoC §1.3 — and the sender represents and warrants that all statements relating to the goods and their clearance "are and continue to be true, correct and complete" — §13.1.
"Sender shall authorize FedEx … to make and file customs declarations and all related actions as a direct representative, in the name of and on behalf of and at the risk of the Sender or Recipient" — §13.6.

A2 confirmed: "Sender is solely responsible for the completeness and accuracy of the information provided to FedEx. FedEx accepts no liability resulting, directly or indirectly, from the information provided by Sender" — CoC §7.9.
The ETD reporting surface is transmission and failure reports, not QA.

A3 confirmed: Upload API validation is structural — "Invalid request: no file information", "destinationCountryCode is Required", "Invalid destination country code" — vendored `upload-documents-api.json`; nothing inspects invoice content.
Faults surface as holds — "When Shipments are held by customs or other agencies due to incorrect or missing documentation, FedEx may attempt to notify the Recipient", §13.4 — and as fees: penalties and costs chargeable to the sender, §13.1, "special handling fee for having to make corrections and amendments", §5.4, and clearance fees "listed on your invoice as separate line items".

A4 confirmed with country exceptions: the signature in ETD flows is a reusable uploaded image, `POST /documents/v1/lhsimages/upload` with `customerImageUsages` type `SIGNATURE`, referenced from the ship request — FedEx API ETD quick guide.
"You don't have to print, sign, fold and attach multiple copies of trade documentation to each shipment" — ETD page.
Destinations requiring originals are served explicitly: "If your shipment destination requires a hard copy of Commercial Invoice, 'EWO' will be printed on the AWB and 'ELECTRONIC_DOCUMENTS_WITH_ORIGINALS' will be returned from the Ship API request" — quick guide.

A5 unverified: no FedEx source addresses stamps on digital signatures in either direction; the declarant-plus-lodging structure is only corroborated by §13.6.

## Synthesis for the scope decision

The drafted scope boundary — certification is the label purchase, document QA lives in the consumer's logistics management system, no purchase-time verification is assumed — is evidence-backed on all four lanes, and the third clause can be stated as fact rather than assumption.
The `customs.certify` field is karrio-universal but reaches no carrier in the advisor's lanes: it maps to nothing in the FedEx mapper, and `rg certify connectors/` finds only the CN23 certification-text test constant in the two Nordic connectors.
In every advisor-relevant lane the certification act is the booking itself under the carrier's terms, which matches the platform model the consumer already operates.
A4 remains nuanced in a way that matters: the operator's "a copy of a signature is acceptable" has no affirmative legal blessing anywhere in the frame surveyed; what exists is the absence of signature requirements, identification-based gates, and fully digital channels.
The obligations that do bind are instrument-specific — origin certificates originals-only, EU-Korea manuscript signatures, the PEM template, supplier's declarations unless both documents are electronic — and they bind at issuance, not at booking.
The advisory class "passes unverified, fails later with fees" is real on every lane, DHL with named amounts; it is recorded here as a candidate, not pursued, pending current per-lane fee sources and a decision on whether fee existence is lane-differentiated enough to advise on.

## Open questions

1. `vendor/` is absent from the current `connectors/postnord` checkout while the connector's CLAUDE.md, `customs.py:168`, and the probe note:71 still cite it — connector hygiene for the connector-sync pass; the PostNord pin is 102 commits behind origin/main at 2026-11-17.
2. PostNord's current 2026 fee names and amounts are unconfirmed; the price-list PDFs are WAF-blocked and the 2019 mirror was used.
3. UPU primary texts sit behind a registration wall; the Convention and Letter Post Regulations are quoted via the joint WCO-UPU guide.
4. The phytosanitary original-and-stamp regime, Reg (EU) 2016/2031 with ISPM 12, was in A4/A5 scope but unverified this pass.
5. Norway-lane specifics, EEA Protocol 4 origin declarations and the VOEC interplay, are outside this evidence.
6. EU-Japan EPA and EU-UK TCA signature status rests on Tullverket guidance rather than treaty text; EUR-Lex was WAF-blocked for those documents.
7. The FedEx create-documents page still shows NAFTA-era certification wording in 2026; stale upstream content, flagged rather than resolved.
8. The karrio-side certify mapping was verified for FedEx at snapshot `92605aa53`; re-verify if that mapper changes.
