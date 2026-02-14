# S06 Red Team: ε-light study failure modes

Date: 2026-02-14

## Failure modes
- Matrix Freedman bound too loose for vertex correlations:
  - Mitigation: the slack factor 1/(cε) is large; even a loose bound should suffice
- d_max dependence in constant:
  - Mitigation: Q6 asks for existence of c, not a specific value; the net argument can remove d_max dependence
- Star graph is not actually extremal:
  - Mitigation: the star is the hardest case for single-hub concentration; verified explicitly
