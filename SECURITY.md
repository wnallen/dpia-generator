# Security policy

## Supported versions

Only the latest release on `main` is supported. Fixes are not backported; the current version is
the top entry of the `## Version` section in `SKILL.md`.

## Reporting a vulnerability

Please report privately, not in a public issue: open the repository's **Security** tab and choose
**Report a vulnerability** (GitHub private vulnerability reporting).

Include the version, a minimal manifest or input that reproduces the problem, the command you ran,
and what happened against what you expected. Do not include real personal data or real client
material in a report; the fictional manifests in `examples/` are a good starting point.

This is a single-maintainer project and reports are handled on a best-effort basis. You will get
an acknowledgement, and credit in the changelog if you want it.

## What counts

The builder (`scripts/build_dpia.js`) treats the manifest as semi-trusted input: it is authored
from instructions that can include untrusted ingested content such as vendor pages and pasted
specifications. In scope:

- **Output-path confinement** — any manifest (`outputDir`, `outputFilename`, symlinks, hard links)
  that makes the builder write outside the permitted output roots.
- **Document injection** — manifest content that produces malformed OOXML, escapes XML escaping,
  or yields a `.docx` that passes validation but carries content the manifest did not state.
- **Gate bypass** — a manifest that gets a document built while the rating gate or the
  regulator-conclusion gate (exit 3) should have stopped it.
- **Prototype pollution or code execution** through manifest keys or values.
- **Instruction injection** — ingested content that reliably steers the skill past one of its
  consequential-step gates in `SKILL.md` (privilege header, filing confirmation, consultation flag).
- The CI workflow and the pinned `docx` dependency.

Not security issues — please open an ordinary issue instead:

- A legal citation, date or characterisation that is wrong or out of date.
- A build failure on a manifest that is simply invalid (exit 1 with a named cause is by design).
- Anything that requires the attacker to already control the machine, `DPIA_OUTPUT_ROOTS`, or the
  files of the skill itself.

## Handling of data

The skill and its builder run locally in the environment that invokes them. The builder makes no
network requests and sends nothing anywhere; it writes one `.docx` to the output directory.
