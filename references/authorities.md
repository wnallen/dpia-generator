# Recurring Authorities — Citation Register

Read this in Step 1 alongside `published-dpias.md`, and again when assembling Appendix A.

Almost every DPIA this skill produces cites the same fifteen-odd sources. Re-deriving them from memory each run is how fabricated pinpoints get into a filed document, and it is why a no-network run ends up tagging *everything* `[model knowledge — verify]` — which is honest but useless, because it gives the reviewing attorney no way to tell the settled citations from the risky ones.

This file separates them.

## How to use it

- **Each entry's own tag governs.** Cite an entry with the tag it carries here, never a stronger one; where an entry carries no tag, use the tier default below.
- **Tier A** entries are statutory and treaty-level instruments with stable public identifiers. An untagged Tier A entry (e.g. the GDPR and UK GDPR) is cited as `[official publication]` for its statutory identifier only — dates and status notes inside an entry are never upgraded by that default; a Tier A entry tagged `[web search — verify]` keeps that tag and moves to `[official publication]` only once verified against the official text (fetched, pinpoint read, reference captured here). The article and recital *text* for the GDPR provisions this skill relies on is reproduced in `references/legal-framework.md`; quote from there rather than from recall.
- **Tier B** entries are guidance, opinions, decisions and case law. They ship **UNVERIFIED**: cite them as `[model knowledge — verify]`, or `[web search — verify]` where the entry records a web corroboration, until a run actually fetches the source, and only then upgrade the tag on that citation.
- **`[publisher site]` (since v5.0)** marks a published DPIA or report read at the site of the body that published it — a SURF DPIA at surf.nl, a police force's own DPIA. It is evidence of what that document says and nothing more: the publisher is not a supervisory authority, so the tag never becomes `[regulator site]`, and a legal proposition the document asserts still needs its own authority. The analog cards in `references/analogs/` record which of their sources carry it.
- **Three tags, three levels of confidence — do not conflate the middle one with the top one.** `[model knowledge — verify]` is pure recall (highest fabrication risk). `[web search — verify]` means the identifier or pinpoint was **corroborated by independent web search but the primary source was not fetched and read** — better than recall, still not authority. `[official publication]` / a fully verified Tier B tag means **the document was fetched, the pinpoint was read, and the exact reference captured**. Moving a citation from recall to `[web search — verify]` is a real improvement and is allowed; moving it to `[official publication]` from a search snippet is **not** — that step requires the fetch.
- **Currency and corroboration passes** (2026-08-04, 08-11, 09-12, 09-23, 11-21 and 2026-12-13) are logged in `references/currency-log.md` — maintenance reading only; the tags and dates on the entries below already reflect them. Primary-source fetches were blocked in every earlier pass; the 2026-12-13 pass fetched EUR-Lex, legislation.gov.uk and fedlex.admin.ch, and only the entries it read there moved to `[official publication]`.
- When a run does verify an entry, update it here — status, exact pinpoint, date checked — the same way `published-dpias.md` grows. That is the whole point of the file: the verification burden should fall once, not once per DPIA.

**Pinpoints below are descriptive, not exact.** They tell you which part of the source to cite for which proposition. Capture the precise section, paragraph or page number when you verify, and record it here. Do not invent a section number to make a citation look precise — an approximate pinpoint honestly labelled is defensible; a precise one that is wrong is not.

---

## Tier A — statutory instruments (`[official publication]` once verified; each entry's tag governs)

### Regulation (EU) 2016/679 (GDPR)

CELEX `32016R0679`; OJ L 119, 4 May 2016. EUR-Lex: `https://eur-lex.europa.eu/eli/reg/2016/679/oj`

The provisions this skill relies on, and what each is cited for:

| Provision | Cited for |
|---|---|
| Art. 35(1) | The "likely to result in a high risk" threshold — the general DPIA obligation |
| Art. 35(3)(a)–(c) | The three statutory triggers; mandatory DPIA regardless of the nine criteria |
| Art. 35(4) | Supervisory authorities' published mandatory-DPIA lists |
| Art. 35(7)(a)–(d) | The required content — and therefore the structure of Sections 1, 2, 4 and 5 |
| Art. 35(2) | The obligation to seek the DPO's advice |
| Art. 35(9) | Views of data subjects where appropriate |
| Art. 36(1) | Prior consultation on residual high risk — the flag |
| Recitals 84, 90, 91 | Evaluating the risk's origin, nature, particularity and severity; nature/scope/context/purposes and the mitigation measures; large-scale processing |
| Art. 5(1)(b)–(e) | Purpose limitation, minimisation, accuracy, storage limitation — Section 2 |
| Art. 6(1)(a)–(f) | Lawful basis; the closing paragraph excluding (f) for public authorities |
| Art. 9(1), 9(2)(a)–(j) | Special-category prohibition and conditions |
| Art. 10 | Criminal convictions and offences data |
| Art. 22(1)–(3); Arts. 13(2)(f), 14(2)(g), 15(1)(h) | Automated decision-making; the "meaningful information about the logic involved" standard (which sits in the three transparency/access provisions, not in Art. 22) |
| Arts. 12–22 | Data subject rights feasibility — §2.7 |
| Art. 28(2), 28(3) | Processor and sub-processor obligations |

