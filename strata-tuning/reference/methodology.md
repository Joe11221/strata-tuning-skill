# Methodology: targets, tests, finding the bottleneck

Numbers are from the reference box: RTX 2080 Ti (sm_75), two RTX 3060 (sm_86) and a Tesla V100 (sm_70) as the last
stage, each on PCIe Gen3 x8, a 10-core Xeon, Strata 0.2.27. "Qwen4" = a 35B-A3B MoE at Q6_K (every expert in VRAM).
"Hui" = a Flash-Next IQ3_S MoE (about half the experts in VRAM, the rest on CPU).

## 1. Targets

Set a number before tuning, in the owner's words, with the conditions. The Qwen4 history:

| Step | Target | Outcome |
|---|---|---|
| Flags only | "≥95-100 tok/s decode and ≥2,500 tok/s prefill on a 16K prompt, single request, 4 slots served"; stretch to 115, then 130 if upside remains | ~103 / ~3,030 with the fastest card last |
| Engine switches | 115-120 decode, keep 16K ≥2,500 | 133-137 decode, 16K about 3,060 |
| After that | 150-160 decode and ≥4,000 16K prefill | prefill met (4,308-4,334); decode stopped at ~141 |

Conditions matter as much as the number: slots served, context size, thinking on or off, image reader placement.

**Judging whether a target is reachable.** After the third round the 3060 stages already ran at about 75% of their
memory bandwidth, and a different split decoded about 3% faster but dropped 16K prefill to 3,600. So 150-160 needed
kernel work on the slowest stage or a better drafter, not flags. When a target is out of reach, say so with per-stage
numbers instead of turning more knobs. A lever whose counters predict under 5% (see 4.6) is not worth building.

## 2. Tests

| Test | What it gives | When |
|---|---|---|
| Sniff | 2 decode runs (~400 tokens, temperature 0, thinking off), draft acceptance, one fresh ~16K prompt | Every candidate; run twice |
| Thinking decode | decode with effort high | When users live at high effort |
| Long prompts | prefill and decode after 60K / 120K / 200K+ | On the winner; before changing context or `--kv-resident` |
| Concurrency | 1 vs N at once, mixed read/write | When slots or concurrency settings change |
| Images | time to first token, correctness | Image reader moves, new model |
| Sampling probe | which sampling params the server honours | New server image or family |
| Thinking length | thinking tokens, wall time, correctness on ~13 prompts | Fine-tunes that change thinking |
| Coding quality | a ~25-task subset, 3 seeds, pass@1 with CI, paired per-task comparison, runaways | Any model you might serve |
| Standard | Strata's own `strata bench run --url <server>` protocol | Benchmark reports for upstream |

Write the scripts you need around the server's OpenAI-compatible API; the shape matters more than the language.

## 3. Keeping the numbers honest

| Risk | What to do |
|---|---|
| Cached prompts or images | Every prompt carries a timestamp nonce; image tests use never-seen images. A repeat came back in 0.1 s. |
| Someone else using the server | Idle-gate each step: `/v1/status` shows `in_flight == 0` and no request in the last 60-120 s. Redo the step if the request counter grew by more than your own requests. Outside traffic caused a 25 tok/s outlier once. |
| Two test runners at once | Happened three times (a waiter matched its own command line in `pgrep`). Clashing runs show as no drafting and decode stuck near 80 tok/s. Discard them and rerun. Use one chain script and wait on PIDs. |
| Run-to-run noise | Decode varies about ±5 tok/s (132.8-150.3 within one config). Six prompts of 400 tokens per run, median and mean both reported, repeats for anything within 5% of the alternative. Keep a change only if it beats the noise (≥5% decode with no prefill loss; for quality, the paired difference must clear its CI). |
| Stale baseline | Rerun the baseline next to the candidate the same day. |
| A change that alters output | Compare 10 fixed greedy prompts to a reference **and** to a second start of the unchanged engine (the noise floor). Window-size changes (pipeline, `--spec`, draft vocab, split) change near-tie words but are repeatable start to start; read the differing answers. A change that rewrites most text was rejected. |
| Single-request gain that costs concurrency | Always run N at once too. One round cost 9% aggregate (262.7 → 239.9 tok/s) and was reported as the one cost. |
| Benchmark overfitting | Run the full suites once, on the final candidate only; use sniffs for everything else. |
| Concurrency above slot count | 3 slots means at most 3 in flight. A half-resident MoE is fastest one at a time (70 tok/s alone vs ~52 total at 4). |
| Thinking runaways | Cap `max_tokens`; count runs that hit it and whether they still passed. |
| Different settings on each side | Effort, temperature, top_p/top_k, `max_tokens`, seeds, concurrency must match. If they differ, say so and rerun if it matters. |
| The wrong binary | `sha256sum` the engine inside the running container before reporting (see `engine-work.md`). |

## 4. Finding the bottleneck

### 4.1 Read the start log

