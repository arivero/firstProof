# D01 Red Team: Φ₄³ measure shift discovery risks

Date: 2026-02-14

## Failure modes
- Power counting heuristic wrong in non-perturbative regime:
  - Mitigation: perturbative RG is reliable for UV behavior; check against lattice results
- Barashkov-Gubinelli 2d method might extend to 3d:
  - Mitigation: their proof uses L² bounds that fail in 3d by dimension counting
- Question might have unexpected YES answer:
  - Mitigation: Hairer's phrasing ("Are they equivalent?") suggests unknown answer, but NO is more natural given the regularity gap
