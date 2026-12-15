# Engine work: when settings run out

Read this when a model stays below its target after the matching levers in `levers.md`, or when the engine crashes or
misbehaves.

## 1. Settings or engine?

Don't call settings exhausted too early. On the example machine, a brief said settings had topped out at ~103
tok/s. Three opt-in switches nobody had tried, plus a kernel mode, then took it to 134-137.

Before changing the engine:

1. Measure where the time goes (`methodology.md` section 4).
2. List the engine's switches for that code path. Many exist only as env switches and are missing from `--help`:
   `git grep -n 'getenv("STRATA_' engine/src | grep -i <area>`. Per-card default tables show which switches someone
   found faster on a given card.
3. Check whether a newer upstream release already fixes it: read the release notes and search the history
   (`git log -S`). Two fixes on the example machine already had upstream equivalents.
4. Change the engine only when a measurement points at code, or to fix a crash.

## 2. Branches

If you keep a fork, a naming scheme that worked: `<topic>-<release>` for a change on the release you run, and
`<topic>` for the same change ported to upstream `main`, which is what a pull request uses. Keep finished experiments
as tags (`exp/<topic>-<date>`) and delete the branch.

## 3. Building and deploying a change

- **Build only what changed.** A full build can take most of an hour. Building one binary against a worktree of the
  release you run is faster. Run it at low priority (`nice -n 19`) if the server is serving.
- **Match your hardware.** Set the GPU architectures your cards need (for example `CMAKE_CUDA_ARCHITECTURES` or the
  HIP equivalent) and any build options your model route needs. Strata had a separate GGUF engine geometry at
  0.2.27.
- **Use script files for build commands.** Variables like `$ORIGIN` passed through ssh, a container and a shell on one
  line lost an argument and broke the configure step.
- **Keep the old build runnable.** If you deploy with container images, build each change `FROM` the previous image
  with only the changed binary copied in, under a new tag, so rollback means pointing at the old tag. Without
  containers, keep the old binary beside the new one. Don't delete a build any profile still uses.
- **Check what is running.** Tags, paths and profiles drift. Before you report a number, hash the engine binary the
  running server uses and record it.

## 4. Before/after checks for every change

| Check | How | Pass |
|---|---|---|
| Speed | your short sniff and prompt tests, old and new build in the same session, idle server | difference within your measured noise, or a gain beyond it |
| Same output | fixed greedy prompts against the old build, and the old build against a second start of itself | identical wherever two starts of the old build agree |
| Stability | concurrent jobs at the slot count, then count errors, timeouts and engine restarts in the log | none |

Lessons:

- **Two starts of the unchanged build are your baseline for "same output".** A resident model repeated 10/10. A
  streaming MoE repeated 4-6/10, because its adaptive expert cache moves experts between GPU and CPU, which round
  differently. There, greedy output cannot validate a change. Rely on speed and stability checks.
- **Output can depend on what ran earlier in the session.** Test a differing prompt alone after a fresh start before
  blaming the change.
- **Reproduce before fixing.** One crash appeared only when requests exceeded the slot count, which made the server
  read prompts during decode. Lower load hid it.

## 5. Example: a crash under concurrency

- **Symptom:** one quant logged `verify: timed out at layer 0` under 3 concurrent requests and restarted until the
  server returned 503. Another quant of the same model never did.
- **Cause:** the failing quant lent first-stage expert slots to prompt reading, which switches the decode graph. The
  pipelined decode path never checked for that switch.
- **Fix and evidence:** refresh the state before each pipelined launch. Failed jobs went from 17 of 50 to 0 of 50, a
  75-job soak passed, and speed stayed within noise.

The lesson generalizes: a quant or conversion that changes memory layout can take engine paths the stock model never
hits. Soak-test new files at full concurrency.

## 6. Proposing a change upstream

Follow the project's contributing guide and agent policy first. Practices that held up:

1. Draft the title and body in a file and review the exact text before posting. If you are an agent, get approval
   first.
2. Search open and closed issues and PRs first, and join an existing thread when one covers the problem.
3. Keep to one problem per PR. Sections: problem and result, related discussion, approach, validation (passed, failed and not
   run kept apart), limits.
4. Build every backend the change touches and run the project's full check. Report each step, including failures that
   come from upstream code.
5. Give numbers only as measured, with hardware and exact flags. Mark conclusions from reading code as unconfirmed.
6. Give each benchmark row its provenance: build hash, model files and hashes, and conversion. Drop rows you cannot
   source.
7. GitHub shows single newlines in PR bodies as line breaks, so join wrapped lines before posting.
