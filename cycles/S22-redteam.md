# S22 Red Team: Q3 Hecke Algebra Markov -- Deep Study

**Date:** 2026-02-15
**Persona:** Hostile referee (stress-testing every claim)

## Challenges

### 1. "The DAHA obstruction is hand-waving, not a theorem"

The S22 study claims that DAHA corrections "necessarily involve spectral eigenvalues that encode F*-dependent information." But this is not proved rigorously. What if there exists a DAHA element that:
- Generates transitions between states
- Has stochastic normalization
- Happens to have the correct stationary distribution
- Does NOT reduce to a Y_i-dependent correction of T_i

**Severity:** MEDIUM. The claim is plausible but not proven. The S22 study acknowledges this by weighting DAHA obstruction at only 0.05 in the confidence breakdown.

**Mitigation:** The study correctly treats this as supplementary evidence, not a load-bearing pillar. The main obstruction (Pillar I) is rigorous.

### 2. "The parameter count applies only to n=3"

The S19 parameter count showing 0 free parameters for nearest-neighbor chains is proven only for n=3. For larger n, the Cayley graph has more edges, potentially leaving free parameters even after stationarity constraints.

**Severity:** LOW. For n=3, the result is exact. For larger n, the nearest-neighbor graph is more constrained (each vertex has degree n-1 but the graph has n! vertices), making the parameter-count argument stronger, not weaker. The ratio of constraints to free parameters increases with n.

**Mitigation:** The study's confidence decrease is justified even without the parameter count applying to general n, because Pillar I (stationarity failure) and Pillar II (q=1 degeneracy) are n-independent.

### 3. "The CMW multiline queue is a real gap"

The study acknowledges that the Corteel-Mandelshtam-Williams multiline queue paper is unread. This is the single most likely source of a positive answer. The multiline queue construction is algebraically different from the Hecke/vertex model approaches and might survive the q=1 specialization.

**Severity:** MEDIUM. This is a genuine epistemic gap. The study's 15% confidence implicitly reserves probability for this scenario.

**Mitigation:** The gap cannot be closed without reading the paper (source unavailable). The study correctly identifies this as the most important future work. However, D22 Section 3a argues that projecting multi-level dynamics to single-level generically introduces F*-dependence, which would apply to multiline queues as well.

### 4. "15% is still too high for a question with 12 failed approaches"

A skeptical reader might argue that 12 exhaustive failures across all known frameworks should drive confidence below 10%.

**Severity:** LOW. The study's justification for 15% rests on epistemic humility, not on concrete positive evidence. This is a defensible methodological choice. Going below 10% without a proof of impossibility would be overconfident in the negative direction.

### 5. "The manuscript revision recommendations are marginal"

Adding a q=1 degeneracy paragraph and updating route counts from 9 to 12 are small changes. Is the S22 study justified as a full cycle for such minor revisions?

**Severity:** LOW (process concern, not mathematical). The study's primary value is the integrated obstruction argument and confidence reassessment, not the line-level revisions. The synthesis of three pillars into a coherent picture is the intellectual contribution.

## Overall Assessment

The S22 study is sound. The main vulnerability is the DAHA claim (Challenge 1) and the CMW gap (Challenge 3), both of which are acknowledged and properly weighted. The confidence decrease from 20% to 15% is justified but not dramatic. The manuscript revision recommendations are reasonable and proportionate.

**Recommendation:** Accept the 15% confidence. Prioritize acquiring the CMW paper if further Q3 work is desired.
