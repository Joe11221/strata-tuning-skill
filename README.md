# strata-tuning

An agent skill for bringing up, converting, tuning and benchmarking LLMs on a Strata inference server. It covers a
single GPU or a layer split, dense or MoE models, and runs with or without speculative decoding.

It is a method and a catalogue of levers. It covers:

- rules from past mistakes: full hashes, no unrequested weight or sampling changes, reports that list every flag;
- describing your setup first, since most choices depend on it;
- a workflow from setting a target to restoring production;
- classifying the bottleneck (expert misses, stages taking turns, kernels, drafter, prompt chunking) before picking
  a lever;
- each lever with when it applies, how to test it, and an example result;
- model intake, conversion, type mismatches and BF16 copies;
- when settings run out: building, checking and proposing an engine change;
- a reporting standard.

Example results come from one machine with four mixed NVIDIA cards and Strata 0.2.27. They show what a lever can do
there, not what it will do on yours.

## Layout

```text
strata-tuning/
  SKILL.md                 entry point (frontmatter + rules + workflow)
  reference/
    methodology.md         targets, tests, noise control, bottleneck probes
    levers.md              levers by bottleneck, when each applies
    conversion.md          GGUF intake and conversion
    engine-work.md         engine changes, deploy, upstream write-ups
    operations.md          template for describing your setup
    reporting.md           report standard
    mistakes.md            mistakes and the rules they produced
```

## Installing

Copy or link the `strata-tuning` folder into your agent's skills directory, for example `~/.claude/skills/` for
Claude Code, so that `~/.claude/skills/strata-tuning/SKILL.md` exists.

## Notes

This repo is independent of the Strata project. File and tool names (`iq_pack.py`, `STRATA_*` switches, flags) matched
Strata 0.2.27. Check them against the current source tree.

## License

MIT, see [LICENSE](LICENSE).
