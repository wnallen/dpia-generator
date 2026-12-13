# US State Comprehensive Privacy Laws — Harmonized Assessment Pattern

**Regime code:** `us-state` (standalone assessment module — Model B; thin). Covers the
Virginia-pattern **data protection assessment** obligation that most post-2021 state
comprehensive privacy laws share: Virginia (CDPA), Connecticut (CTDPA), Texas (TDPSA), Oregon,
Montana, Delaware, New Hampshire, New Jersey, Minnesota, Tennessee, Indiana, Kentucky,
Nebraska, Rhode Island, **Maryland** and successors. Colorado and California are carried by
their own modules (`us-co`, `us-ca`) because their regulators have issued prescriptive content
rules; the states here have statutes but (as of build) no equivalent rulemaking.

> **Sourcing status (2026-08-04; roster updated 2026-08-11 and 2026-09-12):** statutes not fetched; the
> pattern below is `[model knowledge — verify]` and the state list changes session to session.
> Roster notes from the 2026-08-11 web-search pass (`[web search — verify]`):
>
> - **Maryland (MODPA, effective 2025-10-01)** was missing from earlier versions of this
>   roster and is **not** a clean Virginia-pattern member: assessments are required **per
>   processing activity, including for each algorithm used**, with stricter sensitive-data
>   and profiling rules and data-minimization duties beyond the pattern. Treat Maryland as
>   Colorado-grade prescriptive until its text is read; do not rely on the harmonized screen
>   alone. **2026 amendment (corroborated 2026-09-12):** "sensitive data" now includes
>   **inferred sensitive data**, and sales to immigration-enforcement-linked government
>   entities are restricted; MODPA became **enforceable 2026-04-01** (cure window to
>   2027-04-01).
> - **Kentucky:** the KCDPA's assessment obligations apply to processing occurring **on or
>   after 2026-06-01** (amended pre-effectiveness). **HB 692 (signed 2026-04-13)** classifies
>   smart-TV **ACR (automatic content recognition) data as sensitive data from 2027-07-01** —
>   a future-dated trigger-list delta.
> - **Connecticut (re-screened 2026-09-12 — no longer a clean thin-pattern member):** SB 1295
>   (2025) materially amended the CTDPA. Since **2026-07-01** the law applies at **35,000
>   consumers** (down from 100k) — and with **no numeric threshold at all** for any
>   controller that (a) **sells personal data** or (b) **processes sensitive data**,
>   effectively joining the Texas/Nebraska no-threshold group for those activities. A
>   **profiling impact-assessment duty applies to processing created or generated on or
>   after 2026-08-01**, and the sensitive-data list expanded (incl. neural data). Re-screen
>   Connecticut against the amended text on every run; the harmonized screen alone
>   under-states it.
> - **New Jersey:** the NJDPA was amended by **A5328 (signed 2026-06-30)** — a data
>   broker/data collector **registration** framework (registry provisions inoperative for
>   270 days, so launching ~late March 2027, with the AG deferring enforcement until it is
>   live) and a **ban on the sale of sensitive data with no volume threshold**; the June
>   2025 proposed NJDPA regulations **expired unadopted 2026-06-02**, so the
>   no-equivalent-rulemaking premise of this module still holds for NJ. (detail
>   corroborated 2026-11-21)
> - **Kentucky's 2026-06-01 assessment date is confirmed against the statute**
>   (KRS 367.3621(8): "processing activities created or generated on or after June 1,
>   2026"; the Act itself took effect 2026-01-01) — official text seen 2026-11-21.
> - **No new comprehensive state privacy law was enacted between 2026-09-23 and
>   2026-11-21** (24 states incl. Florida; MA, PA, MI, WI, GA all still without one). No
>   federal comprehensive privacy law or AI-law moratorium has been enacted (the SECURE
>   Data Act, H.R. 8413, had a June 2026 subcommittee hearing and no markup).
> - **Enacted 2026, not yet effective:** Oklahoma (SB 546, eff. 2027-01-01, requires DPAs);
>   Louisiana (SB 386, eff. 2027-01-01, requires DPAs); Vermont (S.71/Act 145, eff.
>   2028-01-01, requires DPAs **plus** a content-prescribed profiling impact assessment);
>   Alabama (HB 351, eff. 2027-05-01, **reportedly no formal DPA duty — verify against the
>   text before relying on the outlier**).
> - **2026-08-31 cross-check pass** (`[web search — verify]`): two roster questions were
>   resolved against search — **Idaho has no comprehensive privacy law** (breach-notification
>   and sectoral statutes only; it appears in some third-party trackers regardless, so treat
>   third-party state rosters as leads, never as sources), and **Nebraska's assessment duty
>   is confirmed** (**Neb. Rev. Stat. § 87-1116**, the NDPA's data-protection-assessment
>   section — Nebraska stays in the roster; some trackers wrongly report no duty). Same
>   pass: **Montana's threshold was lowered** to 25k consumers (15k + >25% sale revenue on
>   the alternative prong) effective 2025-10-01.
>
> Verify the specific state's statute and effective date before declaring the regime
> applicable.

