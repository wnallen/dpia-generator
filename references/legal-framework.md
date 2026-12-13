# Legal Framework Reference

Read this before completing the Article 35(1)/(3) triggering screen in Step 0, before scoping the necessity/proportionality assessment in Step 2, and before deciding whether Article 36 prior consultation is required in Step 4.

## GDPR Article 35 — The Statutory Hook

**Art. 35(1):** Where a type of processing, in particular using new technologies, and taking into account the nature, scope, context and purposes of the processing, is likely to result in a high risk to the rights and freedoms of natural persons, the controller shall, prior to the processing, carry out a DPIA.

**Art. 35(3) — three statutory triggers where a DPIA is always required:**
- (a) systematic and extensive evaluation of personal aspects based on automated processing, including profiling, on which decisions are based that produce legal or similarly significant effects;
- (b) processing on a large scale of special categories of data (Art. 9) or data on criminal convictions and offences (Art. 10);
- (c) systematic monitoring of publicly accessible areas on a large scale.

**Art. 35(4):** Supervisory authorities publish lists of processing operations subject to mandatory DPIA. The UK list (published by the ICO, now maintained by the Information Commission), the CNIL list, and the EDPB opinions on the 22 Member State lists are the authoritative reference points beyond the Art. 35(3) statutory list.

**Art. 35(7) — required content (this is the structure of your DPIA):**
- (a) a systematic description of the envisaged processing operations and the purposes;
- (b) an assessment of the necessity and proportionality of the processing operations in relation to the purposes;
- (c) an assessment of the risks to the rights and freedoms of data subjects;
- (d) the measures envisaged to address the risks, including safeguards, security measures and mechanisms to ensure the protection of personal data and to demonstrate compliance.

**Art. 35(2):** Controller shall seek the advice of the DPO, where designated, when carrying out a DPIA.

**Art. 35(9):** Where appropriate, the controller shall seek the views of data subjects or their representatives on the intended processing, without prejudice to the protection of commercial or public interests or the security of processing operations.

**Recital 84:** The controller is responsible for a DPIA that evaluates the origin, nature, particularity and severity of the risk; its outcome informs the measures taken, and a high risk the controller cannot mitigate calls for prior consultation.

**Recital 90:** The DPIA assesses the particular likelihood and severity of the high risk, taking into account the nature, scope, context and purposes of the processing and the sources of the risk, and should include the measures, safeguards and mechanisms envisaged for mitigating that risk, ensuring the protection of personal data and demonstrating compliance.

**Recital 91:** Large-scale processing operations which aim to process a considerable amount of personal data at regional, national, or supranational level and which could affect a large number of data subjects and which are likely to result in a high risk should be subject to a DPIA.

## GDPR Article 36 — Prior Consultation

**Art. 36(1):** The controller shall consult the supervisory authority prior to processing where a DPIA indicates that the processing would result in a high risk in the absence of measures taken by the controller to mitigate the risk.

The practical reading post-EDPB guidance: if your DPIA shows **residual** (post-control) risk that is still High, you must consult the supervisory authority *before* starting the processing. This is not a notification; it is a stop-the-line obligation. Build your DPIA's executive summary so this flag is unmissable.

**The pragmatic corollary — consultation is often avoidable, and the DPIA should say so.**
The statutory text keys to high risk "in the absence of measures taken by the controller to
mitigate the risk." Where the DPIA itself recommends mitigations (Section 5) that, once
implemented, bring every High residual below High, the accurate conclusion is **conditional**:
consultation is required *only if* the controller proceeds without implementing those
mitigations. This is not a loophole — it is the assessment doing its job: the DPIA identifies
the measures, the controller commits to them before processing, and the risk the statute
cares about never materializes at the High level. Score the post-mitigation residual per
`references/risk-matrix.md` and declare `"conditional"`; the builder derives and gates the
answer. Where a High residual survives even the recommended mitigations, the unconditional
obligation stands and no drafting choice changes it.

## WP29 Nine Criteria (WP248rev01, October 2017)

The Article 29 Working Party identified nine criteria. WP29's rule: meeting two or more criteria generally indicates the processing is likely to result in high risk and a DPIA should be conducted. Meeting one criterion may also trigger the requirement depending on context.

