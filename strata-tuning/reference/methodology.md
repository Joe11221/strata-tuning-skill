# Methodology: targets, tests, finding the bottleneck

## The example machine

Several files quote results from one machine. They are examples, not expectations.

- Four mixed NVIDIA cards in a layer split: RTX 2080 Ti (sm_75), two RTX 3060 (sm_86), and a Tesla V100 (sm_70) as the
  last stage. Each card was on PCIe Gen3 x8. 10-core Xeon, Strata 0.2.27.
- **Qwen4-35B-A3B Q6_K_XL:** an MoE with every expert resident in VRAM and an MTP drafter.
- **Flash-Next IQ3_S:** an MoE with about half its experts in VRAM, the rest computed on the CPU.

## 1. Targets

Set a number with its conditions before tuning: slots served, context size, thinking on or off, single request vs
concurrent, where the image reader sits. Raise the target once you meet it.

Example progression on the example machine (Qwen4-35B-A3B):

| Target | Outcome |
|---|---|
| ≥95-100 tok/s decode, ≥2,500 tok/s 16K prefill, single request, settings only | ~103 / ~3,030 after card order and split |
| 115-120 decode, keep prefill | 133-137 after engine switches |
| 150-160 decode, ≥4,000 prefill | prefill met; decode stopped at ~141 |

**Is the target reachable?** If the busiest GPU already runs near its memory bandwidth, or each candidate trades
decode against prefill, more settings won't get you there. Say so with the per-stage numbers. Before building
anything, estimate its payoff from counters (section 4.5). A change predicted to gain about 2% rarely pays.

## 2. Tests

Build these around the server's OpenAI-compatible API. Pick the ones that match your goal.

| Test | What it gives | When |
|---|---|---|
| Short sniff | Decode speed over a few ~400-token outputs at temperature 0, draft acceptance if speculative, one fresh mid-size prompt for prefill | Every candidate, more than once |
| Thinking decode | Decode with reasoning on, at the effort your users run | Reasoning models |
| Long prompts | Prefill and decode after long contexts (for example 60K, 120K+) | On the winner; before changing context or KV placement |
| Concurrency | Total and per-request speed at 1 and at N requests, with N no higher than the slot count | When throughput matters or slot settings change |
| Images | Time to first token and correctness | Vision models; when the image reader moves |
| Sampling probe | Which sampling parameters the server honours | New server build or model family |
| Quality | Pass rate with a confidence interval on tasks like your users' tasks, several seeds, paired per-task against the current model | Before serving a model |
| Strata's own benchmark | `strata bench run` | Results you will compare with others |

## 3. Keeping the numbers honest

| Risk | What to do |
|---|---|
| Cached prompts or images | Strata caches prompts and images (a repeat came back in 0.1 s). Put a nonce in every prompt and use unseen images. |
| Other traffic | On a shared server, check the activity endpoint before each step (nothing in flight, no recent requests) and redo any step that overlapped other requests. |
| Two of your own runs at once | Run one chain script and wait on PIDs or lock files, not `pgrep -f`. Overlapping runs show up as missing drafts and flat decode. |
| Run-to-run noise | Measure your own noise band: repeat one config several times. On the example machine decode varied about ±5% (132.8-150.3 tok/s in one config). Report median and mean, and repeat any candidate within the noise of the alternative. |
| Stale baseline | Measure the baseline in the same session as the candidate. |
| A change that alters output | Compare fixed greedy prompts against a reference and against a second start of the unchanged build. That second start is your noise floor (see `engine-work.md`). |
| A single-request gain that costs throughput | If anyone sends concurrent requests, run N at once too. One change on the example machine gained single-request speed but cost 9% total throughput. |
| Overfitting to the benchmark | Use short tests while searching and run the full suites only on the final candidate. |
| Concurrency above the slot count | Extra requests queue or get 503s and distort the result. |
| Runaway thinking | Cap `max_tokens` and count runs that hit the cap. |
| Mismatched settings | Keep effort, temperature, top_p/top_k, `max_tokens`, seeds and concurrency the same on both sides, or say what differed. |
| The wrong binary | Hash the engine binary in the running server before you report (`engine-work.md`). |

## 4. Finding the bottleneck

Classify the bottleneck first: the right lever depends on it, and a lever aimed at the wrong one does nothing.