## 1a. Applicability thresholds — screen these before the trigger test

An assessment duty attaches only where the state's law applies to the controller at all, and
the thresholds vary enough to change the answer (well over a 7× spread; Delaware drops to 10,000 from 2027-01-01).
Compact screen for the roster states; every row `[model knowledge — verify]` except where
tagged `[web search — verify]` from the 2026-08-31 pass. Verify the statute before declaring
a close-call state applicable — and treat near-threshold counts (within ~5%) as
applicability-likely, since compliance lead time runs ahead of the count.

| State | Main prong (consumers/yr) | Alternative prong |
|---|---|---|
| Virginia | 100k | 25k + >50% gross revenue from sale of PD |
| Connecticut | **35k** (SB 1295, from 2026-07-01; excl. payment-transaction data) `[web search — verify]` | **No threshold** where the controller sells PD or processes sensitive data `[web search — verify]` |
| Texas | **No numeric threshold** — conducts business in TX or targets TX residents, processes or sells PD, and is not an SBA small business (small businesses still need consent to sell sensitive data) `[web search — verify]` | — |
| Oregon | 100k (excl. payment-transaction data) | 25k + ≥25% revenue from sale |
| Montana | 25k (lowered from 50k, eff. 2025-10-01) `[web search — verify]` | 15k + >25% revenue from sale `[web search — verify]` |
| Delaware | 35k → **10,000 from 2027-01-01** (House Bill No. 380) | 10k → **5,000** + >20% revenue from sale (from 2027-01-01); **assessment duty (§ 12D-108) only at not less than 100,000 consumers, 50,000 from 2027-01-01** |
| New Hampshire | 35k | 10k + >25% revenue from sale |
| New Jersey | 100k | 25k + **any** revenue from sale |
| Minnesota | 100k | 25k + >25% revenue from sale |
| Tennessee | >$25M revenue **and** 175k `[web search — verify]` | >$25M revenue **and** 25k + >50% revenue from sale |
| Indiana | 100k `[web search — verify]` | 25k + >50% revenue from sale `[web search — verify]` |
| Kentucky | 100k `[web search — verify]` | 25k + >50% revenue from sale `[web search — verify]` |
| Nebraska | **No numeric threshold** — Texas model, SBA small-business exemption `[web search — verify]` | — |
| Rhode Island | 35k | 10k + >20% revenue from sale |
| Maryland | 35k | 10k + ≥20% revenue from sale |

**No-assessment outliers (in effect, deliberately outside this module):** Utah (UCPA) and
Iowa impose **no** data-protection-assessment duty `[model knowledge — verify]` — a
processing whose only US-state footprint is Utah/Iowa residents raises no `us-state` limb
however large the scale, and the applicable-regimes table should say so rather than leave
the states unmentioned. (Alabama, not yet effective, reportedly joins them — see the roster
note above.) **Florida is also deliberately outside this roster:** the Florida Digital Bill
of Rights carries an assessment-style regime but applies only to controllers over ~$1B
revenue meeting further criteria — name it in the applicable-regimes table (in or out) for
any consumer processing with Florida residents rather than leaving it silent.
`[web search — verify]`