1. **Evaluation or scoring**, including profiling and predicting (e.g., aspects concerning performance at work, economic situation, health, personal preferences or interests, reliability or behavior, location or movements).
2. **Automated decision-making with legal or similar significant effect** (Art. 22(1)).
3. **Systematic monitoring** — observing, monitoring or controlling data subjects, including data collected through networks or "a systematic monitoring of a publicly accessible area" (Art. 35(3)(c)).
4. **Sensitive data or data of a highly personal nature** — Art. 9 special category data, Art. 10 criminal data, and data of a highly personal nature (financial data, location data, electronic communications).
5. **Data processed on a large scale** — judged by number of data subjects, volume of data, duration of processing activity, and geographical extent.
6. **Matching or combining datasets** from different sources where the combination would exceed the reasonable expectations of the data subject.
7. **Data concerning vulnerable data subjects** — employees (because of the power imbalance), children, patients, asylum seekers, the elderly, mentally ill, those experiencing financial difficulty.
8. **Innovative use or applying new technological or organizational solutions** — IoT, AI/ML, biometrics, combined fingerprint and facial recognition for improved physical access control.
9. **Processing that prevents data subjects from exercising a right or using a service or a contract** — including processing to allow, modify, or refuse data subjects access to a service or entry into a contract.

Source: Article 29 Working Party, "Guidelines on Data Protection Impact Assessment (DPIA) and determining whether processing is 'likely to result in a high risk' for the purposes of Regulation 2016/679," wp248rev.01, adopted 4 October 2017. Endorsed by the EDPB on 25 May 2018.

**EDPB harmonised DPIA template (2026).** The EDPB adopted a harmonised DPIA template v1.0 on 10 March 2026 (published 14 April 2026 with an Explainer; public consultation closed 9 June 2026; **final version still not issued as of 2026-12-13**, and no supervisory authority has yet adopted it — the CNIL treats it as complementary to its own PIA tools and says existing AIPDs remain valid). It standardises DPIA *documentation structure* — methodology remains the controller's choice — and supervisory authorities are expected to adopt or align national templates with it. It complements, and does not supersede, WP248rev01. `[web search — verify]` (corroborated 2026-09-12). Before an EU-scope DPIA is finalised, check whether the competent SA has adopted the template and, where it has, map this skill's output sections to the template's structure in the cover note.

**EDPB July 2026 plenary drafts (AI-relevant — draft status, cite as drafts only).** The 7 July 2026 plenary adopted draft **Guidelines 02/2026 (anonymisation)** and **03/2026 (web scraping for generative AI)** — consultation **closed 30 October 2026; finals not yet issued as of 2026-12-13** — plus final blockchain guidelines. For any AI-training or scraping DPIA, check whether the finals have issued and cite accordingly. `[regulator site]` (drafts and document pages read at edpb.europa.eu 2026-12-13)

**EDPB 17 September 2026 plenary (announced 21 September).** Adopted draft **Guidelines 04/2026** on the application of the power to impose administrative fines in relation to other corrective powers (a five-step test for whether to fine at all; **consultation closed 13 November 2026; final not yet issued as of 2026-12-13** — cite as a draft) and the **final DSA–GDPR interplay guidelines (Guidelines 3/2025, v2.0)**. Relevant to a DPIA's enforcement-posture discussion and to any intermediary-service processing in DSA scope. `[regulator site]` (press release, both PDFs and the document page read 2026-12-13)

**EDPB October–November 2026 plenaries (corroborated 2026-11-21, `[web search — verify]`).** 13 October: **Statement 1/2026 on smart glasses** with the "connected gaze" report (wearables DPIAs); BCR opinions 24–28/2026. 10 November: **Guidelines 1/2024 on legitimate interest, final version 2.0** — the current statement of the Art. 6(1)(f) three-part test, to be cited in every §2.2 LIA in place of the 2024 consultation draft; **the 2027 Coordinated Enforcement Framework topic is automated decision-making, including AI in recruitment (Art. 22 and Art. 15(1)(h))** — an enforcement-posture line for any AI-in-HR DPIA; **Statement 2/2026** on the first review of the Korea adequacy decision (Commission report COM(2026) 384 of 23 July 2026; four-year review cycle agreed); **Statement 3/2026** supporting the use of other model clauses (Council of Europe and Ibero-American RIPD clauses) for onward transfers under the EU SCCs, subject to the Commission's FAQ conditions; **Recommendations 1/2026** on applications for processor BCRs. Check edpb.europa.eu for the finals of 02/2026, 03/2026 and 04/2026 before citing any of them as more than drafts.

