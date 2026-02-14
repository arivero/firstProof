# Research State (Living Brief)

This file is the durable "working memory" for continuing research across context resets.
It is **not** a citable source.

Date: (update at each session)

## North Star (Current Paper)
- Manuscript: `paper/main.md` (survey connecting all ten questions).
- Thesis: Prove/answer the ten research-level questions from *First Proof* (arXiv:2602.05192).
- Source material: `sources/2602-38b7ffb1.md`

## Hard Guardrails
1. Do not put cycle IDs in rendered manuscript content.
2. Do not cite conversation transcripts as bibliography sources.
3. Prefer OA sources first; otherwise mark `PENDING`.
4. Treat preprints as idea guides; verify key claims with independent sources.

## Novelty Guardrail (Anti-Herd)
Default to:
1. **Derivation-first:** write the claim as an explicit lemma/derivation before looking for "supporting quotes".
2. **One computation per concept:** attach at least one toy model that actually computes something.
3. **Literature as anchor, not driver:** use standard sources to sanity-check and attribute, but let the argument be forced by the project's own logic.

## Operational Loop (One Session)
1. Pick one thread + one concrete question (keep scope bounded).
2. If exploratory, prefer a Study cycle (`Snn`) and write a blackboard note; promote later.
3. Record decisions/results via `scripts/log-entry.sh`; put longer math in blackboards/notebooks.
4. If an external claim matters, ingest/track its primary source via `paper/bibliography.md`.
5. Promote only "stable" results into manuscripts.
6. **Content-cycle accountability:** for every `Cnn` cycle, record the diffstat.

## Active Threads (Pick One)
Ten threads, one per question in *First Proof*. Each thread maps to a
satellite paper (`papers/q01/` … `papers/q10/`).

(Threads not yet scoped — run a D-cycle on the source to enumerate them.)

## Immediate Next Actions
1. Append a log entry via `scripts/log-entry.sh` at the start of each session.
2. Run a `D00` discovery cycle to read and scope the ten questions.
3. Create satellite paper directories as questions are picked up.
