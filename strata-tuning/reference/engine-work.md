# Engine work: when settings run out, and how a change gets deployed and upstream

Read this when a model is slower than its target after the levers in `levers.md` are tried, or when the engine
crashes or misbehaves.

## 1. First decide: settings or engine?

"Settings are exhausted" was wrong once already. A brief said flags were exhausted at about 103 tok/s. Most of the
gain to 134-137 tok/s then came from three opt-in switches nobody had tried (`--pipeline-windows 2`,
`STRATA_PW_WITH_BATCH=1`, `STRATA_PIPELINE_HIT_MIN=0`) and `STRATA_EXP_MODE=8`.

Before any engine change:

1. Measure where the time goes (`methodology.md` section 4).
2. List the engine's switches for that path. Many exist only as env switches and are not in `--help`:
   `git grep -n 'getenv("STRATA_' engine/src | grep -i <area>`. The per-card tables (`nv_defaults`) are a good list of
   switches someone has already found faster on one card.
3. Check whether upstream `main` already has a fix (fetch first; read the release notes and `git log -S`). Two of our
   fixes turned out to have upstream equivalents.
4. Change the engine only when the measurement points at code, or for a crash.

## 2. Branches on a fork

Work only on your fork (remote `origin`). Never push to `upstream`.

Naming that worked: `<topic>-<release>` for a change on the release you run (for example `-0227` for v0.2.27); the
same `<topic>` without a suffix for the port onto upstream `main`, which is what a PR uses. A measurement-only
experiment gets `<topic>-experiment`; once concluded, keep it as a tag (`exp/<topic>-<date>`) and delete the branch.

## 3. Building and deploying an engine change

### Build only the target you changed

A full image build can take about 35 minutes. For an engine fix, build one binary in a dev container instead:

- Source: a git worktree of the deployed release (release + patch).
- Container: a CUDA devel image, run `nice -n 19` so a serving engine is not starved.
- Recipe: a script file. CMake flags used:
  `-DCMAKE_CUDA_ARCHITECTURES="60-real;70-real;75-real;86-real;86-virtual"` (match your cards),
  `-DSTRATA_GEOMETRY=q4_lite` for the Qwen4-style GGUF engine (leave it out for the components engine),
  `-DCMAKE_BUILD_WITH_INSTALL_RPATH=ON '-DCMAKE_INSTALL_RPATH=$ORIGIN'`, target `strata` only.
- Put the build in a script file and run `docker exec <dev container> bash /work/<script>.sh`. Passing `$ORIGIN`
  through ssh, docker and bash on one command line swallowed an argument and broke the configure step.

### Image tags: one new tag per change, the old one kept

Each change gets a new tag built `FROM` the previous one, with only the changed file copied in. Example chain:

| Tag | Built from | Adds |
|---|---|---|
| `<stock>` | release source build | stock engines |
| `<stock>-vision-1` | the stock tag | server files for vision on the GGUF engine and an honest `/health` |
| `<stock>-vision-2` | `-vision-1` | the GGUF engine with a crash fix |
| `<stock>-vision-3` | `-vision-2` | the components engine with a prompt-buffer fix |

A typical Dockerfile is two lines:

```dockerfile
FROM <previous tag>
COPY --chmod=755 strata /opt/strata/q4gguf/strata
```

Rollback means putting the previous tag back on the selector line (back the selector up first). Do not delete an
older tag while any profile uses it. Keep Dockerfiles and binaries in a dev directory per tag.

### Always check which engine is actually running

Tags and profiles drift. Before every measurement you will report:

```sh
docker exec strata sha256sum /opt/strata/q4gguf/strata \
  /opt/strata/components/engine/<version>/strata
docker inspect -f '{{.Config.Image}}' strata
```

The GGUF engine is `/opt/strata/q4gguf/strata`; the Flash-Next models use the components engine. A benchmark chain
should stop by itself if the sha does not match.

## 4. Before/after checks for every engine change

Run all three. Keep the logs next to the results.

| Check | How | Pass condition |
|---|---|---|
| Speed | the 6-prompt sniff (thinking off, temperature 0, 400 tokens each) plus fresh 16K and 4K prompts, idle-gated, old and new image the same day | medians within the noise band (about ±5%); report median and mean |
| Same text at temperature 0 | 10 fixed prompts against a reference from the old image and against a second start of the old image | identical for every prompt that is identical between two starts of the old image |
| Concurrency soak | coding-bench jobs N at a time against the served slot count, then count in the engine log | 0 failed jobs, 0 timeouts, 1 engine start |

Notes from doing this:

- **Two starts of the unchanged engine are the baseline for "same text".** One resident model matched 10/10 between
  starts. A streaming MoE did not (5/10 after a plain restart) because the adaptive expert cache moves experts between
  GPU and CPU, which round differently; another quant managed 4/10. On those models greedy text cannot validate a
  change; use speed and the crash/soak checks.
