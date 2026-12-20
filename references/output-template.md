# Output Template — Exact Structure of the DPIA .docx

Read this before authoring the manifest in Step 5. The structure below is the constant across all DPIAs produced by this skill; only the narrative content changes per processing activity. The document is assembled by `scripts/build_dpia.js` from a JSON manifest — **do not hand-write a per-run generator**; the block-by-block mapping from this template to manifest blocks is at the end of this file.

## Output Tiers

The manifest's top-level `"tier"` (SKILL.md Step 0.7) selects one of three structures. Everything
below "File and Header" describes the **full** tier; the two shorter tiers are defined here. Cover
page, header, footer, register, matrices, mitigations table and every gate are identical at all
three. Golden manifests for each sit in `examples/` — copy the skeleton, replace the content.

**`screening` — screening memo (budget 1,000 words; title "DPIA SCREENING ASSESSMENT", filename
prefix `DSA_`).** Headings, in order:

1. **Screening conclusion** — required / not required per regime, in the first sentence; then the one condition that keeps it true.
2. **The processing** — what, whose data, which categories, which vendor, how long. A short `table` is usually enough.
3. **The screen** — Art. 35(3) triggers and the nine WP248 criteria as a `table` (criterion | met? | why), plus the national list checked.
4. **Risks noted** — a `riskRegister` of the few risks that exist (no matrix block needed). A High residual is refused at this tier: move to standard.
5. **What would change this** — the concrete changes that would trigger a full DPIA (new data category, new purpose, new recipient).
6. **Sources and sign-off** — tagged citations as `bullets`, then the `signature` block.

No cover note, no appendices: assumptions go in section 2, open questions in section 5.

**`standard` — the default (budget 4,000 words).** Headings, in order:

- **Summary and decision** — the full tier's executive summary, decision first: may the controller proceed, on what conditions, who does what by when.
- **Scope and basis** — replaces the cover note: applicable regimes and their triggering conclusions, assumptions, prior-work reconciliation, the analog relied on. Half a page.
- **1–7** — the same seven sections as the full tier, each cut to what the decision needs: sub-sections merge into one heading each; §4 carries the register, a narrative paragraph only for Medium and High residuals, and the residual matrix alone; §5 is the `mitigations` block plus the consultation statement; §6 is one line on EU-only scope.
- **Appendix A — Sources** — every citation with its tag; open questions follow as a short list under the same heading where there are any.

**`full`** — the structure in the rest of this file, preceded by a **contents list**: a builder-generated
page after the cover linking to every level-1 and level-2 heading (no page numbers — a static
list cannot go stale in a viewer that does not update fields). Top-level `"toc": true|false`
overrides the tier default at any tier.

**Links.** URLs written in full inside `bullets`, table cells, `mitigations` rows and a `para`
that sets `"link": true` render as live hyperlinks. Write the URL itself, not link text.

## File and Header

**Filename:** `[prefix]_[SystemName]_[YYYY-MM-DD].docx`, saved to `/mnt/user-data/outputs/`. The prefix is derived by the builder from the document title's initials: the default title yields `DPIA_`; a `docTitle` of "DATA PROTECTION ASSESSMENT" yields `DPA_` — a producible record must not ship under a DPIA filename.

**Every page should carry a header (top-right), posture-derived by the builder:**
> PRIVILEGED & CONFIDENTIAL — ATTORNEY WORK PRODUCT — where the manifest names a `counsel`
> CONFIDENTIAL — DRAFT FOR DPO REVIEW — where no counsel is named (the DPO-led posture)

An explicit `headerText` overrides either default; `""` omits the header entirely (regulator-production posture).

**Every page should carry a footer with:**
- Page X of Y
- DPIA reference number (placeholder: `[DPIA-YYYY-NNN]`)
- "AI-generated draft (dpia-generator) — [for attorney review / for DPO review]" — the reviewer
  phrase is derived by the builder, not a manifest knob: "for attorney review" only where the
  manifest names a `counsel` **and** the default work-product header is used (no `headerText`
  override); "for DPO review" otherwise
  (a DPO-led run with no counsel, or a producible record built with `"headerText": ""`). The
  "AI-generated draft" half never varies.

