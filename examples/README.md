# Golden manifests

One complete, buildable manifest per output tier (SKILL.md Step 0.7). They are the starting
skeleton for a new manifest and the proof, in CI, that each tier's structure builds clean.

| File | Tier | Shows |
|---|---|---|
| `screening-visitor-sign-in.json` | `screening` | Threshold memo: no trigger, three Low risks, "what would change this". 3 pages. |
| `standard-ai-assistant.json` | `standard` | DPO-led, EU-only AI-assistant rollout: decision first, six risks, four committed mitigations, one matrix. 5 pages. |
| `full-instalment-scoring.json` | `full` | Counsel-led automated scoring across EU, UK and Switzerland: contents list, notice check with drift, conditional consultation backed by committed mitigations, three matrices, regulator table. 11 pages. |

**The controllers, people and facts are fictional.** Copy the block structure; replace every
word of content. Nothing here is a fact about any real processing, and no rating, owner or date
carries over to a real assessment. The authorities cited are real and carry the tags and read
dates recorded in `references/analogs/`.

Build one:

```bash
node scripts/build_dpia.js examples/standard-ai-assistant.json
```

The examples set no `outputDir`, so the file lands in the builder's default output directory;
add `"outputDir"` (and `DPIA_OUTPUT_ROOTS` for a directory outside the allowed roots) to send
it elsewhere.

`scripts/run_regression.js` builds every `*.json` in this directory and fails if any exits
non-zero, prints a `WARNING`, leaves a Medium or High residual without a mitigation, or omits
`tier`. A change to the builder that breaks an example breaks the suite.
