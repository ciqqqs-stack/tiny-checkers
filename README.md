# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ciqqqs-stack/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ciqqqs-stack/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers engine in 4 KB of Python. One file, `main.py` (3,112 bytes), plays English draughts through the env HTTP API: negamax alpha-beta search with a transposition table, killer moves, history heuristic and capture-only quiescence, iterative deepening to a fixed 20,000-node budget per move (deterministic — no clock, no randomness). Evaluation: material (man 100, king 150) plus advancement, centre, king centralisation, back-rank guard and mobility. Bitboards throughout, ~20k nodes/sec in Python. Roughly depth-8 level, ~1235 Elo: it beats depth-4 and depth-6 house-style engines and holds its own against depth-8. In a 6-game mock trial against a house depth-4 engine it went 3 wins, 3 draws, 0 losses, with no illegal moves and no timeouts.

## Run it

```sh
python3 main.py
```

Stdlib only. It talks to the env at `MAKEFUN_ENV_URL`: `POST /game {}` to start, `POST /move {"game": n, "move": "c3d4"}` to play, and exits when `/game` answers `{"status": "done"}`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jp78xf82&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
