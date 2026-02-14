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
| Q02 | Universal Whittaker function for Rankin-Selberg integrals | Representation Theory / Number Theory | 6 | S02 done; JPSS newform as universal Whittaker (80% YES) |
| Q03 | Markov chain for interpolation ASEP/Macdonald ratios | Algebraic Combinatorics | 5 | **Detailed analysis** in manuscript (C03): Hecke chain construction |
| Q04 | Superadditivity of 1/Φₙ under finite free convolution | Free Probability | 2 | **n=2,3,4-biquad,5-biquad proved**; Route B ruled out; Route A confirmed |
| Q05 | O-slice filtration for incomplete transfer systems | Equivariant Algebraic Topology | 8 | S05 done; d_T(H) dimension characterization (70% YES) |
| Q06 | ε-light subsets in graphs | Spectral Graph Theory | 4 | **Proved for c(d_max)**; universal c: probabilistic routes blocked, BSS route open |
| Q07 | Lattices with 2-torsion as π₁ of rationally acyclic manifolds | Geometric Topology | 9 | **Detailed partial analysis** (C05): Smith/Wall flawed; surgery vs Davis. NO 55% |
| Q08 | Lagrangian smoothing of 4-valent polyhedral surfaces | Symplectic Geometry | 10 | **Detailed partial analysis** (C05): 4-plane model, 2-coloring, Polterovich. YES 65% |
| Q09 | Polynomial characterization of rank-1 tensor scaling | Algebraic Geometry / Tensor Analysis | 3 | **Proved** (manuscript) |
| Q10 | Preconditioned CG for RKHS-constrained CP decomposition | Numerical Linear Algebra | 1 | **Solved** (manuscript) |

Priority: 1 = highest tractability for AI-assisted proof, 10 = lowest.

## Immediate Next Actions
1. S04d-resume: compute Φ₆(σ,κ₄) on κ₆=0 subfamily (setup on blackboard 2).
2. Q6 universal constant: explore BSS-style deterministic route (probabilistic routes blocked).
3. S09: deeper Q7 surgery-theoretic analysis (Farrell-Jones, L-theory computation).
4. Q04 general-n: extend biquadratic Route A beyond n=6.
