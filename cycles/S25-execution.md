# S25 Execution: Q6 epsilon-Light Subsets — Numerical Error Fix

Date: 2026-02-15

## Work performed
- Independent re-derivation of Freedman exponent from $\sigma^2, R, t$ definitions
- Traced error source: $2m$ substituted as $m \leq nd_{\max}$ instead of $2m \leq nd_{\max}$
- Verified corrected bound: $\varepsilon/[2(cn + 1/3)] = 3\varepsilon/[2(3cn+1)]$
- Verified line 616 issue: $D_i = (\xi_i - p)B_i$ is nonzero for both $\xi_i$ values
- Confirmed final bound $\sigma^2 \leq p d_{\max} \cdot 2m$ survives via direct variance path
- Assessed Tropp Theorem 3.1: log improvement only, same $d_{\max}$ dependence
- Evaluated 4 unexplored routes from D25; two-round sampling is most promising

## Artifacts produced
- `blackboards/3.md`: Updated with corrected computations and 9-route status table
- `cycles/S25-Q6-study.md`: Full study deliverable with all corrected text

## Commands run
None (pure mathematical verification).

## Result
Three manuscript fixes ready for promotion:
1. Lines 633-637: Factor-of-2 in denominator ($2cn \to cn$)
2. Lines 615-620: Replace false "$D_i$ nonzero only when $\xi_i=1$" claim
3. Line 664: Improve constant from $1/(2d_{\max}+2)$ to $1/(d_{\max}+1)$

Plus one enrichment: Tropp Theorem 3.1 sentence for the remark.

## Promotion candidate (pointer)
- Location: `blackboards/3.md`, Sections 1 and 2
- Corrected proof text blocks in `cycles/S25-Q6-study.md`, Sections 1 and 2

## Discovery flag
- Did this computation reveal something unexpected? **no**
- The error was conservative and already identified by D25. Independent
  verification confirmed all findings without surprises.

## Spawned cycles
- `C10` (or next available): Promote corrected proof text into `paper/main.md`