### Regulation (EU) 2025/2518 — GDPR Procedural Regulation

Adopted 26 November 2025; OJ L 2025/2518 of 12 December 2025; in force 1 January 2026; **applies from 2 April 2027** (Art. 37(2); under Art. 36, Chapters III–IV reach ex officio investigations opened, and complaints lodged, after that date, and Chapters V–VI reach Art. 65 and Art. 66 referrals after it). CELEX `32025R2518` (confirmed on EUR-Lex). Harmonises cross-border enforcement procedure (complaint handling, admissibility, parties' rights, a 15-month time limit for the lead authority's draft decision, extendable once by up to 12 months — Art. 12) in the Art. 60/65 machinery. Cited for enforcement mechanics wherever a DPIA discusses one-stop-shop posture or likely enforcement timelines — never for Art. 35/36 substance, which it does not touch. `[official publication]` (EUR-Lex text and document record read 2026-12-13).

### UK GDPR and the Data Protection Act 2018

The UK GDPR as it forms part of retained EU law, read with the DPA 2018 (c. 12). Cite the UK provision by its UK GDPR article number and note where it departs from the EU text.

### Data (Use and Access) Act 2025

`[official publication]` **Chapter 18** — Data (Use and Access) Act 2025 (c. 18), Royal Assent **19 June 2025**. Official text: `https://www.legislation.gov.uk/ukpga/2025/18` (the "bare year path" problem is resolved — the chapter number is 18). Main data-protection provisions commenced **2026-02-05** via the Commencement No. 6 Regulations, **SI 2026/82** (corroborated 2026-08-11); amendments consequential on the Information Commission provisions (ss. 117–119), in force with s. 119, in **SI 2026/386**; the Information Commission replaced the ICO on **2026-09-30** under Commencement No. 9, **SI 2026/1015** (legislation.gov.uk read 2026-12-13: the chapter number and Royal Assent date, SI 2026/82 reg. 2, SI 2026/1015 regs 2–3 and SI 2026/386 regs 1–3). Cite the specific amending section, not the Act as a whole. Substantive analysis is in `references/jurisdictions/uk-gdpr.md`.

### US state statutes and rules (Phase 1 modules)

The **section identifiers** below were corroborated by independent web search on 2026-08-04 (`[web search — verify]`); the LII / Justia / official-portal texts were **not fetched**, so a primary-source read is still required to reach `[official publication]` and to capture sub-paragraph enumerations verbatim.

- **Colorado:** C.R.S. § 6-1-1309 (data protection assessments); Colorado Privacy Act Rules, 4 CCR 904-3 — **Rule 8.02 SCOPE, Rule 8.04 DATA PROTECTION ASSESSMENT CONTENT, Rule 9.06 assessments for profiling** (`[web search — verify]`, section titles confirmed; the enumerated 8.04 element list still to be read verbatim). **The rules were amended October 2025** (SB 24-041 / SB 25-276 implementation) — cite the amended set. Official rules PDF and amendment redline: coag.gov.
- **California:** Cal. Civ. Code § 1798.185(a)(14) (risk assessments; (a)(15) is the ADMT mandate); CPPA regulations, **11 CCR Article 10 — § 7150 (when a risk assessment is required), § 7152 (risk assessment requirements)** (`[web search — verify]`), OAL-approved 2025-09-22, effective 2026-01-01, first filing due 2028-04-01, review at least every three years; **§ 7150(b) enumerates six trigger activities** (module §2). Official statute PDF: `cppa.ca.gov/regulations/pdf/`. 2026 session outcomes (corroborated 2026-11-21): **SB 947** (employer automated decision systems; signed 2026-09-30, Ch. 859, eff. 2027-07-01), **SB 923** (deletion-right expansion; signed 2026-09-27, Ch. 482, eff. 2027-01-01), **SB 690** (CIPA reform; signed 2026-09-30, eff. 2027-01-01); **AB 1542** (sensitive-PI sale ban) **vetoed**; SB 420 status unconfirmed.
- **Virginia pattern:** Va. Code § 59.1-580 and state analogs (CT, TX, OR, MT, DE, NH, NJ, MN, TN, IN, KY, NE, RI, and — with stricter, per-algorithm assessment duties — **MD** (MODPA, eff. 2025-10-01, 2026 amendment adds inferred sensitive data)). **CT is no longer a clean pattern member** (SB 1295: 35k threshold, none for sale/sensitive-data processing from 2026-07-01, profiling impact assessments from 2026-08-01). Enacted 2026 with future effective dates: OK, LA (2027-01-01), AL (2027-05-01, reportedly no DPA duty), VT (2028-01-01). Verify per state actually relied on; the list rolls forward session to session (roster notes in `us-other-states.md`, updated 2026-09-12).

