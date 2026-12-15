# Levers: what each does and what it measured

Kind says whether it is a command-line flag, an env switch in the profile's `env`, a file, or a fork build. All
numbers are single-request decode in tok/s and prompt reading in tok/s from a short sniff, thinking off, temperature 0,
on the reference box (see `methodology.md`). They show the size of effect, not what your hardware will do. Re-measure
each lever on your own box.

"Qwen4" = a 35B-A3B MoE at Q6_K_XL, every expert in VRAM. "Hui" = a Flash-Next IQ3_S MoE, about half the experts in
VRAM.

## Summary

Work through these in roughly this order.

| Lever | Kind | Qwen4 effect | Hui effect | Keep? |
|---|---|---|---|---|
| Card set and order (fastest card last) | profile `gpu` | 77.5 → 102.7 decode, 16K prefill 2,091 → 3,030; fastest first was worse (90.5) | n/a | yes |
| Hand-set layer split | profile `layer_split` | auto split collapsed prefill (1,470 vs 3,021) | same | yes, re-tune per model |
| Quant choice | file | Q8 slower (95.9); IQ3 +12-15% decode, -18% prefill | n/a | Q6_K_XL for Qwen4 |
| Slots / context | flags | 4 × 327,680 → 3 × 371,712 free up to 363K; 512K -24% and 1M -46% 16K prefill | 3 × 262,144 | 3 slots |
| `--pipeline-windows 2` + `STRATA_PW_WITH_BATCH=1` + `STRATA_PIPELINE_HIT_MIN=0` | flag + env | 99.7 → 113.6; with mode 8, 133-137 | 62.5 → 69.8 | yes |
| `STRATA_EXP_MODE=8` | env | serial 101.2 → 115.0, text identical | about 0 (miss-bound) | yes |
| `--prefill 1536` + split `9,19,28` | flag | 16K 3,044 → 4,334; 4K 1,433 → 2,545; decode about -3% | n/a | yes (resident MoE) |
| `--prefill-pipe 12288` | flag | not used | 16K 979 → 1,145 | yes (streaming MoE) |
| English draft head (`draft_vocab_en.bin`) | file in drafter folder | 130.8-133.4 → 137.5 | noise | yes for English/code |
| `--spec 2` (with the pipeline) | flag | 137.5 → 144.1 | `--spec 3` best (~75 vs 69.2 at 4) | Qwen4 2, Hui 3 |
| `--kv-resident 20480` | flag | needed for context | expert slots +41%, decode 74.5 → 84.2, thinking 68.5 → 93.3, 16K +11% | yes |
| `--pool-workers` = physical cores − 1 | flag | not tested (pool idle) | 74.5 → 82.7 (+10-20%) | yes for streaming MoE |
| Image reader on a spare card | profile | 9.6 s → 1.9 s first token; on a shared card cost 14% prefill | n/a | spare card only |
| `STRATA_ARGMAX_ROWS_SM70=1` | env | exact, neutral | not measured | harmless |
| `STRATA_PIPED_CONCURRENT=1` | env | not A/B tested | not A/B tested | in the profiles |
| CPU governor `performance` | OS | no measurable change (cores already at 3.4-3.8 GHz) | | owner's call |
| Effort high vs xhigh | request | no gain at xhigh; ~6% more thinking | | high |
| `--conversation-cache-slots 16` | flag | up to 16 parked; some evictions not parked with `--batch` + MTP | | 16 |
| Fine-tune for shorter thinking (LoRA) | model | thinking -55%, coding -12-15 points | | not served |
| `--pipeline-windows 3` | fork build | 130.9 vs 130.9; worse at `--spec 2` | not tried | no |
| `STRATA_QFUSE=1` | env | changes the text | | no |
| `STRATA_GU_NT512=1` | env | 132.7 vs 135.4 | | no |
| `--mtp-q4` | flag | within noise, changes text | | no |
| `STRATA_PIPELINE_LAZY_CHAIN=1` | env | 114 vs 115 before mode 8 | | no |
| `STRATA_SPLIT_OVERLAP=1` | env | 105 vs 102 serial, ignored with pipeline windows | | no |

## Card order and layer split

The last stage runs the output head and the MTP drafter, so put the fastest card last. Qwen4 with a V100 last
decoded 102.7 where V100 first gave 90.5. Moving the drafter off the last card cost 8-14 tok/s
(`STRATA_MTP_STAGE0=1`: 100-106 vs 114).

Always set the split by hand; auto split collapsed prefill. Examples:

| Model | Split | Decode | 16K prefill |
|---|---|---:|---:|
| Qwen4 | 10,20,30 (prefill 1536) | 145-149 | ~3,600 |
| Qwen4 | 9,19,28 (prefill 1536) | ~141 | 4,308-4,334 |
| Qwen4 | ±1 layer around 10,20,30 | within noise | |
| Hui | 13,26,34 | ~75 | 1,143-1,146 |
| Hui | 12,25,34 | ~78 | 1,149-1,151 |

