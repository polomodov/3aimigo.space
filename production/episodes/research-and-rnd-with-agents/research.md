# S1E18 · Research and R&D with agents

The [hosts’ research notes](https://github.com/polomodov/polomodov/blob/457dcc254d4bc30a47343addd5972023367f6fc5/docs/research/2026-12-10-3-aimigo-research-and-rnd.md) are dated 10 December 2026. They supply the seven discussion blocks and the proposed two-week trial. The 45 minutes are a planning estimate. No broadcast time is confirmed.

## Sources checked on 16 December 2026

- [Nicholas Carlini, Anthropic](https://www.anthropic.com/research/building-c-compiler), 5 February 2026. The project author reports that 16 agents working on a C compiler ran into the same bug when building Linux. Varying which files GCC compiled helped isolate failures. Use this as an example of dividing work with a reference implementation. The project does not establish a general speedup.
- [Andrej Karpathy, autoresearch](https://github.com/karpathy/autoresearch). The project README describes five minutes of training per run and a validation score in bits per byte. Startup and compilation are outside the training budget. Compare this automatic check with the proposed VR comfort test. The latter is a discussion example.
- Alexander Polomodov’s companion article, dated 17 December 2026, is available by direct link in [English](https://polomodov.tech/en/2026-12-17-research-and-rnd-with-agents/) and [Russian](https://polomodov.tech/2026-12-17-research-and-rnd-with-agents/). Its proposed trial compares time to a decision and cost per reproducible result with earlier work. A single question over two weeks can reveal problems in a team’s process. It cannot establish a general effect.

## What would change our minds?

Ask for an example where adding agents shortened a decision even though the team had no automatic test. Conversely, when a fast test exists, check whether duplicate work or a backlog of reviews still makes the whole project take longer.
