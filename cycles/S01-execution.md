# S01 Execution: Φ⁴₃ variance computation (Q1)

Date: 2026-02-14

## Work performed
- Computed Var[∫:φ³:ψ dx] = 6∫∫ C(x,y)³ ψ(x)ψ(y) dx dy
- UV analysis: C ~ |x−y|^{−1} in d=3 ⟹ C³ ~ |x−y|^{−3} ⟹ ∫r^{−1}dr → ∞ (log divergence)
- Non-perturbative: anomalous dimension η ≈ 0.036 worsens divergence (η > 0)
- Kakutani criterion: Var = ∞ ⟹ φ_ψ ⊥ φ
- d=2 comparison: C ~ log|x−y|, C³ integrable, equivalence (Barashkov-Gubinelli 2021)

## Artifacts
- `blackboards/5.md`: 148 lines

## Discovery flag
- **no**: The log-divergence follows standard power counting.

## Spawned cycles
- `C01-Q1`: promote into manuscript when rigorous non-perturbative bound available