**GDPR Procedural Regulation — Regulation (EU) 2025/2518** (26 November 2025): in force 1 January 2026, **applies from 2 April 2027**; harmonises cross-border complaint handling, admissibility and investigation deadlines (15-month cap, extendable) in the Art. 60/65 machinery. It changes enforcement mechanics, not Art. 35/36 substance — cite it where a DPIA discusses the one-stop-shop or likely enforcement posture. `[official publication]` (EUR-Lex text and document record read 2026-12-13)

## Triggering Logic to Apply in Step 0

Document your triggering analysis in this exact form in the DPIA cover note:

1. Does the processing fall within Art. 35(3)(a), (b), or (c)? If yes → mandatory DPIA, stop here.
2. Is the processing on the UK (Information Commission, formerly ICO) / CNIL / other applicable DPA's published "DPIA always required" list? If yes → mandatory DPIA, stop here.
3. How many WP29 nine criteria does the processing meet? If two or more → mandatory DPIA, in line with WP29 guidance. If one → mandatory DPIA likely; explain the reasoning.
4. If zero criteria met → DPIA is prudential, not mandatory. Conduct it as a voluntary Art. 24 accountability exercise.

## Lawful Basis Drill-Down for Step 2

Identify the Art. 6(1) basis explicitly. For special-category data, identify the Art. 9(2) condition in addition.

- **(a) consent** — must be freely given, specific, informed, unambiguous; in employment, government, and similarly power-imbalanced contexts, consent is **generally not freely given** (EDPB Guidelines 05/2020 on consent; CNIL position; ICO position).
- **(b) contract** — necessity test is strict: would the contract still function without this processing?
- **(c) legal obligation** — must be a specific legal obligation under EU or Member State law, not a vague best-practice expectation.
- **(d) vital interests** — narrow; effectively limited to life-and-death scenarios.
- **(e) public task** — for public authorities or processing carried out under a specific public-interest mandate.
- **(f) legitimate interests** — requires a three-part LIA: purpose (is the interest legitimate?), necessity (is processing necessary to achieve it?), balancing (does the controller's interest outweigh the data subject's rights and reasonable expectations?). Not available to public authorities in performance of their tasks (Art. 6(1) closing paragraph). Cite **EDPB Guidelines 1/2024 on legitimate interest, final v2.0 (adopted 10 November 2026)** for the test — `[regulator site]` (PDF read at edpb.europa.eu 2026-12-13); the 2024 draft is superseded.

For Art. 9 special-category data, identify which of (a)–(j) applies. For Art. 9(2)(b) (employment/social-security context), check the Member State's national derogation under Art. 9(2)(b).

For Art. 10 criminal data, processing must be authorized by EU or Member State law providing appropriate safeguards.

## EDPB Recommendations 01/2020 — Transfers (Schrems II)

For any DPIA touching cross-border transfers to a non-adequacy jurisdiction:

A separate Transfer Impact Assessment (TIA) is required alongside the DPIA, following the EDPB's six-step methodology (know your transfer; identify the transfer tool; assess third-country law; identify supplementary measures; take procedural steps; re-evaluate periodically). The CNIL's published TIA guide operationalizes this for French-led assessments.

For transfers to the United States:
- If the importer is **EU-US Data Privacy Framework certified**, the DPF provides adequacy and a separate TIA is not strictly required — but document that the certification was verified on the DPF list, and note the Schrems III litigation risk. The concrete posture as of September 2026: the General Court **dismissed** the first annulment challenge (T-553/23 *Latombe v Commission*, 3 September 2025), but an **appeal is pending before the CJEU (C-703/25 P)** — Microsoft was granted leave to intervene 2026-06-29; **no hearing date, Advocate General opinion or judgment as of 2026-11-21** — and US oversight-body concerns persist: the PCLOB still lacks a quorum, the US Supreme Court's **Trump v. Slaughter** (29 June 2026) overruled Humphrey's Executor and made FTC commissioners removable at will, and the **EDPB Chair wrote to Commissioner McGrath on 31 July 2026** asking the Commission to reassess the DPF in that light (no public Commission response found; the next periodic review is due 2027). The adequacy decision has not been suspended. `[web search — verify]` (corroborated 2026-09-12; re-checked 2026-11-21)
- If the importer is **not DPF certified**, SCCs plus a TIA are required, with supplementary measures (most commonly customer-managed encryption keys) addressing FISA 702 and EO 12333 risks identified in Schrems II.

