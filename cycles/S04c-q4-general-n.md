# S04c: Q4 General-n Deepening (Route B Investigation)

**Question:** Can Route B (log-discriminant superadditivity + finite Cramér-Rao) prove the general-n Stam inequality?

**Status:** Complete

## Key Negative Result
**Route B is NOT viable.** Two fatal obstacles:

1. Log-discriminant superadditivity χ_n(p ⊞_n q) ≥ χ_n(p) + χ_n(q) is FALSE.
   - Counterexample n=2: σ_p = σ_q = 3 gives χ(r) = (1/2)log(24) < (1/2)log(12) + (1/2)log(12)
   - Structural reason: log is concave, σ is additive, log(σ_p+σ_q) < log(σ_p) + log(σ_q)

2. Finite Cramér-Rao bound χ_n ≤ F(1/Φ_n) for concave F does not exist.
   - For n=3: χ_3 = (1/6)log(1/Φ_3) + (1/3)log σ + const
   - σ is a free parameter independent of 1/Φ_3

## Positive Results (Route A Support)

### Cauchy-Schwarz Tightness
For all n ≥ 2 centered: 1/Φ_n ≤ 8σ/(n(n-1))²
Equality at κ_k = 0 for k ≥ 3. Verified n = 2,3,4,5.

### n=5 Biquadratic Computation
κ_4 = e_4 - (3/20)σ². With u = κ_4/σ²:
1/Φ_5 = σ/50 - 4σ · φ_5(u), where φ_5(u) = 2u²/(3-10u)
φ_5 is convex on domain, φ_5(0) = φ_5'(0) = 0.

### Pattern (n=4 vs n=5)
- n=4: φ_4(u) = u²/(1+6u)
- n=5: φ_5(u) = 2u²/(3-10u)
Both rational, convex, vanishing at origin with vanishing derivative.

### General κ_4 Formula
κ_4 = e_4 - ((n-2)(n-3))/(n(n-1)) · σ²/2
Verified: n=4 gives 1/12, n=5 gives 3/20.

## Deliverables
- Results NOT yet written to blackboard (agent ran out of write access)
- Key formulas captured in this cycle file for transfer to blackboards/1.md

## Next Steps
1. Update blackboards/1.md with n=5 computation and Route B ruling-out
2. Seek general formula for a_n, b_n in φ_n(u) = c_n u²/(a_n + b_n u)
3. Route A for general n: prove convexity of φ_n for all n
