# Maintenance — keeping the regime modules honest

The skill's coverage is only as good as its most stale module. Four standing rules:

1. **Volatility banners are contracts.** Modules carrying an explicit banner — Brazil
   (ANPD RIPD regulation pending), Malaysia (JPDP DPIA guideline issued 2026-04-30; rebuild
   from its text pending), Indonesia (implementing regulation GR 33/2026 enacted 2026-07-16;
   the supervisory authority's establishment still pending) — must be **re-searched on every
   run that touches them**, and rebuilt from the final instrument when it lands, never
   patched by prose. Vietnam's module carries a re-verify-every-run sourcing note (Decree
   356/2025 landed; its dossier forms not yet read), and Australia's tranche-two reforms are
   the same class. The UAE's executive regulations are **still unissued** (an earlier note
   that they had issued was withdrawn on 2026-11-21) and Chile's Ley 21.719 has been
   postponed: its entry into force is now "el 15 de octubre de 2027" (LeyChile consolidated
   text) — both tracked in the screening catalog.
2. **Dates are check-by dates.** Every sourcing banner records when its corroboration pass
   ran (latest pass: 2026-12-13, per `references/currency-log.md`). A banner more than ~6 months old should be treated as a
   prompt to re-verify before reliance, not as a fact.
3. **`tech-law-radar` feeds the queue.** The sibling skill's periodic sweeps are the
   designed intake for new instruments (the Malaysian guideline's text and effective date, an SDF designation
   wave in India, a CPPA enforcement action interpreting § 7152). Radar findings that touch
   a covered regime become module updates; findings that touch a screening-catalog regime
   are promotion candidates.
4. **Promotion has one path.** Screening entry → full module via the standard build: fetch
   (or search-corroborate, honestly tagged) the primary sources, write the module skeleton,
   add the registry code, add a fixture if the regime introduces new gate behavior, bump
   the version. Kenya (v3.8) is the worked example.

The first session run from an environment whose fetch tool can reach official portals
should also execute the `[official publication]` upgrade pass recorded in
`references/authorities.md` — the corroborated middle tier is deliberate, not final.

Skill-level eval prompts (the workflow behaviors the regression suite cannot test) live in
`docs/eval-prompts.md`.
