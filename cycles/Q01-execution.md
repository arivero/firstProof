# Q01 Execution: Referee pass on C01 promotion wave

Date: 2026-02-14

## Summary
Opus subagent performed cold referee review of paper/main.md. 10 issues found: 1 CRITICAL, 4 MAJOR, 5 MINOR.

## Findings addressed
1. CRITICAL (Q6): Concentration exponent n-dependent → weakened theorem to c(d_max)
2. MAJOR (Q6): Martingale bound unjustified → added worst-case argument
3. MAJOR (Q6): Quadratic variation unverified → added explicit calculation
4. MAJOR (Q9): Sufficiency direction incomplete → added sketch
5. MAJOR (Q4): Cauchy-Schwarz strictness unclear → added two-case analysis

## MINOR issues addressed
6. Q4 additivity lemma: expanded with coefficient formula computation
7. Q10 PSD vs PD: assumed K ≻ 0 throughout

## MINOR issues deferred (presentation-only)
8. Q4 discriminant sign convention: clear enough as-is
9. Q4 κ₄ formula: derivable from context
10. Q9 domain dimension notation: standard in algebraic geometry

## All fixes committed in separate commit (referee fixes).