| Bottleneck | Signs | Lever family |
|---|---|---|
| Expert misses (streaming MoE) | Expert-cache hit rate below ~98%, CPU expert work each window, prompt stages waiting on copies | Free VRAM for experts, CPU worker count, bigger prefill chunks |
| Stages taking turns (layer split) | Each GPU busy only a fraction of the time, stages running one after another | Pipeline windows, layer split, card order |
| Kernels (everything resident, single GPU or split) | A GPU near its memory bandwidth, kernel time dominating | Kernel mode switches, per-card tables, engine work |
| Drafter | Low acceptance, or long draft time per window | Draft length, draft vocabulary, drafter placement |
| Bus (PCIe) | Wait copy near the bytes/bandwidth estimate, cards near link bandwidth in `nvidia-smi dmon`, large gaps between stages | Link checks (4.6), more VRAM, bigger chunks, fewer stages |
| Prompt chunking | Prefill far below decode-equivalent throughput, pipeline fill/drain visible per chunk | Chunk size, split balance |

### 4.1 Read the start log

- **Experts:** lines like `expert cache ... N of its M profiled pairs` and the decode hit rate. Resident means every
  pair fits; streaming means it does not.
- **CPU:** sample per-core use during decode. Strata's pool workers spin while waiting, so 100% CPU does not mean CPU-bound.
- **PCIe:** the engine's bandwidth probe per card (`grep 'PCIe probe'`). See 4.6 for what to do with it.
- **VRAM:** check per-card use and whether the prompt path "allocates its own buffers" or "borrows N slots". Borrowing
  can slow prefill.

### 4.2 Decode window timing (`STRATA_DECODE_TIMING=1`)

Prints per-window verify and draft time and tokens per window. Example: 20.9 ms a window (verify 18.4, draft 2.2) for
2.16 tokens.

### 4.3 Per-GPU busy time

Profile the server with your vendor's system profiler (Nsight Systems on NVIDIA, `rocprofv3` or similar on AMD),
send a request inside the capture window, and sum kernel time per device. For NVIDIA:

```sh
nsys profile -t cuda --cuda-graph-trace=node --delay 75 --duration 12 -f true -o <out> \
  strata serve --profile <profile>.json --output jsonl
```

On the example machine's split, each GPU was busy only 19-25% of the time because the stages ran in turn. That
pointed to pipeline windows, which overlap windows across GPUs. On a single GPU or a balanced split the picture will
differ.

`STRATA_VERIFY_PROFILE` crashed and Nsight Compute stalled the engine on that split. Test both on yours before
relying on them.

### 4.4 Prompt timing per stage (`STRATA_PREFILL_TIMING=1`)

Prints each chunk's time on each stage. Use it to see whether time goes to compute, pipeline fill and drain (helped
by smaller chunks and a lighter first stage), or waiting on expert copies (helped by bigger chunks).

### 4.5 Predicting a change's payoff

Before building something, look for counters that predict its gain. Example: a fork-only switch,
`STRATA_PIPELINE_DEPTH3_STATS=1`, predicted that a third pipeline window would gain about 2%. It was built anyway and
gained nothing.

### 4.6 PCIe: link, copies and hand-off

PCIe costs time in three places. Measure each one separately: a fast link can still lose time in hand-off, and a
slow link may not matter at all.

| Where | When it matters | What crosses the bus |
|---|---|---|
| Expert copies | streaming MoE, mostly during prefill | expert weights, host to device |
| Stage hand-off | layer split | activations between stages, every window |
| KV in pinned RAM | `--kv-resident` with long contexts | K/V beyond the resident cells |

#### Step 1: check that the link is what you think it is

Slots often run slower than their label: a x16 slot wired x8, a card that trained at a lower generation, a riser.
Read the negotiated link while the card is busy, because many cards drop the link speed when idle.

```sh
nvidia-smi --query-gpu=index,name,pcie.link.gen.current,pcie.link.gen.max,pcie.link.width.current,pcie.link.width.max --format=csv
nvidia-smi topo -m             # which cards share a switch or CPU socket
sudo lspci -vv -s <bus id> | grep -E 'LnkCap|LnkSta'   # LnkSta "downgraded" = trained below capability
dmesg | grep -iE 'aer|pcie bus error'                  # corrected errors can cut throughput
```

On AMD, `amd-smi` or `rocm-smi` and `lspci` give the same information.

#### Step 2: measure bandwidth, then compare it with the engine's figure

- **Strata's probe.** At start the engine prints a host-to-device figure per card and a `pcie_frac` it derives from it:
  `layer split: CUDA1 PCIe probe 6.3 GB/s ... -> pcie_frac 0.17`. On the example machine every card read 6.2-6.7 GB/s
  (Gen3 x8) and `pcie_frac` fell from its default of 0.55 to 0.17-0.18.
- **An independent test.** Run a standalone bandwidth test with the server stopped: NVIDIA's `nvbandwidth`, or
  `bandwidthTest` from the CUDA samples; on AMD, `rocm_bandwidth_test`. Test pinned host memory in both directions,
  one card at a time and then all cards at once.
