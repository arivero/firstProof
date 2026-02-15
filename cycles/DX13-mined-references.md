# DX13: Reference Mining from DX12 Sources

**Cycle:** DX13 (Discovery)
**Date:** 2026-02-15
**Input:** 7 DX12 source files in `sources/`
**Method:** Extract references cited by DX12 papers that are relevant to Q1--Q10 and absent from bibliography [1]--[29]

---

## Source Availability Assessment

Of the 7 DX12 sources, **only one** was successfully acquired with full content:

| Source | Status | Reason |
|--------|--------|--------|
| `casselman-shalika-1980-unramified-whittaker.md` | FAILED | sci-hub 403 (resolved to wrong DOI: de Jong 1996) |
| `demazure-1974-invariants-symetriques.md` | FAILED | sci-hub: no matching proxies |
| `lusztig-1989-affine-hecke-algebras.md` | WRONG PAPER | arXiv resolved to Blumer et al. 2011 (arXiv:1111.5032, quantum walks) |
| `cameron-martin-1944-wiener-integrals.md` | FAILED | sci-hub 403 (resolved to Montgomery--Samelson 1943) |
| `matessi-2019-lagrangian-pairs-pants.md` | FAILED | sci-hub 403 (resolved to Bhosle--Singh 2018) |
| `batson-spielman-srivastava-2012-sparsifiers.md` | FAILED | sci-hub 403 (correct citation metadata visible but no content) |
| `hairer-2014-regularity-structures.md` | SUCCESS | Full paper (10762 lines, ~80 references), arXiv:1303.5113 |

**Consequence:** Reference mining is limited to Hairer 2014. The 6 failed sources cannot contribute cited references. This constrains our yield but Hairer's bibliography is extensive (~80 entries) and highly relevant to Q1.

---

## Discovered Sources

### 1. Glimm and Jaffe -- Positivity of the $\phi_3^4$ Hamiltonian (1973)

- **Cited as:** [GJ73] in Hairer 2014, p. 6 (Section 1.1)
- **Full reference:** J. Glimm and A. Jaffe. Positivity of the $\phi_3^4$ Hamiltonian. *Fortschritte der Physik* 21 (1973), 327--376.
- **Relevance to Q1:** This is one of the foundational papers establishing that the $\Phi_4^3$ measure exists as a well-defined object. Our Q1 section [lines 1079--1087] invokes the $\Phi_4^3$ measure $\mu$ and cites only Barashkov--Gubinelli [10] and Gubinelli--Hofmanova [11] for its construction. Glimm--Jaffe is the original constructive result. Hairer explicitly lists it among "the major achievements of the programme of constructive quantum field theory."
- **How it strengthens Q1:** Provides historical foundation for the existence of $\mu$. Our argument implicitly assumes $\mu$ is well-defined; citing the constructive QFT origin would anchor this assumption.
- **Priority:** HIGH
- **DOI:** Not standard (1973 journal); no arXiv.

### 2. Feldman -- The $\lambda\phi_3^4$ field theory in a finite volume (1974)

- **Cited as:** [Fel74] in Hairer 2014, pp. 6, 14, 166
- **Full reference:** J. Feldman. The $\lambda\phi_3^4$ field theory in a finite volume. *Communications in Mathematical Physics* 37 (1974), 93--120.
- **Relevance to Q1:** Feldman's work (together with [FO76]) is repeatedly cited by Hairer as establishing the $\Phi_4^3$ measure via constructive methods. Hairer notes (Remark 1.17) that the renormalization constants required for his regularity structure construction are "the same as the ones appearing in the construction" of the measure by Feldman. Our Q1 analysis uses Wick renormalization ($:\!\phi^4\!:$, $:\!\phi^3\!:$) which originates from this constructive programme.
- **How it strengthens Q1:** Provides the constructive QFT foundation for the Wick-ordered objects $:\!\phi^k\!:$ used in our variance computation [lines 1111--1136].
- **Priority:** HIGH
- **DOI:** 10.1007/BF01646494

### 3. Da Prato and Debussche -- Strong solutions to the stochastic quantization equations (2003)

