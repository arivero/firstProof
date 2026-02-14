# D04 Red Team: Q4 discovery risks

Date: 2026-02-14

## Failure modes
- Connection to free Stam inequality may be superficial:
  - Mitigation: check whether the normalization $\Phi_n = n^3 \Phi^*$ is exact or only asymptotic. The finite-$n$ corrections matter.
- Computational verification may be misleading:
  - Mitigation: use exact arithmetic (symbolic computation) for small $n$, not just floating point. Sample edge cases (nearly-degenerate polynomials).
- Proof approach may require deep MSS machinery beyond our reach:
  - Mitigation: try direct algebraic approaches first (expanding the convolution formula, using resultant/discriminant identities). Fall back to computational verification if a proof eludes us.
- The $n = 2$ equality may be a degenerate case:
  - Mitigation: check whether $n = 3$ gives strict inequality or equality. If always equality, the structure is much simpler.
