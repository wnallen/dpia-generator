# Australia Privacy Act — Privacy Impact Assessments

**Regime code:** `au-privacy` (overlay — Model A, thin). Australia has **no general
private-sector PIA mandate**; the mandatory instrument exists for Commonwealth agencies (and, once the Privacy (Children's
Online Privacy) Code 2026 commences 12 months after its 10 December 2026 registration, for
child-accessible online services), and
the private-sector expectation is OAIC guidance plus an accelerating reform program that has
already changed the ADM and litigation landscape.

> **Sourcing status (2026-08-04):** oaic.gov.au and legislation.gov.au not fetched at build
> time; reform dates below corroborated by search `[web search — verify]`.

## 1. Where a PIA is actually required

- **Commonwealth agencies:** the Privacy (Australian Government Agencies — Governance) APP
  Code 2017 (recalled s. 12) requires a written PIA for all **high privacy risk projects**,
  with a published PIA register. Mandatory, but only for agencies. `[official publication]`
  (legislation.gov.au, agencies APP Code read 2026-12-13)
- **Private sector (APP entities):** no general PIA obligation — but once the Privacy
  (Children's Online Privacy) Code 2026 is in force, an APP entity providing a social media,
  relevant electronic or designated internet service must conduct a PIA before a new service
  or activity likely to be accessed by children is made available, and keep a public register
  of the PIAs it conducts under section 44 of the Code; otherwise, the OAIC's **Guide to undertaking
  privacy impact assessments** is the methodology the regulator expects to see for
  high-risk projects, and APP 1's open-and-transparent-management obligation is the hook
  enforcement uses. UNVERIFIED.

Screen conclusion: `regulatorConclusions["au-privacy"].piaRequired` — true for agency /
agency-contractor projects that are high privacy risk; otherwise false with a Section 6 note
that the PIA is the prudential accountability record.

## 2. Reform overlay that changes DPIA answers now

- **Statutory tort for serious invasions of privacy** — in force from **2025-06-10**; a
  litigation-exposure line in the executive summary for intrusive processing. First judicial
  application: *Kurraba Group Pty Ltd v Williams* [2025] NSWDC 396 (7 October 2025,
  interlocutory injunction) — the tort is live, not theoretical. `[web search — verify]`
  (corroborated 2026-08-11)
- **APP 1.7 ADM transparency** — from **2026-12-10**, privacy policies must disclose
  computer programs used to make (or substantially and directly assist in making) decisions
  significantly affecting individuals — feed §1.10's policy consistency check. The OAIC's
  **final guidance issued 2026-09-30**: APP Guidelines Chapter 1 v2.0 ("September 2026"), an
  APP 1.7–1.9 transparency fact sheet, an agency supplement and a flowchart; the OAIC reads
  "arranged for" to cover vendor-operated programs and human-reviewed outputs, with no duty
  to disclose trade secrets. `[web search — verify]` (corroborated 2026-11-21; OAIC PDF
  `APP-Guidelines-APP-1-...-September-2026-v2.pdf`)
- **Children's Online Privacy Code** — the **Privacy (Children's Online Privacy) Code 2026**
  (F2026L01709), dated 8 December 2026, was **registered on 10 December 2026**; the OAIC's
  **exposure draft** was consulted on to 2026-06-05. It commences the day after the end of the
  period of 12 months beginning on registration — registered, not yet in force. Once in force
  it adds a mandatory pre-launch PIA and a public PIA register for child-accessible services
  (private-sector bullet above). `[web search — verify]`
  (corroborated 2026-08-11; re-checked 2026-11-21)
- **OAIC, *Facial Recognition Technology: a guide to assessing the privacy risks* (July
  2026)** — the regulator's own FRT risk method; cite for any Australia-scope biometric
  DPIA. `[web search — verify]` (corroborated 2026-11-21)
- **Tranche-two reforms — exposure draft out (2026-08-31):** the AG's Department released
  the exposure-draft **Privacy Amendment (Personal Data Protection) Bill 2026** with a
  consultation paper on 2026-08-31 (submissions closed 2026-09-18; the Government has signalled
  introduction before the end of 2026 — still not introduced as of 2026-11-21). Contents: a
  **"fair and reasonable" test** (rewritten APP 3), a **controller/processor framework**,
  and a **right to erasure for large digital platforms**. Still an exposure draft — not an
  introduced bill, not law; characterize it as proposed reform, do not assert its rules.
  Check for an introduced bill on every Australia-scope run. `[web search — verify]`
  (corroborated 2026-09-12)

## 3. Method and divergence

GDPR spine over-satisfies OAIC's ten-step guide. Deltas for Section 6: no special-category
consent regime (sensitive information has its own consent rules under APP 3); APP 8
accountability model for overseas disclosure (the discloser stays liable — different shape
from adequacy/SCCs, one §1.9 row); small-business exemption (under AUD 3M turnover) may take
the client out of the Act entirely — check scope first; employee-records exemption for
private employers (workplace monitoring may be outside the Act — the reverse of the EU
answer).

## 4. Privilege posture

Australian legal professional privilege covers in-house counsel acting in a legal capacity
with sufficient independence. Agency PIAs are register-listed (title, at minimum) and
FOI-exposed; private PIAs are OAIC-producible in an investigation. Standard two-document
practice for candid analysis.

## 5. Source notes

- Privacy Act 1988 + POLA Act 2024 — legislation.gov.au. `[official publication]` (legislation.gov.au, POLA Act read 2026-12-13)
- OAIC, Guide to undertaking privacy impact assessments; agency APP Code — oaic.gov.au. UNVERIFIED.