- **Experts resident?** `expert cache ... N of its M profiled pairs`, `decode expert cache hit rate`. Qwen4: every
  pair resident (10,240 of 10,240) so caching never limited it. Hui: about half (12,202 of 24,576), about 5% of
  lookups missing, about 70 CPU expert computations per window. Not resident means VRAM-bound; resident means
  latency/compute. So kernel switches moved Hui under 3%, while levers that free VRAM for experts moved it 10-40%.
- **CPU:** per-core sample during decode (`top -1`, `mpstat`). Pool workers spin at 100% while waiting, which looks
  CPU-bound but isn't; a fully resident model leaves the pool idle.
- **PCIe:** the engine probes each card's host-to-device bandwidth: `grep 'PCIe probe' <engine log>`. Gen3 x8 measured
  6.2-6.7 GB/s and `pcie_frac` fell from the default 0.55 to 0.17-0.18. Stage hand-off goes through mapped pinned host
  memory, about 40 KB per row, an estimated 0.5-1.5 ms a window (from reading the code, not timed). Not the bottleneck.
- **VRAM per card:** `nvidia-smi --query-compute-apps`; the prompt path either "allocates its own buffers" or "borrows
  N slots" (borrowing cost 14% prefill when the image reader shared a card).

### 4.2 Decode window timing (`STRATA_DECODE_TIMING=1`)

Add the env switch to a copy of the profile and read the engine log: per-window verify and draft time, and tokens per
window. Qwen4 at the start: **20.9 ms a window (verify 18.4, draft 2.2) for 2.16 tokens.** With
`--pipeline-windows 2` the first sign was 15.8-17.5 ms a window at 1.85 tokens.

### 4.3 Per-card busy time (nsys)

Nsight Systems inside the image, attached to the server start, graph nodes traced:

```sh
nsys profile -t cuda --cuda-graph-trace=node --delay 75 --duration 12 -f true -o /data/nsys/<out> \
  /opt/strata/terminal/bin/strata serve --profile /config/<profile>.json --output jsonl
```

Send a decode request inside the capture window (after the delay), then sum kernel time per device. For Qwen4 with
serial windows:

- The four stages ran **one after another**, so each card was busy **19-25%** of the time. GPU time per window:
  2080 Ti 4.4 ms, each 3060 5.1 ms, V100 5.8 ms (it also runs the head and the drafter).
- Inside a stage about 45% was routed experts and 25% dense Q8_0 projections. The expert down projection took as long
  as gate/up while reading half the bytes, which pointed at the kernel layout (expert mode 8).
- 19-25% busy is what led to pipeline windows: when every card idles three quarters of the time, overlapping
  consecutive windows is worth more than any single-kernel speed-up. After mode 8 and pipelining, the V100 was the
  busiest card at 46%.

Tools that did not work on this split: `STRATA_VERIFY_PROFILE` crashed the engine, and Nsight Compute stalled it (it
also needs root, and the Strata CLI refuses a runtime directory it does not own). Per-kernel numbers came from nsys.

### 4.4 Prompt reading per stage (`STRATA_PREFILL_TIMING=1`)

Prints each chunk's time on each stage. Qwen4: a 4,096-token chunk took about 650 ms on each of the first three
cards and about 390 ms on the V100. A 16K prompt was four chunks over four stages, so most of its time went on
filling and draining the pipeline; a 4K prompt (one chunk) ran the cards one after another. That pointed at smaller
chunks and a lighter first stage (it also reads the embeddings and the per-layer table): 3,044 → 4,334.

Hui: about 50% of each stage's prompt time was "wait copy", streaming missing experts over PCIe (about 6 GB per stage
per chunk), so the opposite fix applied: fewer, bigger chunks.

### 4.5 Pipeline depth counters (`STRATA_PIPELINE_DEPTH3_STATS=1`)

A fork-only switch that scores, without changing tokens, whether the drafter's guess for the window after the
speculative one would have been on the path. Two starts, 4,765 windows: a third window would have been behind 4.5% of
windows, about 2% of decode at best. A third window was built anyway and gave 0% to slightly negative. **Trust the
counters.** Accounting worth knowing: a correct guess makes the next window cost about 7-8 ms instead of about 16 ms,
but only 24-39% of guesses were right.

### 4.6 Reproducing a measurement

| Measurement | Switch or command | Output |
|---|---|---|
| Window timing | `STRATA_DECODE_TIMING=1` in the profile env | engine log |
| Prompt stage timing | `STRATA_PREFILL_TIMING=1` | engine log |
| Per-card busy time | the nsys command above, then `nsys stats` per device | `.nsys-rep` |
| PCIe link | read the start lines | engine log |
| Speed sniff | your sniff script against the server URL (some models need `--effort none`) | jsonl |
| Greedy check | 10 fixed prompts at temperature 0 | json per label |
| Soak | N parallel jobs × many tasks against the served slot count | batch json and the engine log |

### 4.7 Not measured on the reference box

Per-kernel timings with Nsight Compute, the hand-off cost (estimated from code), two-stage NVIDIA splits with pipeline
windows, and anything on upstream newer than the check date.
