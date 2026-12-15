# New GGUF intake and conversion

Strata's GGUF engine does not load a GGUF as-is. Conversion rearranges files; it must not re-quantize anything.
Go through every step for each new GGUF (new model, new quant, new release of one you already have) and record each
outcome in the doc section for that model. Steps marked **ask** stop for the owner's decision (rule 3).

## 1. Identify the file

- Model card: base model, what was changed vs stock (fine-tune, abliteration, LoRA, vision tower, tokenizer, PLE, MTP),
  native context, rope keys, recommended sampling.
- Repo version: latest commit and release (`/api/models/<repo>/commits/main`). Pin the revision. Re-check right before
  downloading: releases land mid-download.
- Publisher: the exact repo you meant. A file with the right name from the wrong repo looks identical in size and
  tensor directory.

## 2. Download and verify

- Full sha256 of every file against the Hugging Face LFS hash (`/api/models/<repo>?blobs=true`), never a prefix.
- Files identical to ones already on the host (same full hash, e.g. a shared PLE table) are hard-linked, not
  downloaded.
- Download straight to the host with resume; write a `SHA256SUMS` with repo, revision and full hashes; `sha256sum -c`.

## 3. Inspect the tensor types

Before converting, list every tensor's type (gguf-py in the Strata image) and check, per layer:

- `ffn_gate_exps` and `ffn_up_exps` have the same type (Strata fuses them; the pack tool refuses a mismatch).
- Every expert type has a kernel for its role (gate/up vs down).
- The MTP block's expert type (Q8_0 is needed by the drafter converter; else use the publisher's Q8_0 sidecar).
- Which small dense tensors (hyper-connection `hc_*`, `output_hc_*`, `ssm_alpha/beta`, `ple_value`, routers, norms)
  are stored as BF16/F32 versus quantized (Q8_0). This decides section 6.

A mismatch or unsupported type: **ask**. Options in section 5.

## 4. Convert

Run all steps in the Strata image with `--network none` and the host's non-root uid.

| Step | Tool | Output | Notes |
|---|---|---|---|
| 1 | `tools/qwen4_split_gguf.py --gguf <shard1> --out trunk40.gguf` | 40-layer trunk view | Byte-exact slices; keeps `context_length` and rope keys as in the source |
| 2 | `tools/iq_pack.py --gguf trunk40.gguf --out pack --compat-bf16` | `pack/` (expert index, `native_experts.txt`, `dense.bin`) | Refuses layers whose gate and up types differ. Writes some small tensors as BF16 copies (see section 6) |
| 3 | `make_profile.py --no-base --n-layer 40 --n-expert 256` | expert profile | Reusable within a family |
| 4 | `tools/mtp_qwen4_rt.py --gguf <mtp source> --out mtp-rt` | drafter runtime | Needs Q8_0 routed experts in the MTP block. Embedded MTP blocks are often Q4_0/Q4_K (rejected): use the publisher's Q8_0 sidecar, else the stock drafter. Add a `draft_vocab.bin` from the repository's own list |
| 5 | none | `--ple-gguf <shard 2>`, `--ple-io ram` | The PLE / n-gram table stays a GGUF in RAM |
| 6 | `strata_tokenizer.extract_hf(pre="qwen35")` | `serve/tokenizer` | Strata's server uses its own chat template, not the GGUF's; diff the two and report |
| 7 | none | `mmproj-BF16.gguf` | Vision projector; reuse when the card says the tower is unchanged |

The downloaded GGUF is never modified. Every change goes into generated files (`trunk40.gguf`, `pack/`) with a
manifest. Put the steps in a wrapper script per model family so they are repeatable.

Tool names above are the ones in the Strata source tree at the time of writing; check the current tree.

### When the conversion refuses

Stop and give the owner options. Precedents:

- **Unsupported kernel type** (one IQ3_S quant had `blk.2.ffn_down_exps` as IQ2_S on the down path). Options were
  re-encode to Q8_0 or an engine kernel. Re-encode worked: decode +12-15%, 16K prefill -18% vs Q6. Not adopted.
- **Gate/up type mismatch** (a Q6_K quant had gate Q6_K and up Q8_0 in layers 0-9). Chosen: donor tensors from the
  publisher's own Q8_0 GGUF, spliced into the trunk only (section 5). Afterwards the engine crashed under 3
  concurrent requests (layer-0 verify timeout); the engine maintainer fixed it (`engine-work.md`).
- **Fine-tunes that change small dense tensors** (a LoRA) need a fresh pack: `dense.bin` holds BF16 copies of
  GatedDeltaNet tensors.

### LoRA / fine-tune merges

Strata loads no LoRA. Merge into the base, splice only the changed tensors into a copy of the shard, verify with a
byte diff that nothing else changed, then convert as above. Read any third-party script in full before running it, in
a container with only the needed mounts.

## 5. GGUF donor tensors (type mismatch or unsupported type). Always ask; the owner may skip.

Show the owner the failing tensors and the options, with what each costs:

- **Publisher donor:** the same tensors from the publisher's own higher-precision GGUF (e.g. Q8_0), fetched by byte
  range. Closest to the original weights; only those tensors change; costs their size in download and VRAM.
- **Local re-encode:** e.g. Q6_K → Q8_0 with ggml. Keeps the published values to within Q8_0 rounding; no download.
- **Downgrade the other half:** e.g. up Q8_0 → Q6_K. Loses precision; not recommended.
- **Engine work:** kernels or a per-half type; longest, but nothing changes in the weights.
- **Another quant** of the same model whose types fit.
- **Skip the model.** Record it and stop.

Never splice without a yes for this model.

Procedure after a yes for the publisher donor:

1. **Same release.** The donor file must come from the same repo and release as the main file (check the commit and the
   donor's full LFS sha256; two releases of one model had different Q8_0 files). Pin the revision in the URL:
   `https://huggingface.co/<repo>/resolve/<revision>/<path>`.
2. **Fetch only the needed tensors** with stdlib range requests, no full download. The helper prints each tensor's
   type, shape, offset and size from the donor's header, downloads the bytes, and writes a manifest (url, per tensor:
   type, dims, offset, size, sha256). Check the printed shapes match the trunk's tensors exactly.
3. **Splice into the generated trunk only**, never the downloaded GGUF. The splice copies the KV section byte for byte,
   rewrites the tensor table with the donor types and recomputed offsets, and prints, per replaced tensor, the relative
   RMS difference between old and donor values (both dequantized).
4. **Check.**
   - Same weights: each RMS difference should be about the old type's own rounding (0.019 for Q6_K vs Q8_0). Much
     larger means a wrong tensor, file or release: stop.
   - Nothing else changed: compare every other tensor's bytes between old and spliced trunk.
   - The downloaded shard's sha256 still matches `SHA256SUMS`.
5. **Swap in and keep the record.** Replace the trunk with the spliced file, keep the manifest beside it, then build the
   pack and continue.
6. **Test concurrency too.** A spliced model gets the usual tests plus a run at the served slot count.
7. **Record:** which tensors, old and new type and byte sizes, donor repo, revision and sha256, the RMS numbers, the
   byte-check result, and "donor approved by the owner".

## 6. BF16 copies: identify them every time

`iq_pack.py --compat-bf16` writes BF16 copies of small dense tensors the engine reads only as BF16. A tensor that is
**Q8_0 in the GGUF is rounded** (one BF16 step: max about 0.39%, RMS about 0.15% relative); one already BF16 is copied
exactly. After every pack build, run an analysis script over the trunk and pack (it reads `pack/conversions.json`,
compares each copy with the dequantized source and prints, per tensor kind and source type: count, max abs/relative
error, RMS relative error, fraction changed) and record the table.

Where the copies are used:

- Prompt reading computes these tensors in BF16 on every GPU count. On one GPU the engine skips the stored copy and
  dequantizes the Q8_0 rows itself (same values); on a split it loads the copies and keeps the Q8_0 rows (a later fork
  build can skip the copies; see `levers.md`).
- Generation reads the GGUF's Q8_0 hc projections on CUDA (`STRATA_HC_Q8=1` turns itself on for Q8_0-hc files);
  `ssm_alpha/beta` and `ple_value` are BF16 on every path.
- So rounded copies affect what the model computes from the prompt, and therefore every answer.

Known results: one stock Q6_K_XL had 302 rounded tensors (660.5 MiB); one Flash-Next IQ4_XS 195 (1.20 GiB); one IQ3_S
none (already BF16 in the file).

**Option: donor replacement. Always ask; the owner may skip.** If the table shows rounded tensors, stop and ask, with
the table in front of the owner, whether to replace those copies with the original weights from the publisher's BF16
checkpoint:

- **Use the BF16 donor:** do the steps below.
- **Skip:** keep the pack as built. Record "donor skipped by the owner" and the BF16 table, and carry on. Skipping is a
  normal choice, not a failure.

Never apply a donor without a yes for this model, and don't ask again for the same pack unless something changes.

Donor steps (only after a yes):

- Fetch only the needed tensors by HTTP byte range (the safetensors header gives offsets), from the same base model
  revision the GGUF was quantized from; map HF tensor names to GGUF names; check shapes.
- Write them into `pack/dense.bin` at the offsets in `pack/index.txt` (same size, BF16); keep a manifest (source repo,
  revision, names, sha256) beside the pack.
- Sanity check each donor tensor against the GGUF's dequantized Q8_0 (relative RMS about the Q8_0 rounding, 0.4-2%);
  anything larger means a wrong tensor or revision.
- This mixes sources (pack copies = original BF16, GGUF = Q8_0); decode still reads the GGUF's Q8_0 hc unless
  `STRATA_HC_Q8=0`.
- Fine-tunes: the donor must be the fine-tune's own BF16 weights, never the base model's.

## 7. Profile, tests, records

Profile (copy the family's best, change paths and `model_name` only), selector entry, speed and quality tests
(`methodology.md`), client config entry, doc section with every step above (hashes, types table, BF16 table, donor
decision). Restore production.