**Exemption screen (all roster states):** employment-context data is exempt (contrast
California); non-profit, HIPAA and GLBA exemptions vary between entity-level and data-level
by state. Check the specific state's exemption architecture before declaring it applicable.

## 1. The shared pattern (Virginia CDPA as archetype)

- **Statute:** Va. Code § 59.1-580 (data protection assessments) and its analogs. UNVERIFIED.
- **Trigger (enumerated):** targeted advertising; sale of personal data; profiling with
  reasonably foreseeable risk of the enumerated harms; sensitive data; and a catch-all for
  processing presenting a heightened risk of harm.
- **Content:** identify and weigh benefits (controller, consumer, stakeholders, public)
  against potential risks to consumer rights, as mitigated by safeguards. No prescriptive
  element list — the Colorado Rule 8.04 structure over-satisfies every state in this group.
- **Engagement:** production to the state AG pursuant to a **civil investigative demand**;
  the assessment is exempt from public-records disclosure, and most statutes state that
  production does not waive privilege or work-product protection. UNVERIFIED per state.
- **Interoperability:** every statute in this group provides that a single assessment
  prepared for another law with reasonably comparable scope satisfies it.
- **HR carve-out:** all states in this group exempt employment-context data (contrast
  California).

## 2. How to run it

Do not produce fifty state limbs. Method:

1. Identify which states' thresholds the controller actually meets — run the §1a threshold
   screen (Texas and Nebraska apply with no numeric threshold at all; the consumer-count
   prong elsewhere spans 25k–175k, and Delaware's drops to 10,000 from 2027-01-01), and name the no-assessment outliers (Utah, Iowa) in the
   applicable-regimes table where their residents are in scope.
2. Run the trigger screen once on the enumerated-activity pattern; note any state-specific
   deviation only if it changes the answer.
3. Satisfy the content with the GDPR-spine DPIA plus the Colorado-style benefits inventory
   and balancing verdict; one `complianceMap` (`"regime": "us-state"`) mapping the
   Virginia-pattern elements.
4. One row in the regulator-engagement table: *produced on AG demand; no filing; no
   consultation.*

Manifest conclusion key: `regulatorConclusions["us-state"].assessmentRequired`.

## 3. Privilege posture

Same as Colorado: drafted expecting production under a CID, with statutory non-waiver
language in most states (UNVERIFIED per state); keep candid strategic analysis in the
privileged spine document.

## 4. Adjacent state AI/ADM statutes (flag in Section 6; none adds a privacy assessment duty)

Where the processing involves automated decisions about residents of these states, name
the statute in the applicable-regimes table even though it carries no data-protection
assessment of its own (all `[web search — verify]`, corroborated 2026-11-21): **Texas
TRAIGA** (HB 149, in force 2026-01-01 — intent-based discrimination standard, AG
enforcement, no impact-assessment duty); **Illinois HB 3773** (Human Rights Act AI
amendment, in force 2026-01-01 — the IDHR's proposed notice rules were withdrawn in June
2026, so notice content is unsettled); **New York City Local Law 144** (bias audits);
**New York RAISE Act** (effective 2027-01-01, frontier developers only); **California SB
947** (employer ADS, effective 2027-07-01 — see `us-california.md` §6a) and the CPPA ADMT
regulations (compliance from 2027-01-01); **Colorado's ADMT Act** (effective 2027-01-01 —
see `us-colorado.md`). Connecticut's (processing created on or after 2026-08-01) and Delaware's
(§ 12D-108(a)(2), from 2027-01-01, HB 380) profiling impact assessments are the state-law
*assessment* duties in this group and is carried in
the roster note above.
