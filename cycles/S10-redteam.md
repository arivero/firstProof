# S10 Red Team: PCG derivation risks

Date: 2026-02-14

## Failure modes
- Kronecker identity applied incorrectly:
  - Mitigation: dimension check at every step. $(Z \otimes K)$ is $N \times nr$, $\operatorname{vec}(\tilde{W})$ is $nr \times 1$, result is $N \times 1$ ✓. $(Z^\top \otimes K)$ is $nr \times N$, $\operatorname{vec}(U)$ is $N \times 1$, result is $nr \times 1$ ✓.
- Sparse scatter/gather has index confusion (mode-k unfolding ordering):
  - Mitigation: entry $(i_s, m_s)$ maps to position $m_s \cdot n + i_s$ in column-major vectorization. The scatter/gather loops over observed entries, not positions. Ordering is handled by the index set.
- Preconditioner factorization error:
  - Mitigation: verified $(I_r \otimes K)[(Z^\top Z) \otimes K] = (Z^\top Z) \otimes K^2$ by expanding the Kronecker product. $(A \otimes B)(C \otimes D) = AC \otimes BD$.
- MTTKRP cost not accounted for:
  - Mitigation: $B = \bar{T}Z$ is computed in the outer ALS loop, not in the CG inner loop. Stated as precomputed input.