- **Cited as:** [DPD03] in Hairer 2014, pp. 6, 160, 165
- **Full reference:** G. Da Prato and A. Debussche. Strong solutions to the stochastic quantization equations. *Annals of Probability* 31(4) (2003), 1900--1916.
- **Relevance to Q1:** This is the key predecessor to both Hairer's regularity structure approach and the Barashkov--Gubinelli variational approach [10] that we cite. Da Prato--Debussche solved the 2D stochastic quantization equation; the 3D extension is exactly the dynamical $\Phi_4^3$ model underlying Q1. Our manuscript's "most promising route" (line 1212) via regularity structures builds directly on this lineage.
- **How it strengthens Q1:** Establishes the 2D case of the stochastic quantization problem, contextualizing why the 3D case (our Q1) is fundamentally harder and why Hairer's regularity structures were needed.
- **Priority:** MEDIUM
- **DOI:** 10.1214/aop/1068646370

### 4. Parisi and Wu -- Perturbation theory without gauge fixing (1981)

- **Cited as:** [PW81] in Hairer 2014, p. 5
- **Full reference:** G. Parisi and Y. S. Wu. Perturbation theory without gauge fixing. *Scientia Sinica* 24(4) (1981), 483--496.
- **Relevance to Q1:** The stochastic quantization programme originated with this paper. Hairer explicitly states that the dynamical $\Phi_4^3$ equation "formally corresponds to" $\partial_t \Phi = \Delta\Phi - \Phi^3 + \xi$, citing [PW81]. Since our Q1 asks about the $\Phi_4^3$ *measure* (which is the invariant measure of this dynamics), Parisi--Wu provides the conceptual origin.
- **How it strengthens Q1:** Establishes why the dynamical and static $\Phi_4^3$ problems are connected -- the measure we study is the invariant measure of the Parisi--Wu stochastic quantization dynamics.
- **Priority:** MEDIUM
- **DOI:** Not readily available (Chinese journal, 1981).

### 5. Gubinelli, Imkeller, and Perkowski -- Paraproducts, rough paths and controlled distributions (2015)

- **Cited as:** [GIP12] in Hairer 2014, pp. 8, 15--17
- **Full reference:** M. Gubinelli, P. Imkeller, and N. Perkowski. Paracontrolled distributions and singular PDEs. *Forum of Mathematics, Pi* 3:e6 (2015). arXiv:1210.2684.
- **Relevance to Q1:** This paper develops the "paracontrolled distributions" approach, which is the main alternative to Hairer's regularity structures for treating singular SPDEs. Gubinelli is also a co-author of our [10] (variational method for $\Phi_4^3$). Hairer devotes Section 1.6 of his paper to comparing his approach with GIP's.
- **How it strengthens Q1:** Provides the alternative theoretical framework underlying Gubinelli's approach. Since we cite Gubinelli's later work [10, 11], citing the foundational paracontrolled machinery would complete the citation chain.
- **Priority:** MEDIUM
- **DOI:** 10.1017/fmp.2015.2; arXiv:1210.2684

### 6. Aizenman -- Geometric analysis of $\phi^4$ fields and Ising models (1982)

- **Cited as:** [Aiz82] in Hairer 2014, pp. 6, 155
- **Full reference:** M. Aizenman. Geometric analysis of $\phi^4$ fields and Ising models. I, II. *Communications in Mathematical Physics* 86(1) (1982), 1--48.
- **Relevance to Q1:** Aizenman proved the *triviality* of $\phi^4$ in $d \geq 4$. This result is the mathematical justification for why $d = 3$ is the critical borderline -- the $\Phi_4^3$ measure is the last dimension where a nontrivial interacting theory exists. Our Q1 analysis focuses on $d = 3$ without explaining why this dimension is special; Aizenman's triviality result provides the answer.
- **How it strengthens Q1:** Explains why Q1 asks specifically about $d = 3$: in $d \geq 4$, the $\Phi_4^d$ measure is trivially Gaussian, making the shift question vacuous.
- **Priority:** MEDIUM
- **DOI:** 10.1007/BF01205659

### 7. Glimm and Jaffe -- *Quantum Physics: A Functional Integral Point of View* (1987)

- **Cited as:** [GJ87] in Hairer 2014, p. 6
- **Full reference:** J. Glimm and A. Jaffe. *Quantum Physics. A Functional Integral Point of View.* Springer-Verlag, New York, second edition, 1987.
- **Relevance to Q1:** This monograph is the standard reference for constructive quantum field theory, including the Wick ordering, the $\Phi_4^3$ measure, and the connection between Euclidean QFT and statistical mechanics. Our Q1 argument uses Wick-ordered monomials $:\!\phi^3\!:$ and $:\!\phi^4\!:$ without citing a reference for the Wick ordering conventions.
- **How it strengthens Q1:** Provides a definitive reference for the Wick ordering conventions used in lines 1085--1086, 1111--1136 of our manuscript.
- **Priority:** MEDIUM
- **DOI:** 10.1007/978-1-4612-4728-9