The TIA can live as an appendix to the DPIA where the transfer is one component of a broader processing assessment, or as a standalone document. Either way, the DPIA must reference it.

## EU AI Act Intersection

For DPIAs covering high-risk AI systems (Annex III categories include employment/HR, biometric identification, education, credit scoring, law enforcement, critical infrastructure), the AI Act imposes a separate Fundamental Rights Impact Assessment (FRIA) obligation on deployers (Art. 27 EU AI Act).

**Timing (EUR-Lex text and document record of Regulation (EU) 2026/1744 read 2026-12-13):** the "Digital Omnibus on AI" — **Regulation (EU) 2026/1744**, published OJ 24 July 2026, in force 27 July 2026 — **postponed the Annex III high-risk obligations (including Art. 27 FRIA) from 2 August 2026 to 2 December 2027**, and the Annex I embedded high-risk obligations to 2 August 2028; the final text sets fixed calendar dates (the proposed standards-readiness trigger was dropped) and leaves the Art. 27(1)–(3) duty unchanged, but **replaces Art. 27(4) and (5)**: where an Art. 27 obligation is already met through the Art. 35 GDPR DPIA, the deployer may cross-refer to, or include, the relevant DPIA sections in the FRIA (before the Omnibus the FRIA "shall complement" the DPIA), and the AI Office's questionnaire template must allow those cross-references. The Art. 50 transparency duties (AI-interaction disclosure, deepfake labelling, emotion-recognition notification) did apply from 2 August 2026 as originally scheduled, and the same Omnibus (new Art. 111(4)) gave generative systems already on the market before 2 August 2026 until **2 December 2026** to comply with the Art. 50(2) machine-readable marking duty — a four-month grace period that has now ended. `[official publication]` — so as of now the FRIA is an *incoming* obligation to flag with its 2027 date, not a live one. **FRIA template (2026-11-16):** the AI Office published a **draft Art. 27 FRIA template and explanatory notice** (Art. 27(5), with Fundamental Rights Agency input) for feedback until **15 January 2027**, with a pilot phase (volunteers by 4 December 2026); not yet adopted by the Commission, but it is the structure a deployer's FRIA will be expected to follow — map the DPIA's sections to it in the cover note once adopted. The Commission's **Art. 50 transparency Guidelines** were approved 20 July 2026 and the **Code of Practice on transparency of AI-generated content** found adequate 8–9 July 2026; the Art. 50(2) machine-readable-marking transition ended **2 December 2026**. `[web search — verify]` (corroborated 2026-11-21) The separate "Data Omnibus" (proposed GDPR/ePrivacy amendments, including an AI-training legitimate-interest basis and Art. 22 tweaks; procedure 2025/0360(COD)) remains **unadopted as of 2026-11-21 and has not reached trilogue**: the **Council agreed its negotiating mandate on 21 October 2026** (keeping the personal-data definition and a revised, renumbered AI-development legitimate-interest provision with added safeguards for sensitive data), while Parliament's joint ITRE–LIBE draft report (22 June 2026, ~1,840 amendments) awaits a **committee vote now expected in early 2027**; adoption is not expected before 2027 and the "Art. 88c" numbering may not survive. The final shape is genuinely uncertain: GDPR Arts. 22 and 35 are unchanged in force; do not cite the proposal as law. `[web search — verify]` (corroborated 2026-09-12; stage corrected 2026-11-21)

The DPIA and FRIA cover overlapping but distinct ground:

- **DPIA**: GDPR-driven, focused on personal data processing risks to data subjects.
- **FRIA**: AI Act-driven, broader fundamental rights scope, including non-personal-data harms (discrimination, dignity, freedom of expression).

A well-scoped DPIA for a high-risk AI system can satisfy substantial portions of the FRIA, but they are not identical. Flag in the DPIA cover note where a separate FRIA is also required and whether the controller intends to produce one or merge it with the DPIA.
