# D08 Red Team: Lagrangian smoothing discovery risks

Date: 2026-02-14

## Failure modes
- Global monodromy obstruction kills smoothing:
  - Mitigation: check simplest example (polyhedral torus) for monodromy
- Hamiltonian isotopy too rigid:
  - Mitigation: Q8 specifically asks for Hamiltonian isotopy; if only Lagrangian isotopy works, report the gap
- Polterovich surgery requires area matching:
  - Mitigation: the surgery has a parameter controlling the neck size; check if global area constraints can be satisfied
- Problem is fundamentally non-computational:
  - Mitigation: lowest AI-tractability ranking; provide the best analysis possible without full rigor
