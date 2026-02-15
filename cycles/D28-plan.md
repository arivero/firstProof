# D28 Plan: Q9 Polynomial Characterization of Rank-1 Tensor Scaling

Date: 2026-02-15

## Goal
Investigate three new approaches to Q9 (polynomial characterization of rank-1 Lambda from T) not fully explored in S17: effective Nullstellensatz sharpening, camera-free reformulations, and GIT/invariant-theoretic approaches. Determine whether any route changes the 60% NO prediction.

## Novelty candidates (shortlist)
1. Effective Nullstellensatz bounds: can Kollar/Jelonek-type bounds give tighter degree growth, proving NO rigorously?
2. Camera-free reformulation: rewrite rank-1 detection using only T-to-T algebraic relations that bypass Q entirely.
3. GIT quotient approach: view the rank-1 locus as a GIT quotient and use invariant generators with known degree bounds.

## Decision criteria
- Q9 is at 60% NO, the weakest negative prediction in the paper
- If any approach yields a bounded-degree candidate, confidence swings to YES
- If all three approaches reinforce degree growth, confidence increases toward NO

## What Goes Where
- D is triage: define the claim + scope, and specify the minimum witness needed.
- Detailed computations belong in S-cycles on blackboards.

## Allowed files (edit/write)
- `cycles/D28-*.md`
- `cycles/index.md`
- `docs/research-log.gz` (append via `scripts/log-entry.sh`)
- `docs/research-state.md`

## Read-only references (if needed; never edit in D)
- `paper/main.md` (Q9 section, lines 687-855)
- `blackboards/7.md` (S17 elimination theory analysis)

## Forbidden files (do not edit)
- `paper/bibliography.md`
- `sources/`

## Expected spawns
- If a new route is found viable: `S20` for derivation witness on blackboard slot 7
- If all routes close: no spawn needed; update prediction in research-state

## Acceptance criteria
- Assessment of all three approaches with explicit reasons for viability/failure
- Updated confidence level for Q9
- Deliverable written to `cycles/D28-Q9-tensor-discovery.md`
