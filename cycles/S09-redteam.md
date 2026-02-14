# S09 Red Team: Rank-1 tensor scaling study failure modes

Date: 2026-02-14

## Failure modes
- Flattening minors insufficient (need higher syzygies):
  - Mitigation: for rank-1 tensors, 2×2 minors of ALL flattenings are known to be sufficient (Landsberg's tensor textbook)
- Q-dependence not fully eliminated:
  - Mitigation: the extended tensor T factors as Λ ⊗ Q in a mode-separated way; minors capture Λ-rank directly
- Genericity assumption too strong:
  - Mitigation: the question explicitly assumes Zariski-generic A; this is exactly the hypothesis needed