- **Text can depend on what the server ran earlier in the session.** In one check the fixed image differed on one
  prompt in the full sequence, but run alone after a fresh start it matched the old image exactly, and the unpatched
  source rebuilt with the same toolchain matched too. Test both "fresh start, prompt alone" and "full sequence" before
  blaming a patch.
- **Reproduce before you fix.** One crash did not reproduce at 3 parallel × 25 tasks. It needed 4 parallel × 50 jobs,
  because a fourth request against 3 slots makes the server read prompts beside a decode.

## 5. Worked examples

### A doorbell crash under concurrency

- **Symptom:** a Q6_K quant under 3 concurrent requests logged `native ERR verify: timed out at layer 0; its GPU waits
  were released and the GPU finished` 24 times; after 3 engine stops in 10 minutes the server returned 503. The
  stock quant never showed it.
- **Cause (code and logs):** that quant lends stage-0 expert slots to prompt reading, so a doorbell graph runs the
  windows. The pipelined path never refreshed that state and always launched the zero-doorbell graph while the service
  loop waited for a doorbell. The stock quant never lends stage-0 slots (0 doorbell switches); the other switched 165
  times in the original log.
- **Fix:** the pipelined launch refreshes the state and launches the doorbell graph when needed, and the window in
  flight remembers which graph it runs (+35/-5 lines). Startup captures 64 graphs instead of 32.
- **Evidence:**

  | Run | Image | Jobs | Failed | Timeouts | Engine starts |
  |---|---|---:|---:|---:|---:|
  | 4 parallel, 25 tasks × 2 seeds | before | 50 | 17 | 6 | 3 |
  | same load | after | 50 | 0 | 0 | 1 |
  | soak: 3 parallel, 25 tasks × 3 seeds, 1,404.8 s | after | 75 | 0 | 0 | 1 |

  Speed, 6-prompt sniff: 142.1 / 143.7 (median / mean) before, 138.8 / 144.0 after; 16K prompt 4,317 vs 4,318.
- **Upstream:** a PR built for CUDA and HIP before asking for review.

### A fused-prefill buffer crash

- **Symptom:** one Flash-Next quant with default `STRATA_PF_FUSED=1` stopped with "the fused layout's MoE buffers are
  too small for layer 12's expert path at a chunk of 8192 tokens". `STRATA_PF_FUSED=0` avoided it.
- **Cause:** each card decides whether to shrink its prompt buffers, but the per-layer "runs fused" list was made once,
  on the first card, which cannot run Q5_0-down layers fused. The other cards shrank their buffers for all 48 layers,
  and layer 12 then ran the int8 path in buffers too small for it. An instrumented build confirmed it.
- **Fix:** each stage asks its own card (+18/-2 lines). Upstream fixed the same bug differently in a later release.
- **Evidence:** same-day, fixed engine 52K / 130K prompts 1,946 / 2,469 tok/s with no failures, decode 83.2; old engine
  with `PF_FUSED=0` 1,803 / 2,227, decode 83.7.
- **Not fixed:** the startup "prompt kernels" line still prints the first card's counts.

### Making mode 8 the default

q4_lite builds default to `STRATA_EXP_MODE=8` on sm_70, sm_75 and sm_86. Measured 103.7 → 117.3 tok/s with serial
windows, greedy text identical. Not deployed as an image (profiles set the env switch instead).

## 6. Writing it up for upstream

Follow the project's own `AGENTS.md` and contributing guide first. What we found worked:

1. **Draft first, post never without approval.** Write the exact title and body to a file, show the owner the exact
   text, and post only after they say so. This applies to PRs, issues, comments and edits of a PR body.
2. **Title area prefix** as the project requires (`[Engine]`, `[GUI]`, `[TUI]`, `[Benchmark]`, `[Docs]`, `[Other]`).
   A check fails a PR without one.
3. **Search first** (open and closed issues and PRs) and add to an existing thread when it covers the point.
4. **One problem per PR.** Body sections: Problem and result / Related discussion / Approach / Validation (passed,
   failed and not run, kept apart) / Limits.
5. **Build every backend the change touches** (CUDA and HIP for shared engine files). Run the project's whole check,
   not one folder, and report each step's result, including any that fail on upstream code.
6. **Disclose tooling per the project's policy** and keep generated-by notes out of PR text if it asks you to.
7. **Numbers only as measured,** each with the hardware and the exact flags. Mark anything from reading code as
   unconfirmed static analysis.
8. **GitHub renders single newlines in PR bodies and comments as line breaks.** Join wrapped lines before posting.
9. **Provenance for benchmarks:** say which image and engine sha each row ran, which files changed and how, and drop
   rows you cannot source. In one case a benchmark row was dropped because the "fine-tune" files were really another
   publisher's abliterated build under the first publisher's file names (144 of 1,224 tensors differed). Hash every
   model file against its publisher before reporting it.

Fork PR notes that are not your fault: some repos' intake workflows fail on every fork PR when `pull_request_target`
is restricted, and checks may show `action_required` until a maintainer approves workflow runs from your fork.
