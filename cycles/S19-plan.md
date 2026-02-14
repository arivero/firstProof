# S19 Plan: Q3 Non-reversible Markov chain

Date: 2026-02-14

## Goal
Investigate whether a non-reversible Markov chain on S_n(λ) can have stationary distribution π(μ) ∝ F*_μ/P*_λ with transition probabilities not using F*_μ. This is the last unexplored salvage direction for Q3.

## Deliverable (keep bounded)
- Target: Analysis of non-reversible chain feasibility (additive circulation, lifting, orthogonal decomposition)
- Output file(s):
  - `blackboards/6.md` (overwrite promoted Q5 content)

## Key questions
1. Can the Hecke kernel K_i be modified with an antisymmetric circulation J satisfying πJ=0, π(K+J)=π, K+J ≥ 0?
2. Does the lifting trick (embed in larger state space) circumvent Kolmogorov?
3. Can directed Hecke operators produce a non-reversible chain naturally?
4. Does the Metropolis-Hastings issue (trivial per question's nontriviality requirement) extend to non-reversible constructions?

## Allowed files
- `blackboards/`
- `notebooks/`
- `docs/research-log.gz`
- `cycles/S19-*.md`

## Forbidden files
- Manuscripts: `paper/main.md`, `papers/*/main.md`
- `paper/notes/`, `papers/*/notes/`
- Bibliography: `paper/bibliography.md`
- `sources/`

## Acceptance criteria
- Mathematical analysis of non-reversible chain feasibility written to blackboard
- Clear verdict on whether this direction can succeed
- Updated prediction for Q3