Later, on a different card set (two 3060s, then two V100s), the Qwen4 split became 8,16,28. Re-tune whenever the card
set changes.

## Pipeline windows

**What it does.** Starts the next decode window on the first cards while the last card still verifies this one.
Without it the stages run one after another and each card is busy only 19-25% (nsys).

- `--pipeline-windows 2`: opt-in on NVIDIA. The parser clamps values above 2.
- `STRATA_PW_WITH_BATCH=1`: required with `--parallel`/`--batch`, or batch windows run without the pipeline.
- `STRATA_PIPELINE_HIT_MIN=0`: the default gate (`theta 0.2`) held back windows that would have paid. A wrong guess
  costs little (a fresh window took 20.2 ms against 20.9 serial). Two-prompt runs: 114.5-115.1 with the gate, 121.0
  with every guess launched.

| Config | Qwen4 | Hui |
|---|---:|---:|
| serial | 99.7-101.2 | 62.5 |
| + pipeline, `HIT_MIN=0` | 113.6 | 69.8 |
| + draft subset / `--spec 3` | 117.0 | 72.7 |
| + mode 8 (all of it) | 133.1-137.2 | about 75-78 |

**How to test.** Add the three to a profile copy, run the sniff three times, run the 10-prompt greedy check (text
differs from serial at near-tie words in 8 of 10 but repeats exactly start to start), and run N at once.
**Cost.** Only a request decoding alone is pipelined; N-at-once throughput did not change (Hui 118.9 → 117.9).
Prompt reading is unchanged.

**Three windows in flight (negative result).** The counters predicted about 2% best case; built anyway it gave 130.9
vs 130.9 at `--spec 3` and 133.9-138.3 vs 138.9-141.8 at `--spec 2`. Wrong third windows hold up the first cards.

## Expert kernel mode 8 and per-card tables

`STRATA_EXP_MODE=8` selects a different layout for the routed-expert kernels. The engine's per-card table
(`nv_defaults`) already turns it on for some cards, but it applies per-card tables only when every visible card has
the same compute capability. On a mixed box (sm_75, sm_86, sm_70) **no table applied at all**, so set the switch
yourself.

| Measurement | Before | After |
|---|---:|---:|
| 3060 expert down projection, per layer-window | 112 µs | 39 µs |
| 3060 gate/up | 117 µs | 73 µs |
| Qwen4 decode, serial | 99.7-101.2 | 115.0 |
| Qwen4 decode, pipelined | 116.4-117.0 | 133.1-137.2 |
| Hui decode, serial | 62.5 | 64.2 |

Greedy text identical, 10 of 10. Hui moves under 3% because it is miss-bound (CPU expert computations, not GPU kernels).
The whole sm_86 or sm_70 table on top of mode 8: no gain.

## Drafter: `--spec`, `--spec-min-p`, draft head, placement

- **`--spec`** (draft length). Under the pipeline, shorter windows are accepted whole more often, so the next guess is
  right more often. Qwen4: `--spec 4` 130 vs 137 at `--spec 3`; `--spec 2` 144.1 vs 137.5. Hui: `--spec 3` beats 4.
- **`--spec-min-p`**: 0.5 kept. 0.3 was worse (131); 0.6 and 0.7 within noise.
- **Draft head subset.** The drafter's output head can be limited to a token list, `draft_vocab.bin` in the drafter
  folder. Starting from a related model's list (106,299 rows) when the vocabulary matches, then the repository's
  `draft_vocab_en.bin` (English and code, 40,525 rows): Qwen4 137.5 vs 130.8-133.4 with the same text on English
  probes. Chinese, Japanese and Korean get almost no drafts with it. `tools/draft_vocab.py` and setup's
  `--draft-vocab en|cyrillic|fr|latin` can make another list.
- **Placement.** Keep the drafter on the last card.
- **Quant.** `--mtp-q4` (head or whole drafter in Q4_0): within noise, changes text. Not kept.

## Prompt reading: `--prefill` and `--prefill-pipe`

Resident MoE (compute-bound): smaller chunks overlap better across stages, and a lighter first stage helps.

| `--prefill`, split | 16K prompt | 4K prompt |
|---|---:|---:|
| 4096, 10,20,30 | 3,044 | 1,433 |
| 2048, 10,20,30 | 3,548-3,594 | 1,935-1,985 |
| 2048, 9,19,28 | 4,099-4,127 | 2,367-2,379 |
| 2048, 8,18,28 | 3,989 | 2,345 |
| **1536, 9,19,28** | **4,268-4,334** | **2,530-2,545** |

Greedy text identical for every chunk size.

Streaming MoE (half the experts over PCIe): the opposite. `--prefill-pipe 12288` (was 6144): 16K 979 → 1,145, with
decode about 75 → 78. 24576 and 3072 within noise.

## `--kv-resident`

