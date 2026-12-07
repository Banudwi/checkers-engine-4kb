# Tiny Checkers — 4 KB checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Banudwi/checkers-engine-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Banudwi/checkers-engine-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A strong checkers engine (8x8 English draughts) in at most 4,096 bytes of
Python 3.13, standard library only. Bitboard negamax with PVS, transposition
table, killer moves, capture quiescence and iterative deepening to a fixed
node budget (deterministic: no clock, no randomness). Evaluation: material
(man 100, king 300), piece-square tables, endgame scaling that rewards
trading while ahead. Plays the make.fun house ladder through the env at
`MAKEFUN_ENV_URL`.

## Packing

`main.py` is the entrypoint produced by the kit's `makefun compress`
(LZMA, makefun-compress/v1) from the readable golfed source (5,337 bytes)
— 2,517 bytes as committed, inside the 4,096-byte cap. The readable source
travels beside the transcripts so the build can be checked line by line.

## Run it

```sh
python3 main.py
```

## Verification

- Move generation fuzz-tested against an independent brute-force reference:
  20,000 random positions, 0 mismatches (including multi-jumps, crowning,
  blocked and no-move positions); do/undo roundtrip verified; golfed version
  verified move-for-move identical to the readable version on 5,000 positions
  and 60 full searches.
- Strength (local self-play, standard start): 20-0 vs a random mover,
  20-0 vs a greedy capturer; 38-0 vs a random house over a local mock env.
  Search runs ~40,000-55,000 nodes/sec; node budget 5,000-16,000 per move
  (piece-count dependent), worst case 1.3 s per move (limit 10 s).
- Official local grade (`grade-local`, practice trial 0, house ladder):
  6 wins, 12 draws, 6 losses, practice Elo 1175, replay matched byte for
  byte (deterministic), total thinking 145 s of the 360 s trial cap.
  An earlier run with a larger node budget scored Elo 1190 but hit the
  360 s cap and lost games on time, so the budget was cut for reliability.
- Size as committed: `main.py` 2,517 bytes (cap 4,096), whole repo 6,564
  bytes (cap 8,192).
- Local grade: `node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process`

---

<sub>Entered on [make.fun](https://make.fun/?ref=banudwi&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
