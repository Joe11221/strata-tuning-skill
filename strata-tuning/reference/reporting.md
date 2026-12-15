# Reporting standard

A report says exactly what ran so anyone can rerun it. Use this shape for doc sections, issue comments and benchmark
pull requests.

## Provenance (always)

- **Model:** repo, revision (commit sha), file names, sizes, full sha256 per file; which files were reused by hash
  match; any replaced tensors (names, source file and revision, sizes; a manifest path).
- **Conversion:** wrapper script and the tool invocations; precision changes with numbers (BF16 copies, re-encodes).
- **Engine:** image tag and image id; `sha256sum` of the engine binary inside it; source commit and whether the build
  tree was clean; any patched server files (with hashes).
- **Profile:** the full engine command line as run (copy the "engine started" line from the engine log), profile
  settings (gpu order, layer split, parallel, effort, vision), every env switch.
- **Environment:** what else was running on the host, outside traffic seen, and whether steps were idle-gated.

## Results

- Speed: decode (thinking off and on), draft acceptance, 16K prefill, long-prompt prefill/decode; the baseline from
  the same session next to it; how many repeats; the noise band seen.
- Quality: pass@1 with CI, solved in ≥1 seed, per category, thinking tokens median/total, runaways (still passed),
  per-run wall time with concurrency noted; paired per-task wins/losses vs the baseline.
- Failures: errors with exact text, which runs, whether reruns fixed them.
- What was not measured.

## Rules

- Every flag as run, including ones that had no effect (say so and why they were passed).
- Which experiments go in is the owner's choice; never alter how a reported run is described.
- Numbers only as measured; cite the results file or doc section.
- No API keys, tokens or passwords.
- Plain language; tables for numbers.
