# Describing your setup (template)

Fill this in for your server and keep it with your own notes. Each section ends with the choices it affects.

## Hardware

| GPU index | Card | VRAM | Compute capability / arch | PCIe link (measured) | Reserved for other work? |
|---|---|---|---|---|---|
| | | | | | |

Also: CPU model, physical cores, RAM, power limits, and where model files live (local disk or a mount that might be
missing at boot).

Affects: single GPU or layer split, card order, whether per-card tables apply (`levers.md`), CPU worker count, how
much pinned RAM you can give KV.

## Model

Family, quant, dense or MoE, resident or streaming at your context size, drafter or not, vision or not.

Affects: which bottleneck to expect, which levers apply, the conversion route.

## Deployment

- How Strata runs: container, systemd service, or by hand. Where profiles live and which one is live.
- How you switch models. A script that waits for the server to go idle and then for `/health` to report the model
  loaded saves mistakes. Back up whatever it edits before changing it.
- Endpoints: `GET /health` (model, family, context, images, loaded) and `GET /v1/status` (in flight, last request).
  Check the names in your version.
- How you test a new build without touching production: a second port, or a temporary override you restore.

## Users

Who sends requests, from where, and how to warn them before a switch. Clients that need a config entry for a new model
name.

Affects: whether benchmarks need idle-gating (`methodology.md`), when you can switch, and whether single-request
speed or total throughput matters more.

## Adding a model

1. Start from the closest working profile for the same family. Change paths, a model name that clients can tell
   apart, and only what you are testing.
2. Record the profile, the build it runs on, and the previous production profile for rollback.
3. Keep engine work off reserved cards.

## Records

Keep one record per model or experiment: provenance, flags, results, and what you did not measure (`reporting.md`).
Name results files by profile and date so every number traces back to a run.
