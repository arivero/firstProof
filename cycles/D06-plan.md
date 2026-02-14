# D06 Plan: ε-light subsets in graphs (Q6, Spielman)

Date: 2026-02-14

## Goal
Triage Q6: determine whether a constant c > 0 exists such that every graph G and every ε ∈ (0,1) admits an ε-light subset S with |S| ≥ cε|V|.

## Novelty candidates (shortlist)
1. Probabilistic construction via vertex sampling at rate p = cε, using matrix concentration for vertex-dependent edge selection
2. Deterministic construction via interlacing families or barrier methods (MSS-style)

## Decision criteria
- Priority 4 of 10 (moderate tractability)
- Clean spectral graph theory problem with connections to Spielman-Srivastava sparsification
- Star graph K_{1,n} is the key extremal case to test

## What Goes Where
- D06: triage + scope + spawn S-cycle
- S06: explicit witness computations in blackboards/

## Allowed files (edit/write)
- `cycles/D06-*.md`, `cycles/index.md`
- `docs/research-log.gz`, `docs/research-state.md`

## Forbidden files (do not edit)
- `paper/bibliography.md`, `sources/`

## Expected spawns
- `S06`: verify star graph case + matrix concentration bound
  - Deliverable: 1–2 pages in `blackboards/2.md`
- `B06` (optional): anchor to Spielman-Srivastava / MSS literature

## Acceptance criteria
- One-sentence claim with scope disclaimer
- S06 cycle specified with blackboard slot and bounded deliverable
