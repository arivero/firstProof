# S04d — Q4 General-n: n=6 Cumulant Structure

**Type:** Study
**Date:** 2026-02-14
**Question:** Q4 (Finite free Stam inequality)
**Target:** Compute κ₆ for n=6; set up Φ₆ computation on κ₆=0 subfamily

## Results

### κ₆ formula for n=6 (centered biquadratic)
$$κ_6 = e_6 - \frac{σ e_4}{15} + \frac{2σ^3}{225}$$

Derivation: e₆(r) = e₆(p) + e₆(q) + (1/15)(σ_p e₄(q) + e₄(p) σ_q). Solving for additive cumulant κ₆ = e₆ + aσ³ + bσκ₄ gives a = -1/225, b = -1/15.

### κ₆ = 0 one-parameter subfamily
e₆ = (σ/15)(κ₄ + σ²/15). At κ₄ = 0: e₆ = σ³/225.

### Leading term confirmed
1/Φ₆|_{κ₄=κ₆=0} = 2σ/225 = 8σ/(6·5)². ✓

### φ₅''(0) correction
S04c agent error corrected: φ₅''(0) = 4/3 (not 2/3). Direct: φ₅(u) = (2/3)u² + O(u³), so φ₅''(0) = 2·(2/3) = 4/3.

### Pattern: φ_n''(0) = 2c_n/a_n
n=4: 2·1/1 = 2. n=5: 2·2/3 = 4/3.

## Not completed
Explicit Φ₆ as function of (σ, κ₄) on κ₆=0 subfamily. Requires computing A_a = g(a)/p'(a) for 3 root-pairs and expressing 1/Φ₆ = 1/(2Σ A_k²) in terms of elementary symmetric functions. Setup on blackboard 2.

## Deliverable
Blackboard 2 overwritten with n=6 Route A investigation (258 lines).

## Status
**Partial.** Cumulant structure complete; Φ₆ computation pending.
