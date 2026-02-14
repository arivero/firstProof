# S03 Red Team: Q3 Markov chain study risks

Date: 2026-02-14

## Failure modes
- Weight ratios don't match F*_μ/P*_λ:
  - Mitigation: explicit verification needed for n=3 case
- Swap rates negative for some parameter values:
  - Mitigation: restrict to the Hall-Littlewood regime 0 < t < 1, x_i > 0
- Chain not irreducible:
  - Mitigation: S₃ connected under adjacent transpositions; distinct parts ensure all swaps nontrivial
