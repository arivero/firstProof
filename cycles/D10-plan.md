# D10 Plan: Q10 — Preconditioned CG for RKHS-constrained CP decomposition

Date: 2026-02-14

## Goal
Deep-dive into Q10 (Kolda). Define the algorithmic solution, identify the key mathematical structures enabling efficient computation, and spawn an S-cycle to write the full derivation.

## Novelty candidates (shortlist)
1. Efficient matrix-vector product exploiting Khatri-Rao + kernel structure through the sparse observation mask
2. Complete-data Kronecker preconditioner using joint eigendecomposition of K and Z^TZ

## Decision criteria
- Q10 is the most tractable question (algorithmic, not existence/impossibility).
- The answer requires: (a) CG formulation, (b) efficient matvec, (c) preconditioner choice, (d) complexity analysis.
- All components draw on standard NLA techniques applied to a specific structured system.

## What Goes Where
- D10 defines the claim and scope.
- S10 writes the full derivation to `blackboards/q10-pcg.md`.
- Later C-cycle promotes to `papers/q10/main.md`.

## Allowed files (edit/write)
- `cycles/D10-*.md`
- `cycles/index.md`
- `docs/research-log.gz` (append via `scripts/log-entry.sh`)
- `docs/research-state.md`

## Forbidden files (do not edit)
- Bibliography ledger: `paper/bibliography.md`
- `sources/`

## Expected spawns
- `S10`: Full derivation of the PCG method for the RKHS CP subproblem
  - Deliverable: complete algorithm + complexity analysis in `blackboards/q10-pcg.md`

## Acceptance criteria
- One-sentence novelty claim about the algorithmic approach.
- Key insight identified: how the observation mask S interacts with Kronecker structure.
- S10 spawned with concrete deliverable.
