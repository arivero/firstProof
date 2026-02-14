# D00 Plan: Scope all ten First Proof questions

Date: 2026-02-14

## Goal
Read and classify all ten questions from the First Proof paper (arXiv:2602.05192). For each, identify the mathematical field, key objects, the shape of the expected answer (yes/no/construction/algorithm), and a rough tractability assessment. Spawn individual D01–D10 triage cycles.

## Novelty candidates (shortlist)
Not applicable — D00 is a scoping pass, not a novelty selection.

## Decision criteria
- This is the mandatory first cycle per `cycles/index.md`.
- All ten questions need initial classification before any can be prioritized.

## What Goes Where
- Classification table and priority ranking go in this cycle's execution file.
- Thread descriptions go to `docs/research-state.md`.
- No derivations in this cycle (that's for S-cycles).

## Allowed files (edit/write)
- `cycles/D00-*.md`
- `cycles/index.md`
- `docs/research-log.gz` (append via `scripts/log-entry.sh`)
- `docs/research-state.md`

## Read-only references (if needed; never edit in D)
- `sources/2602-38b7ffb1.md` (the paper)

## Forbidden files (do not edit)
- Bibliography ledger: `paper/bibliography.md`
- `sources/`

## Expected spawns
- D01–D10: one triage cycle per question (deep-dive into each)

## Acceptance criteria
- All ten questions enumerated with: field, key objects, answer shape, tractability estimate.
- `docs/research-state.md` updated with thread descriptions.
- D01–D10 queued in `cycles/index.md`.
