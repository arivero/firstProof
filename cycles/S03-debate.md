# S03 Debate: Are the swap rates always positive?

Date: 2026-02-14

## Question
The Hecke-derived swap rate K_i(μ, s_iμ) = (t−ξ)/((1+t)(1−ξ)) requires ξ < 1 or ξ > t for positivity. Is this always satisfied?

## Working answer
For 0 < t < 1 and x_i > 0: ξ = t^d · x_{i+1}/x_i where d = μ_i − μ_{i+1} ≥ 1. When d ≥ 1 and x ratios are generic, ξ ≠ 1, so the rate is well-defined. Positivity holds when ξ < 1 (which occurs for t < 1 and moderate x-ratios).

## Next check
Verify for all 6 edges in the n=3 chain that rates are positive for generic (t, x₁, x₂, x₃).
