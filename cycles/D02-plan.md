# D02 Plan: Universal Whittaker function for Rankin-Selberg (Q2, Srivastava)

Date: 2026-02-14

## Goal
Triage Q2: determine whether a single Whittaker function W for GL_{n+1} can compute Rankin-Selberg L-functions L(s, Π × π) for all generic π of GL_n simultaneously.

## Novelty candidates (shortlist)
1. Newform approach: take W = W° (essential Whittaker newform of Π), show u_Q twist compensates conductor variation
2. Kirillov model approach: show W° has sufficient support in the Kirillov model

## Decision criteria
- Priority 6 of 10 (moderate tractability)
- Representation theory / number theory problem
- Concrete witness for n=2 (GL_3 × GL_2) is computable via Casselman-Shalika

## What Goes Where
- D02: triage + scope + spawn S-cycle
- S02: explicit GL_3 × GL_2 computation

## Allowed files (edit/write)
- `cycles/D02-*.md`, `cycles/index.md`
- `docs/research-log.gz`, `docs/research-state.md`

## Forbidden files (do not edit)
- `paper/bibliography.md`, `sources/`

## Expected spawns
- `S02`: GL_3 × GL_2 Rankin-Selberg witness
  - Deliverable: explicit computation for unramified Π with varying conductors in `blackboards/5.md`

## Acceptance criteria
- One-sentence claim with scope disclaimer
- S02 cycle specified with blackboard slot and bounded deliverable
