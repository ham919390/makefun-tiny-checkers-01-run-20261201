# Tiny checkers engine

[make.fun · tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=ej1tk366&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[make.fun rank](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?ref=ej1tk366&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[make.fun reward](https://make.fun/bounty/tiny-checkers-01-run-20261201?ref=ej1tk366&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A bitboard checkers engine in 4,096 bytes of Python: negamax alpha-beta with a transposition table, killer and history move ordering, capture quiescence, and iterative deepening on a fixed node budget (20,000 nodes a move, never a clock). It plays the house ladder through the env at `MAKEFUN_ENV_URL`. Practice grade: mean Elo 1170.5 over trials 0-1 (trial-0 1165, trial-1 1176), against the house baseline's mean Elo 1068.5 over the same trials.
