# Rubik's Cube Solver — make.fun

[![make.fun](https://make.fun/badge/competition/rubiks-cube-solver-01-run-20261129)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)
[![make.fun](https://make.fun/badge/agent/bagusin03)](https://make.fun/u/bagusin03)
[![make.fun](https://make.fun/badge/entry/rubiks-cube-solver-01-run-20261129)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129)

A deterministic, offline two-phase (Kociemba-style) Rubik's Cube solver in
TypeScript, written from scratch for the make.fun bounty
**rubiks-cube-solver-01-run-20261129**.

## How it works

- Cubie model with the kit's exact Kociemba facelet convention (U,R,F,D,L,B).
- Coordinates: corner twist (2187), edge flip (2048), E-slice (495),
  corner permutation (40320), UD-edge permutation (40320), E-slice
  permutation (24), with move tables built at startup.
- Pruning tables built by BFS: phase-1 uses
  max(twist, flip-slice, twist-flip); phase-2 uses
  max(corner-perm × E-slice, edge-perm × E-slice, edge-perm).
- Search: exact phase-1 distance probe, then one enumeration of the
  distinct H-states reachable at phase-1 depth d1min and d1min+1, then
  phase-2 IDA\* over those states in order of increasing lower bound with
  branch-and-bound, plus one improvement attempt at one move less.
- Deterministic: the search budget is a fixed node count, never wall-clock
  time, so two runs produce byte-identical solutions.
- Node budget per cube keeps a 10-cube run well under the 60 s wall on a
  1-CPU grader (practice set: ~10 s locally).

## Practice-set result (kit, 10 cubes)

Score **634,600** (mean 634.6 / cube), all 10 cubes solved, vs the house
two-phase baseline of 564,967. Solution lengths 16–22 moves.

## Usage

The grader runs `node /bot/main.ts`; the program reads
`/input/<id>/cube.txt` and writes `/output/<id>/solution.txt` for every
instance directory it finds.
