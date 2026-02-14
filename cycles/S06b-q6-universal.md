# S06b — Q6 Universal Constant Investigation

**Type:** Study
**Date:** 2026-02-14
**Question:** Q6 (ε-light subsets)
**Target:** Remove d_max dependence from c in the ε-light subset theorem

## Summary

Investigated 7 routes to remove d_max dependence from the constant c:

1. **Scalar + ε-net:** Dead. Net size (3/δ)^n overwhelms scalar concentration O(ε²).
2. **Matrix Bernstein (intrinsic dimension):** Dead. No improvement over Freedman.
3. **Degree-normalized sampling:** Dead. Trades d_max for δ_min.
4. **Lovász Local Lemma:** Dead. ε-lightness is spectral, not per-vertex decomposable.
5. **Refined Matrix Freedman:** Stuck. Same d_max bottleneck.
6. **Partition + recursion:** Same issue. Concentration still needs d_max.
7. **Greedy/BSS potential:** **OPEN.** Most promising deterministic route.

## Key Insight

All probabilistic approaches face a fundamental bottleneck: x^T L_S x is a degree-2 polynomial in the ξ_v, and its concentration rate is governed by ‖B(x)‖_op ≤ max_v ℓ_v(x), which can equal λ_max(L) for star-like graphs (eigenvector localization at hubs).

## Most Promising Direction

BSS-style barrier potential for vertex selection. Adapting the Batson–Spielman–Srivastava edge sparsification framework to vertex selection could bypass concentration bottleneck entirely.

## Deliverable
Blackboard 3 overwritten with detailed analysis (274 lines).

## Status
**Complete.** No universal constant proved; best remaining route identified.
