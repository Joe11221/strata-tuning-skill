---
name: strata-tuning
description: Bring up, convert, tune and benchmark LLMs on a Strata inference server. Use when trying a new model or quant on Strata, chasing a decode or prefill speed target, changing what a Strata server serves, comparing models on speed or quality, or deciding whether a problem needs engine changes rather than settings.
---

# Strata: bring-up, tuning, benchmarking

A method for getting a model running on Strata, finding where the time goes, changing one setting at a time, and
reporting what ran. It assumes as little as possible about your hardware, model or deployment. Wherever a step depends
on your setup, it says so.

The reference files include results from one example machine. They show which levers exist and how large an effect
can be. They do not predict your results: a lever that won there can lose on your hardware, and the reverse.

## First, describe your setup

Write these down before tuning. Most later choices depend on them, and `reference/operations.md` has a template.

- **Hardware:** GPU count, vendor (CUDA or ROCm), model, VRAM and compute capability of each card, and the PCIe link
  of each. Note whether the cards match or are mixed. Also CPU cores and RAM.
- **Model shape:** dense or MoE; if MoE, whether every expert fits in VRAM (resident) or some stay in RAM
  (streaming); whether it has an MTP or draft model for speculative decoding; vision or not.
- **Placement:** one GPU, or a layer split across several.
- **Deployment:** how the server runs (container or bare), how you switch models, which endpoint clients use, and who
  else uses it.
- **Goal:** single-request latency, total throughput across many requests, long-context prefill, or a mix.

## Rules

These come from real mistakes (`reference/mistakes.md`).

1. **Right version, full hash.** Check the model repo's latest release before downloading. Verify every file by its
   full sha256 against the publisher's hash. Record the revision.
2. **Don't change model behaviour to silence a warning.** Leave YaRN, rope scaling, sampling and chat-template
   overrides alone unless the model card calls for them. If an engine warning suggests one, check the model's config
   first.
3. **Don't change weights or precision without a decision.** Keep main weights byte-identical to what was published.
   If a conversion needs a type change, stop and choose between the options in `reference/conversion.md`. If you are
   an agent working for someone, they choose.
4. **Report what ran.** Every flag, env switch, image or binary hash, and model revision (`reference/reporting.md`).
5. **Measure before tuning, one change at a time.** Set a target, find the bottleneck, change one thing, rerun, and
   keep it only if it beats the run-to-run noise you measured.
6. **If the server is shared, don't disturb its users.** Wait for it to go idle before switching or benchmarking,
   warn users of a switch window, and leave cards reserved for other work alone.
7. **End where you started.** Put the production configuration back and confirm the server reports the model
   loaded.

## Workflow

1. **Set a target with its conditions.** For example: "≥100 tok/s decode and ≥2,500 tok/s prefill on a 16K prompt,
   single request, 3 slots served". The conditions matter as much as the number. See `reference/methodology.md`.
2. **Get and check the model.** Follow the intake steps in `reference/conversion.md`.
3. **Convert it if your model family needs it.** Stop on any type mismatch or unsupported kernel (rule 3).
4. **Make a profile.** Start from the closest working profile for the same model family. Change only paths, the
   model name and what you are testing.
5. **Measure noise and a baseline.** Run the same short test several times to learn your noise band, then measure the
   baseline in the same session as each candidate.
6. **Find the bottleneck.** Use the probes in `reference/methodology.md` (start log, window timing, per-GPU busy time,
   per-stage prompt timing). Classify it before choosing a lever.
7. **Tune.** Pick levers from `reference/levers.md` that match the bottleneck and your setup. If settings fall
   short, read `reference/engine-work.md` before you conclude they are exhausted.
8. **Test quality if you will serve it.** Use a task set that matches what users do with the model, paired against
   the current model, with more than one seed.
9. **Record and report** in the `reference/reporting.md` shape.
10. **Restore** (rule 7).

## Reference files

- `reference/methodology.md`: targets, tests, noise control, classifying the bottleneck, probes.
- `reference/levers.md`: levers grouped by the bottleneck they address, when each applies, how to test it, and example
  results.
- `reference/conversion.md`: model intake, conversion, type mismatches, donor tensors, BF16 copies.
- `reference/engine-work.md`: when settings run out; building, deploying and checking an engine change; proposing it
  upstream.
- `reference/operations.md`: a template for describing your setup.
- `reference/reporting.md`: what a report must contain.
- `reference/mistakes.md`: mistakes and the rules they produced.

## Working with other agents

Give long runs (downloads, conversions, benchmark chains) to a background helper with a full brief: these rules, the
paths, and the state to leave the server in. A helper reads messages only between tool calls, so prefer short steps
over one long blocking command.

When you hand engine work to an agent that does not load this skill, tell it to read `SKILL.md`,
`reference/engine-work.md`, `reference/methodology.md`, `reference/levers.md` and `reference/mistakes.md` first.
Give it the symptom or target with numbers, the profile and build, the repro, the log paths, what you suspect, the
state to leave the server in, and the reply you want: cause, fix, before/after numbers.
