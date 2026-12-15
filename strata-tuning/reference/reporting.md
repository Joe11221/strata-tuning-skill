# Reporting standard

A report lists what ran so anyone can rerun it. Use this shape for doc sections, issue comments and benchmark
pull requests.

## Provenance (always)

- **Model:** repo, revision (commit sha), file names, sizes, full sha256 per file; which files were reused by hash
  match; any replaced tensors (names, source file and revision, sizes; a manifest path).
- **Conversion:** wrapper script and the tool invocations; precision changes with numbers (BF16 copies, re-encodes).
- **Engine:** Strata version, image tag or binary path, and the `sha256sum` of the engine binary the server ran; source commit and whether the build
  tree was clean; any patched server files (with hashes).
- **Profile:** the full engine command line as run (copy the "engine started" line from the engine log), profile
  settings (GPUs and their order, layer split if any, parallel slots, effort, vision), every env switch.
- **Hardware:** GPUs, driver and CUDA/ROCm version, CPU, RAM.
- **Environment:** what else was running on the host, outside traffic seen, and whether steps were idle-gated.

## Results

- Speed: decode (thinking off and on if it applies), draft acceptance if speculative, prefill at the prompt sizes you
  test, long-prompt prefill and decode; the baseline from
  the same session next to it; how many repeats; the noise band seen.
- Quality: pass@1 with CI, solved in ≥1 seed, per category, thinking tokens median/total, runaways (still passed),
  per-run wall time with concurrency noted; paired per-task wins/losses vs the baseline.
- Failures: errors with exact text, which runs, whether reruns fixed them.
- What was not measured.

## Rules

- Every flag as run, including ones that had no effect (say so and why they were passed).
- Which experiments to include is a choice. How a reported run is described is not: never alter it.
- Numbers only as measured; cite the results file or doc section.
- No API keys, tokens or passwords.
- Plain language; tables for numbers.
