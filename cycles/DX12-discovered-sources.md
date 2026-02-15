# DX12: Discovered Sources — Uncited References in Manuscript

**Cycle:** DX12 (Discovery)
**Date:** 2026-02-15
**Input:** `paper/main.md` (2058 lines), `paper/bibliography.md` ([1]–[29])

## Summary

Systematic reading of the manuscript identified **12 sources** mentioned or implied
by name, theorem, or attribution that are not among the 29 current references.
Sources are ranked HIGH / MEDIUM / LOW by how much their formal citation would
strengthen the paper.

---

## Discovered Sources

### 1. Cameron–Martin theorem / Cameron–Martin space
- **Location:** Lines 1106–1108 ("The Cameron–Martin factor (the second exponential) is well defined for $\psi \in H^1$")
- **Implied source:** R. H. Cameron and W. T. Martin, "Transformations of Wiener integrals under translations," *Annals of Mathematics* 45(2):386–396, 1944.
- **Reason:** The Cameron–Martin factor is a load-bearing step in the Q1 singularity argument. It is invoked by name but never cited; the Feldman–Hajek theorem [12] is a *consequence* of this earlier work, not a substitute for citing it.
- **Priority:** MEDIUM — the argument uses only the standard Cameron–Martin shift, which is folklore, but a formal citation strengthens the chain of reasoning.

### 2. Shintani–Casselman–Shalika formula
- **Location:** Line 1313 ("the Shintani–Casselman–Shalika formula gives")
- **Implied sources:**
  - W. Casselman and J. Shalika, "The unramified principal series of $p$-adic groups. II. The Whittaker function," *Compositio Mathematica* 41(2):207–231, 1980.
  - T. Shintani, "On an explicit formula for class-1 'Whittaker functions' on $GL_n$ over $\mathfrak{P}$-adic fields," *Proceedings of the Japan Academy* 52(4):180–182, 1976.
- **Reason:** This formula is invoked by name as the key identity evaluating the unramified Rankin–Selberg integral. It is not covered by [16] or [17] (which are the JPSS papers on conductors and Rankin–Selberg convolutions, not the explicit Whittaker formula).
- **Priority:** HIGH — this is a named theorem used in a verified case of Q2.

### 3. Matessi (tropical Lagrangian smoothing)
- **Location:** Line 1868 ("Matessi–Mikhalkin: tropical Lagrangian surfaces")
- **Implied source:** D. Matessi, "Lagrangian pairs of pants," *International Mathematics Research Notices* 2019(15):4738–4781, 2019 (or the joint Matessi–Mikhalkin work on tropical Lagrangian correspondences).
- **Reason:** Matessi is cited by name alongside Mikhalkin [26] as providing "independent evidence" for the Q8 smoothing result, but no Matessi reference appears in the bibliography.
- **Priority:** MEDIUM — supporting evidence for Q8; the argument does not depend on this result but invokes it as corroboration.

### 4. Batson–Spielman–Srivastava spectral sparsification
- **Location:** Lines 683–684 ("Batson–Spielman–Srivastava barrier-function framework for spectral sparsification, adapted from edge selection to vertex selection")
- **Implied source:** J. Batson, D. Spielman, and N. Srivastava, "Twice-Ramanujan sparsifiers," *SIAM Journal on Computing* 41(6):1704–1721, 2012.
- **Reason:** The BSS method is named as "the most promising unexplored direction" for removing the $d_{\max}$ dependence in Q6. This is a concrete methodological attribution without citation.
- **Priority:** MEDIUM — named as a future direction, not used in the proof itself.

### 5. Hairer's regularity structures
- **Location:** Lines 1212–1213 ("The most promising route appears to involve regularity structures combined with Girsanov-type estimates [13]")
- **Implied source:** M. Hairer, "A theory of regularity structures," *Inventiones Mathematicae* 198(2):269–504, 2014.
- **Reason:** Regularity structures are invoked as the "most promising route" for completing the Q1 proof. Hairer is an author of [1] but this specific foundational work is not cited. Reference [13] (Shigekawa) covers the Girsanov-type estimates but not regularity structures.
- **Priority:** MEDIUM — mentioned as a route for future work; the current argument does not use regularity structures directly.

### 6. Chevalley's theorem (constructible sets)
- **Location:** Line 832 ("by Chevalley's theorem, the rank-1 image is constructible")
- **Implied source:** C. Chevalley, "Sur la théorie des variétés algébriques" (or standard algebraic geometry references, e.g., Hartshorne *Algebraic Geometry* II.3.16, or Mumford *The Red Book*).
- **Reason:** The constructibility of the rank-1 image is used to justify that "polynomial equations exist" for Q9. Chevalley's theorem is invoked by name.
- **Priority:** LOW — this is a standard result in algebraic geometry (essentially textbook level). A citation to a standard reference would be courteous but not essential.

### 7. Effective Nullstellensatz
- **Location:** Line 835 ("standard degree bounds (e.g., effective Nullstellensatz) grow at least polynomially")
- **Implied source:** W. D. Brownawell, "Bounds for the degrees in the Nullstellensatz," *Annals of Mathematics* 126(3):577–591, 1987; or J. Kollár, "Sharp effective Nullstellensatz," *Journal of the AMS* 1(4):963–975, 1988.
- **Reason:** Degree bounds from the effective Nullstellensatz are cited as evidence that bounded-degree equations likely do not exist (Q9). No specific source is given.
- **Priority:** LOW — the claim is qualitative ("grow at least polynomially"), and any standard reference would suffice.

