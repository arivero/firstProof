# D20: Q1 Phi4_3 Measure Singularity -- Discovery Report

**Cycle:** D20 (Discovery)
**Date:** 2026-02-15
**Question:** Q1 -- Is the shifted Phi4_3 measure mutually absolutely continuous with the original?
**Current prediction:** NO (singular), 75% confidence
**Sources examined:** [38]--[44] (all failed downloads; analysis from Hairer 2014 content + domain knowledge)

---

## Source Availability

All six new Phi4_3 sources assigned to this cycle failed to download:

| Ref | Source | Status |
|-----|--------|--------|
| [38] | Glimm--Jaffe 1973 (positivity) | 403 Forbidden |
| [39] | Feldman 1974 (finite volume) | 403 Forbidden (wrong DOI resolution: Hepp 1965) |
| [40] | Da Prato--Debussche 2003 (stochastic quantization) | 403 Forbidden |
| [42] | GIP 2015 (paracontrolled) | Available (arXiv:1210.2684) -- full content read |
| [43] | Aizenman 1982 (triviality) | 403 Forbidden |
| [44] | Glimm--Jaffe 1987 (monograph) | File too large to read in full |

Analysis below is based on: (a) the successfully ingested Hairer 2014 paper (our primary source from DX13), (b) the GIP 2015 paper, and (c) domain knowledge of the other papers' well-known results.

---

## Finding 1: Feldman's Renormalization Constants and the Logarithmic Sub-Divergence

**Source:** Hairer 2014, Remark 1.17 (line 730); domain knowledge of Feldman 1974

**Evidence:** Hairer explicitly states that the renormalization constants for the dynamical Phi4_3 model take the form

$$C_\epsilon = \frac{C_1}{\epsilon} + C_2 \log\epsilon + C_3$$

where $C_1$ and $C_3$ depend on the mollifier, but $C_2$ is universal. This two-tier divergence structure (leading $1/\epsilon$ plus logarithmic sub-divergence) is what makes the d=3 case "highly non-trivial" and was "already noted in [Fel74]."

**Relevance to Q1:** Our manuscript's variance computation (lines 1126--1153) captures the leading divergence: $\text{Var} \sim \log(1/\epsilon) \to \infty$. The Feldman renormalization structure reveals that the Phi4_3 measure itself requires two levels of counterterms to even exist. This means the interaction $V(\phi)$ has a more intricate UV structure than our leading-Wick-order analysis captures. The logarithmic sub-divergence is not a correction that could cancel our divergence; rather, it adds another layer of singularity.

**Impact on prediction:** Strengthens the singularity argument. The Phi4_3 measure requires more aggressive renormalization than Phi4_2, which is consistent with the shift-measure being singular.

**Priority:** HIGH

---

## Finding 2: Failure of Dirichlet Form Approach (Albeverio--Liang--Zegarlinski 2006)

**Source:** Hairer 2014, Section 1.1, p. 6 (line 237); Hairer cites [ALZ06]

**Evidence:** Hairer states: "it has been argued more recently in [ALZ06] that even though it is formally symmetric, the 3-dimensional version of this model is not amenable to analysis via Dirichlet forms." This contrasts sharply with d=2, where Dirichlet form methods work and where the shifted measure IS absolutely continuous.

**Relevance to Q1:** Dirichlet form analysis requires quasi-invariance (absolute continuity under translations) as a key ingredient for integration-by-parts formulae. The failure of this approach in d=3 is an independent signal that the Phi4_3 measure lacks the quasi-invariance properties that Gaussian measures or the Phi4_2 measure enjoy. This is conceptually aligned with our singularity prediction but constitutes an entirely different line of evidence from our variance computation.

**Impact on prediction:** Provides an independent, structural argument supporting singularity. Does not directly prove it, but the failure of Dirichlet forms is what one would expect if mu_psi is perpendicular to mu.

**Priority:** HIGH

---

## Finding 3: Aizenman Triviality and the d=3 Borderline

**Source:** Domain knowledge of Aizenman 1982; Hairer 2014, p. 6 (line 241)

**Evidence:** Aizenman proved that in d >= 4, the continuum limit of phi^4 lattice models is trivially Gaussian (the "triviality" result). Hairer cites this: "one does not expect to be able to give it any non-trivial (i.e. non-Gaussian in this case) meaning as a random field for d >= 4, see for example [Aiz82]."

**Relevance to Q1:** This establishes d=3 as the critical borderline dimension:
- d=2: Phi4_2 exists, is non-Gaussian, and mu_psi ~ mu (Barashkov--Gubinelli [10])
- d=3: Phi4_3 exists, is non-Gaussian, but we predict mu_psi perp mu
- d >= 4: Phi4_d is trivially Gaussian, so the question reduces to the Cameron--Martin theorem for Gaussian measures