### 8. Guerra, Rosen, and Simon -- The $P(\phi)_2$ Euclidean quantum field theory (1975)

- **Cited as:** [GRS75] in Hairer 2014, p. 155
- **Full reference:** F. Guerra, L. Rosen, and B. Simon. The $P(\phi)_2$ Euclidean quantum field theory as classical statistical mechanics. I, II. *Annals of Mathematics* (2) 101 (1975), 111--189; ibid. 191--259.
- **Relevance to Q1:** This is the foundational work establishing the 2D $\Phi_4^2$ measure via the connection to classical statistical mechanics. Hairer cites it when noting that certain quantities are "negative, which is a well-known fact [GRS75]." Our Q1 argument references the Ising universality class and anomalous dimension [lines 1157--1158]; Guerra--Rosen--Simon is the rigorous mathematical foundation for the statistical mechanics / QFT duality underlying this connection.
- **How it strengthens Q1:** Provides the mathematical foundation for the 2D analogue, making our 3D extension more rigorous.
- **Priority:** LOW
- **DOI:** 10.2307/1970988

### 9. Nelson -- The free Markoff field (1973)

- **Cited as:** [Nel73] in Hairer 2014, p. 165
- **Full reference:** E. Nelson. The free Markoff field. *Journal of Functional Analysis* 12 (1973), 211--227.
- **Relevance to Q1:** Nelson's paper establishes the Gaussian free field (the "free Markoff field") as the starting point for constructive QFT. The Gaussian free field $\mu_0$ is exactly the base measure in our Q1 setup [line 1083: "where $\mu_0$ is the Gaussian free field with covariance $C = (-\Delta + m^2)^{-1}$"]. Hairer cites Nelson for the "hypercontractive estimate" used in the $\Phi_4^3$ construction.
- **How it strengthens Q1:** Provides the foundational reference for the Gaussian free field $\mu_0$ that appears in our Q1 measure definition.
- **Priority:** LOW
- **DOI:** 10.1016/0022-1236(73)90025-6

### 10. Albeverio, Liang, and Zegarlinski -- Integration by parts for $\phi_3^4$ (2006)

- **Cited as:** [ALZ06] in Hairer 2014, p. 6
- **Full reference:** S. Albeverio, S. Liang, and B. Zegarlinski. Remark on the integration by parts formula for the $\phi_3^4$-quantum field model. *Infinite Dimensional Analysis, Quantum Probability and Related Topics* 9(1) (2006), 149--154.
- **Relevance to Q1:** Hairer cites this paper to note that "the 3-dimensional version of this model is not amenable to analysis via Dirichlet forms." This is directly relevant to our Q1: it provides evidence that the $\Phi_4^3$ measure has properties fundamentally different from Gaussian measures, supporting our singularity prediction.
- **How it strengthens Q1:** Provides an independent argument (failure of Dirichlet form approach) supporting our prediction that $\mu_\psi \perp \mu$.
- **Priority:** LOW
- **DOI:** 10.1142/S0219025706002275

---

## Sources Considered and Excluded

The following references from Hairer 2014 were considered but excluded:

- **Lyons [Lyo98], Friz--Victoir [FV10b]** (rough paths theory): Not directly relevant to Q1--Q10; the manuscript does not use rough paths.
- **Connes--Kreimer [CK00, CK01]** (renormalization Hopf algebras): Interesting algebraic structure but not cited or needed by our arguments.
- **Bony [Bon81]** (paraproducts): Technical tool underlying [GIP12] but too low-level for our purposes.
- **Wiener [Wie38]** (homogeneous chaos): Already implicitly covered by our citation of the Gaussian free field framework.
- **Nualart [Nua06]** (Malliavin calculus): Our manuscript cites Shigekawa [13] for the Girsanov-type estimates; Nualart is an alternative reference for the same material but would be redundant.
- **Feldman--Osterwalder [FO76]** (Wightman axioms for $\Phi_4^3$): Closely related to #2 (Feldman 1974) but more technical and less directly relevant to our argument.
- **KPZ references [KPZ86, BG97, Cha00]**: Not relevant to Q1--Q10.

