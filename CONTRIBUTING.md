# Contributing

Thanks for looking. This is a single-maintainer project, so small, focused pull requests are the
ones that get merged. For anything larger than a bug fix or a citation correction, open an issue
first so the approach can be agreed before you write it.

Security problems go through `SECURITY.md`, not a public issue.

## Setup

```bash
git clone https://github.com/wnallen/dpia-generator.git
cd dpia-generator
npm ci            # Node 20 or later; .nvmrc names the version CI runs
npm test          # the regression suite; needs python3 on PATH
```

`npm test` must pass before and after your change. CI runs it on every push and pull request.

## The three kinds of change

### 1. Builder and tests (`scripts/`, `tests/fixtures/`)

- Every behaviour change comes with a regression case. Add the manifest to `tests/fixtures/` and
  its case to `CASES` in `scripts/run_regression.js`, with a one-line `why` saying which defect
  shipped or which gate the case protects. The runner fails on a fixture that has no case.
- A manifest error must exit 1 with a message that names the field or row, never a stack trace.
  Exit 3 (the rating gate and the regulator-conclusion gate) is a hard stop; do not add a way
  around it.
- `outputDir` and `outputFilename` are semi-trusted. Changes near the output-path code keep the
  allowlist, the basename reduction and the symlink checks intact.
- If you change the manifest schema, update the schema comment at the top of
  `scripts/build_dpia.js`, `references/output-template.md` and the golden manifests in
  `examples/`, which the suite builds.
- The `docx` dependency is pinned to an exact version on purpose. Bump it in its own pull request.

### 2. Legal content (`references/`)

The reference layer is only useful if a reviewer can see how far to trust each line.

- **Every statement of law carries a source tag**, and the tag says how you checked it.
  `references/authorities.md` defines the vocabulary: `[official publication]` and
  `[regulator site]` only for text you read at the official source, `[web search — verify]` for
  search corroboration, `[model knowledge — verify]` for recall. Never use a stronger tag than
  your reading supports.
- Give the instrument, the pinpoint, the URL you read and the date you read it.
- Corrections are welcome and are the most valuable contribution. Say what the file states, what
  the source states, and link the source.
- A new jurisdiction follows the promotion path in the README's Maintenance section: screening
  entry first, then a full module with a registry code in the builder and a fixture if the regime
  introduces new gate behaviour.
- Dated verification passes are recorded in `references/currency-log.md`.

Nothing in this repository is legal advice, and contributions do not become legal advice by being
merged. Do not contribute text you are not free to licence under MIT; summarise and cite published
decisions and guidance rather than copying them at length.

### 3. Skill text (`SKILL.md`)

`SKILL.md` is read by a model on every run, so length is a cost. Prefer tightening an existing
instruction to adding a new one, and put detail in `references/` where it is loaded only when
needed. Workflow behaviour the suite cannot test is covered by the graded prompts in
`docs/eval-prompts.md`; if you change a workflow step, run the relevant prompt in a fresh session
and say in the pull request what you observed.

## No real data

Never commit real personal data, client names, or facts from a real assessment — in fixtures,
examples, issues or pull requests. Controllers, people and facts in `examples/` and
`tests/fixtures/` are fictional and must stay that way.

## Versioning and the changelog

Releases are versioned as `MAJOR.MINOR.PATCH`. A breaking change to the manifest schema or to a
gate is a major version. The maintainer normally sets the version at merge; if your pull request
includes the bump, keep these in step:

- the `## Version` section of `SKILL.md` (canonical)
- `CHANGELOG.md` (the long-form entry: what changed and why)
- `version` in `package.json` and `package-lock.json`

## Pull requests

- One topic per pull request, with a description of what changed and how you checked it.
- State which of the three kinds of change it is; a pull request that says "references only, no
  builder change" is quick to review.
- By contributing you agree that your contribution is licensed under the repository's MIT licence.
