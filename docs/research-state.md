# Research State (Living Brief)

This file is the durable "working memory" for continuing research across context resets.
It is **not** a citable source.

Date: 2026-02-14

## North Star (Current Paper)
- Manuscript: `paper/main.md` (survey connecting all ten questions).
- Thesis: Prove/answer the ten research-level questions from *First Proof* (arXiv:2602.05192).
- Source material: `sources/2602-38b7ffb1.md`

## Hard Guardrails
1. Do not put cycle IDs in rendered manuscript content.
2. Do not cite conversation transcripts as bibliography sources.
3. Prefer OA sources first; otherwise mark `PENDING`.
4. Treat preprints as idea guides; verify key claims with independent sources.

## Novelty Guardrail (Anti-Herd)
Default to:
1. **Derivation-first:** write the claim as an explicit lemma/derivation before looking for "supporting quotes".
2. **One computation per concept:** attach at least one toy model that actually computes something.
3. **Literature as anchor, not driver:** use standard sources to sanity-check and attribute, but let the argument be forced by the project's own logic.

## Operational Loop (One Session)
1. Pick one thread + one concrete question (keep scope bounded).
2. If exploratory, prefer a Study cycle (`Snn`) and write a blackboard note; promote later.
3. Record decisions/results via `scripts/log-entry.sh`; put longer math in blackboards/notebooks.
4. If an external claim matters, ingest/track its primary source via `paper/bibliography.md`.
5. Promote only "stable" results into manuscripts.
6. **Content-cycle accountability:** for every `Cnn` cycle, record the diffstat.

## Active Threads

| Thread | Question | Field | Priority | Status |
|--------|----------|-------|----------|--------|
| Q01 | Φ₄³ measure equivalence under smooth shifts | Stochastic Analysis / QFT | 7 | **Detailed analysis** in manuscript (C03): variance divergence + Kakutani |
| Q02 | Universal Whittaker function for Rankin-Selberg integrals | Representation Theory / Number Theory | 6 | **S15**: GL₁ counterexample (n=1 NO 85%); conductor mismatch resolved; n≥2 YES 80% |
| Q03 | Markov chain for interpolation ASEP/Macdonald ratios | Algebraic Combinatorics | 5 | **S14+S16**: Kolmogorov failure; all salvage routes fail. Geometric x only. 35% YES |
| Q04 | Superadditivity of 1/Φₙ under finite free convolution | Free Probability | 2 | **n=2,3,4,5-biquad proved; n=6,7 computed**; a_n=C(n-2,2) verified n≤7 (93% YES) |
| Q05 | O-slice filtration for incomplete transfer systems | Equivariant Algebraic Topology | 8 | **S11 deepening**: lattice-theoretic proof of filtration existence; C_4/V_4 verified (80% YES) |
| Q06 | ε-light subsets in graphs | Spectral Graph Theory | 4 | **Proved for c(d_max)**; universal c: probabilistic routes blocked, BSS route open |
| Q07 | Lattices with 2-torsion as π₁ of rationally acyclic manifolds | Geometric Topology | 9 | **S09 deepening**: PD obstruction (finite NO); equivariant surgery (d≥5 YES). YES 70% |
| Q08 | Lagrangian smoothing of 4-valent polyhedral surfaces | Symplectic Geometry | 10 | **S12 deepening**: surgery gap resolved, 4-valent uniqueness, degenerate perturbation. YES 70% |
| Q09 | Polynomial characterization of rank-1 tensor scaling | Algebraic Geometry / Tensor Analysis | 3 | **Q06**: necessity gap (Q-entanglement); framework correct, proof incomplete. 55% YES |
| Q10 | Preconditioned CG for RKHS-constrained CP decomposition | Numerical Linear Algebra | 1 | **Solved** (manuscript) |

Priority: 1 = highest tractability for AI-assisted proof, 10 = lowest.

## Immediate Next Actions
1. S17: Q9 elimination-theory approach (can invariant theory produce camera-free polynomials?).
2. Q6 universal constant: explore BSS-style deterministic route (probabilistic routes blocked).
3. Q3 non-reversible chain: last unexplored salvage direction (π K = π without detailed balance).
4. General quality pass on remaining sections.
