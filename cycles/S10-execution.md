# S10 Execution: PCG derivation for Q10 (RKHS CP subproblem)

Date: 2026-02-14

## Work performed
- Derived efficient matrix-vector product for the system matrix $\mathcal{A} = (Z \otimes K)^\top \Omega (Z \otimes K) + \lambda(I_r \otimes K)$
- Key insight: route forward/backward maps through observed entries only, avoiding $O(N)$ cost
- Derived complete-data Kronecker preconditioner with joint eigendecomposition
- Wrote full PCG algorithm with complexity analysis

## Artifacts produced
- `blackboards/0.md`: Complete derivation (~120 lines)

## Commands run
(none — pure derivation)

## Result
- Complete PCG algorithm for Q10 with:
  - Matvec: $O(n^2 r + qr)$ per iteration
  - Preconditioner: $O(n^2 r + nr^2)$ per application
  - Setup: $O(n^3 + Mr^2 + r^3)$ one-time
  - No $O(N)$ computation anywhere
  - vs. baseline direct solve $O(n^3 r^3)$
- Ready for promotion to satellite paper `papers/q10/main.md`

## Promotion candidate (pointer)
- Location: `blackboards/0.md` (full document)
- All sections promotable: Setup, Key Identity, CG Applicability, Efficient Matvec, Preconditioner, Complexity Summary, Algorithm

## Discovery flag
- Did this computation reveal something unexpected? **no**
- The derivation follows standard NLA techniques (Kronecker identities, sparse scatter/gather, joint eigendecomposition). No surprises, but the combination is clean and complete.

## Spawned cycles
- `C10`: promote blackboard to `papers/q10/main.md`
