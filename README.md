# DPIA Generator

[![tests](https://github.com/wnallen/dpia-generator/actions/workflows/test.yml/badge.svg)](https://github.com/wnallen/dpia-generator/actions/workflows/test.yml)

A Claude Skill that drafts a Data Protection Impact Assessment under Article 35 GDPR (and its analogs in other covered jurisdictions) for a client's privacy register.

Given a description of a new or modified processing activity, it gathers the missing facts, screens each applicable regime's own trigger, scores risks on a 3×3 likelihood × severity matrix, and builds a reasoned Word document. Coverage is EU/UK GDPR plus one module per further jurisdiction in `references/jurisdictions/` (the authoritative list — currently the US states, Quebec, Brazil, China, India, Switzerland, Singapore, Malaysia, Indonesia, Vietnam, Australia, South Korea and Kenya). Regimes without a module are named as not covered rather than silently absorbed.

# Important

Every output from this Skill is a draft for human review — by counsel where one is in the loop, by the Data Protection Officer otherwise — not legal advice, not a legal conclusion, not a substitute for a lawyer. This Skill may make review faster; it does not replace it.

This Skill does not represent the creator's legal positions: it is a tool. Where a Skill includes a checklist item, a suggested framework, a risk flag, or a characterization of case law or regulatory guidance, that is an aid to the reviewing attorney's own analysis, not a statement of the author's view of the law. The law in many of these areas is unsettled and evolving. The attorney using the Skill — not the Skill, and not the author — is responsible for the legal positions taken in their work product.

## Sample output

Page 4 of the five-page **standard** example (`examples/standard-ai-assistant.json`, a fictional controller): the risk register, the residual-risk matrix computed from it, and the committed mitigations.

<p align="center"><img src="docs/sample-output.png" alt="Sample DPIA page: colour-coded risk register, 3×3 residual-risk matrix and mitigations table" width="640"></p>

## What it does

- **Intake first.** No drafting until the Article 35(7) facts are in hand; gaps become named open questions, never inventions.
- **Triggering screen.** States whether the DPIA is mandatory or voluntary, per regime, against the statutory triggers and the WP29 nine criteria.
- **Prior work and notice profile.** Reconciles with earlier DPIAs (a prior High cannot silently drop), and checks the processing against an indexed privacy notice ("Index our privacy notice", reusable across runs — `references/notice-profile.md`).
- **Real analogs, tagged sources.** Reasoning is anchored in a published DPIA or regulator decision (eight offline cards in `references/analogs/`), and every citation carries a source tag so the riskiest are checked first.
- **Computed ratings.** The builder derives every rating, matrix and Article 36 flag from the risk scores; a stated rating that contradicts them fails the build (exit 3).
- **Gates, not filings.** Flags prior consultation, DPO advice and data-subject consultation where they apply; never files with an authority.
- **Three tiers.** Screening memo (1–3 pages), standard DPIA (5–8), or the full regulator-ready document; `examples/` has a buildable manifest for each.

The output is `DPIA_<SystemName>_<date>.docx` with a posture-derived header (attorney work product where counsel is named, DPO review otherwise). Every output self-identifies as an AI-generated draft — cover, footer and metadata, not removable by manifest.

## Quick start

**As a Skill.** The repository root is the skill folder.

```bash
git clone https://github.com/wnallen/dpia-generator.git ~/.claude/skills/dpia-generator
cd ~/.claude/skills/dpia-generator && npm ci
```

For the Claude apps, zip the folder (without `node_modules/` and `.git/`) and upload it as a custom skill. It expects `web_search`, `web_fetch` and `conversation_search`. Then ask:

- "Run a DPIA on [system/vendor/feature]."
- "We're launching [X] — is this Article 35 / high risk?"
- "Index our privacy notice."

It asks once for missing intake facts, then returns the `.docx` and a short chat summary.

**Builder only.** No Claude needed (Node 20+, `python3` on `PATH`):

```bash
npm ci
cp examples/standard-ai-assistant.json my-dpia.json
# edit my-dpia.json: add  "outputDir": "out",  as a top-level field
DPIA_OUTPUT_ROOTS="$PWD/out" node scripts/build_dpia.js my-dpia.json
```

Without `outputDir` the builder writes to `/mnt/user-data/outputs`; it refuses directories outside that, the OS temp directory, and `DPIA_OUTPUT_ROOTS`. The manifest schema is the comment at the top of `scripts/build_dpia.js`. Exit 3 is fixed by re-examining the scores, never by editing the rating.

## Layout

| Path | Contents |
|---|---|
| `SKILL.md` | Workflow and instructions; its `## Version` section is canonical |
| `references/` | Legal framework, risk matrix, citation register, analog cards, one module per jurisdiction |
| `scripts/` | `build_dpia.js` (manifest → `.docx`), OOXML check, regression suite |
| `examples/`, `tests/fixtures/` | One golden manifest per tier; one fixture per regression case |
| `docs/` | [Maintenance rules](docs/maintenance.md), eval prompts, design records |

## Testing

```bash
npm ci && npm test        # node scripts/run_regression.js; --keep to inspect the .docx files
```

Run it after any change to the builder, `references/risk-matrix.md` or the manifest schema. Every built file is validated (the public docx skill's validator where installed, the bundled `scripts/check_ooxml.py` otherwise). See [CONTRIBUTING.md](CONTRIBUTING.md) for the kinds of change, [docs/maintenance.md](docs/maintenance.md) for keeping the regime modules current, and [SECURITY.md](SECURITY.md) for reporting.

## Changelog and license

[CHANGELOG.md](CHANGELOG.md) is the long-form release record. MIT — see [LICENSE](LICENSE).