- **Expected values.** Usable pinned throughput is roughly 80-85% of the line rate: about 6.5 GB/s for Gen3 x8,
  13 GB/s for Gen3 x16 or Gen4 x8, and 26 GB/s for Gen4 x16. If you get much less, go back to step 1.
- **All cards at once.** If the per-card figure drops when every card transfers together, the cards share an uplink
  (a PCIe switch, a chipset link or one CPU root port). Streaming MoE prefill moves experts on every stage at once, so
  the shared figure is the one that counts.

#### Step 3: watch live traffic during a request

```sh
nvidia-smi dmon -s t -d 1      # per-card PCIe rx/tx in MB/s, once a second
```

Run it during a decode and during a long prompt. A card sitting near its measured bandwidth while kernels are idle is
bus-bound. Near-zero traffic during decode means the bus is not your decode bottleneck.

#### Step 4: expert copies (streaming MoE)

- **Prefill.** `STRATA_PREFILL_TIMING=1` splits each stage's chunk time into compute and "wait copy". On the example
  machine's streaming MoE, wait copy was about 50% of prompt time, with about 6 GB of experts moved per stage per
  chunk.
- **Check the arithmetic.** Bytes moved divided by measured bandwidth should roughly match the wait time: 6 GB at
  6.3 GB/s is about 0.95 s per stage per chunk. If the wait is much longer than that, the copies are not running at
  link speed: look for a shared uplink, pageable memory, or copies serialized behind compute. If it matches, only a
  faster link, more VRAM for experts, or bigger chunks (fewer copies per token) will help.
- **Decode.** The example engine computed missed experts on the CPU instead of copying them. So decode misses showed
  up as CPU expert work per window (about 70 a window), not as bus traffic. Confirm which path your version takes
  with step 3 before buying a faster link for decode.

#### Step 5: stage hand-off (layer split)

On the example machine, stages passed activations through mapped pinned host memory, about 40 KB per row. Reading the
code suggested about 20-40 µs per boundary plus 9 host syncs per window, about 0.5-1.5 ms in all. That figure was
never timed. To time it:

1. Capture a decode with the system profiler (section 4.3). Include memory operations and the OS runtime trace if
   your profiler supports them (`nsys profile -t cuda,osrt ...`).
2. In the timeline, take one decode window. For each stage boundary, measure the gap from the last kernel on stage
   *k* to the first kernel on stage *k+1*. That gap is the hand-off, including any sync the host waits on.
3. Add the gaps for a window and compare the total with the window time from `STRATA_DECODE_TIMING=1`. Repeat over
   several windows.
4. Get per-transfer totals with `nsys stats --report cuda_gpu_mem_time_sum <report>` (older versions call the report
   `gpumemtimesum` or `cudamemcpysum`).

On the example machine, the cards running in turn cost far more than the hand-off, which is why pipeline windows
helped. If the hand-off is a large share of the window, as it can be on a slow link or with many stages, fewer
stages or P2P could help. P2P made little difference on the example machine, where hand-offs were small.

#### Step 6: KV in pinned RAM

With `--kv-resident`, attention reads K/V cells beyond the resident count over the bus. Compare decode at a short and
a long context with the setting on and off (the long-prompt test in section 2), and watch step 3's traffic during the
long-context decode. On the example machine's streaming MoE, decode after a 60K prompt rose from 73-77 to 94.5 tok/s
with it on, because the freed VRAM held more experts. A model with nothing to gain from freed VRAM only pays the bus
cost.

## 5. Reproducing a measurement

| Measurement | How | Output |
|---|---|---|
| Window timing | `STRATA_DECODE_TIMING=1` in the profile env | engine log |
| Prompt stage timing | `STRATA_PREFILL_TIMING=1` | engine log |
| Per-GPU busy time | system profiler, then per-device kernel totals | profiler report |
| PCIe link and bandwidth | `nvidia-smi --query-gpu=pcie...`, `lspci -vv`, `nvbandwidth`, engine `PCIe probe` line | stdout, engine log |
| PCIe traffic live | `nvidia-smi dmon -s t` | stdout |
| Expert copy wait | `STRATA_PREFILL_TIMING=1` (wait copy) | engine log |
| Stage hand-off | profiler timeline gaps between stages, `nsys stats` memory reports | profiler report |
| Speed | your sniff script | results file |
| Same output | fixed greedy prompts | per-label results |
| Stability | N parallel jobs × many tasks at the slot count | results and engine log |

Switch names are from Strata 0.2.27. Check `git grep 'getenv("STRATA_'` in your version.
