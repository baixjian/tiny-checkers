# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/baixjian/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/baixjian/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python: 8x8 English draughts, alpha-beta with iterative deepening on a fixed node budget, transposition table, capture-first ordering, quiescence on captures, and a material + advancement + back-rank + centre evaluation. Deterministic: fixed node count, no clock, no unseeded randomness. Stdlib only.

`main.py` is the packed entrypoint, packed from readable source with `makefun compress`; it talks to the env at `MAKEFUN_ENV_URL` and sends moves as square strings (`c3d4`, `a3c5e7`).

<sub>Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
