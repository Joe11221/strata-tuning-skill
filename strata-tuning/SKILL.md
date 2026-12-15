---
name: strata-tuning
description: Bring up, convert, tune and benchmark LLMs on a Strata inference server (multi-GPU, GGUF, MoE, speculative decoding). Use when trying a new model or quant on a Strata host, chasing a decode/prefill speed target, changing what the server serves, comparing models (speed or coding quality), or handing an engine problem to whoever maintains the engine.
---

# Strata: bring-up, tuning, benchmarking

A method for getting a model running on a Strata server, finding out where the time goes, turning one lever at a
time, and reporting what ran. The worked numbers come from one mixed-GPU box (see `reference/levers.md`); your
hardware will differ, so treat them as examples of the size of effect, not as targets.

On the reference box this process took a 35B-A3B MoE from about 77 to about 141 tok/s decode and a half-resident
IQ3 MoE from about 50 to 85-95 tok/s.

## Before you start

Gather these for your host and keep them in a local notes file (not in this repo):

- Server URL and port, how profiles are stored, how the model is switched, how to check `/health` and activity.
- GPU inventory: model, compute capability, VRAM, PCIe link width, which cards are reserved for other services.
- Who else sends traffic to the server, and who to tell before a switch window.
- Where models, profiles and results live, and where the engine source or fork is.

`reference/operations.md` is a template for that file.

## Hard rules

These come from real mistakes (`reference/mistakes.md`). Don't bend them without the owner's say-so.

1. **Right version, full hash.** Check the repo's latest release and commit before downloading. Verify every file by
   its full sha256 against the publisher's hash, not a prefix. Pin the revision in the records.
2. **Never change model behaviour unasked.** No YaRN, rope scaling, sampling or template overrides unless the model
   card says so and the owner agrees. An engine warning is not a reason; check the card.
3. **Never change weights or precision unasked.** Main weights stay byte-identical to what was published. If a
   conversion needs a type change (re-encode, donor tensors), stop, explain the options and let the owner pick.
4. **Report exactly what ran.** Every flag, env switch, image and binary hash, model revision. Which experiments to
   include is the owner's call; how a reported run is described is not.
5. **Don't disturb other users.** Wait for the server to be idle before switching models, tell other users before and
   after a switch window, and leave GPUs reserved for other services alone.
6. **Measure before tuning, one lever at a time.** Set a target, find the bottleneck, change one thing, rerun, keep it
   only if it beats the noise.
7. **End where you started.** Put the production model back, confirm `/health` shows the model loaded (and images, if
   it served them), and say so.

## Workflow

1. **Decide the question and the target.** Example: "≥95-100 tok/s decode and ≥2,500 tok/s on a 16K prompt, single
   request, 4 slots served". Raise the target when it's met. See `reference/methodology.md`.
2. **Get the model.** Follow `reference/conversion.md` (intake checklist): version and publisher check, download
   straight to the host, full-hash check, reuse identical files by hard link, tensor-type inspection.
3. **Convert for Strata.** Trunk, pack, expert profile, MTP drafter, tokenizer, image reader. Stop on any type
   mismatch or unsupported kernel (rule 3), then identify rounded BF16 copies and ask before using a donor.
4. **Make a profile and a selector entry.** Copy the current best profile for the model family and change only the
   paths, `model_name` and what you are testing. See `reference/operations.md`.
5. **Speed test.** Short sniff (2 decode runs, a fresh 16K prompt), twice; long prompts (60K, 120K+) on the winner;
   a fresh baseline run in the same session. See `reference/methodology.md`.
6. **Tune.** Work through `reference/levers.md` in order of likely payoff. If flags run out short of the target,
   read `reference/engine-work.md` before concluding that settings are exhausted, then hand engine work to the
   engine maintainer.
7. **Quality test (if it's a candidate to serve).** A coding subset of about 25 tasks at your usual effort, 3 seeds,
   paired per-task comparison against the baseline; image and tool-call checks.
8. **Integrate.** Selector entry, client configuration entries (report them; the owner edits their own client
   config), web UI if needed.
9. **Record and report.** Doc section and a report in `reference/reporting.md` form. No git commits unless asked.
10. **Restore production** (rule 7) and tell the other users.

## Reference files

- `reference/methodology.md`: targets, tests, noise control, finding the bottleneck, engine-side probes.
- `reference/levers.md`: every lever turned, with effect and verdict, flags and env switches.
- `reference/conversion.md`: new-GGUF intake, conversion steps, donor tensors, BF16 copies.
- `reference/engine-work.md`: when settings run out, building and deploying an engine change, before/after checks,
  writing it up for upstream.
- `reference/operations.md`: template for your host notes, serving, adding a model.
- `reference/reporting.md`: what a report must contain.
- `reference/mistakes.md`: what went wrong and the rule it produced.

## Delegation

Long runs (downloads, conversions, benches) go to a background helper with a full brief: the rules above, the paths,
the end state. Messages to a running helper only arrive between its tool calls, so a long blocking command delays
them; prefer short steps. Engine source changes go to the engine maintainer, not into a profile tweak.

When handing work to an engine agent that does not load this skill, start the brief with: "Read `SKILL.md` and
`reference/engine-work.md`, `methodology.md`, `levers.md`, `mistakes.md` first; read `reference/reporting.md` before
you report." Then give the symptom or target with numbers, the profile and image, the repro (script and failing runs),
the log paths, what is suspected, the end state on the host, and the reply you want (cause, fix with branch/commit and
image, before/after numbers, end state).
