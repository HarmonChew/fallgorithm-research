# Research issue review

Reviewed against fetched `origin/main` at `87487f0ac20403bc07066af93dce0b8bf9b3763d` on 14 December 2026. The public repository has been renamed. The following are recommendations for the owner. No issue or discussion was closed.

## [#5 · Uncapped greedy games](https://github.com/HarmonChew/fallgorithm-research/issues/5)

The original launcher still requires a [positive frame limit](src/block_stack_ai/runner.py#L453-L456). The initial greedy games reached game over under that limit. They did not demonstrate support for a null limit. Retire this request as unplanned if the owner agrees. The historical launcher feature is outside the final agents' benchmark.

## [#12 · Experiment 003 provenance](https://github.com/HarmonChew/fallgorithm-research/issues/12)

Both findings were fixed in [92c1a7d](https://github.com/HarmonChew/fallgorithm-research/commit/92c1a7d81c1780b97693ed0fe271e02f568b9320). The two review threads were still unresolved when checked.

- [Commit object check](https://github.com/HarmonChew/fallgorithm-research/pull/11#discussion_r4130790331). Previously a tree ID could pass a tree lookup. The [current implementation](experiments/003-tetris-aware-agent/probes/evidence.py#L274-L280) now requires a commit object before resolving its tree. Both [regression tests](tests/test_unit.py#L4957-L4998) passed.
- [Live identity check](https://github.com/HarmonChew/fallgorithm-research/pull/11#discussion_r4130790339). A construction-time snapshot used to survive agent replacement. The [current implementation](src/block_stack_ai/live.py#L94-L106) takes a fresh snapshot on each BEGIN before building the agent. It also rejects a [stale live session](src/block_stack_ai/live.py#L73-L86). The [reload tests](tests/test_live.py#L490) passed.

## [#13 · Early comparisons](https://github.com/HarmonChew/fallgorithm-research/issues/13)

The score is the arithmetic mean of final points per episode. The Tetris rate is four times the number of four-line clears divided by all lines cleared across that agent's games. Zero lines gives no defined rate. Only 003 retained the clear-size breakdown.

| Experiment | Agent | Games | Mean points | Tetrises | Share of lines |
|---|---|---:|---:|---:|---:|
| [000](experiments/000-connection/result.json) | Script, seed 42 | 1 | 0 | 0 | Undefined |
| [001](experiments/001-greedy-heuristic/notes.md#L70-L73) | Random | 10 | 162.9 | Unreported | Undefined |
| [001](experiments/001-greedy-heuristic/notes.md#L70-L73) | Greedy | 10 | 106,621.9 | Unreported | Unreported |
| [002](experiments/002-path-aware-lookahead/notes.md#L126-L129) | Greedy | 10 | 106,621.9 | Unreported | Unreported |
| [002](experiments/002-path-aware-lookahead/notes.md#L126-L129) | Lookahead | 10 | 2,822,959.9 | Unreported | Unreported |
| [003](experiments/003-tetris-aware-agent/notes.md#L454-L467) | Frozen lookahead | 10 | 2,822,959.9 | 2 | 8 / 9,128 = 0.0876% |
| [003](experiments/003-tetris-aware-agent/notes.md#L454-L467) | Tetris-oriented | 10 | 567,266.2 | 10 | 40 / 3,495 = 1.1445% |

000 was a 31-frame connection test. Experiments 001–003 each used even seeds 2 through 20. Their frame limits were 60,000 for 001 and 200,000 for 002 and 003. One lookahead game reached the cap. Within 003 the new objective increased four-line clears but lost survival and points. These experiments predate the final rules and timing model.
