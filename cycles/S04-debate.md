# S04 Debate: Is the n=3 proof strategy generalizable?

Date: 2026-02-14

## Question
The n=3 proof exploits: (1) additivity of e₂, e₃ for centered polynomials, (2) a specific formula for 1/Φ₃ in terms of σ=-e₂ and τ=e₃, (3) Cauchy-Schwarz. Does this generalize to n≥4?

## Working answer
Partially. At n=4, e₄ is NOT additive (has a cross-term (1/6)e₂(p)e₂(q)). One must work with the true finite free cumulants κₖ, which ARE additive by definition. The formula for 1/Φₙ in terms of κₖ becomes increasingly complex. However, the n=3 proof suggests that 1/Φₙ may be concave as a function of the cumulants, which would suffice. The concavity of 1/Φ₃ in (σ,τ) with σ fixed is manifest (it's -3τ²/(2σ²), a downward parabola in τ).

## Next check
Compute 1/Φ₄ symbolically in terms of finite free cumulants and check concavity. If concave, the general proof likely exists via the same approach.
