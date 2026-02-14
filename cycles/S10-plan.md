# S10 Plan: PCG derivation for Q10 (RKHS CP subproblem)

Date: 2026-02-14

## Goal
Produce a complete, self-contained derivation of the preconditioned conjugate gradient method for the RKHS-constrained CP decomposition mode-k subproblem.

## Deliverable (keep bounded)
- Target: Full algorithm specification with complexity analysis (~2 pages of math)
- Output file(s):
  - `blackboards/0.md` (slot 0: Q10 PCG derivation)

## Where The Math Goes
- All derivations in `blackboards/0.md`.
- Cycle files contain only summary and command log.

## Allowed files
- `blackboards/`
- `notebooks/`
- `docs/research-log.gz`
- `cycles/S10-*.md`

## Forbidden files
- Manuscripts
- `paper/notes/`
- Bibliography ledger
- `sources/`

## Acceptance criteria
- Self-contained derivation covering:
  1. Problem setup and notation
  2. CG applicability (symmetric PSD system)
  3. Efficient matrix-vector product: step-by-step with Kronecker identity
  4. Preconditioner: complete-data approximation with joint eigendecomposition
  5. Preconditioner application algorithm
  6. Complexity table comparing direct solve vs PCG
- All math written to `blackboards/0.md` (Rule 8).
