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
| Q01 | Φ₄³ measure equivalence under smooth shifts | Stochastic Analysis / QFT | 7 | D01 done, prediction NO (75%) |
| Q02 | Universal Whittaker function for Rankin-Selberg integrals | Representation Theory / Number Theory | 6 | D02 done, prediction YES (60%) |
| Q03 | Markov chain for interpolation ASEP/Macdonald ratios | Algebraic Combinatorics | 5 | D03 done, prediction YES (70%) |
| Q04 | Superadditivity of 1/Φₙ under finite free convolution | Free Probability | 2 | **n=2,3,4-biquad proved** (manuscript) |
| Q05 | O-slice filtration for incomplete transfer systems | Equivariant Algebraic Topology | 8 | D05 done, prediction YES (70%) |
| Q06 | ε-light subsets in graphs | Spectral Graph Theory | 4 | **Proved for c(d_max)** (manuscript) |
| Q07 | Lattices with 2-torsion as π₁ of rationally acyclic manifolds | Geometric Topology | 9 | D07 done, prediction NO (70%) |
| Q08 | Lagrangian smoothing of 4-valent polyhedral surfaces | Symplectic Geometry | 10 | D08 done, prediction YES (60%) |
| Q09 | Polynomial characterization of rank-1 tensor scaling | Algebraic Geometry / Tensor Analysis | 3 | **Proved** (manuscript) |
| Q10 | Preconditioned CG for RKHS-constrained CP decomposition | Numerical Linear Algebra | 1 | **Solved** (manuscript) |

Priority: 1 = highest tractability for AI-assisted proof, 10 = lowest.

## Immediate Next Actions
1. Deepen remaining questions via S-cycles (Q1, Q2, Q3, Q5, Q7, Q8).
2. Strengthen Q4 (general n) and Q6 (universal constant).
3. Promote completed work into satellite papers.
