# S21 Execution: Q2 Universal Whittaker -- Deep Analysis

**Cycle:** S21 (Study)
**Date:** 2026-02-15

## Steps Completed

1. **Read Matringe [18] in full** (all 24 pages). Extracted:
   - Theorem 3.1: explicit formula for $W_\pi^{ess}$ via BZ derivative filtration
   - Corollary 3.3: test vector identity $I(W_\pi^{ess}, W^0_{\pi'}, s) = L(\pi, \pi', s)$ for unramified $\pi'$
   - Proposition 2.3: surjectivity of $\Phi^-$ on fixed-vector spaces
   - Full reference list (confirms Shintani [S], Jacquet-Shalika [J-S], Jacquet [J] correction)

2. **Verified conductor-matching attribution.** Manuscript correctly attributes test vector theorem to Matringe [18] + ABL [20]. The $u_Q$ formulation itself is from the ABL/JPSS tradition, not Matringe. Recommended clarifying the two-source attribution.

3. **Assessed Casselman-Shalika citation.** Confirmed HIGH priority (DX12 source #2). The Shintani-Casselman-Shalika formula is invoked by name at line 1313 without citation. Recommended adding [30] = Casselman-Shalika 1980.

4. **Evaluated ramified case gap.** Matringe's BZ machinery (Prop 2.3) is suggestive but does not close the one-variable surjectivity gap. The gap remains: for $c(\pi) \leq c(\Pi)$ with multi-pole L-functions, need linear independence of oldform-shifted test vectors.

5. **Confirmed final confidence:** n=1 raised to 90% (three independent arguments); n>=2 maintained at 80% (no new progress on surjectivity gap).

## Files Produced

- `cycles/S21-Q2-study.md` (main deliverable, ~200 lines)
- `cycles/S21-plan.md`
- `cycles/S21-execution.md` (this file)
- `cycles/S21-debate.md`
- `cycles/S21-redteam.md`

## Key Findings

1. Matringe Corollary 3.3 is correctly cited; confirms test vector for unramified $\pi'$
2. The gap for Q2 is precisely the one-variable surjectivity for ramified $\pi$ with $c(\pi) \leq c(\Pi)$
3. Casselman-Shalika [30] should be added (HIGH priority, named theorem without citation)
4. No satellite paper warranted; Q2 is survey material
