# D09 Plan: Polynomial characterization of rank-1 tensor scaling (Q9, Kileel)

Date: 2026-02-14

## Goal
Triage Q9: determine whether a polynomial map F with bounded-degree coordinates exists that characterizes rank-1 scaling of quadrifocal tensors.

## Novelty candidates (shortlist)
1. Cross-ratio elimination: form ratios of tensor entries to cancel Q-dependence, then test Segre condition via 2×2 minors
2. Elimination-theoretic approach via invariant theory of the GL action

## Decision criteria
- Priority 3 of 10 (high tractability)
- Connection to multiview geometry / algebraic vision
- Segre variety structure naturally provides bounded-degree equations

## What Goes Where
- D09: triage + scope + spawn S-cycle
- S09: explicit construction for n=5

## Allowed files (edit/write)
- `cycles/D09-*.md`, `cycles/index.md`
- `docs/research-log.gz`, `docs/research-state.md`

## Forbidden files (do not edit)
- `paper/bibliography.md`, `sources/`

## Expected spawns
- `S09`: cross-ratio construction + Segre characterization
  - Deliverable: 1–2 pages in `blackboards/3.md`
- `B09` (optional): anchor to Kileel's minimal problems literature

## Acceptance criteria
- One-sentence claim with scope disclaimer
- S09 cycle specified with blackboard slot and bounded deliverable
