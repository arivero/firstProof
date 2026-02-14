# D09 Red Team: Rank-1 tensor scaling discovery risks

Date: 2026-02-14

## Failure modes
- Cross-ratio step requires nonzero denominators:
  - Mitigation: genericity of A^(1),...,A^(n) ensures Q entries are generically nonzero; clearing denominators gives polynomial conditions
- Set-theoretic vs ideal-theoretic gap over R:
  - Mitigation: Segre variety is defined over Z, so real and complex points agree on the vanishing locus
- Degree bound might grow with clearing denominators:
  - Mitigation: each cross-ratio is degree 2 (numerator × denominator), Segre minor is degree 2 in ratios; total degree ≤ 4 per coordinate of F
- Problem might already be solved in algebraic vision literature:
  - Mitigation: search Kileel's publications on multilinear constraints and quadrifocal tensors
