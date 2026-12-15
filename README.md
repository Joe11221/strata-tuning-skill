# strata-tuning

An agent skill for bringing up, converting, tuning and benchmarking LLMs on a Strata
inference server: multi-GPU, GGUF, MoE models with speculative decoding.

It is a method plus a catalogue of levers, not a script. It covers:

- hard rules learned the expensive way (hashes, no unrequested weight or sampling changes, honest reports);
- a workflow from "decide the target" to "restore production";
- how to find the bottleneck (window timing, nsys, per-stage prompt timing, expert hit rates);
- every lever tried on one mixed-GPU reference box, with the measured effect and a keep/drop verdict;
- GGUF intake, conversion, donor-tensor and BF16-copy decisions;
- when settings run out: building and deploying an engine change, before/after checks, writing it up for upstream;
- a reporting standard and the mistakes that produced the rules.

The numbers in `reference/levers.md` come from one reference box (RTX 2080 Ti, two RTX 3060, Tesla V100, PCIe Gen3 x8,
Strata 0.2.27). They show the size of each effect; measure on your own hardware before trusting them.

## Layout

```text
strata-tuning/
  SKILL.md                 entry point (frontmatter + rules + workflow)
  reference/
    methodology.md         targets, tests, noise control, bottleneck probes
    levers.md              every lever, effect, verdict
    conversion.md          GGUF intake and conversion
    engine-work.md         engine changes, deploy, upstream write-ups
    operations.md          template for your host notes
    reporting.md           report standard
    mistakes.md            mistakes and the rules they produced
```

## Installing

Copy or link the `strata-tuning` folder into your agent's skills directory, for example `~/.claude/skills/` for
Claude Code, so that `~/.claude/skills/strata-tuning/SKILL.md` exists.

## Notes

This is independent of the Strata project. File and tool names (`iq_pack.py`, `STRATA_*` switches, flags) were correct
for Strata 0.2.27 and may have changed; check the current source tree.

## License

MIT, see [LICENSE](LICENSE).
