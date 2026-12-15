# Levers

Levers are grouped by the bottleneck they address (see `methodology.md` section 4). For each one:

- **Applies when** names the setups where it can matter.
- **Test** says how to tell whether it helped.
- **Example** gives the result on the example machine described in `methodology.md`. Your result can be larger,
  smaller or the opposite.

"Kind" says whether a lever is a command-line flag, an env switch in the profile's `env`, a file, or a fork build.
Flag and switch names are from Strata 0.2.27; check them against your version.

## Quick index

| Lever | Kind | Bottleneck | Applies when |
|---|---|---|---|
| Card order | profile `gpu` list | stages, drafter | layer split over cards that differ |
| Layer split | profile | stages, prefill | layer split |
| Quant choice | model file | all | always |
| Slots and context size | flags | VRAM | always |
| Pipeline windows | flag + env | stages | layer split with speculative decoding |
| Expert kernel mode | env | kernels | MoE |
| Per-card tables | engine | kernels | cards of mixed compute capability |
| Draft length, draft vocabulary, drafter placement | flag, file | drafter | speculative decoding |
| Prefill chunk size | flag | prefill | always; direction depends on resident vs streaming |
| KV in pinned RAM | flag | expert misses, VRAM | streaming MoE, or long contexts |
| CPU worker count | flag | expert misses | streaming MoE |
| Image reader placement | profile | prefill, VRAM | vision models with a spare card |
| Conversation cache | flag | re-reading prompts | multi-turn clients |

## Layout: card order, layer split, slots

### Card order

The profile's `gpu` list sets which card runs which stage. The last stage also runs the output head and, with
speculative decoding, the drafter. So the last card does more work per window than the others.

- **Applies when:** a layer split over cards that differ in speed, VRAM or link width.
- **What to try:** every order that is practical, starting with the card that has the most headroom (speed and spare
  VRAM) last. The best order depends on per-stage load, which also depends on the split, so re-tune the split for each
  order you try.
- **Test:** short sniff and a 16K prompt for each order, split re-tuned.
- **Example:** with one V100 among slower cards, V100 last gave 102.7 decode and V100 first 90.5. After a later
  hardware change (two 3060s and two V100s) the best order and split both changed. "Fastest last" was a good first guess on that
  machine, not a rule. A card that is faster but has less VRAM, a slower link, or other work on it can lose.

### Layer split

- **Applies when:** a layer split.
- **What to try:** set it by hand. Balance per-stage time, not layer count: the first stage also reads embeddings, the
  last runs the head and drafter. Move one or two layers at a time and measure decode and prefill together, since
  they can move in opposite directions.
- **Example:** auto split collapsed prefill (1,470 vs 3,021 tok/s on 16K). Two hand splits gave 145-149 decode with
  ~3,600 prefill against ~141 decode with ~4,300 prefill. The choice depends on your goal.

### Quant choice

- **Applies when:** always. Measure both speed and quality.
- **Example:** for one 35B MoE, Q8 was slower than Q6_K_XL (95.9 vs 102.7), and an IQ3 quant gave +12-15% decode but
  -18% prefill. A smaller quant can also make a streaming model resident, which changes which levers matter.

### Slots and context size

- **Applies when:** always. VRAM spent on KV for more slots or longer context is VRAM not spent on experts or buffers.
- **Test:** the speeds you care about at the slot count and context you will serve.
- **Example:** 3 slots of 363K cost nothing measurable against 4 of 327K. Raising context to 512K cost 24% prefill
  and 1M cost 46%.

## Stages taking turns (layer split)

### Pipeline windows

Starts the next decode window on the first cards while the last card still verifies the current one.

- **Applies when:** a layer split with speculative decoding where GPUs sit idle waiting on each other. On a single
  GPU it has nothing to overlap. At 0.2.27 it was opt-in on NVIDIA and on by default on some AMD cards.
- **Settings:** `--pipeline-windows 2`; `STRATA_PW_WITH_BATCH=1` if you use `--parallel`/`--batch`, or batch windows
  run without the pipeline; `STRATA_PIPELINE_HIT_MIN=0` launches every guess instead of gating them. Whether the gate
  helps depends on how much a wrong guess costs on your split. Measure both.
- **Test:** sniff three times, greedy check (window changes alter near-tie words but should repeat start to start),
  and N at once if throughput matters. Only a request decoding alone is pipelined.
- **Example:** resident MoE 99.7 → 113.6 (133-137 with the kernel mode below). Streaming MoE 62.5 → 69.8.
  Concurrent throughput was unchanged.
- **Three windows** (fork build): counters predicted ~2% gain; measured 0% or worse.

## Kernels

### Expert kernel mode (`STRATA_EXP_MODE`)

Selects the layout of the routed-expert kernels.

- **Applies when:** MoE, when GPU kernel time is a large part of each window. A streaming MoE spends its time on
  misses, so it gains little.
- **Test:** sniff, greedy check (should be identical).
- **Example:** mode 8 took the resident MoE from 101 to 115 serial, with identical text. The streaming MoE gained
  under 3%.

### Per-card tables

