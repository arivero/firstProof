# D06 Red Team: ε-light discovery risks

Date: 2026-02-14

## Failure modes
- Vertex correlation kills concentration:
  - Mitigation: star graph analysis shows worst case is manageable; try matrix Freedman with vertex filtration
- Result already known:
  - Mitigation: search Spielman group publications; if known, cite and move to next question
- Constant c depends on graph class:
  - Mitigation: the question asks for universal c; if impossible, document the obstruction
- PSD condition too global:
  - Mitigation: decompose into edge contributions and use union bound over net on unit sphere