## Cover Page

Single page, centered content:

```
DATA PROTECTION IMPACT ASSESSMENT

[System / Processing Activity Name]
Version 1.0 — DRAFT FOR DPO REVIEW

[Date]

Controller: [Controller name — placeholder if unknown]
Data Protection Officer: [DPO name — placeholder]
Counsel of Record: [only when the manifest names a counsel — omitted otherwise]
DPIA Reference: [DPIA-YYYY-NNN]

Status: ☐ Draft  ☐ Under [reviewer] Review  ☐ Approved  [+ per-regime blocking states]

AI-GENERATED DRAFT — produced by the dpia-generator skill.
```

Use a horizontal rule above and below the central block. Leave generous white space.

**Status vocabulary is derived, not fixed.** The builder composes the checkbox row from the
manifest's `jurisdictions`: the base lifecycle states are `Draft / Under DPO Review /
Approved` (the review officer's exact statutory title varies by regime — DPO,
Encarregado, Person in Charge of PI Protection — but the cover checkbox uses "DPO"
uniformly), and each declared regime with a consultation-style blocking state contributes
its checkbox — the Art. 36 box for EU/UK, `Requires FDPIC Consultation` for `ch-fadp`,
`Requires PIPC-Designated Agency Assessment` for `kr-pipa`. Checklist regimes contribute
none: a Colorado-only cover offers no Art. 36 box. A manifest `statusOptions` array overrides
the derived list entirely; a `status` outside the vocabulary renders as an additional checked
box with a note on stderr, so the cover always reflects the declared status.

## Cover Note (immediately after the cover page, before the executive summary)

The **cover note** is where SKILL.md routes the run's scope-and-provenance findings: it is a
level-1 "COVER NOTE" section rendered from ordinary `heading` / `para` / `table` blocks — the
first content section of the document, unnumbered, before the executive summary. It carries:

- the **applicable-regimes table** with one triggering conclusion per regime (mandatory /
  prudential / not required / not covered), including any coverage-fallback rows;
- **documented assumptions** where the user declined or was unavailable for intake questions;
- the **prior-work reconciliation statement** (supersedes / supplements / refreshes, or the
  prescribed could-not-check wording where the check could not run);
- notice-profile provenance and any staleness caveat;
- where relevant, the EDPB harmonised-template alignment note.

Analysis does not live here — conclusions and recommendations belong to the executive summary;
the cover note records what was in scope, on what factual basis, and what was carried over.

## Executive Summary (1 page)

Concise, prose, in counsel's voice. Structure:

1. **Processing in one sentence.** "This DPIA assesses [system] which [purpose] by processing [data categories] of [data subject categories]."
2. **Article 35 triggering conclusion.** "A DPIA is [mandatory / prudential] because [reasoning, with specific Art. 35(3) or WP29 criteria citations]."
3. **Top residual risks (3–5 bullets).** Each one named with its residual rating.
4. **Article 36 prior consultation flag.** "This DPIA [does / does not] require Article 36 prior consultation with the [Information Commission (UK; the ICO for documents dated before 2026-09-30) / CNIL / [DPA]] before processing commences, because [residual risk findings]."
5. **Counsel's bottom-line recommendation.** "We recommend the controller [proceed / proceed conditionally on the mitigations identified in Section 5 / do not proceed pending [specific changes]]."

## Section 1 — Description of the Processing (Art. 35(7)(a))

Sub-sections:

- **1.1 Nature of the processing** — what the system does, what processing operations are performed (collection, structuring, retrieval, AI inference, transmission, erasure).
- **1.2 Scope** — volume, number of data subjects affected, geographic reach, frequency.
- **1.3 Context** — the business or operational context, the relationship between controller and data subject, the data subject's reasonable expectations.
- **1.4 Purposes** — the business outcomes the processing serves; map each purpose to the Art. 6 lawful basis identified in Section 2.
- **1.5 Categories of personal data** — table format. Columns: Data category | Examples | Special category (Y/N) | Source.
- **1.6 Categories of data subjects** — list, flag vulnerable populations.
- **1.7 Recipients and processors** — table. Columns: Recipient | Role (controller/joint controller/processor/sub-processor) | Location | Lawful basis for sharing.
- **1.8 Retention** — period and justification per data category.
- **1.9 Cross-border transfers** — destination(s), legal mechanism, link to TIA appendix if relevant.
- **1.10 Privacy policy consistency check** — see below.

### Section 1.10 — Privacy Policy Consistency Check

Drift between the controller's published privacy policy and a newly-proposed processing is one of the most common (and most overlooked) failure modes in DPIA practice. The new feature is approved; the policy is not updated; the controller is now operating outside its own representations to data subjects and to regulators. A DPIA that does not surface this drift is incomplete.

This section cross-checks each material commitment in the controller's published privacy policy against the proposed processing. Where the notice (or a notice profile — `references/notice-profile.md`) is available, the table is **emitted by the builder's `noticeCheck` block, never hand-authored as a `table`**: the manifest states the notice's provenance (`notice.source`, plus `audience` / `date` / `profile` where known) and one row per commitment checked — the verbatim `commitment` with its `section` pinpoint, the new `processing` reality, a `verdict` of `consistent` / `drift` / `conflict`, and, for any drift or conflict, the committed `action`. The builder colour-codes the verdicts (green / amber / red, from the same palette as the ratings), refuses an inconsistent row with no resolution, and appends the resolution footnote itself. Common drift patterns to test for:

| Policy commitment | New processing reality | Verdict |
|---|---|---|
| "We collect [X, Y, Z]" | New feature also collects [W] | consistent / drift / conflict |
| "We don't sell personal data" | New feature shares with [advertising partner] — may be a "sale" under CCPA/CPRA | consistent / drift / conflict |
| "We retain data for the lifetime of your account" | New feature retains derived inferences for [longer period] | consistent / drift / conflict |
| "We don't use AI to make decisions about you" | New feature uses ML scoring with human review | consistent / drift / conflict |
| "We don't transfer data outside [region]" | New sub-processor in [non-listed jurisdiction] | consistent / drift / conflict |

Resolution rule: any drift or conflict entry must be addressed before deployment — either by amending the privacy policy (the usual answer) or by changing the processing to come back into line with the existing policy. The builder enforces the row-level half of this (an inconsistent row with no committed `action` is exit 1); the rest is on the manifest author: flag the drift in the executive summary, and repeat every resolution in Section 5's mitigations table with the policy owner named and a target date.

Where the profile records a type as `silent` and the processing touches it, carry the finding as a row using the **silence-row convention** (`references/notice-profile.md`): the `commitment` field holds a bracketed meta-statement — `"[Notice silent — no retention commitment; profile customers-2026-03]"` — which the verbatim-quote rule does not govern, because a silence row quotes nothing. Any `flags` on the loaded profile entry (an embedded instruction found at indexing) are surfaced in this section's narrative and in Appendix B.

If the controller's privacy policy is not available to counsel at the time of the DPIA — no notice profile, no pasted or fetchable notice — note this as an open question in Appendix B and recommend the check be completed before sign-off. Never populate the check from a notice reconstructed from memory: an invented commitment is a fabricated citation.

## Section 2 — Necessity and Proportionality (Art. 35(7)(b))

Reasoned legal analysis, not a checklist. Sub-sections:

- **2.1 Necessity** — is the processing necessary to achieve the purpose? Discussion of less-intrusive alternatives considered and rejected, with reasoning.
- **2.2 Lawful basis** — identify Art. 6(1) basis with full reasoning; Art. 9(2)/Art. 10 if applicable; LIA in narrative form if relying on legitimate interests; consent freely-given analysis if relying on consent in a power-imbalance context.
- **2.3 Data minimization** — Art. 5(1)(c) analysis of each data field.
- **2.4 Accuracy** — Art. 5(1)(d) analysis, particularly for AI/ML where model outputs become personal data.
- **2.5 Storage limitation** — Art. 5(1)(e) analysis tied to the retention periods in §1.8.
- **2.6 Purpose limitation** — Art. 5(1)(b) analysis, including function-creep risk.
- **2.7 Data subject rights** — feasibility of each Art. 12–22 right in the proposed system, with particular focus on Art. 21 (right to object), Art. 17 (erasure), Art. 22 (ADM).
- **2.8 Proportionality conclusion** — explicit statement: "The processing as designed is / is not / is conditionally proportionate to its purpose, because…"

## Section 3 — Consultation of Stakeholders (Art. 35(2), (9))

- **3.1 DPO consultation** — date(s) and substance of DPO consultation; if not yet conducted, flag as pending.
- **3.2 Data subject consultation** — if appropriate (e.g., employee representatives for workplace monitoring), describe; if not conducted, justify.
- **3.3 Other stakeholders** — CISO, business owner, ethics committee, ML governance forum.

## Section 4 — Risk Assessment (Art. 35(7)(c))

Sub-sections:

- **4.1 Risk identification methodology** — short paragraph stating that risks are assessed per the CNIL methodology aligned with WP29 guidance, using a 3×3 likelihood × severity matrix. Reference `risk-matrix.md` is the source of the rubric.
- **4.2 Risk register** — the master table. See format below.
- **4.3 Risk-by-risk narrative** — for each Medium or High residual risk, a paragraph of analysis explaining the threat scenario, the data subject impact, the controls relied on, and why the residual rating is what it is.
- **4.4 Risk matrix visualization** — a 3×3 grid table showing the distribution of inherent risks (one matrix) and residual risks (second matrix), with risk reference numbers placed in the relevant cells.

### Risk Register Table Format

The register is rendered by the `riskRegister` block; its columns are fixed by the builder and are, in order:

1. **ID** (R1, R2, R3, …) — manifest `id`
2. **Risk to data subjects** — the feared event, named concretely — manifest `risk`
3. **Inherent** — the *derived* rating in bold, colour-coded, with the manifest's `likelihood` × `severity` on a second line beneath it
4. **Existing / planned controls** — manifest `controls`
5. **Residual** — the *derived* rating, colour-coded, with `*` on any High rating (Art. 36), and `residualLikelihood` × `residualSeverity` beneath it
6. **Post-mitigation** — *optional*: appears only when at least one row states
   `mitigatedLikelihood` + `mitigatedSeverity` (together or not at all) — the residual expected
   once Section 5's recommended mitigations are implemented. Rendered `L x S = Rating`, derived
   and colour-coded; a stated `mitigatedRating` is checked like the other ratings (exit 3 on
   disagreement). This column is what makes a "conditional" consultation conclusion derivable.

The ratings columns are **not** manifest inputs: the builder derives them from `risk-matrix.md`'s mapping. Stating `inherentRating` / `residualRating` in the manifest is optional and is treated as an assertion to be checked — a disagreement stops the build with exit 3. See the risk-rating gate in SKILL.md Step 5.

**Rating and scores share a cell** (since v5.0) so the two text columns get the width: eight columns broke words mid-syllable on A4 portrait.

**Threat scenario and data subjects affected do not get register columns.** An eleven-column table is unreadable on A4 portrait, and both fields need prose rather than a cell. They belong in §4.3's risk-by-risk narrative, which must, for every Medium or High residual risk, name the threat actor and route, the categories of data subjects affected, the controls relied on, and why the residual rating lands where it does.

Colour coding per `risk-matrix.md`: Low = green (#C6EFCE), Medium = amber (#FFEB9C), High = red (#FFC7CE). The builder applies it; do not restate hex values in the manifest.

### 3×3 Matrix Visualization

Two stacked tables (Inherent, then Residual), emitted by two `matrix` blocks pointing at the same register. The builder plots the register's risk IDs into the cells and colours them from the same mapping that produced the ratings, so the register and the matrices cannot disagree. Each renders as:

```
              | Severity: Low | Severity: Medium | Severity: High |
