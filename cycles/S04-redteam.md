# S04 Red Team: Q4 study risks

Date: 2026-02-14

## Failure modes
- n=3 proof has an algebra error in the Φ₃ formula:
  - Mitigation: verified step-by-step; a⁴+b⁴+c⁴ = 18e₂² and D² = Δ both checked against standard discriminant formulas.
- Translation invariance of ⊞ₙ assumed without proof:
  - Mitigation: follows from c₁ = a₁+b₁ (the mean is additive). Centering then convolving = convolving then centering.
- The general-n approach may fail because 1/Φₙ is NOT concave in the cumulants:
  - Mitigation: the approach via finite de Bruijn identity is independent of concavity. It requires only a differential identity + monotonicity.
- The n=2 equality might be misleading about the general structure:
  - Mitigation: n=3 gives strict inequality, confirming the expected behavior. The bound tightens with increasing n.
