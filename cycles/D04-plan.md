# D04 Plan: Q4 — Superadditivity of 1/Φₙ under finite free convolution

Date: 2026-02-14

## Goal
Deep-dive into Q4 (Srivastava). Identify the mathematical structure, compute the n=2 case, connect to free probability, and spawn an S-cycle for verification and proof attempt.

## Novelty candidates (shortlist)
1. The inequality is the finite-dimensional analogue of the free Stam inequality (free Fisher information power inequality)
2. For n=2, equality holds — this is provable by direct computation

## Decision criteria
- Second-highest tractability; concrete inequality with computational verification path
- Connection to free probability (MSS framework) provides proof strategy

## What Goes Where
- D04: identify the claim, compute n=2, connect to free probability
- S04: computational verification for n=3,4,5; attempt proof via MSS machinery

## Allowed files (edit/write)
- `cycles/D04-*.md`
- `cycles/index.md`
- `docs/research-log.gz`
- `docs/research-state.md`

## Forbidden files (do not edit)
- `paper/bibliography.md`, `sources/`

## Expected spawns
- S04: Computational verification + proof attempt for the finite free Stam inequality
  - Blackboard slot: `blackboards/1.md`

## Acceptance criteria
- n=2 equality proven
- Connection to free Stam inequality identified
- S04 spawned with clear deliverable
