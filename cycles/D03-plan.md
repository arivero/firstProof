# D03 Plan: Markov chain for ASEP/Macdonald interpolation (Q3, Nelson)

Date: 2026-02-14

## Goal
Triage Q3: determine whether an explicit Markov chain exists whose stationary distribution gives ratios F*_μ/P*_λ of interpolation ASEP to Macdonald polynomials at q=1.

## Novelty candidates (shortlist)
1. Yang-Baxter / Hecke algebra approach: derive swap rates from intertwining operators of Knop-Sahi
2. Matrix product ansatz generalization from single-species to multispecies ASEP

## Decision criteria
- Priority 5 of 10 (moderate tractability)
- Algebraic combinatorics problem with concrete computational witness (n=3 case)
- The q=1 specialization collapses to Hall-Littlewood / t-deformed territory

## What Goes Where
- D03: triage + scope + spawn S-cycle
- S03: explicit n=3 witness computation

## Allowed files (edit/write)
- `cycles/D03-*.md`, `cycles/index.md`
- `docs/research-log.gz`, `docs/research-state.md`

## Forbidden files (do not edit)
- `paper/bibliography.md`, `sources/`

## Expected spawns
- `S03`: n=3 Markov chain witness
  - Deliverable: 6×6 stochastic matrix for λ=(3,2,0) in `blackboards/4.md`

## Acceptance criteria
- One-sentence claim with scope disclaimer
- S03 cycle specified with blackboard slot and bounded deliverable