Strata ships per-card default switches (`nv_defaults`). At 0.2.27 the engine applied them only when every visible card
had the same compute capability.

- **Applies when:** mixed cards. Your cards may run without their tuned defaults. Read the table for each card and try
  its switches by hand.
- **Example:** mode 8 was in one card's table but never applied on the mixed split until it was set by hand.

### Smaller switches (example machine)

| Switch | Result |
|---|---|
| `STRATA_ARGMAX_ROWS_SM70=1` | exact, neutral (Volta only) |
| `STRATA_QFUSE=1` | changed the text; rejected |
| `STRATA_GU_NT512=1` | 132.7 vs 135.4; rejected |
| `STRATA_PIPELINE_LAZY_CHAIN=1` | no gain |
| `STRATA_SPLIT_OVERLAP=1` | small gain serial, ignored with pipeline windows |

## Drafter (speculative decoding)

- **Draft length (`--spec`).** Applies with any drafter. Shorter drafts are accepted whole more often, and under
  pipeline windows that makes the next guess right more often. Example: the resident MoE was best at 2, the streaming one at
  3. Sweep it.
- **`--spec-min-p`.** Example: 0.5 best; 0.3 worse; 0.6-0.7 within noise.
- **Draft vocabulary.** A `draft_vocab.bin` in the drafter folder limits the drafter's output head to a token list.
  Applies when your traffic is mostly in the languages the list covers. Example: an English-and-code list (40,525
  rows) gave 137.5 vs ~132. Text in other scripts gets almost no drafts with it. Strata has tools to build lists for
  other languages.
- **Drafter placement.** Example: moving the drafter off the last card to the first cost 8-14 tok/s. It also took
  VRAM from that card.
- **Drafter quantization (`--mtp-q4`).** Example: within noise and it changed the text; not kept.

## Prompt reading (prefill)

- **`--prefill` (chunk size).** Applies to resident models where prefill is compute-bound across stages: smaller
  chunks overlap better. Example: 4096 → 1536 with a rebalanced split took 16K prefill from 3,044 to 4,334, with
  decode about -3%.
- **`--prefill-pipe`.** Applies to streaming models, where stages wait on expert copies: bigger chunks amortize the
  copies. Example: 6144 → 12288 took 16K prefill from 979 to 1,145.
- **Fused prompt kernels (`STRATA_PF_FUSED`).** On one mixed split, 0.2.27 failed with "fused layout's MoE buffers
  are too small". `STRATA_PF_FUSED=0` works around it; a later release fixed it.

## Expert misses and VRAM (streaming MoE)

### KV in pinned RAM (`--kv-resident N`)

Keeps the first N K/V cells per layer in VRAM and the rest in pinned host RAM.

- **Applies when:** a streaming MoE (freed VRAM becomes expert cache), or contexts too long for VRAM. On a fully
  resident model it only moves KV.
- **Cost:** pinned RAM per slot, and possible long-context decode loss. Test both.
- **Example (streaming MoE, N=20480):** expert slots +41%, decode 74.5 → 84.2, thinking decode 68.5 → 93.3, 16K
  prefill +11%, 60K hit rate 92% → 97.6%. N=40960 was worse.

### CPU workers (`--pool-workers`, `--host-core`)

- **Applies when:** a streaming MoE, where the CPU computes missed experts.
- **Example:** on a 10-core CPU, 9 workers beat 10 (74.5 → 82.7) because 10 left one unpinned. Hyperthread counts
  (14-19) did not help. The 0.2.27 default is physical cores minus one, so check before overriding it.

## Other

- **Image reader placement.** On a spare card, first-token time for a large image dropped from 9.6 s to 1.9 s. On a
  card that also serves prompts it cost 14% prefill.
- **Conversation cache (`--conversation-cache-slots`).** Keeps parked conversations so they aren't re-read. At 0.2.27,
  with `--batch` plus a drafter and no `--batch-mtp`, some evictions were not parked, and `--batch-mtp` was refused on a
  layer split. Count "not parked" lines in your log.
- **CPU governor `performance`.** No measurable change on the example machine. Cores already ran at full clock.
- **Thinking effort.** Higher effort gave no measurable quality gain there and ~6% more thinking. Measure on your tasks.
- **Fine-tunes that shorten thinking.** One LoRA cut thinking 55% and coding pass rate 12-15 points. Test quality, not
  only speed.

## Tried with no gain on the example machine

Upstream `main` at the time (same as the release), 1 vs 4 slots for a single request (same), `STRATA_VERIFY_PROFILE`
(crashed on that split). On the streaming MoE: mode 8, `--spec 2`, the English draft vocab and other splits were all
within noise. Each could still help elsewhere.

## Hardware

Measure the bus first (`methodology.md` section 4.6): check the negotiated link, the shared-uplink bandwidth, the copy
wait against the bytes moved, and the hand-off gaps. Then decide whether a hardware change would help.

For a streaming MoE, more VRAM raises the expert hit rate and outweighs most settings. Wider PCIe links matter while
experts miss and little once they are resident. P2P mattered little with a layer split, since stages pass small
activations.
