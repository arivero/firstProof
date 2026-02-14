# Research Motivations and Open Questions

This file lists what the project is trying to achieve. Read it at the start of
every session to orient work toward genuine research goals, not just mechanical
expansion.

## Overarching Thesis
Address the ten research-level mathematics questions posed in
*First Proof* (Abouzaid, Blumberg, Hairer, Kileel, Kolda, Nelson,
Spielman, Srivastava, Ward, Weinberger, Williams; arXiv:2602.05192).

## Foundational Goals
Produce correct, proof-level answers to each of the ten questions.

## Paper Architecture
- **Main paper** (`paper/main.md`): a survey/review paper that frames
  all ten questions and connects their answers.
- **Ten satellite papers** (`papers/q01/` through `papers/q10/`): one
  independent letter per question, each containing a self-contained
  proof or solution.

## Satellite Paper Status and Aims
<!-- Track status of companion papers here. -->
(No satellites created yet — one will be spawned per question as work begins.)

## Lifecycle Rule
Every satellite paper must end in one of two states:
1. **Publication track** (P cycle) — compiled, submitted, done.
2. **Discarded** (`git rm -r`) — content salvaged to notebooks if valuable, then deleted.

No paper should linger indefinitely in draft.

## Session Priority Rule
Open questions come first. If a session can make progress on an open question,
do that. If not, targeted expansion of below-limit satellites. Never expand
a paper that's already at the page limit.
