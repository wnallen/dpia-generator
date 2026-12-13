# UK GDPR / EU GDPR Divergence — DPIA-Relevant Notes

**Regime code:** `uk-gdpr` (divergence overlay on the EU GDPR spine — Model A).

Consult this whenever the user's processing has UK or dual UK/EU scope; its analysis feeds the Jurisdictional Divergence section (Section 6 of the .docx). The two regimes remain materially aligned but have diverged in specific places that change DPIA conclusions.

**Privilege posture:** same as the EU spine — the DPIA is internal counsel's work product; the Information Commission (formerly the ICO) does not collect it absent an Art. 36 consultation or an investigation. The default privileged header stands. Note that UK litigation privilege is narrower than US work-product doctrine; legal-advice privilege covers lawyer-client communications, and a DPIA authored by non-lawyers without counsel's direction may fall outside it — which is an argument for keeping counsel in the drafting loop, recorded here rather than asserted in the document.

## The Data (Use and Access) Act 2025 (DUAA)

The DUAA came into force in stages from 2025. It amended the UK GDPR and the Data Protection Act 2018. **Commencement status (corroborated by web search 2026-08-11):** the main data-protection provisions — recognised legitimate interests, the Art. 22A–22D automated-decision-making reform, and the new international-transfers regime — commenced **5 February 2026** via the Commencement No. 6 Regulations (SI 2026/82); the complaints provisions commenced 19 June 2026; the restructuring of the ICO into an **Information Commission** has commenced: **the Information Commission took over from the ICO on 2026-09-30** under the Commencement No. 9 and Transitional and Saving Provisions Regulations 2026, **SI 2026/1015** (made 2026-09-10; commences ss. 117(4)(a), 118 and 119 — the office of Information Commissioner is abolished and its functions transfer; acts of the Commissioner before that date, and statutory references to the Commissioner, are read as the Commission) (**the handover took effect on 2026-09-30 as scheduled** — ICO announcement of that date, legislation.gov.uk SI 2026/1015; corroborated 2026-11-21. The Commission's **chair is vacant**: the board appointed **Maggie Carver as Deputy Chair** carrying out the chair's responsibilities while a permanent chair is recruited, expected to conclude in spring 2027; **Paul Arnold is interim CEO**; seven non-executive directors were appointed 2026-07-15; the sponsor department moved from DSIT to **DCMS** (ICO adequacy pages updated 2026-11-05); the body keeps the "ICO" acronym as the Information Commission's Office, ico.org.uk remains its domain, and the head office is now in Manchester; John Edwards had stepped aside in 2026 pending an independent HR investigation). Name the **Information Commission** (not the ICO) as the Art. 36 counterparty in any UK-scope document dated on or after 2026-09-30; the builder's footnote and regulator-table text switch from ICO to Information Commission by document date. `[web search — verify]` (corroborated 2026-09-23: ICO announcement, ministerial written statement HCWS337 of 2026-09-14, SI 2026/1015 listing) The amendments most relevant to DPIA work:

### Lawful basis changes — recognized legitimate interests

DUAA introduces a list of "recognised legitimate interests" in a new UK GDPR Annex (national security, public security, defence, emergencies, crime prevention, safeguarding vulnerable individuals, democratic engagement) for which controllers can rely on Art. 6(1)(f) without a balancing test. For processing falling within these categories, the LIA section of the DPIA can be shorter, but should still explain the necessity step.

### Article 22 — automated decision-making

DUAA loosened the UK Art. 22, replacing it with **new Articles 22A–22D** (in force 5 February 2026). Under EU GDPR, Art. 22(1) creates a default right not to be subject to a solely automated decision producing legal or similarly significant effects, with three narrow exceptions. The UK position now permits more solely-automated decision-making provided the controller implements safeguards (notification, human review on request, ability to contest) — except where special-category data is processed, where the EU-style default still applies. The ICO consulted (March–May 2026) on draft ADM and profiling guidance under the new regime — including ADM in recruitment — and the draft states a **DPIA will be required for most ADM activities**; SI 2026/425 (in force 12 May 2026) also placed the Commissioner (now the Commission) under a statutory duty to prepare a code of practice on AI and ADM. `[web search — verify]` (legislation.gov.uk read 2026-12-13: s. 80 commenced by SI 2026/82 reg. 2(j); SI 2026/425 made 16 April, laid 21 April, in force 12 May 2026 — the ICO consultation and its draft's DPIA statement remain at web-search level)

**Practical DPIA effect:**
- A solely automated decision touching only non-special-category data may be permissible under UK GDPR where it would not be under EU GDPR.
- A dual-jurisdiction deployment must comply with the stricter EU position.
- For processing in scope of UK GDPR only, the DPIA's Art. 22 section can rely on the safeguards model; for processing in scope of EU GDPR, the DPIA must still establish that the processing falls into one of the Art. 22(2) exceptions.
- For high-risk AI in employment / hiring contexts, the EU AI Act (which applies extraterritorially to any deployer placing outputs on the EU market) and EDPB guidance still create strong de facto pressure to retain meaningful human review even for UK-only deployments.

### International transfers

DUAA recasts the UK approach to international transfers around a "data protection test" (protection "not materially lower" than the UK standard) — broadly equivalent to adequacy but framed more flexibly; in force 5 February 2026, with the ICO's **updated international-transfers guidance published 15 January 2026** operationalizing a three-step restricted-transfer test. `[web search — verify]` The UK government has greater discretion to recognize a third country as providing adequate protection. **Practical effect:** the UK's adequacy list and the EU's adequacy list will diverge over time, and a transfer that is permissible under UK GDPR may still require SCCs and a TIA under EU GDPR.

For UK transfers: use the UK International Data Transfer Agreement (IDTA) or the UK Addendum to the EU SCCs, plus a Transfer Risk Assessment (TRA) — the ICO's UK equivalent of the EDPB Recommendations 01/2020 TIA.

For EU transfers: use the EU SCCs (2021 modular version) plus an EDPB-style TIA.

**EU→UK direction:** the European Commission renewed both UK adequacy decisions on 19 December 2025 (after a six-month bridge), extending them to **27 December 2031** — the post-DUAA UK regime was assessed as still adequate. `[web search — verify]` (corroborated 2026-08-11)

### Cookies and electronic communications (PECR-equivalent)

DUAA narrowed the consent requirements for certain low-risk cookie purposes (statistical analytics, performance measurement). Not typically core to DPIA work, but relevant when the processing under assessment involves website analytics or session tracking.

### DPO and DPIA process

**Correction (2026-08-11): the DUAA did NOT replace the DPO.** An earlier version of this module stated that DUAA introduced a "Senior Responsible Individual" (SRI) in place of the DPO — that was a feature of the **failed DPDI Bill**, not of the DUAA as enacted. The DUAA **retained the DPO, RoPA and DPIA regimes unchanged**. `[web search — verify]` (corroborated 2026-08-11 across multiple DUAA-vs-DPDI comparisons)

The Art. 35(2) requirement to seek the DPO's advice on a DPIA therefore applies identically in both regimes, and a dual-jurisdiction controller needs no separate UK role.

## Where the DPIA's Conclusion Could Materially Differ

When writing Section 6 of the DPIA, focus on the places where UK and EU positions would actually drive a different *conclusion*, not just different terminology:

| Area | EU GDPR position | UK GDPR position | DPIA effect |
|---|---|---|---|
| Solely automated decisions (non-special-category) | Default prohibited (Art. 22(1)), narrow exceptions | Permitted with safeguards under DUAA | UK-only deployment can permit ADM that EU deployment cannot |
| Legitimate interests for recognised categories | Three-part LIA required | LIA balancing step not required for recognised interests | Shorter LIA permissible for UK-scope recognised interests |
| Transfers to a "non-adequate" third country | EU SCCs + TIA + supplementary measures | UK IDTA / UK Addendum + TRA + supplementary measures (UK position on specific countries may differ) | Watch for cases where UK has recognized adequacy but EU has not (or vice versa) |
| Workplace biometric processing | EU-wide pattern of restrictive enforcement (CNIL, AEPD, GPDP, APDD) | ICO has signaled equivalent restrictiveness (Serco 2024 enforcement) | Effectively aligned — both jurisdictions hostile to workplace biometric T&A |
| DPO consultation | Required where DPO designated (Art. 35(2)) | Unchanged — DUAA retained the DPO regime | No divergence; one DPO serves both regimes |

## Default Position for Dual-Jurisdiction DPIAs

When the processing has both UK and EU scope, apply the **higher** standard from each regime. State this explicitly in Section 6: "Where UK GDPR permits a less restrictive approach than EU GDPR, this DPIA applies the EU GDPR standard to maintain a single defensible compliance posture." This is what most cross-jurisdictional controllers do, and it removes the need to maintain two versions of the same DPIA.

State the exception clearly: where the controller wants the benefit of UK divergence (e.g., to deploy an ADM feature in the UK that would not pass Art. 22(1) in the EU), the DPIA must explicitly carve out the UK-only deployment and analyze it on its own.

## Source Notes

- Data (Use and Access) Act 2025 — UK Parliament. `[official publication]` **Chapter 18** — the Act is Data (Use and Access) Act 2025 (c. 18), Royal Assent 19 June 2025; cite `https://www.legislation.gov.uk/ukpga/2025/18` (the bare-year-path problem is resolved). Chapter number and Royal Assent date read on legislation.gov.uk (introductory text, 2026-12-13); cite the specific amending section rather than the Act as a whole.
- DUAA Commencement No. 6 Regulations, SI 2026/82 (main data-protection provisions in force 2026-02-05); Commencement No. 5, SI 2026/31; **Consequential Amendments and Transitional Provision Regulations, SI 2026/386** (incl. Information Commission preparatory provisions); **Commencement No. 9 and Transitional and Saving Provisions Regulations 2026, SI 2026/1015** (Information Commission from 2026-09-30) — `https://www.legislation.gov.uk/uksi/2026/1015/contents/made`. `[web search — verify]` (corroborated 2026-08-11 / 2026-09-12 / 2026-09-23) — `https://www.legislation.gov.uk/uksi/2026/82/contents/made` (legislation.gov.uk read 2026-12-13: SI 2026/82 reg. 2, SI 2026/31, SI 2026/386 reg. 1 and SI 2026/1015 reg. 2 as made; tag left because the description of SI 2026/386 was not checked provision by provision)
- ICO published guidance on DUAA changes — refresh from https://ico.org.uk before each material DPIA touching UK scope, as the regulator's (now the Information Commission's) interpretation continues to evolve; updated international-transfers guidance published 2026-01-15; draft ADM/profiling guidance consulted on March–May 2026 — **final guidance scheduled for Winter 2026 publication, not out as of 2026-11-21; no draft of the statutory AI/ADM code of practice (SI 2026/425 duty) either; no commencement regulations after No. 9 (SI 2026/1015); the refreshed IDTA/Addendum promised for 2026 not yet issued; check status per run**
- ICO's "When do we need to do a DPIA?" page — the UK-specific Art. 35(4) list of mandatory DPIA triggers (no change to the list surfaced by the 2026-08-11 corroboration pass)
- ICO Transfer Risk Assessment Tool — the UK equivalent of the EDPB TIA methodology
