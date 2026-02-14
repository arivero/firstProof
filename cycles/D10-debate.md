# D10 Debate: Preconditioner choice for Q10

Date: 2026-02-14

## Question
Is the complete-data Kronecker preconditioner the right choice, or would a simpler regularization-only preconditioner P = λ(Iᵣ ⊗ K) be better?

## Current position
The complete-data preconditioner is superior because it captures the data-fitting structure, not just the regularization. The condition number of P_prec^{-1}A depends on how well the sampling pattern approximates uniform sampling. For reasonably distributed observations, the complete-data preconditioner should give fast convergence (few CG iterations). The simpler regularization-only preconditioner would converge slowly when the data-fitting term dominates (small λ), which is the typical operating regime.

## What would change my mind?
- If the eigendecomposition of Z^TZ is unstable or Z^TZ is ill-conditioned (unlikely since r is small and Z comes from a Khatri-Rao product).
- If there's an even better preconditioner exploiting the specific structure of SSᵀ (possible but likely application-dependent and harder to describe generically).
