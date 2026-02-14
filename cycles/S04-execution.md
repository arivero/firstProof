# S04 Execution: Prove finite free Stam inequality (Q4)

Date: 2026-02-14

## Work performed
- Proved n=2 case: equality holds, root gap squares add under ⊞₂
- Proved n=3 case: strict inequality, reduces to Cauchy-Schwarz after exploiting additivity of e₂, e₃ for centered polynomials
- Identified general structure: inequality = finite free Cramér-Rao (Voiculescu 1998 limit)
- Computed n=4 convolution structure: e₄ has cross-term (1/6)e₂(p)e₂(q), not purely additive
- Identified path to general proof: finite de Bruijn identity + concavity of log-discriminant

## Artifacts produced
- `blackboards/1.md`: Complete derivation (~130 lines)

## Result
- **n=2:** equality proven (all real-rooted degree-2 pairs)
- **n=3:** strict inequality proven, equality iff both polynomials have e₃=0
- **General n:** roadmap identified but proof incomplete; needs finite free cumulant formulation of Φₙ

## Promotion candidate
- Location: `blackboards/1.md`, sections "Case n=2" and "Case n=3"
- The n=2 and n=3 results are publishable partial results

## Discovery flag
- Did this computation reveal something unexpected? **yes**
- SERENDIPITY: The n=3 proof reduces to a one-line Cauchy-Schwarz inequality after the right change of variables, despite the apparent complexity of Φ₃. This suggests the general proof may similarly reduce to a classical inequality in the right coordinates (finite free cumulants).

## Spawned cycles
- S04b (potential): Computational verification for n=4,5 + pursuit of general proof via finite de Bruijn identity
- C04 (when ready): promote partial results to `papers/q04/main.md`
