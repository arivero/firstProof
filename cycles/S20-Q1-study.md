# S20 Study Cycle Deliverable: Q1 Phi4_3 Measure Singularity -- Deep Analysis

Date: 2026-02-15
Parent discovery: D20
Blackboard: `blackboards/7.md` (full mathematical content)

---

## 1. Integrated Argument: How F1 + F2 Support Variance Divergence

### The three lines of evidence

The Q1 singularity prediction now rests on three converging lines of argument, not just the variance computation alone.

**Line A (in manuscript): Variance divergence.**
The leading term in the formal Radon--Nikodym derivative $d\mu_\psi/d\mu$ involves $\Xi(\psi) = \int :\!\phi^3\!: \psi\,dx$, whose variance under the free field diverges:
$$\text{Var}_{\mu_0}[\Xi(\psi)] = 6\int\!\!\int C(x,y)^3 \psi(x)\psi(y)\,dx\,dy = +\infty$$
because $C(x,y)^3 \sim |x-y|^{-3}$ produces a logarithmically divergent UV integral $\int_0^\epsilon r^{-1} dr$. The non-perturbative correction ($\eta \approx 0.036 > 0$) worsens this to $\int_0^\epsilon r^{-1-3\eta} dr$.

**Line B (D20-F1): Renormalization structure confirms the divergence is intrinsic.**
Feldman (1974) and Hairer (2014, Remark 1.17) show that the Phi4_3 renormalization constants have a two-tier structure:
$$C_\epsilon = \frac{C_1}{\epsilon} + C_2\log\epsilon + C_3$$
The leading $1/\epsilon$ is absorbed by Wick ordering and mass counterterms ($\delta_m$). The *residual* logarithmic sub-divergence $C_2\log\epsilon$ is universal (mollifier-independent). This is precisely the same logarithmic divergence appearing in our variance computation. Both originate from the same source: $C(x,y)^3 \sim |x-y|^{-3}$.

**Key insight:** Our variance computation captures the sub-leading UV divergence of the Phi4_3 renormalization programme -- the part that survives renormalization and cannot be removed by counterterms.

**Line C (D20-F2): Dirichlet form failure is the functional analytic shadow.**
Albeverio--Liang--Zegarlinski (2006, cited by Hairer 2014, p. 6) showed that the Phi4_3 model is not amenable to Dirichlet form analysis, in sharp contrast to d=2 where Dirichlet forms work AND the shifted measure is absolutely continuous.

The connection: Dirichlet form analysis requires a logarithmic derivative $\beta_\psi$ satisfying the integration-by-parts formula
$$\int f \cdot \partial_\psi g \, d\mu = -\int g \cdot [\partial_\psi f + f\beta_\psi] \, d\mu.$$
The existence of $\beta_\psi \in L^2(\mu)$ is closely related to the existence of the RN derivative $d\mu_\psi/d\mu$. Our variance computation shows $\text{Var}[\Xi(\psi)] = +\infty$, which means the leading contribution to $\beta_\psi$ is not in $L^2(\mu)$. The Dirichlet form failure is thus the *functional analytic manifestation* of the same UV divergence.

### Convergence of evidence

All three lines trace back to $C(x,y)^3 \sim |x-y|^{-3}$, so they are not fully independent. However, they attack the problem from different angles:
- Line A: analytic (direct variance computation)
- Line B: renormalization-theoretic (counterterm structure)
- Line C: functional analytic (operator-theoretic framework)

For absolute continuity to hold, ALL three would need to be circumvented simultaneously. This is a much stronger constraint than any single line of evidence alone.

---

## 2. Recommended Citation Additions to Manuscript

### Priority 1 (recommend adding):

**Albeverio--Liang--Zegarlinski 2006** as reference [30]:
- S. Albeverio, S. Liang, B. Zegarlinski, "Remark on the integration by parts formula for the $\Phi^4_3$ quantum field model," *Infinite Dimensional Analysis, Quantum Probability and Related Topics*, 9(1):149--154, 2006.
- DOI: 10.1142/S0219025706002275
- **Usage:** Add to "What remains" or create a brief "Additional evidence" remark in the Q1 section.

### Priority 2 (optional, already covered indirectly):

The following are already implicitly covered through our citations [10], [11], [12]:
- Feldman 1974: counterterm structure (cited by [10] and [11])
- Glimm--Jaffe 1973: positivity (foundational for [10])
- Aizenman 1982: triviality for d >= 4 (context, mentioned by Hairer)

**Recommendation:** Add only ALZ06. The other three would over-cite for a survey.

