# S02: Q2 Universal Whittaker Function (Rankin-Selberg)

**Question:** Does there exist a universal Whittaker function for Rankin-Selberg integrals?

**Status:** Complete

## Deliverables
- blackboards/0.md: 199 lines, JPSS newform theory, conductor analysis, GL₃×GL₂ computation
- Prediction: YES (80% confidence, up from 60%)

## Key Finding
The JPSS newform W°_Π serves as universal Whittaker function via the u_Q conductor-matching mechanism. For GL_n × GL_{n-1}, the local integral Z(s, W°_Π, W°_Π') produces the correct L-factor L(s, Π × Π') when conductors are compatible (c(Π') ≤ c(Π)).

## Obstacles Identified
1. Conductor mismatch: when c(Π') > c(Π), u_Q twist alone may not suffice
2. Supercuspidal pairs: JPSS theory guarantees newform exists but explicit test vectors are case-dependent
3. Archimedean places: different framework (Jacquet-Shalika)

## References
- Jacquet-Piatetski-Shapiro-Shalika (JPSS), 1981
- Matringe, 2013 (test vectors for GL_n)
- Miyauchi, 2014 (conductor formula)
