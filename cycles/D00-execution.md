# D00 Execution: Scope all ten First Proof questions

Date: 2026-02-14

## Decision
- Chosen target: Full scoping of all 10 questions from arXiv:2602.05192
- Why now: Mandatory first cycle per project setup

## Question Classification

| Q# | Author | Field | Key Objects | Answer Shape | AI Tractability |
|----|--------|-------|-------------|--------------|-----------------|
| Q1 | Hairer | Stochastic Analysis / QFT | Φ₄³ measure, shift maps, measure equivalence | Yes/No proof | Low |
| Q2 | Nelson | Representation Theory / Number Theory | GL(n+1) Whittaker models, Rankin-Selberg integrals, conductors | Existence proof | Low-Medium |
| Q3 | Williams | Algebraic Combinatorics / Probability | Interpolation ASEP/Macdonald polynomials, Markov chains | Construction + proof | Medium |
| Q4 | Srivastava | Free Probability / Spectral Graph Theory | Finite free convolution ⊞ₙ, root dispersion Φₙ | Inequality proof or counterexample | Medium-High |
| Q5 | Blumberg | Equivariant Algebraic Topology | N∞ operads, incomplete transfer systems, slice filtration | Characterization theorem | Low |
| Q6 | Spielman | Spectral Graph Theory | Graph Laplacians, ε-light subsets, PSD condition | Existence proof or counterexample | Medium |
| Q7 | Weinberger | Geometric Topology / Lie Groups | Uniform lattices, 2-torsion, rational acyclicity | Yes/No proof | Low |
| Q8 | Abouzaid | Symplectic Geometry | Polyhedral Lagrangian surfaces in R⁴, Hamiltonian isotopy | Construction or obstruction | Low |
| Q9 | Kileel | Algebraic Geometry / Tensor Analysis | Multiview tensors, rank-1 characterization, polynomial maps | Construction or impossibility | Medium-High |
| Q10 | Kolda | Numerical Linear Algebra | RKHS-constrained CP decomposition, preconditioned CG | Algorithm + complexity analysis | High |

## Priority Ranking (by tractability for rigorous AI-assisted work)

1. **Q10** (High): Algorithmic/methodological — exploiting Kronecker structure through sparse sampling. Well-established NLA techniques.
2. **Q4** (Medium-High): Concrete inequality, computationally verifiable, connects to free probability.
3. **Q9** (Medium-High): Computational algebra approach viable for small cases; uniform degree bound question.
4. **Q6** (Medium): Spectral graph theory with clear linear-algebraic formulation; connects to Spielman's own sparsification work.
5. **Q3** (Medium): Constructive, small-case computation possible; combinatorial Markov chain design.
6. **Q2** (Low-Medium): Deep number theory but structured; candidate Whittaker functions exist.
7. **Q1** (Low): Frontier stochastic analysis; requires regularity structures expertise.
8. **Q5** (Low): Deep equivariant homotopy theory; structural theorem needed.
9. **Q7** (Low): Surgery theory + lattice rigidity; highly specialized.
10. **Q8** (Low): Symplectic geometry frontier; local-to-global smoothing.

## Scope disclaimer
This is a triage/classification pass only. No mathematical claims are being made. Individual D01–D10 cycles will deep-dive into each question.

## Updates made
- `cycles/index.md`: D01–D10 queued
- `docs/research-state.md`: threads enumerated
- `docs/research-log.gz`: entry appended

## Spawned cycles
- D01–D10: individual discovery triage per question (see index)
