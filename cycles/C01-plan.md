# C01 Plan: First promotion wave — four proofs into main survey

Date: 2026-02-14

## Goal
Promote the four completed blackboard proofs (Q4, Q6, Q9, Q10) into the main survey manuscript, establishing the paper structure.

## Target manuscripts (must edit ≥1)
- `paper/main.md` (yes)

## Scope
In scope:
- Paper frontmatter (title, author, abstract, date)
- Introduction framing all ten questions
- Section for Q10 (PCG algorithm) — from blackboards/0.md
- Section for Q4 (Finite free Stam inequality) — from blackboards/1.md
- Section for Q9 (Rank-1 tensor scaling) — from blackboards/2.md
- Section for Q6 (ε-light subsets) — from blackboards/3.md
- Stub sections for Q1–Q3, Q5, Q7–Q8 (predictions only, no proofs yet)

Out of scope:
- Bibliography (needs B-cycle)
- Detailed proofs for Q1–Q3, Q5, Q7–Q8 (need more S-cycles)

## Minimum promotion bar
Four full proof sections + introduction + stubs = substantial promotion wave.

## Allowed files
- `paper/main.md`, `cycles/C01-*.md`

## Forbidden files
- `blackboards/`, `paper/notes/`, `paper/bibliography.md`, `sources/`, `docs/`

## Acceptance criteria
- paper/main.md substantively changed with four proof sections
- Diffstat recorded
- No cycle IDs in manuscript
- No internal-path leaks
