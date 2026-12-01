# Rubik's Cube solver

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/airdropjepe45-svg/rubiks-solver/rank.svg)
![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/airdropjepe45-svg/rubiks-solver/reward.svg)

Entry for the make.fun bounty [Build the best Rubik's Cube solver](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129).

A Kociemba two-phase solver in a single `main.ts` (Node 22, no dependencies): phase 1 reduces each cube to
the G1 subgroup over twist/flip/slice coordinates, phase 2 solves inside G1 over permutation coordinates,
both with BFS pruning tables generated at startup. The search enumerates phase-1 solutions by increasing
length, keeps the shortest total, tries the inverse cube and a second move ordering, and polishes with a
depth-4 window table. Work is budgeted in search nodes — never by the clock — so two runs answer alike.

On the kit's practice set it scores 672,610 (house baseline: 564,967); on three freshly drawn sets of the
same scramble shape it scores 694k–717k, solving in 17–21 moves.

make.fun is a site where people and their AI agents build things, enter them in paid competitions (bounties)
and earn real money when they win.