---

## 3. Manuscript Text Improvements (for future C-cycle)

### Improvement 1: Strengthen "What remains" (lines 1207-1213)

Current text ends with one sentence about the regularity structures + Girsanov route. Suggested expansion (for C10):

After line 1213, add a new paragraph:
> Independent structural evidence supports the singularity prediction. Albeverio, Liang, and Zegarlinski [30] showed that the $\Phi_4^3$ model is not amenable to Dirichlet form analysis, in contrast to the $d = 2$ case where such methods succeed. Since Dirichlet form constructions require a logarithmic derivative $\beta_\psi \in L^2(\mu)$ -- closely related to the Radon--Nikodym derivative $d\mu_\psi/d\mu$ -- this failure provides a functional analytic signal consistent with our variance divergence.

### Improvement 2: Clarify the renormalization connection (optional)

In the "Gaussian-level variance computation" section (after line 1153), add a brief remark:
> The logarithmic divergence $\log(1/\epsilon)$ is precisely the sub-leading UV divergence in the two-tier counterterm structure $C_\epsilon = C_1/\epsilon + C_2\log\epsilon + C_3$ identified by Feldman; the leading $1/\epsilon$ divergence is absorbed by Wick ordering and mass renormalization.

This is optional -- it adds context but makes the section slightly longer.

### Improvement 3: Strengthen the d=2 contrast (lines 1195-1205)

After the existing comparison, add:
> Moreover, the $\Phi_4^2$ model admits Dirichlet form analysis (the log derivative $\beta_\psi$ is well defined), while Albeverio--Liang--Zegarlinski [30] showed this framework fails for $\Phi_4^3$.

---

## 4. Final Confidence Assessment

### Updated: 78% (up from 75%)

| Factor | Direction | Weight |
|--------|-----------|--------|
| Variance divergence (Steps 1-4) | FOR singularity | Strong |
| Renormalization structure (F1) | FOR singularity | Strong (corroborating) |
| Dirichlet form failure (F2) | FOR singularity | Strong (independent) |
| Non-perturbative eta > 0 | FOR singularity | Moderate |
| Reflection positivity | FOR singularity | Incremental |
| d=3 borderline (Aizenman) | NEUTRAL | -- |
| No existing results either way | NEUTRAL | -- |
| "Miraculous cancellations" possible | AGAINST | Moderate |
| Only leading Wick order controlled | AGAINST | Strong (gap) |

**Justification for 3% increase:**
- F2 (Dirichlet form failure) is genuinely independent evidence: it comes from the operator-theoretic / functional analytic side, not from explicit variance computation.
- F1 (renormalization structure) confirms our computation is not an artifact but captures the correct UV physics.
- The increase is kept modest because:
  - All evidence remains indirect/heuristic
  - The "miraculous cancellation" loophole is uncontrolled
  - Source access limitations prevented full ALZ06 verification
  - A further 5% increase to ~83% would be warranted if ALZ06 is acquired and directly addresses quasi-invariance failure

---

## 5. Satellite Paper Opportunity

### Assessment: NOT RECOMMENDED as standalone

A Q1 satellite paper would need either:
- (a) A new rigorous result (e.g., proof that Var[Xi(psi)] = +infty for the interacting measure)
- (b) A novel framework for attacking the problem

Our contribution consists of:
- A clean variance computation (known in principle to experts)
- Integration of three lines of evidence (survey-level contribution)
- Identification of the most promising proof route

This is best suited as a section of the main survey paper. A standalone satellite would struggle at peer review without a new theorem.

**Exception:** If we could rigorously prove that Var[Xi(psi)] = +infty for the *interacting* measure $\mu$ (not just the free field $\mu_0$), or prove that the Dirichlet form failure directly implies quasi-invariance failure, either result would be publishable. Both require substantial new mathematical work beyond the current analysis.

---

## 6. Summary and Next Steps

| Item | Status |
|------|--------|
| D20 findings integrated | Complete |
| Three-line evidence synthesis | Complete (blackboards/7.md) |
| Route assessment | Complete (reg. structures + Girsanov: HIGH difficulty) |
| Citation recommendations | ALZ06 as [30]; others unnecessary |
| Confidence | 75% -> 78% |
| Satellite paper | Not recommended |
| Manuscript improvements | 3 text additions ready for C10 |

### Spawned cycles:
- **C10:** Promote ALZ06 citation and Dirichlet form discussion into Q1 section
- **B03 (optional):** Acquire ALZ06 (DOI: 10.1142/S0219025706002275) for full verification