Lik: High     |    [R#, R#]   |    [R#]          |    [R#, R#]    |
Lik: Medium   |               |    [R#]          |                |
Lik: Low      |    [R#]       |                  |                |
```

Color the cells per the matrix in `risk-matrix.md` (Low cells green, Medium cells amber, High cells red).

## Section 5 — Measures to Address Risks (Art. 35(7)(d))

Section 5 is one `mitigations` block — **never a hand-authored `table`** — with one row per recommended measure. The builder renders ID | Mitigation | Type | Risks | Owner | Due | Effect:

- **`measure`** — specific and actionable ("role-based access to score history, reviewed quarterly"), never "improve security".
- **`kind`** — Technical / Organizational / Contractual / Transparency.
- **`risks`** — the register IDs the measure addresses; an ID not in the register is exit 1. Every Medium or High residual should be covered by at least one row (the builder notes any that is not).
- **`owner`** — a role or function taken from the facts. Omit it when unknown: the cell renders `[to be named]` and the row is uncommitted. Never invent one.
- **`due`** — a real `YYYY-MM-DD`, or `"pre-launch"` (rendered "Before processing starts"). Omit when unknown (`[to be set]`).
- **`effect`** — optional free text. The builder already writes the rating change for each linked risk from the register's post-mitigation scores ("R1: High → Low"); add words only for what the scores do not say.

A row with both a named owner and a due date is **committed**. Commitment is what the conditional pathway below rests on.

End the section with the **Article 36 flag**:

> **Article 36 Prior Consultation:** Based on the residual risk assessment in Section 4, this DPIA [does / does not] require prior consultation with the [competent supervisory authority] under Article 36 GDPR. [Reasoning.]

The trigger is **any residual rating of High**, not only High likelihood × High severity — a Medium × High residual rates High and engages Art. 36 the same way. Where the register carries a starred row, this statement must say "does", the executive summary must carry the flag, and the cover-page `status` should normally be `Requires Art. 36 Prior Consultation`; the builder warns on stderr in either direction — a starred row with a status that does not reflect it, or that status with no starred row.

**Conditional pathway.** Art. 36(1) keys to high risk *in the absence of mitigating measures*. Where every High-rated residual carries a post-mitigation score below High, the honest statement is conditional, and the builder derives exactly that: "Article 36 prior consultation is required **only if** the controller proceeds without implementing the Section 5 mitigations; with those mitigations implemented before processing commences, no residual risk rates High and consultation is not required." Declare `"conditional"` in the manifest (the gate checks it, and since v5.0 also requires each such High residual to be covered by a committed `mitigations` row — a post-mitigation score with no owner and date behind it derives "required"); the register footnote and engagement table carry the conditional language; the recommended cover status is `Draft` with the executive summary stating the condition. Where any High residual has no post-mitigation score below High, the unconditional flag stands.

A `matrix` block with `"stage": "mitigated"` may follow the residual matrix to show the post-mitigation grid.

Where the manifest declares more than one regime — EU + UK included: two regulators with no one-stop-shop between them — follow the Article 36 statement with the **regulator-engagement table**, emitted by one `regulatorTable` block — **never hand-authored as a `table`**. The builder renders Regime | Engagement mechanism | Conclusion for every declared jurisdiction from `regulatorConclusions` plus its registry, appending any per-regime reasoning passed in the block's `notes`; a declared regime with no conclusion fails the build. This is the same computed-not-asserted rule as the matrix: the table a regulator reads cannot disagree with the declared conclusions the gate checks.

## Section 6 — Jurisdictional Divergence (where applicable)

Only include this section where the processing has scope beyond EU GDPR. One subsection per applicable regime, using the analysis framework in that regime's module file in `references/jurisdictions/` (descriptive filenames — `brazil-lgpd.md` for `br-lgpd`; each module declares its code in its opening lines) — UK/EU divergence first where UK scope exists. Address, per regime:

- Whether the analysis above applies equally under this regime.
- Where the regime's position would permit or require a different conclusion (and whether the controller is taking advantage of a permissive divergence).
- For multi-jurisdiction deployments, an explicit statement that the higher standard applies unless carved out.
- For a regime with no module file: the coverage-fallback statement — screened on the GDPR spine only, own-regime obligations not assessed.

If the processing has only EU scope, keep the section numbering fixed (later references such as §7.3 depend on it): carry the Section 6 heading with a one-line `para` — "Not applicable — EU-only scope." The builder does not number headings; the numbering is the manifest's.

## Section 7 — Conclusion and Approval

- **7.1 Counsel's conclusion** — restating the bottom-line recommendation from the executive summary.
- **7.2 Open items requiring resolution before sign-off** — itemized list.
- **7.3 Review cadence** — when the DPIA must be revisited (default: annually, plus material change triggers: new sub-processor, model change >X%, change in applicable law, security incident).
- **7.4 Sign-off block** — signature lines for Controller and DPO (the regime's statutory title where it differs), plus Counsel **only where the manifest names a `counsel`** — never a placeholder Counsel line on a DPO-led run.

## Appendix A — Reference DPIAs and Authorities Cited

Bulleted list of:
- Statutes and recitals cited
- Supervisory authority guidance cited
- Published DPIA(s) used as analog, with URL and what they were used for
- Standards (ISO 31000, ISO 27701, NIST Privacy Framework) cited

Every entry carries its source-attribution tag; see `references/authorities.md` for which of the recurring authorities may go out as `[official publication]` and which ship UNVERIFIED. Where a run could not fetch anything, say so here in terms that distinguish it from having searched and found nothing.

## Appendix B — Open Questions and Follow-Up Items

Anything the user could not answer in intake, anything that materially affected the analysis, anything that requires further investigation before the DPIA is finalized.

## Appendix C — Revision History

Table: Version | Date | Author | Summary of changes. For the initial draft: "v1.0 — [date] — dpia-generator (AI) — initial draft for [counsel / DPO] review" — the reviewer matching the document's posture (counsel where the manifest names one, DPO otherwise). Human reviewers add their own rows on adoption.

---

## Template → Manifest Mapping

The document is built by `scripts/build_dpia.js`, which owns everything on this list so that no run has to re-derive it: A4 portrait with 1100-twip margins, Calibri 11pt body, navy headings, the running posture-derived header, the "Page X of Y | reference | AI-generated draft (dpia-generator) — [reviewer phrase]" footer (header and reviewer phrase posture-derived; see File and Header above) and the cover generation notice (builder-owned, no manifest knob), the cover page and its status checkboxes, the register and matrix colour fills, and the likelihood × severity → rating mapping. None of that belongs in the manifest, and none of it should be reimplemented per run.

Author the manifest against this table, then run the builder:

| Template section | Manifest blocks |
|---|---|
| Tier and contents list | Top-level `tier` — `screening` \| `standard` \| `full` (unknown value is exit 1; a High residual under `screening` is exit 1; over-budget text warns). Top-level `toc` — boolean, default on for `full` only. |
| Cover page | Top-level fields — `systemName`, `date`, `version`, `controller`, `dpo`, `counsel`, `reference`, `status`. Emitted automatically; no block needed. `counsel` is genuinely optional and is the posture signal: omit it on a DPO-led run and the cover carries no Counsel of Record line, the header reads "CONFIDENTIAL — DRAFT FOR DPO REVIEW", and the footer says "for DPO review" — never fill it with a placeholder name. Optional `docTitle` overrides "DATA PROTECTION IMPACT ASSESSMENT" for regimes that name the instrument differently; optional `headerText` overrides the posture-derived header (`""` omits it — deliberate for documents drafted for regulator production; see the per-regime privilege notes); optional `statusOptions` overrides the per-regime derived status vocabulary (see the cover-page section above). |
| Jurisdictional scope | Top-level `jurisdictions` — array of regime codes, default `["eu-gdpr"]`. Every code must exist in the builder's `REGIMES` registry. |
| Regulator conclusions | Top-level `regulatorConclusions` — one entry per declared regime. **Required** (per regime) wherever a `riskRegister` block exists; prior-consultation regimes are checked against the register, exit 3 on disagreement. Legacy `art36` still accepted as an alias filling every declared prior-consultation regime without an explicit entry — the GDPR-family entries and Kenya (`ke-dpa`); refused where no declared regime engages prior consultation. |
| Statutory content checklist (checklist regimes) | one `complianceMap` block per regime — `{"regime":"<code>","rows":[{"element":"...","section":"..."}]}`; every `section` must match a heading in the manifest (exit 1 otherwise) |
| Regulator-engagement table (§5) | one `regulatorTable` block — `{"notes":{"<code>":"reasoning"}}`; rows computed from `regulatorConclusions` + the registry, exit 1 on a declared regime without a conclusion |
| Cover note | `heading` (level 1, "COVER NOTE") + `table` for the applicable-regimes table + `para` for assumptions, reconciliation, and provenance |
| Executive summary | `heading` (level 1) + `para` for the five numbered elements; `bullets` for the top residual risks |
| §1 Description | `heading` per sub-section + `para`; `table` for §1.5 data categories and §1.7 recipients |
| §1.10 policy consistency check | one `noticeCheck` block — `{"notice":{"source":"...","audience":"...","date":"...","profile":"..."},"rows":[{"commitment":"...","section":"...","processing":"...","verdict":"consistent|drift|conflict","action":"..."}]}`; verdicts colour-coded by the builder, `action` required on drift/conflict (exit 1), stale `notice.date` warns. Falls back to a `para` recording the Appendix B open question where no notice is available |
| §2 Necessity and proportionality | `heading` + `para` throughout — prose, not tables |
| §3 Stakeholder consultation | `heading` + `para` |
| §4.2 Risk register | one `riskRegister` block (give it an `id` if the DPIA needs more than one); rows may add `mitigatedLikelihood`/`mitigatedSeverity` for the conditional-consultation pathway |
| §4.3 Risk-by-risk narrative | `heading` + `para` per Medium/High residual risk |
| §4.4 Matrix visualisation | two `matrix` blocks — `{"stage":"inherent"}` and `{"stage":"residual"}` (plus an optional `{"stage":"mitigated"}` where post-mitigation scores exist), all with `source` set to the register's `id` |
| §5 Measures | one `mitigations` block — `{"source":"<register id>","rows":[{"measure":"...","kind":"Technical","risks":["R1"],"owner":"CISO","due":"pre-launch"}]}`; unknown risk ID, bad `kind`, bad `due` or duplicate mitigation id is exit 1 |
| §6 Jurisdictional divergence | `heading` + `para` per applicable regime; on EU-only scope, the heading plus one `para`: "Not applicable — EU-only scope." |
| §7 Conclusion and approval | `heading` + `para` + one `signature` block |
| Appendices A–C | `pagebreak`, then `heading` + `bullets` (A, B) and `table` (C) |

Run it, and read the exit code before delivering anything:

```bash
node scripts/build_dpia.js /home/claude/dpia_manifest.json
```

`0` built and validated (written mode 0600 via a temp file and rename); `1` manifest error — including duplicate register or risk ids, a heading level outside 1–3, and a `table` with an empty column or row; `2` validation did not pass; `3` gate failure — the risk-rating gate (a stated rating disagrees with the derived one) or the regulator-conclusion gate (a declared prior-consultation conclusion disagrees with the register): a scoring or conclusion error to re-examine, never a value to overwrite. Deliver only on `0`. On exit 2 the builder has removed the failed file — there is nothing to unpack; fix the manifest content that caused it and rebuild.