### Canada / Quebec (Phase 1 module)

- **Quebec:** CQLR c. P-39.1 as amended by Law 25 (S.Q. 2021, c. 25). `[web search — verify]` **s. 3.3** (PIA for any project of acquisition/development/redesign of an information system or electronic service delivery) and **s. 17** (PIA before any communication of PI outside Quebec) — **both section numbers confirmed by web search on 2026-08-04**; capture the CAI guide pinpoint on first fetch.
- **Federal:** PIPEDA, S.C. 2000, c. 5 (no PIA obligation — cite only for the accountability principle); TBS Directive on Privacy Impact Assessment (federal institutions only).

### Brazil (Phase 2 module)

- **Lei nº 13.709/2018 (LGPD)** — `[official publication]` (planalto.gov.br, read 2026-12-13) RIPD at **Arts. 5(XVII) and 38**; Art. 38 sole paragraph prescribes the minimum content (types of data, collection/security methodology, risk-mitigation analysis). Confirmed by web search on 2026-08-04; official text: planalto.gov.br `/ccivil_03/_ato2015-2018/2018/lei/l13709.htm`.
- **ANPD resolutions** — **correction from verification (2026-08-04, refined 2026-11-21):** Resolução CD/ANPD **nº 2, de 27 de janeiro de 2022** is the **small-agents** regulation ("agentes de tratamento de pequeno porte"); its **Art. 4 defines "alto risco" (general and specific criteria) for the purposes of that regime**, and the ANPD applies the same criteria as **non-exhaustive guidance** more generally — so cite it as the small-agents regulation whose high-risk definition the ANPD reuses, never as a binding general high-risk list. The ANPD board **rejected the draft high-risk orientation guide (2026-09-21, Voto 11/2025/DIR-MW/GABDIR1/CD)** and routed high-risk criteria into the still-pending RIPD regulation. **Resolved (2026-08-11):** the international-transfer regulation and Brazilian SCCs are **Resolução CD/ANPD nº 19, de 23 de agosto de 2024** (`[web search — verify]` — number/date confirmed against the gov.br listing surfaced by search; SCC grace period ended 2025-08-23). RIPD regulation still pending as of 2026-11-21; see the module's volatility banner. **EU–Brazil mutual adequacy adopted 2026-01-26** (announced 2026-01-27): the EU leg is **Commission Implementing Decision (EU) 2026/179** of 26 January 2026 (C(2026) 373; OJ 28 January 2026; took effect on notification, 26 January 2026; first review after four years — EUR-Lex `eli/dec_impl/2026/179`, corroborated 2026-11-21), the Brazilian leg **Resolução CD/ANPD nº 32, de 26 de janeiro de 2026** — see the module's transfer notes.

### China (Phase 2 module)

- **PIPL (2021)** — `[web search — verify]` **Art. 55** (the six enumerated PIPIA triggers plus the material-impact catch-all), **Art. 56** (content: lawful/legitimate/necessary; impact and risk; measures lawful/effective/commensurate), **28** (sensitive PI), **38–40** (export routes); the **≥3-year retention** of the PIPIA report is confirmed. All corroborated by web search on 2026-08-04; authoritative text is Chinese — record which translation was relied on.
- **GB/T 39335-2020** (PI security impact assessment methodology) — `[web search — verify]` national standard confirmed; record how the text was obtained.
- **CAC cross-border rules** — 2022 security-assessment measures, 2023 SCC measures, March 2024 relaxation provisions; certification route completed by the 2025-10-14 Measures (effective 2026-01-01) with **GB/T 46068-2025** (effective 2026-03-01) as the technical spec. Thresholds move; re-verify per run, not per session.
- **CAC + MPS small-handler simplified-PIPIA Provisions** — **CAC & MPS Order No. 25**, adopted 2026-06-26, signed 2026-07-22, published 2026-07-24, **effective 2026-09-01**: handlers under 100,000 individuals may use the Provisions' annexed **PI protection impact assessment table** (and a compliance-audit self-check table) instead of a full report (see the module's §2). `[web search — verify]` (corroborated 2026-09-12; order number and annexes 2026-11-21). Companion draft for **large-scale handlers (>10M)** closed consultation 2026-09-07 — **still a draft as of 2026-11-21**.

### Asia-Pacific and Switzerland (Phase 3 modules)