---

## Satellite Paper Opportunities

### A. "The $\Phi_4^3$ Shift Problem: From Constructive QFT to Singular SPDEs" (Q1)

The cluster of references around Q1 is substantial: Glimm--Jaffe, Feldman, Da Prato--Debussche, Parisi--Wu, Gubinelli--Imkeller--Perkowski, and Aizenman, plus our existing [10, 11, 12, 13]. A satellite paper could:

- **Fully develop** the variance divergence argument with rigorous bounds (not just the heuristic anomalous dimension argument)
- **Connect** the Feldman--Hajek dichotomy to the constructive QFT literature more carefully
- **Discuss** whether the paracontrolled (GIP) or regularity structure approach is more promising for proving singularity
- **Assess:** Moderate opportunity. The Q1 analysis is currently a prediction (75% confidence); a satellite paper would need to either prove or substantially strengthen the singularity claim.

### B. Cross-domain satellite: unlikely

No cluster of discovered sources supports a cross-domain satellite paper (e.g., the hoped-for "Finite Free Probability via Hecke Algebras" connecting Q3 and Q4). This is because 6 of 7 DX12 sources failed to download, preventing discovery of bridges between the Hecke algebra (Q3), representation theory (Q2), and free probability (Q4) literatures.

---

## Priority Summary

| Priority | Count | Sources |
|----------|-------|---------|
| HIGH     | 2     | #1 (Glimm--Jaffe 1973), #2 (Feldman 1974) |
| MEDIUM   | 5     | #3 (Da Prato--Debussche 2003), #4 (Parisi--Wu 1981), #5 (Gubinelli--Imkeller--Perkowski 2015), #6 (Aizenman 1982), #7 (Glimm--Jaffe 1987 monograph) |
| LOW      | 3     | #8 (Guerra--Rosen--Simon 1975), #9 (Nelson 1973), #10 (Albeverio--Liang--Zegarlinski 2006) |

---

## Answers to Focus Questions

1. **Do Casselman--Shalika or Lusztig cite Langlands' original work?** -- UNKNOWN. Both source files failed to download (403 Forbidden / wrong paper). Cannot answer from available data.

2. **Does Hairer cite Barashkov--Gubinelli 2020b (arXiv:2004.01513)?** -- **NO.** Hairer 2014 was published before Barashkov--Gubinelli 2020. He cites the earlier Barashkov--Gubinelli variational paper implicitly through the constructive QFT lineage, but not the specific 2020 preprint. (This is expected: Hairer's paper is from 2014.)

3. **Does Matessi cite Polterovich's original 1991 surgery paper?** -- UNKNOWN. The Matessi source file failed to download (403 Forbidden, wrong DOI resolution).

4. **Does Batson--Spielman--Srivastava cite matrix concentration classics?** -- UNKNOWN. The BSS source file failed to download (403 Forbidden). However, based on domain knowledge, BSS 2012 is known to cite Rudelson's work and the barrier function method literature.

5. **Satellite paper opportunities?** -- One moderate opportunity identified around Q1 (constructive QFT cluster). No cross-domain bridges found due to download failures.

---

## Recommendation

**Immediate actions:**
- Add Glimm--Jaffe [GJ73] and Feldman [Fel74] to the bibliography as [30] and [31] if Q1 section is expanded for publication.
- Consider adding Gubinelli--Imkeller--Perkowski [GIP12] (arXiv:1210.2684) as it completes the citation chain from our [10, 11] to the foundational paracontrolled theory.

**Re-acquisition needed:**
- The 6 failed DX12 downloads should be re-attempted via arXiv where possible. Specifically:
  - Casselman--Shalika 1980: try `numdam.org` (Compositio Mathematica is often freely available there)
  - Lusztig 1989: correct the arXiv ID (1111.5032 is wrong; try DOI 10.1090/S0894-0347-1989-0991016-9 via JSTOR)
  - Cameron--Martin 1944: try JSTOR DOI 10.2307/1969276 (Annals of Mathematics)
  - Matessi 2019: try arXiv (likely has an arXiv preprint)
  - Batson--Spielman--Srivastava 2012: try arXiv:0808.0163

**Cycle assessment:** Partial success. The single successfully acquired source (Hairer 2014) yielded 10 relevant mined references, 2 at HIGH priority. The 6 download failures significantly limit our yield for Q2, Q3, Q6, Q8.
