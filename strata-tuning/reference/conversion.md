# Model intake and conversion

How a model gets into Strata depends on its family. Strata's setup command handles supported families. Some
families or quants need manual conversion steps. Check your version's docs for the route your model takes. The intake
checks below apply to every route.

## 1. Identify the model

- Model card: base model, what was changed vs stock (fine-tune, abliteration, merged LoRA, vision tower, tokenizer,
  MTP head), native context, rope settings, recommended sampling.
- Repo version: the latest commit and release. Record the revision, and re-check right before downloading, since a
  release can land mid-download.
- Publisher: confirm the exact repo. Files with the same name from another repo can match in size and tensor list
  and still hold different weights.

## 2. Download and verify

- Compare the full sha256 of every file with the publisher's hash (Hugging Face shows LFS hashes; the API offers
  `?blobs=true`). Never compare a prefix.
- If a file is identical to one you already have (same full hash), hard-link it instead of downloading it again.
- Write a checksum file with the repo, revision and hashes, and check against it.

## 3. Inspect tensor types

List every tensor's type (for GGUF, `gguf-py`) and check what your route requires. Examples of checks that
mattered on the GGUF route for a 35B MoE:

- Strata fuses some expert tensor pairs (gate and up), so they must share a type in each layer.
- Every expert type needs a kernel for its role. One IQ3 quant used IQ2_S for one layer's down projection, and that
  had no kernel.
- The drafter converter needed Q8_0 experts in the MTP block. Embedded MTP blocks are often lower precision, and a
  publisher's separate Q8_0 MTP file can stand in.
- Which small dense tensors (norms, routers, hyper-connection and state-space parameters) are stored BF16 versus
  quantized. This decides section 6.

On a mismatch or an unsupported type, stop and choose an option from section 5 (rule 3).

## 4. Convert

Keep the downloaded files unmodified. Write every change into generated files with a manifest beside them, and wrap
the steps in a script per model family so you can repeat them. Run conversions without network access and with only
the mounts they need.

Example: the manual GGUF route for a Qwen-family 35B MoE at 0.2.27. Tool names and arguments vary by family and
version.

| Step | Tool | Output | Notes |
|---|---|---|---|
| Trunk | `tools/qwen4_split_gguf.py` | trunk-only GGUF view | byte-exact slices; keeps context and rope keys |
| Pack | `tools/iq_pack.py --compat-bf16` | expert index and dense tensors | refuses mismatched gate/up types; writes BF16 copies of some tensors (section 6) |
| Expert profile | `make_profile.py` | profile per layer and expert count | reusable within a family |
| Drafter | `tools/mtp_qwen4_rt.py` | drafter runtime | add a `draft_vocab.bin` if you use one (`levers.md`) |
| Tokenizer | `strata_tokenizer.extract_hf` | tokenizer | Strata uses its own chat template; diff it against the model's and report differences |
| Vision | none | projector GGUF | reuse when the card says the vision tower is unchanged |

### Fine-tunes and LoRAs

Strata at 0.2.27 loaded no LoRA. Merge it into the base, write only the changed tensors into a copy, byte-diff to
confirm nothing else changed, then convert. A fine-tune that changes small dense tensors needs a fresh conversion.
Read any third-party merge script before running it.

## 5. When types don't fit: options

Lay out the options with their costs, and choose (or let whoever owns the deployment choose):

| Option | Cost |
|---|---|
| **Donor tensors** from the same publisher's higher-precision file of the same release, fetched by byte range | Closest to the original weights. Only those tensors change. Costs their size in download and VRAM. |
| **Local re-encode** (for example Q6_K → Q8_0) | Values stay within the new type's rounding. No download. |
| **Downgrade the other tensor** | Loses precision. |
| **Engine work** (a kernel or per-tensor type support) | Slowest, but the weights stay as published. |
| **Another quant** whose types fit | A different model file. |
| **Skip the model** | None. |

Donor procedure:

1. Use the same repo and release as the main file, pinned by revision. Different releases of one model can ship
   different higher-precision files.
2. Fetch only the needed tensors with HTTP range requests, using offsets from the donor's header. Record type, shape,
   offset, size and hash per tensor in a manifest. Check that shapes match.
3. Splice into a generated copy, never the download. Copy metadata byte for byte, rewrite the tensor table, and print
   per tensor the relative RMS difference between old and donor values, both dequantized.
4. Check: each RMS difference should be about the old type's rounding (for example ~0.02 for Q6_K vs Q8_0). A much
   larger difference means the wrong tensor or release. Also confirm no other tensor's bytes changed and the
   download's hash still matches.
5. Run the usual tests plus a concurrency soak. One spliced model exposed an engine crash under concurrent requests.
6. Record the tensors, the old and new types, the donor source and hash, the RMS figures, and who approved it.

## 6. BF16 copies of small tensors

At 0.2.27, the pack step with `--compat-bf16` wrote BF16 copies of small dense tensors that the engine reads only
as BF16. A source tensor stored Q8_0 gets rounded (max ~0.39%, RMS ~0.15% relative). One already BF16 copies exactly.
The copies feed prompt reading, so they affect every answer.

After each conversion, compare every copy with its dequantized source and record count, max error and RMS error per
tensor kind. Examples: one Q6_K_XL had 302 rounded tensors (660 MiB), one IQ4_XS had 195, one IQ3_S had none.

If tensors were rounded, you can replace the copies with the original BF16 weights from the publisher's unquantized
checkpoint:

- Fetch only those tensors by byte range from the same base revision the quant was made from (for a fine-tune, the
  fine-tune's own weights). Map names, check shapes, write them at the copies' offsets, and keep a manifest.
- Check each against the dequantized source: the RMS difference should be about the source type's rounding.
- Note that the result mixes sources: prompt reading uses the BF16 originals, while decode may still read the
  quantized tensors.

Skipping this is a normal choice. Record the table either way.

## 7. After conversion

Profile, speed and quality tests (`methodology.md`), client configuration, and a record of every step above:
hashes, type table, BF16 table, decisions.
