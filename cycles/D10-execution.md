# D10 Execution: Q10 — Preconditioned CG for RKHS-constrained CP decomposition

Date: 2026-02-14

## Decision
- Chosen target: Efficient preconditioned CG solver for the mode-k RKHS subproblem in CP decomposition with missing data
- Why now: Highest-tractability question; algorithmic answer using standard NLA building blocks

## One-sentence novelty claim (non-manuscript)
The sparse observation mask SSᵀ destroys global Kronecker structure, but the matrix-vector product can still be computed in O(n²r + qr) by routing through the observed entries only, and the "complete-data" Kronecker preconditioner (Z^TZ) ⊗ K² + λ(Iᵣ ⊗ K) admits O(n²r + nr²)-cost application via joint eigendecomposition.

## Scope disclaimer
This is an algorithmic/methodological answer, not a theorem. The answer explains *how* to solve the system efficiently and *why* it works, with complexity analysis.

## Key structural insight
The system matrix is:
  A = (Z ⊗ K)ᵀ SSᵀ (Z ⊗ K) + λ(Iᵣ ⊗ K)

**Matvec:** For v = vec(W̃), W̃ ∈ R^{n×r}:
1. Compute P = KW̃. Cost: O(n²r).
2. For each observed entry s at position (iₛ, mₛ): uₛ = Z_{mₛ,:} · P_{iₛ,:}. Cost: O(qr).
3. Scatter back: for each row i, accumulate Σₛ uₛ · Z_{mₛ,:} over observed entries in row i → gives UZ ∈ R^{n×r}. Cost: O(qr).
4. Compute K(UZ). Cost: O(n²r).
5. Add regularization λKW̃. Total output: vec(K·UZ + λKW̃).
**Per-iteration cost: O(n²r + qr).**

**Preconditioner:** Complete-data approximation (SSᵀ → I):
  P_prec = (Z^TZ) ⊗ K² + λ(Iᵣ ⊗ K) = (Iᵣ ⊗ K)((Z^TZ) ⊗ K + λI_{nr})
Application via eigendecompositions of K and Z^TZ at cost O(n²r + nr²).
Setup: O(n³ + r³) one-time.

**Total CG complexity:** O(κ · (n²r + qr)) where κ is the condition number of P_prec^{-1}A.

## Witness needed (for S)
- Minimal witness: full self-contained derivation with: Kronecker identities used, step-by-step matvec, preconditioner factorization, complexity table.
- Expected artifact: `blackboards/q10-pcg.md`

## Updates made
- `cycles/index.md`: D10 done, S10 queued
- `docs/research-state.md`: Q10 status updated
- `docs/research-log.gz`: entry appended

## Spawned cycles
- `S10`: Full derivation of PCG method
  - Blackboard slot: `blackboards/q10-pcg.md`
  - Deliverable: Complete algorithm specification + complexity analysis