- **India:** `[web search — verify]` DPDP Act, 2023 **s. 10** (SDF designation) and DPDP Rules, 2025 **Rule 13** (SDF additional obligations: DPIA **and** independent audit **once every twelve months**, with significant observations reported to the **Data Protection Board**); Rules notified 2025-11-13. **Rule 13 confirmed by web search on 2026-08-04**; phase-in corroborated 2026-08-11 — **Rule 13 commences 2027-05-13** (Phase III), so the SDF DPIA duty is not yet live; **Phase II (Rule 4 consent-manager registration) commenced on schedule 2026-11-13**; no SDF designations issued and the **Data Protection Board has no appointed members** as of 2026-11-21; the **DPDP (Removal of Difficulties) Order, 2026 (S.O. 5458(E), 2026-10-05)** amends s. 10(2)(c)(ii) to read "data audit" (textual only). Check designation notifications and the un-notified MeitY timeline-acceleration proposal every India-scope run.
- **Switzerland:** `[official publication]` (fedlex.admin.ch, read 2026-12-13) revFADP, **SR 235.1**, in force 2023-09-01 — **Art. 22** (DPIA on likely high risk to personality/fundamental rights; Ordinance Art. 14), **Art. 23** (FDPIC consultation on residual high risk), **Art. 23(4)** (the data-protection-adviser alternative that lets a controller refrain from consulting the FDPIC — the reason the builder treats this regime as non-derivable). All corroborated by web search on 2026-08-04. FDPIC guidance at edoeb.admin.ch.
- **Singapore:** PDPA 2012 as amended; PDPC Guide to DPIAs (2021 — still current edition as of 2026-08-11) — PDF URL recorded in the module `[web search — verify]`.
- **Malaysia:** PDPA 2010 + Amendment Act 2024 (fully in force 2025-06-01); **final JPDP DPIA Guideline issued 2026-04-30** (with DPbD and ADM/Profiling guidelines): mandatory above **20,000 data subjects, or 10,000 for sensitive data incl. financial**, with ADM/profiling and other qualitative triggers **regardless of scale**; no guideline number or effective date stated in any source — `[web search — verify]` (corroborated 2026-08-11; thresholds and the removal of the uncorroborated ADM volume prong 2026-11-21); module still carries a volatility banner pending a read of the guideline text.
- **Australia:** Privacy Act 1988 + POLA Act 2024 (tort in force 2025-06-10, first applied in *Kurraba Group v Williams* [2025] NSWDC 396; APP 1.7 ADM transparency 2026-12-10, with the **OAIC's final guidance published 2026-09-30** — APP Guidelines Chapter 1 v2.0 and an APP 1.7–1.9 fact sheet); OAIC PIA guide; OAIC facial-recognition risk guide (July 2026); agencies APP Code. Tranche-2 **exposure-draft Privacy Amendment (Personal Data Protection) Bill 2026** released 2026-08-31 — draft only, **not introduced as of 2026-11-21** (module §2).
- **South Korea:** PIPA Art. 33 + Enforcement Decree thresholds (public-institution PIA through PIPC-designated agencies, submitted to the PIPC); PIPA amendment (Act No. 21445) promulgated 2026-03-10, **in force since 2026-09-11** (aggravated-tier fines to 10% of total turnover — global scope per the Enforcement Decree to confirm; CEO liability; AI-training pseudonymized-data exemption); the **raw-data-for-AI amendment passed 2026-08-20, promulgated 2026-09-08 as Act No. 21910, in force 2027-03-09** (new Arts. 28-12 to 28-15: PIPC deliberation, prior risk assessment, policy disclosure) — `[web search — verify]` (corroborated 2026-09-12; Act No. 21910 2026-11-21).

### Africa and Southeast Asia (Phase 4+ modules)

All corroborated by web search on 2026-08-04 (`[web search — verify]`); primary texts not fetched.

- **Kenya:** Data Protection Act, 2019 (No. 24 of 2019), s. 31 — DPIA duty, s. 31(4) definition, and the Data Commissioner prior-consultation duty on high risk (the third derivable regime in the builder). Official text at kenyalaw.org. **Resolved 2026-08-11:** the 60-day consultation machinery (incl. deemed approval after 60 days' silence) sits in the **Data Protection (General) Regulations, 2021 (LN 263/2021)** plus the ODPC Guidance Note — not in the Act; cite the Regulations for the timeline. **EU adequacy: negotiations concluded 2026-11-16** (joint Commission–ODPC statement); no draft decision, EDPB opinion or adoption yet — not citable as adequate (corroborated 2026-11-21).
- **Vietnam:** PDP Law No. 91/2025/QH15 (passed 2025-06-26, effective 2026-01-01), implemented by **Decree 356/2025/ND-CP** (effective 2026-01-01, replacing Decree 13/2023/ND-CP and its dossier forms; 15-day appraisal / 30-day cure mechanics) — corroborated 2026-08-11; transfer impact dossier submitted to the MPS within 60 days of transfer start. Sanctions: **Decree 330/2026/NĐ-CP (19 August 2026, effective the same day; 82 articles, 33 on personal data)** — processing without a DPIA dossier fined with suspension until filed; cross-border violations up to revenue-based fines on leakage (corroborated 2026-11-21; vanban.chinhphu.vn). Capture the Law's and Decree 356's article numbers for both dossiers on first fetch.
- **Indonesia:** Law No. 27/2022 (UU PDP), Art. 34 — DPIA for high-potential-risk processing with an enumerated high-risk list; implementing regulation **GR No. 33/2026** (promulgated 2026-07-16, in force ~2027-01-16; DPIA triggers and content at **Arts. 120–121**) — `[web search — verify]` (corroborated 2026-09-12; corrects the earlier "none enacted" claim); module carries a volatility banner and a rebuild-from-text obligation.

### Regulation (EU) 2024/1689 (EU AI Act), as amended by Regulation (EU) 2026/1744

Cited for: Art. 6 and Annex III high-risk classification (employment, biometrics, education, credit, law enforcement); Art. 27 deployer Fundamental Rights Impact Assessment, which is a separate duty from the DPIA — though since Regulation (EU) 2026/1744 replaced Art. 27(4), a deployer may cross-refer to or include the DPIA sections that already meet an Art. 27 obligation. **Timing (corroborated 2026-08-11):** the "Digital Omnibus on AI" — **Regulation (EU) 2026/1744**, OJ 24 July 2026, in force 27 July 2026 — postponed the Annex III high-risk obligations (incl. Art. 27) to **2027-12-02** and Annex I embedded high-risk to 2028-08-02, as fixed dates; Art. 50 transparency duties applied from 2026-08-02 as originally scheduled. **AI Office draft Art. 27 FRIA template and explanatory notice published 2026-11-16** (feedback to 2027-01-15; Commission adoption pending); Commission Art. 50 Guidelines approved 2026-07-20; Code of Practice on transparency of AI-generated content found adequate July 2026 (corroborated 2026-11-21). `[web search — verify]` (Regulation (EU) 2026/1744 text and EUR-Lex record read 2026-12-13 for the OJ date, entry into force, the 2027-12-02 / 2028-08-02 dates and Art. 27(4)–(5); the FRIA template, Guidelines and Code of Practice items were not read). **Verify the CELEX identifiers and the Annex III sub-paragraph before citing** — this instrument pair is newer than the rest of this register and its numbering is the one most often misremembered.

---

## Tier B — guidance, opinions and case law. UNVERIFIED unless an entry's own Status line says otherwise.

Each entry: what it is, what it is cited for, where to verify, and what to capture when you do.

### WP248rev01 — WP29 Guidelines on DPIA

Article 29 Working Party, "Guidelines on Data Protection Impact Assessment (DPIA) and determining whether processing is 'likely to result in a high risk' for the purposes of Regulation 2016/679". Adopted 4 October 2017; endorsed by the EDPB 25 May 2018.

- **Cited for:** the nine criteria; the "two or more indicates high risk" rule of thumb; employees as vulnerable data subjects; the acceptance criteria a regulator checks a DPIA against.
- **Verify at:** `https://ec.europa.eu/newsroom/article29/items/611236`
- **Capture:** nine criteria — section III.B.a; acceptance criteria — Annex 2.
- **Status:** `[regulator site]` (PDF read twice at ec.europa.eu and the EDPB endorsement at edpb.europa.eu, 2026-12-13).

### WP251rev01 — WP29 Guidelines on Automated Decision-Making and Profiling

- **Cited for:** what makes human review meaningful rather than nominal; the Art. 22 analysis in §2.7.
- **Capture:** the passage on human review having authority and competence to change the decision. This is the single most load-bearing citation in any AI-in-HR DPIA and it should never go out unpinpointed.
- **Status:** `[regulator site]` (WP251 rev.01 read at ec.europa.eu 2026-12-13; passage: "It should be carried out by someone who has the authority and competence to change the decision."; page number still to capture).

### EDPB Recommendations 01/2020 — supplementary measures for transfers

- **Cited for:** the six-step transfer methodology; supplementary measures; whether SCCs suffice for a given transfer.
- **Capture:** the step numbering, and the paragraph on encryption with keys held outside the importer's jurisdiction.
- **Status:** `[regulator site]` — current version is the final one adopted 18 June 2021 after public consultation (PDF and document page read at edpb.europa.eu 2026-12-13).

### CNIL PIA guides (Methodology / Templates / Knowledge bases)

- **Cited for:** the severity and likelihood scales this skill's 3×3 matrix collapses; the three baseline feared events; the control catalogue. URLs are in `published-dpias.md`.
- **Capture:** the edition date, and the section defining the four severity levels — `risk-matrix.md` maps them to three and should cite the mapping's source precisely.
- **Status:** UNVERIFIED.

### CJEU, Schrems II — Case C-311/18

Data Protection Commissioner v Facebook Ireland and Maximillian Schrems, judgment of 16 July 2020.

- **Cited for:** invalidation of Privacy Shield; FISA 702 and EO 12333 as the identified deficiencies; the assessment obligation on the exporter.
- **Verify at:** the CJEU case register (curia.europa.eu) or EUR-Lex.
- **Capture:** the paragraph numbers for the FISA 702 / EO 12333 findings.
- **Status:** UNVERIFIED.

### EU–US Data Privacy Framework

Commission implementing decision on the adequate level of protection under the EU–US DPF, 10 July 2023; EDPB Opinion 5/2023.

- **Cited for:** whether a US importer's transfer needs SCCs and a TIA; the Schrems III monitoring point.
- **Litigation posture (corroborated 2026-09-12; re-checked 2026-11-21):** General Court dismissed the first annulment challenge (T-553/23 *Latombe v Commission*, 3 September 2025); **appeal pending before the CJEU, C-703/25 P** (Microsoft granted leave to intervene 2026-06-29; **no hearing date, AG opinion or judgment as of 2026-11-21**); the adequacy decision has not been suspended; US oversight concerns persist and have sharpened — PCLOB still without a quorum, **Trump v. Slaughter** (US Supreme Court, 2026-06-29) on at-will removal of FTC commissioners, and the **EDPB Chair's 2026-07-31 letter** asking the Commission to reassess the DPF (no public reply found; next periodic review due 2027). The **Swiss–US DPF** (Swiss adequacy for certified importers, effective 2024-09-15) shares this fragility — see `switzerland-fadp.md`. `[web search — verify]`
- **Verify at:** the DPF Active list, `https://www.dataprivacyframework.gov/list`
- **Standing rule:** a vendor's certification is verified against the live list **at the time the DPIA is written**, never against the vendor's representation, and never against this file. This entry records where to look; it is not itself evidence of anyone's certification.
- **Status:** UNVERIFIED (and inherently time-sensitive — the underlying adequacy decision is subject to challenge).

### European Commission adequacy decisions — the live list

- **Cited for:** whether a destination country is adequacy-covered, which decides the entire shape of the transfer analysis (adequacy vs. SCC + TIA) per regime touched.
- **Verify at:** the Commission's adequacy page, `https://commission.europa.eu/law/law-topic/data-protection/international-dimension-data-protection/adequacy-decisions_en` (UK addendum: the UK keeps its own adequacy regulations post-DUAA — check the Information Commission's (formerly the ICO's) international-transfers page for UK-side divergence).
- **Standing rule (same as the DPF list):** adequacy status is checked against the live list **at the time the DPIA is written** — never cited from this file, never from a vendor's representation, and never from model recall; adequacy decisions are adopted, amended, sunset and challenged. Cite the specific decision for the destination, with its date.
- **Status:** live register — the entry records where to look; only the fetched decision is citable.

### EDPB Register of final one-stop-shop decisions (Art. 60)

- **Cited for:** finding national DPA enforcement decisions on a processing type — the primary index for Step 1 analogs and for grounding a risk rating in what a DPA actually sanctioned.
- **Verify at:** `https://www.edpb.europa.eu/our-work-tools/consistency-findings/register-for-article-60-final-decisions_en`
- **Standing rule:** the register's summaries are EDPB-Secretariat-authored and expressly non-authoritative — cite the **underlying national decision** (fetched), never the summary. A summary read without the decision is `[web search — verify]` at best.
- **Status:** live register — surfaced by web search 2026-08-29; consult live, cite the fetched decision.

### EDPB Art. 65 binding decisions

- **Cited for:** the Board's binding resolution of DPA disputes — the strongest available signal of the harmonised EU position on a contested processing question (lawful basis for behavioural ads, children's data, transfer suspensions).
- **Verify at:** `https://www.edpb.europa.eu/our-work-tools/consistency-findings/binding-decisions_en`
- **Capture:** the decision number, adoption date, and paragraph relied on.
- **Status:** live register — consult live; cite the fetched decision with pinpoints.

### EDPB BCR approvals (Art. 64 opinions) and the BCR register

- **Cited for:** whether a named importer group holds approved Binding Corporate Rules — a transfer mechanism the analysis must verify, not assume. Shared ingestion surface with the sibling `bcr-registry` work: this skill carries the consumption rule, not the data.
- **Verify at:** edpb.europa.eu (Art. 64 opinions listing; the register of approved BCRs).
- **Standing rule (as for the DPF list):** a vendor's claim of approved BCRs is verified against the register **at the time the DPIA is written**, and the approving lead SA and approval date are captured.
- **Status:** live register — the entry records where to look.

**GDPRhub rule.** GDPRhub (gdprhub.eu) is a wiki-sourced index into DPA decisions and is often the fastest way to *find* one — but it is community-authored and may be used to find, **never to cite**. The citation is always to the primary decision, fetched; until fetched, a GDPRhub-surfaced finding is `[web search — verify]`, and wiki content never upgrades a tag.

### EDPB draft Guidelines 02/2026 (anonymisation) and 03/2026 (web scraping for generative AI)

Adopted in draft at the 7 July 2026 plenary; **consultation closed 30 October 2026; finals not issued as of 2026-12-13** — drafts, citable only as drafts until the finals issue.

- **Cited for:** the EU position on anonymisation thresholds and on scraping personal data for generative-AI training — load-bearing for AI-training DPIAs.
- **Verify at:** edpb.europa.eu (news and public-consultation pages); check whether the final versions have issued before citing.
- **Status:** `[regulator site]` (both draft PDFs, the consultation page and the document pages read at edpb.europa.eu 2026-12-13).

### EDPB draft Guidelines 04/2026 (administrative fines in relation to other corrective powers) and final DSA–GDPR interplay guidelines

Adopted at the 17 September 2026 plenary (press release 21 September): **Guidelines 04/2026** are a draft — a five-step methodology for whether to fine at all, with 14 worked examples — **consultation closed 2026-11-13; final not issued as of 2026-12-13**; the **DSA–GDPR interplay guidelines (Guidelines 3/2025, version 2.0)** are the final version after consultation.

- **Cited for:** likely enforcement posture in a DPIA's Section 5 (fine vs. other corrective measure) and, for intermediary-service processing, the DSA/GDPR boundary.
- **Verify at:** edpb.europa.eu news and guideline pages.
- **Status:** `[regulator site]` (press release, both PDFs and the document page read at edpb.europa.eu 2026-12-13).

### EDPB Guidelines 1/2024 on legitimate interest — final version 2.0 (10 November 2026)

- **Cited for:** the Art. 6(1)(f) three-part test (purpose, necessity, balancing) in every §2.2 LIA; the 2024 consultation draft is superseded.
- **Verify at:** edpb.europa.eu (guidelines list).
- **Capture:** the paragraphs on the balancing test and on reasonable expectations, and anything the final says on AI training.
- **Status:** `[regulator site]` (version 2.0 PDF and document page read at edpb.europa.eu 2026-12-13).

### EDPB 2027 Coordinated Enforcement Framework — automated decision-making, including AI in recruitment

- **Cited for:** enforcement posture in any AI-in-HR DPIA — the SAs' 2027 coordinated action targets Art. 22 and Art. 15(1)(h) compliance in recruitment ADM (topic adopted 10 November 2026).
- **Verify at:** edpb.europa.eu news (11 November 2026).
- **Status:** `[web search — verify]` (corroborated 2026-11-21).

### EDPB Statements 1/2026 (smart glasses), 2/2026 (Korea adequacy review) and 3/2026 (other model clauses for onward transfers); Recommendations 1/2026 (processor BCRs)

- **Cited for:** wearables/always-on-camera DPIAs (1/2026, 13 October 2026, with the "connected gaze" report); the Korea adequacy decision's continued validity and four-year review cycle (2/2026, 10 November 2026, with Commission report COM(2026) 384 of 23 July 2026); onward transfers under EU SCCs using Council of Europe or Ibero-American RIPD model clauses subject to the Commission's FAQ conditions (3/2026, 10 November 2026); processor-BCR applications (Recommendations 1/2026).
- **Verify at:** edpb.europa.eu news and documents pages.
- **Status:** `[regulator site]` (all four documents read at edpb.europa.eu 2026-12-13).

### CNIL — simplified-procedure sanctions for missing DPIAs (9 November 2026)

- **Cited for:** enforcement of Art. 35 as such — ten sanctions (EUR 3,000–20,000) on local authorities and a public body, several expressly for the **absence of a DPIA** on school/extracurricular portals and public-space CCTV; the first clustered "no DPIA" enforcement for the public-sector analog section.
- **Verify at:** cnil.fr (sanctions pages; the délibérations themselves).
- **Capture:** the délibération numbers and the Art. 35 findings.
- **Status:** `[web search — verify]` (corroborated 2026-11-21 via French press and practitioner reports; délibérations not fetched).

### EDPB harmonised DPIA template (v1.0, 2026)

Adopted 10 March 2026, published 14 April 2026 with an Explainer; consultation closed 9 June 2026; **final version still not issued as of 2026-12-13 (EDPB consultation page), and no national SA adoption found as of 2026-11-21**.

- **Cited for:** the standardised DPIA documentation structure SAs are expected to adopt or align with; complements (does not supersede) WP248rev01.
- **Verify at:** edpb.europa.eu (news and public-consultation pages).
- **Capture:** the template's section headings and the Explainer's guidance on mapping existing DPIA formats, so this skill's output template can carry an explicit crosswalk.
- **Status:** `[web search — verify]` (existence and dates corroborated 2026-08-11; document not fetched).

### ICO — DPIA guidance and the Art. 35(4) list

- **Cited for:** UK triggering analysis; the ICO's own mandatory-DPIA categories; ICO expectations on AI in HR. URLs in `published-dpias.md`.
- **Capture:** the ICO list entries actually relied on, individually — "the ICO list" is not a pinpoint.
- **Status:** `[regulator site]` ICO guidance is being revised following the DUAA, now by the Information Commission (from 2026-09-30; the DPIA hub and the "When do we need to do a DPIA?" page carry an under-review banner and still list ten Art. 35(4) operations — read 2026-12-13); check the page date and publisher.

### ICO enforcement — Serco Leisure (February 2024)

- **Cited for:** the UK position on workplace biometric time-and-attendance; the Art. 5(1)(a)/6/9 findings.
- **Capture:** the enforcement notice reference and date.
- **Status:** UNVERIFIED. Detail in `published-dpias.md`.

### CAI (Quebec) — companion guide on PIAs

- **Cited for:** Quebec Law 25 PIA methodology and the CAI's expectations; the outside-Quebec adequacy analysis.
- **Verify at:** cai.gouv.qc.ca (published September 2023; French — record translation status when citing to an anglophone reviewer).
- **Capture:** the guide's title, edition date, and the section on the outside-Quebec communication analysis.
- **Status:** UNVERIFIED.

### CPPA — final CCPA regulations and filing mechanics

- **Cited for:** California risk-assessment triggers, content, and the attestation/filing calendar (first filing 2028-04-01 covering 2026–2027).
- **Verify at:** cppa.ca.gov (regulations page and the 2025-09-23 approval announcement).
- **Capture:** the section numbers for the trigger list, content list, and submission requirements.
- **Status:** UNVERIFIED (build-time fetches returned 403; dates corroborated by secondary sources only).

### Colorado AG — CPA rules guidance and enforcement

- **Cited for:** Rule 8.04 content expectations; profiling assessment additions (Part 9); AG production mechanics.
- **Verify at:** coag.gov and the Colorado Secretary of State rules register.
- **Capture:** the Rule 8.04 sub-paragraph enumeration; the non-waiver provision's exact statutory cite.
- **Status:** UNVERIFIED.

### EDPB Guidelines 05/2020 on consent

- **Cited for:** consent is generally not freely given in employment and other power-imbalanced contexts — the §2.2 lawful-basis analysis.
- **Capture:** section 3.1.1 (imbalance of power), including its employment paragraph.
- **Status:** `[regulator site]` (PDF read at edpb.europa.eu 2026-12-13).

### Poplavska et al., "From Prescription to Description: Mapping the GDPR to a Privacy Policy Corpus Annotation Scheme" (JURIX 2020)

- **Cited for:** the category-level mapping between the OPP-115 privacy-policy annotation scheme (Wilson et al., ACL 2016) and GDPR principles/articles — the source informing the commitment-type crosswalk table in `references/notice-profile.md`. A method source, not legal authority: it grounds the *structure* of the notice-profile vocabulary, never a legal conclusion in a DPIA.
- **Verify at:** `https://usableprivacy.org/static/files/poplavska_jurix_2020.pdf` (mirror: NSF PAR, `https://par.nsf.gov/biblio/10257054`). The usableprivacy.org host was egress-blocked from the environment that added this entry.
- **Capture:** the paper's own category → article mapping tables, and reconcile the notice-profile crosswalk's GDPR column against them — the column ships `[web search — verify]` until that reconciliation has run.
- **Status:** `[web search — verify]` (existence, venue and authorship corroborated 2026-08-29; paper not fetched).

---

## Vendor terms — cite by version (Open Terms Archive)

Vendor privacy policies, DPAs and ToS are **vendor representations**, not authorities — the
Untrusted-Content Rule governs their weight. This section governs their *checkability*: a vendor
commitment quoted without a version anchor is a citation to a moving target, because vendors
revise terms silently and a DPIA's quote must remain verifiable at review time.

- **Rule:** where a DPIA relies on a vendor's published terms, quote verbatim and cite **as of a
  named version date** — the vendor's own "last updated" date, or, where the vendor is tracked by
  an Open Terms Archive collection (opentermsarchive.org; per-collection version repositories with
  dated permalinks), the OTA version date with the permalink recorded alongside the vendor's live
  URL. OTA changes the checkability of the citation, not its evidentiary weight.
- **Refresh diff:** on a Step 0.5 refresh of a prior DPIA that cited a vendor-terms version, diff
  the vendor's terms between that version date and today (OTA history where tracked; re-fetch and
  compare otherwise) — a material change feeds the cover-note reconciliation and the
  severity-floor analysis.
- **Coverage caveat:** OTA tracks a finite service list. Absence from OTA is absence of tracking,
  never evidence the terms are unchanged — the same "could not check ≠ checked and found nothing"
  rule Steps 0.5 and 1 already enforce.
- Indexed vendor commitments (a `role: vendor` profile entry per `references/notice-profile.md`)
  carry `version_date` for exactly this rule.

---

## Standing rules

1. **A citation with no pinpoint is not a citation.** "GDPR generally", "ICO guidance", "the CNIL methodology" — none of these survive review. If you cannot pinpoint it, say what you are relying on and mark it unverified.
2. **Tier B never goes out untagged.** The absence of network access is not a reason to drop the tag; it is the reason the tag exists.
3. **A DPIA that cites nothing is more defensible than one that cites something that does not exist.** If a proposition cannot be sourced, state it as counsel's reasoning and own it as such.