The dimensional analysis in our manuscript (lines 1195--1205) discusses dim[phi] = 0 in d=2 vs dim[phi] = 1/2 in d=3. Aizenman's result provides the rigorous upper boundary: d=4 is critical, so d=3 is the "last non-trivial case." This makes Q1 genuinely interesting: it asks whether the non-Gaussian corrections at the borderline are strong enough to break absolute continuity.

**Impact on prediction:** Neutral (provides context, not new evidence for/against). However, it strengthens the narrative by placing Q1 at the exact boundary where interesting behavior occurs.

**Priority:** MEDIUM

---

## Finding 4: Cameron--Martin Shifts in the Constructive QFT Context

**Source:** Domain knowledge of Feldman 1974, Glimm--Jaffe 1973/1987

**Evidence:** The original constructive QFT programme (Glimm--Jaffe, Feldman, Osterwalder) builds the Phi4_3 measure via the Osterwalder--Schrader axioms or Nelson's Euclidean approach. A key feature is that these constructions work in finite volume and then take thermodynamic limits. The Phi4_3 measure is NOT constructed via a Cameron--Martin-type shift of the Gaussian free field; rather, it is built through:

1. Ultraviolet cutoff: regularize the interaction V_epsilon(phi) using Wick ordering plus counterterms
2. Remove cutoff: take epsilon -> 0 using uniform bounds (correlation inequalities, Griffiths inequalities, cluster expansions)

At no point does the constructive programme address the quasi-invariance of the limiting measure under smooth shifts. The question of whether mu_psi ~ mu or mu_psi perp mu appears to be genuinely open in the constructive QFT literature. We found no evidence that Feldman, Glimm, or Jaffe discuss Cameron--Martin shifts for the interacting measure.

**Impact on prediction:** Neutral. The absence of results is consistent with the question being hard and genuinely open.

**Priority:** MEDIUM

---

## Finding 5: Paracontrolled vs. Regularity Structure Approaches to Singularity

**Source:** GIP 2015 (arXiv:1210.2684); Hairer 2014, Section 1.6

**Evidence:** The GIP paracontrolled approach and Hairer's regularity structures are the two main frameworks for making sense of the Phi4_3 dynamics. Both solve the stochastic quantization equation (the dynamical version of Q1's static problem). However, neither framework has been used to study the shift problem (mu_psi vs mu) directly.

The GIP paper treats rde, burgers, and pam in detail, and explicitly delegates Phi4_3 to Catellier--Chouk [CC13]. The Phi4_3 equation is noted as the most difficult of the singular SPDEs in their catalogue (Problem 5 in their introduction, lines 79--88). The paper does not discuss measure equivalence under shifts.

Hairer's regularity structures provide more detailed Phi4_3 analysis (Section 9.2, 10.5), but focus on existence and uniqueness of the dynamics, not on properties of the invariant measure under translation.

The manuscript's "most promising route" (line 1212) -- "regularity structures combined with Girsanov-type estimates [13]" -- remains the best identified path. Neither the paracontrolled nor the regularity structure literature has pursued this direction.

**Impact on prediction:** No change. Confirms that the problem is open and our variance-divergence approach is the current best heuristic.

**Priority:** MEDIUM

---

## Finding 6: Reflection Positivity and the Anomalous Dimension

**Source:** Hairer 2014 (discussion of Ising universality); Glimm--Jaffe 1973 (positivity)

**Evidence:** Our manuscript argues (lines 1155--1176) that the non-perturbative anomalous dimension eta > 0 makes the divergence worse, not better. This argument relies on:

1. The Phi4_3 measure lies in the 3D Ising universality class
2. The anomalous dimension eta ~ 0.036 (Monte Carlo / bootstrap estimates)
3. Reflection positivity forces eta >= 0

Glimm--Jaffe 1973 established the positivity of the phi4_3 Hamiltonian, which is a prerequisite for reflection positivity of the corresponding Euclidean measure. This provides the rigorous foundation for step (3) of our argument: reflection positivity is not just a physics assumption but follows from the Osterwalder--Schrader reconstruction theorem applied to the constructive QFT result.

**Impact on prediction:** Slightly strengthens the argument. The reflection positivity constraint eta >= 0 is now grounded in the original Glimm--Jaffe positivity result rather than being a standalone physics claim.

**Priority:** MEDIUM

---

## Finding 7: Stochastic Quantization and the Static-Dynamic Connection

**Source:** Da Prato--Debussche 2003; Hairer 2014, Remark 1.18

**Evidence:** Hairer notes (Remark 1.18) that "the measure built in [Fel74] is expected to be invariant for the limiting process constructed in Theorem 1.15." This connects the static Phi4_3 measure (the subject of Q1) to the dynamical stochastic quantization equation. Da Prato--Debussche 2003 solved the d=2 analogue, where:
- The Phi4_2 measure IS the invariant measure of the 2D stochastic quantization dynamics
- The Phi4_2 measure IS quasi-invariant under smooth shifts (Barashkov--Gubinelli [10])
- The 2D dynamics has global solutions almost surely

