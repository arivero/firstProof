# D10 Red Team: Q10 risks

Date: 2026-02-14

## Failure modes
- Matvec analysis has an error in the Kronecker identity:
  - Mitigation: verify (A ⊗ B) vec(X) = vec(BXAᵀ) carefully with dimension checks in S10.
- Complexity claim is wrong because some step is actually O(N):
  - Mitigation: trace every step; the critical path is scatter/gather through observed entries (O(qr)), never through the full tensor.
- The question expects a specific preconditioner that we don't identify:
  - Mitigation: Present the complete-data preconditioner as primary, mention the regularization-only alternative, and discuss trade-offs.
- Missing the MTTKRP computation cost:
  - Mitigation: B = T̄Z is given as input to the subproblem (already computed in the ALS outer loop). Note this explicitly.
- The system might not be positive definite (K is only PSD, not PD):
  - Mitigation: Note that if K is singular, a small ridge can be added, or work in the range of K. The system is PSD by construction.
