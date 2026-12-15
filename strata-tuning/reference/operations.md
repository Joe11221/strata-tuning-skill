# Operating a Strata host (template)

Copy this into a private notes file for your host and fill it in. Nothing here is specific to one machine.

## The box

| GPU | Card (VRAM, compute capability) | PCIe slot / link | Use |
|---|---|---|---|
| 0 | | | |

Also record: power limits, CPU model and core count, CPU governor, RAM, where models live (local NVMe vs network
mount, and whether the mount can be missing after boot), and the measured PCIe bandwidth per card (the engine prints
it at start; see `methodology.md`).

Keep card order in mind: the profile's `gpu` list sets the stage order, and the last stage runs the output head and
the MTP drafter, so it should be the fastest card (see `levers.md`).

## Serving

- One Strata container at a time, every model on one port, so clients see a single endpoint.
- An env file holds the profile name, the port and the image; the compose file reads them.
- Profiles are JSON files in a config directory; keep a copy in version control.
- A selector script switches the served model. It should: list entries, switch by name, show status, wait until nothing
  is in flight before switching, then wait for `/health` to report the model loaded.
- For a one-off test image without editing the selector: back up the env file, bring the container up with the
  profile, port and image set on the command line, and restore with the selector afterwards.
- Health: `GET /health` (no auth) gives model, family, max context, images, loaded. Activity: `GET /v1/status` (bearer
  key) gives `activity.in_flight` and `last_request_at`.

## Other users of the server

List every client that talks to the port (agent sessions, editor plugins, web UIs that poll the model list) and who to
tell before and after a switch window. Some clients follow whichever model is live and need a `models` entry for a new
one: report the entry, the owner edits their own client config.

## Adding a model

1. Copy the best profile for the model's family; change paths, `model_name` (unique per model so clients can tell them
   apart) and only what you are testing.
2. Add a selector entry: name, profile, port, client id, one-line description with speed and purpose, and an image
   line with the date, the reason and the rollback image. Back up the selector first and sync the repo copy.
3. Keep engine layers off any GPU reserved for another service.

## Records

- A doc section per model or experiment: provenance, flags, results, what was not measured (`reporting.md`).
- Log results files next to the profile name and date so a number can be traced back to a run.
- No git commits or pushes unless the owner asks.
