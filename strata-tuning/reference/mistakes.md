# Mistakes and the rules they produced

Each of these happened during real bring-up and tuning work on a Strata host.

| What happened | Cost | Rule now |
|---|---|---|
| The engine warned that `--max-context` was past the model's trained context and suggested `--rope-scaling yarn`; YaRN was applied to a model that is natively 1,048,576 tokens. The 262,144 in the warning was the engine's built-in default, used because the GGUF lacked `rope.scaling.original_context_length`. | Wrong profiles shipped; results had to be withdrawn. | Check behaviour-changing settings against the model card and config. Never apply rope/YaRN to fix a warning. Rename bad configs so they cannot be selected by accident. |
| A report was told to drop `--yarn-orig-ctx 1048576` from rows that ran with it. | Seen as deceitful. | Report every flag as run. Choose which experiments to report, but never describe a reported run differently from how it ran. |
| A model release was downloaded; a newer release landed the same minute. | A 31.6 GB re-download and a redone conversion. | Check the repo's latest commit and card version right before downloading; record the revision. |
| File reuse was decided from a hash *prefix*. | Had to be re-proved by full hash. | Compare full sha256 values. |
| A quant stored `ffn_gate_exps` Q6_K and `ffn_up_exps` Q8_0 in some layers; the pack refused it and the agent started re-encoding main weights without asking. | Work stopped mid-way; the deployment's owner had to intervene. | Never change a main-weight tensor's type without a deliberate decision. Present options: re-encode, donor tensors from the publisher's higher-precision file, downgrade, engine change. |
| The pack's BF16 copies of small tensors were called "a caveat". | The deployment's owner objected: rounding is a finding and belongs in the report. | State precision changes with numbers (example: 302 Q8_0 tensors as BF16, max 0.39% / RMS 0.15% relative). |
| A model file was labelled as one publisher's fine-tune but was another publisher's build with the same file names. | Benchmark rows had to be dropped from a report. | Hash every model file against its publisher before reporting it. |
| Waiter loops used `pgrep -f <name>`, which matches the waiting shell's own command line. | Loops ran for hours after the job ended. | Wait with lock files or PID files, never `pgrep -f`. |
| `pkill -f` killed the agent's own ssh session. | Lost commands. | Kill by PID. |
| Benchmarks ran while another user was replaying requests against the server. | A 25 tok/s outlier, then re-runs. | Gate every step on the server's activity endpoint showing idle; tell other users before a switch window; rerun disturbed steps and say so. |
| The selector script assumed production was one profile; it was another. | Near-miss restoring the wrong model. | Record the env file and `/health` before a window; restore exactly that. |
| A client plugin was tested against a hand-made mock; real events arrive in a different shape. | Empty notifications in the client. | Test against the real event/response shape. |
| 4 requests were sent to a 3-slot server in a concurrency test. | Confusing 503s. | Match test concurrency to the served slot count. |
| A GPU failed to re-initialise after a model release (`RmInitAdapter failed`). | Reboot needed. | If a GPU disappears from `nvidia-smi` after a swap, stop and report; don't retry. |
| Heredocs with backslash escapes got mangled over ssh. | Broken scripts. | Write scripts to a file locally, then copy them. |