Keeps only the first N K/V cells per layer in VRAM and the rest in pinned RAM. On a model whose experts do not fit,
the freed VRAM goes to the expert cache. On Hui with 10 workers:

| Hui | Without | `--kv-resident 20480` |
|---|---:|---:|
| expert slots | 11,863 | 16,780 (+41%) |
| short decode | 74.5 / 73.7 | 84.2 |
| thinking decode | 68.5 / 71.2 | 93.3 |
| 16K prompt | 1,146-1,149 | 1,275 |
| 60K prompt / decode after | 2,277-2,288 / 73-77 | 2,425 / 94.5 |
| hit rate at 60K | about 92% | 97.6% |

40960 was no better (fewer experts). A fully resident model keeps every expert regardless; there it only sets how
much K/V stays on the cards at long context.

## CPU pool: `--pool-workers`, `--host-core`

On the streaming MoE with a 10-core CPU: 10 workers left one unpinned; 9 workers gave 74.5 → 82.7 decode and 68.5 →
83.4 thinking. 8 workers 78.7; `--host-core sibling` with 10 79.3; 14, 16 and 19 workers on hyperthreads did not help
(19: 73.0). The engine default is already physical cores − 1 and warns about an unpinned worker, so drop an explicit
setting rather than raise it. It matters little for a fully resident model.

## Small switches

- **`STRATA_ARGMAX_ROWS_SM70=1`**: an exact multi-block greedy argmax for Volta. The plain argmax took 55 µs four
  times a window on the V100, on the critical path. Exact and neutral.
- **`STRATA_PIPED_CONCURRENT=1`**: lets slots decode while a prompt is read. Upstream's 3× V100 numbers: writers 9-33
  → 29-47 tok/s beside a 45K read, the reader about 25% slower.
- **`--vram-reserve-mib`, `--vram-reserve-later-mib`**: headroom left free on each card. Not measured.

## Conversation cache and `--batch-mtp` (parking)

With `--batch`/`--parallel` and the MTP drafter but no `--batch-mtp`, a slot taken by a new conversation is often not
parked first ("slot 1 not parked before its overwrite ... without --batch-mtp"). Counted in engine logs: 71 of 185
not parked on one model, 19 of 167 on another. On a layer split `--batch-mtp` is refused, so today you cannot have
both the drafter and full parking. A dropped conversation is read again in full when it returns.

## Fused prompt kernels (`STRATA_PF_FUSED`)

Stock 0.2.27 on a mixed split stopped prompt reading on one Flash-Next quant with "the fused layout's MoE buffers are
too small for layer 12's expert path". Workarounds: `STRATA_PF_FUSED=0` (native int8 kernels), or a fork build where
each stage decides fused layers for its own card. The fix gained 8-11% on long prompts (52K / 130K: 1,946 / 2,469 vs
1,803 / 2,227) with decode unchanged. Upstream fixed the same bug in a later release.

## Split keeps only the Q8_0 hyper-connection rows (hc-skip)

With a GGUF that stores `blk.*.hc_{attn,ffn}_{down,up}` as Q8_0, `STRATA_HC_Q8` is on by default on CUDA and decode
reads those rows. One GPU drops the pack's `--compat-bf16` copies and dequantizes the Q8_0 rows into scratch for
prompt reading; a layer split kept both forms. A fork build makes a split skip the copies too, only when the GGUF
itself carries Q8_0 rows. Results on the reference box:

| | Qwen4 base | Qwen4 hc-skip | Flash-Next quant base | hc-skip |
|---|---:|---:|---:|---:|
| Expert slots | all resident | all resident | 15,990 | 16,444 (+454) |
| Decode, thinking off | 148.8 / 149.0 | 148.8 / 145.1 | 81.0 / 80.7 | 79.4 / 82.7 |
| 16K prompt | 4,715 / 4,766 | 4,687 / 4,724 | 1,209 / 1,216 | 1,231 / 1,237 |
| Greedy text, 10 prompts | | 10/10 identical | | 5/10 identical to base |

For the resident model the 576 MiB just stays free; for the streaming one it becomes expert slots; speed is within
noise. A streaming MoE's greedy text is not repeatable between two starts of the same engine (the adaptive expert
cache), so only the resident model's 10/10 proves the change is exact.

## Tried, no gain

| Tried | Result |
|---|---|
| upstream `main` binary at the time | same as the release, 102 serial |
| 1 slot vs 4 slots, single request | 101.9 both |
| `STRATA_VERIFY_PROFILE` | crashes on this split |
| Streaming MoE: mode 8, `--spec 2`, English head, other splits, argmax rows | 75-80 decode, 16K 1,130-1,154, all noise |
| Swapping the image reader onto a GPU that serves prompts | -14% prefill |

## Hardware levers discussed, not done

More VRAM (a 32 GB V100 or more 16 GB cards), mainly for a streaming MoE's expert hit rate. x16 lanes matter only
while experts miss. P2P helps little with a layer split.
