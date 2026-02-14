# S08 Red Team: Lagrangian smoothing study failure modes

Date: 2026-02-14

## Failure modes
- Manuscript claim "4-valent => two transverse planes" is incorrect:
  - Mitigation: blackboard Section 4 shows the generic case has 4 distinct planes. The smoothing argument is adapted to the immersed-surface viewpoint instead.
- Polterovich surgery may not apply to the 4-distinct-plane configuration:
  - Mitigation: the immersed-surface decomposition (2-coloring) reduces to standard double-point surgery. Need to verify this reduction is rigorous.
- 2-colorability argument may fail for non-orientable or non-planar polyhedral complexes:
  - Mitigation: the argument uses even-sided dual faces (4-valent => quadrilateral dual), which holds for any 2-manifold, not just planar/orientable ones.
- Degenerate vertices (edge directions spanning < 4 dimensions) could break the symplectic cross structure:
  - Mitigation: need case analysis. If edges span 3-dim subspace, the omega-pairing structure changes. This is flagged as an open sub-question.
- Global patching of simultaneous surgeries may fail:
  - Mitigation: surgeries at different vertices have disjoint support (vertex neighborhoods). Finite number of vertices + compactness should suffice. But rigorous proof requires Hamiltonian isotopy estimates.
- Answer could actually be NO (Abouzaid may know a counterexample):
  - Mitigation: we found no obstruction but maintain moderate confidence (65%, not higher). The question is posed by a leading symplectic geometer; non-trivial subtlety is expected.