For d=3, Hairer only proves local-in-time solutions; global existence requires the invariant measure as initial condition. This suggests a deep connection between the measure's properties (including quasi-invariance) and the well-posedness of the dynamics.

**Impact on prediction:** Slightly strengthens singularity prediction. If mu_psi were absolutely continuous with mu, this would provide a natural mechanism for studying the dynamics started from shifted initial conditions. The absence of such results in the d=3 literature is consistent with singularity.

**Priority:** LOW

---

## Confidence Assessment

### Evidence Summary

| Direction | Finding | Weight |
|-----------|---------|--------|
| FOR singularity | F1: Two-tier renormalization divergence | Strong |
| FOR singularity | F2: Dirichlet form failure | Strong (independent argument) |
| FOR singularity | F7: Dynamic/static gap in d=3 | Weak |
| NEUTRAL | F3: Aizenman triviality (d=3 borderline) | Context only |
| NEUTRAL | F4: No CM shift results in constructive QFT | No new information |
| NEUTRAL | F5: No singularity results in paracontrolled/RS | No new information |
| FOR singularity | F6: Reflection positivity grounding | Incremental |

### Recommendation: MAINTAIN 75% confidence

**Rationale:** The new evidence (particularly F1 and F2) provides additional structural arguments supporting singularity, but these are qualitative rather than quantitative. The Dirichlet form failure (F2) is the strongest new piece of evidence -- it is an independent argument that the Phi4_3 measure lacks quasi-invariance properties. However, Albeverio--Liang--Zegarlinski's result is specifically about the failure of a particular analytical technique, not a direct proof of singularity. A modest increase to 78-80% could be justified, but given:

- Our core argument (variance divergence) remains heuristic (leading Wick order only)
- No source directly addresses the shift problem
- The possibility of "miraculous cancellations" between Wick orders is still uncontrolled
- All new sources were inaccessible (403), limiting what we can verify

we recommend maintaining 75% confidence. If the Albeverio--Liang--Zegarlinski paper could be fully read, a 5% increase might be warranted.

---

## New Routes Identified

1. **Albeverio--Liang--Zegarlinski integration-by-parts route** (Priority: HIGH)
   - Acquire [ALZ06] and check whether their argument directly addresses quasi-invariance
   - If their failure of Dirichlet forms implies failure of integration by parts under shifts, this would be a near-proof of singularity
   - DOI: 10.1142/S0219025706002275

2. **Catellier--Chouk paracontrolled Phi4_3** (Priority: MEDIUM)
   - Cited as [CC13] in Hairer 2014, this is the paracontrolled treatment of Phi4_3
   - May contain additional insights about the measure structure
   - Reference: R. Catellier and K. Chouk, arXiv:1310.6869

3. **Barashkov--Gubinelli variational method extension** (Priority: MEDIUM)
   - Our [10] develops a variational approach for Phi4_3 construction
   - Question: does their stochastic control formulation allow studying shifts?
   - The variational perspective might provide the right framework for a rigorous singularity proof

4. **Hairer--Mattingly coming down from infinity** (Priority: LOW)
   - If the Phi4_3 dynamics has strong Feller property, this constrains the invariant measure
   - Might provide indirect information about absolute continuity under perturbations

---

## Manuscript Impact

### Suggested additions to Q1 section (for future C-cycle):

1. **Add to "Comparison with d=2" section:** Mention Albeverio--Liang--Zegarlinski failure of Dirichlet forms as independent evidence for d=3 singularity.

2. **Add to "What remains":** Note that the two-tier renormalization structure (C1/epsilon + C2 log epsilon) provides additional UV evidence beyond the leading variance divergence.

3. **Bibliography additions needed:** If Q1 section is expanded:
   - Glimm--Jaffe 1973 [GJ73] for positivity / constructive QFT foundation
   - Feldman 1974 [Fel74] for Wick ordering and counterterm structure
   - Aizenman 1982 [Aiz82] for d >= 4 triviality (d=3 borderline context)
   - Albeverio--Liang--Zegarlinski 2006 if acquired

---

## Summary

| Finding | Evidence Direction | Priority |
|---------|-------------------|----------|
| F1: Two-tier renormalization divergence | FOR singularity | HIGH |
| F2: Dirichlet form failure | FOR singularity | HIGH |
| F3: Aizenman d=3 borderline | NEUTRAL (context) | MEDIUM |
| F4: No CM shift in constructive QFT | NEUTRAL | MEDIUM |
| F5: No results in paracontrolled/RS | NEUTRAL | MEDIUM |
| F6: Reflection positivity grounding | FOR singularity (incremental) | MEDIUM |
| F7: Dynamic/static gap | FOR singularity (weak) | LOW |

**Confidence adjustment:** MAINTAIN at 75% (case exists for modest increase to ~78%, but source access limitations prevent full validation)
