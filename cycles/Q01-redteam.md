# Q01 Red Team: Referee cycle failure modes

Date: 2026-02-14

## Failure modes
- Referee missed errors (false negatives):
  - Mitigation: used opus model with cold read; most likely issues caught
- Fixes introduced new errors:
  - Mitigation: guard checks pass (no cycle IDs, no internal paths); math checked
- Over-correction (weakened claims too much):
  - Mitigation: Q6 constant is honestly stated; other proofs unchanged in strength