### 8. Selberg's lemma
- **Location:** Lines 1737, 1757 ("by the Selberg lemma, a finite-index torsion-free subgroup...")
- **Implied source:** A. Selberg, "On discontinuous groups in higher-dimensional symmetric spaces," contribution in *Collected Papers*, Vol. I, pp. 475–492, Springer, 1989 (originally 1960).
- **Reason:** Selberg's lemma is invoked twice as a crucial tool in the Q7 construction (producing a torsion-free finite-index subgroup). It is used without citation.
- **Priority:** MEDIUM — this is a named lemma used in a load-bearing step of the Q7 equivariant surgery argument.

### 9. Smith theory
- **Location:** Lines 1720–1725 ("Smith theory constrains the topology of fixed-point sets")
- **Implied source:** P. A. Smith, "Transformations of finite period," *Annals of Mathematics* 39(1):127–164, 1938; or a textbook reference such as Bredon, *Introduction to Compact Transformation Groups*.
- **Reason:** Smith theory is discussed as a natural approach to Q7 that turns out to be vacuous for free actions. It is mentioned by name without citation.
- **Priority:** LOW — the result is mentioned only to be dismissed (vacuous for free actions). A citation is courteous but not load-bearing.

### 10. Serre spectral sequence
- **Location:** Line 1741 ("the Serre spectral sequence forces $H_k(M; \mathbb{Q}) \cong H_k(\Gamma; \mathbb{Q})$")
- **Implied source:** J.-P. Serre, "Homologie singulière des espaces fibrés. Applications," *Annals of Mathematics* 54(3):425–505, 1951; or any standard algebraic topology textbook.
- **Reason:** The Serre spectral sequence is a key step in the Q7 argument, converting rational acyclicity of $\tilde{M}$ into a homological statement about $\Gamma$.
- **Priority:** LOW — standard textbook material in algebraic topology.

### 11. Lovász Local Lemma
- **Location:** Line 676 ("the Lovász Local Lemma, refined matrix Freedman")
- **Implied source:** P. Erdős and L. Lovász, "Problems and results on 3-chromatic hypergraphs and some related questions," in *Infinite and Finite Sets*, Colloq. Math. Soc. János Bolyai 10, pp. 609–627, 1975.
- **Reason:** The Lovász Local Lemma is named as one of the "more refined probabilistic approaches" considered and rejected for removing the $d_{\max}$ dependence in Q6.
- **Priority:** LOW — mentioned as a failed approach, not used in the proof.

### 12. Demazure–Lusztig operators
- **Location:** Line 1387 ("The Demazure–Lusztig action on $\mathbb{C}[x_1, \ldots, x_n]$")
- **Implied sources:**
  - M. Demazure, "Désingularisation des variétés de Schubert généralisées," *Annales scientifiques de l'É.N.S.* 7(1):53–88, 1974.
  - G. Lusztig, "Affine Hecke algebras and their graded version," *Journal of the AMS* 2(3):599–635, 1989 (or *Introduction to Quantum Groups*, Birkhäuser, 1993).
- **Reason:** The Demazure–Lusztig action formula is the definition of the Hecke algebra action that generates the Q3 Markov kernel. The formula is written down explicitly but attributed only by name, without citation. The existing references [14, 15] (Knop–Sahi, Okounkov) treat the polynomial side (Jack/Macdonald polynomials), not the operator algebra side.
- **Priority:** HIGH — the Demazure–Lusztig operators are the constructive foundation of the Q3 Markov chain.

---

## Sources Considered and Excluded

The following were investigated but excluded (already cited, or too speculative):

- **Voiculescu free probability:** Already cited as [3].
- **Marcus–Spielman–Srivastava interlacing:** Already cited as [2].
- **Hartley–Schaffalitzky multiview geometry:** Already cited as [6].
- **Kolda–Bader tensor decomposition survey:** The manuscript uses ALS (line 1026) but only as a generic abbreviation ("ALS sweep"), not citing a specific source. Including Kolda–Bader would be speculative.
- **Kirillov model for GL(n):** Not explicitly mentioned in the text.
- **Arnold/Givental/Weinstein Lagrangian geometry:** Not explicitly attributed in the manuscript.
- **Quillen/May equivariant homotopy theory:** Not explicitly attributed; the HHR reference [7] suffices.

---

## Priority Summary

| Priority | Count | Sources |
|----------|-------|---------|
| HIGH     | 2     | #2 (Shintani–Casselman–Shalika), #12 (Demazure–Lusztig) |
| MEDIUM   | 4     | #1 (Cameron–Martin), #3 (Matessi), #4 (BSS sparsification), #5 (Regularity structures), #8 (Selberg lemma) |
| LOW      | 5     | #6 (Chevalley), #7 (eff. Nullstellensatz), #9 (Smith theory), #10 (Serre spectral seq.), #11 (Lovász Local Lemma) |

**Recommendation:** The two HIGH-priority sources (#2, #12) should be added to the bibliography.
The five MEDIUM-priority sources (#1, #3, #4, #5, #8) would strengthen the paper and
should be considered for inclusion. The five LOW-priority sources are standard textbook
material and can be omitted or cited via textbook references at the author's discretion.
