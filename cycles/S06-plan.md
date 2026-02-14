# S06 Plan: ε-light vertex sampling proof (Q6)

Date: 2026-02-14

## Goal
Produce a rigorous derivation showing that random vertex sampling at rate p = cε yields ε-light subsets of size ≥ cε|V|/2.

## Deliverable (keep bounded)
- Target: ~120 lines of derivation (star graph verification + matrix concentration)
- Output file(s):
  - `blackboards/3.md` (slot 3)

## Where The Math Goes
- Detailed derivation in blackboard slot 3
- Cycle files: prompt, command log, result summary only

## Allowed files
- `blackboards/`, `notebooks/`, `docs/research-log.gz`, `cycles/S06-*.md`

## Forbidden files
- Manuscripts, bibliography, sources, paper/notes/

## Acceptance criteria
- Self-contained proof with explicit constant
- Star graph K_{1,n} verification via Chernoff bound
- Matrix Freedman inequality for vertex-exposure martingale
- Math written to blackboards/3.md (Rule 8)
