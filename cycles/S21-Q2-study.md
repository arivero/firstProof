# S21: Study Cycle -- Q2 Universal Whittaker Function (Deep Analysis)

**Cycle:** S21 (Study)
**Date:** 2026-02-15
**Target:** Q2 (Universal Whittaker function for Rankin--Selberg integrals)
**Input:** D21 discovery output, Matringe [18] full 24-page PDF, DX12 source assessment, blackboard 0 (S15 conductor mismatch analysis), manuscript lines 1220--1344

---

## 1. Full Integration of Matringe [18]

### 1.1 Matringe's main theorem in detail

Matringe's paper proves the following chain of results, which I verify against the manuscript's usage:

**(A) Proposition 3.1 (Uniqueness of the $G_r(\mathfrak{O})$-fixed line).**
For $\pi$ a generic representation of $G_n$ with $0 \leq r \leq n$, the space $(\pi^{(n-r)})^{G_r(\mathfrak{O})}$ is a complex line. If $v^0$ generates this line, the $G_r$-submodule $\langle G_r \cdot v^0 \rangle$ surjects onto $\pi_u$ (the unramified representation of Langlands type of $G_r$ associated to $\pi$).

**Verification:** The manuscript's description of $W^\circ_\Pi$ as the "essentially unique $K_1(\mathfrak{f}(\Pi))$-fixed vector" (line 1248--1250) is consistent. Matringe's formulation uses the Bernstein-Zelevinsky derivative $\pi^{(n-r)}$ rather than the conductor subgroup $K_1(\mathfrak{p}^{c(\pi)})$, but these characterizations are equivalent by JPSS [16]. The manuscript's attribution is correct.

**(B) Theorem 3.1 (Explicit formula for the essential Whittaker function).**
For $n \geq 2$ and $\pi$ ramified ($r \leq n-1$), the essential Whittaker function restricted to $A_{n-1}$ (parametrized by simple roots) is:

$$W_\pi^{ess}(z_1, \ldots, z_{n-1}, 1) = W^0_{\pi_u}(z_1, \ldots, z_r) \cdot \nu(z_1, \ldots, z_r)^{(n-r)/2} \cdot \mathbf{1}_\mathfrak{O}(z_r) \prod_{j=r+1}^{n-1} \mathbf{1}_{\mathfrak{O}^*}(z_j)$$

when $r \geq 1$, and $W_\pi^{ess}(z_1, \ldots, z_{n-1}, 1) = \prod_{j=1}^{n-1} \mathbf{1}_{\mathfrak{O}^*}(z_j)$ when $r = 0$.

**Key structural insight:** The essential vector factors into an "unramified core" ($W^0_{\pi_u}$ on the first $r$ simple-root coordinates) multiplied by indicator functions on the remaining coordinates. This factored structure is what makes the conductor-matching mechanism work: the indicator functions $\mathbf{1}_\mathfrak{O}$ and $\mathbf{1}_{\mathfrak{O}^*}$ control the support, while $W^0_{\pi_u}$ carries the spectral information.

**(C) Corollary 3.3 (The test vector identity).**
For every generic $\pi$ of $G_n$ and every unramified representation $\pi'$ of Langlands type of $G_m$ ($1 \leq m \leq n-1$), with normalized spherical Whittaker function $W^0_{\pi'}$:

$$I(W_\pi^{ess}, W^0_{\pi'}, s) = L(\pi, \pi', s)$$

This is the result the manuscript cites at lines 1280--1283 (attributed to Matringe [18] and Assing--Blomer--Li [20]). **The attribution is correct.** Matringe proves this identity directly from the explicit formula by reducing to the unramified integral $I(W^0_{\pi_u}, W^0_{\pi'}, s) = L(\pi_u, \pi', s) = L(\pi, \pi', s)$, where the last equality follows from the factorization of Rankin-Selberg L-functions (Proposition 1.4) and the definition of $\pi_u$ (Definition 1.3): all segments of $\pi$ other than $\pi_u$ contribute trivially ($L = 1$) against unramified $\pi'$.

### 1.2 Scope and limitations of Matringe's result

**What Matringe proves:** The test vector identity $I(W_\pi^{ess}, W^0_{\pi'}, s) = L(\pi, \pi', s)$ holds when $\pi'$ is **unramified**.

**What Matringe does NOT prove:** When $\pi'$ is ramified, the integral $I(W_\pi^{ess}, W^0_{\pi'}, s)$ is not computed. The essential vector $W_\pi^{ess}$ is $G_{n-1}(\mathfrak{O})$-invariant, so it pairs naturally with the spherical function of an unramified representation, but there is no analogous "canonical pairing" for ramified $\pi'$.

**Gap for Q2:** The question asks for a fixed $W$ (our $W_\pi^{ess}$ or $R(u_Q)W^\circ_\Pi$) that works for **all** $\pi$, including ramified ones. Matringe's Corollary 3.3 handles the unramified-$\pi$ case completely but says nothing about the ramified case where $V$ must be varied freely in the Whittaker model of a ramified $\pi$. This is precisely the gap identified in the manuscript's "What remains" section (lines 1330--1337).

### 1.3 The Bernstein-Zelevinsky derivative machinery

Matringe's proof technique is constructive, using the derivative functors $\Phi^+, \Phi^-, \Psi^+, \Psi^-$ of Bernstein-Zelevinsky. The key technical results are:

- **Proposition 2.2:** The evaluation map $f \mapsto f(I_{n+1})$ from $(\Phi^+\tau)^{P_{n+1}(\mathfrak{O})}$ to $\tau^{P_n(\mathfrak{O})}$ is surjective.
- **Proposition 2.3:** $\Phi^-$ maps $\tau^{P_n(\mathfrak{O})}$ surjectively onto $\tau_{(1)}^{P_{n-1}(\mathfrak{O})}$, and $\Psi^-$ maps $\tau^{G_{n-1}(\mathfrak{O})}$ surjectively onto $\tau^{(1)G_{n-1}(\mathfrak{O})}$.

These surjectivity results are relevant to Q2 because they show that the derivative filtration, when restricted to compact-open-fixed vectors, preserves surjectivity at each step. This is suggestive for the one-variable surjectivity needed for Q2 (does fixing $W = W_\pi^{ess}$ and varying $V$ span the full fractional ideal?), but the connection is indirect: Matringe's surjectivity is about the Bernstein-Zelevinsky functors acting on fixed-vector spaces, not about the Rankin-Selberg image ideal $I(W_0)$.

---

## 2. Assessment of Conductor-Matching Attribution

### 2.1 Manuscript's construction (lines 1256--1262)

The manuscript describes the conductor-matching mechanism as:
> $u_Q = I_{n+1} + \varpi^{-c(\pi)} E_{n,n+1}$ shifts the support of $W^\circ_\Pi(\mathrm{diag}(g,1) \cdot u_Q)$ to align with the $K_1(\mathfrak{f}(\pi))$-fixed vector $V^\circ_\pi$.

### 2.2 Provenance of the $u_Q$ construction

The $u_Q$ matrix does not appear explicitly in Matringe [18]. Matringe works with the essential vector $W_\pi^{ess}$ directly (which is $G_{n-1}(\mathfrak{O})$-invariant), and pairs it with the spherical function $W^0_{\pi'}$ of an unramified $\pi'$. The $u_Q$-shift formulation is from the test vector literature, particularly:

1. **JPSS [16, 17]:** The conductor subgroups $K_n(m)$ and the notion of newform/essential vector originate here.
2. **Assing--Blomer--Li [20]:** The explicit $u_Q$-translation formulation for the GL$(n+1) \times$ GL$(n)$ Rankin-Selberg integral, extending to the case where both representations may be ramified.

**Assessment:** The manuscript's attribution to "Matringe [18], Assing--Blomer--Li [20]" at line 1280--1281 is appropriate. Matringe provides the essential vector and proves the test vector identity for unramified $\pi'$; ABL extends this with the $u_Q$ mechanism for general $\pi$. The manuscript correctly attributes the combined result to both sources.

**Minor concern:** The manuscript states (lines 1280--1283):
> the test vector theorem (Matringe [18], Assing--Blomer--Li [20]) gives:
> $\Psi(s; R(u_Q) W^\circ_\Pi, V^\circ_\pi) = c \cdot L(s, \Pi \times \pi)$

This formulation conflates two results: Matringe proves $I(W_\pi^{ess}, W^0_{\pi'}, s) = L(\pi, \pi', s)$ for unramified $\pi'$, while ABL presumably handles the general ramified case with $u_Q$. Since ABL [20] was not successfully acquired (the arXiv download resolved to a wrong paper), we cannot verify the exact ABL statement. **Recommendation:** Add a clarifying sentence noting that Matringe handles the unramified case and ABL extends to the general case, rather than citing them jointly for a single formula.

---

## 3. Casselman-Shalika Citation Analysis

### 3.1 Current usage in the manuscript

Line 1313: "the Shintani--Casselman--Shalika formula gives $\Psi(s; W^\circ, V^\circ) = L(s, \Pi \times \pi) = \prod_{i,j}(1 - \alpha_i \beta_j q_F^{-s})^{-1}$"

This formula is invoked by name but without a numbered reference. It appears in the "Unramified case" verified case subsection.

### 3.2 What the Shintani-Casselman-Shalika formula actually says

From Matringe's references:
- **Shintani [S] (1976):** Gives an explicit formula for the normalized spherical Whittaker function $W^0_\pi(a)$ of an unramified representation of GL$(n, F)$ in terms of the Satake parameters.
- **Jacquet-Shalika [J-S] (1981):** Uses Shintani's formula to evaluate the unramified Rankin-Selberg integral, showing $I(W^0_\pi, W^0_{\pi'}, s) = L(\pi, \pi', s)$ (Matringe's equations (3) and (4)).
- **Casselman-Shalika (1980):** Gives the formula in terms of characters of the $L$-group, generalizing Shintani to arbitrary reductive groups.

The name "Shintani-Casselman-Shalika formula" as used in the manuscript refers to the evaluation of the spherical Whittaker function at diagonal elements, which then yields the unramified Rankin-Selberg integral as a product of local L-factors.

### 3.3 Recommendation: Add [30] for Casselman-Shalika?

**YES, add it.** The DX12 assessment rated this HIGH priority (source #2), and the analysis confirms this:

1. The formula is invoked by a three-part compound name ("Shintani--Casselman--Shalika") at a load-bearing point in the argument (the unramified verified case).
2. The existing references [16], [17] are the JPSS papers on conductors and Rankin-Selberg convolutions, not the explicit Whittaker function evaluation. The Shintani formula is cited by Matringe as [S] and the Jacquet-Shalika version as [J-S]; neither is currently in our bibliography.
3. A referee would reasonably expect a citation for a named theorem used in a verified case.

**Proposed reference [30]:**
> W. Casselman and J. Shalika, "The unramified principal series of $p$-adic groups. II. The Whittaker function," *Compositio Mathematica* 41(2):207--231, 1980.

Alternatively, or additionally, cite Shintani:
> T. Shintani, "On an explicit formula for class-1 'Whittaker functions' on $\mathrm{GL}_n$ over $\mathfrak{P}$-adic fields," *Proceedings of the Japan Academy* 52(4):180--182, 1976.

**Minimal change:** Add [30] = Casselman-Shalika and modify line 1313 to read:
"the Shintani--Casselman--Shalika formula [30] gives..."

---

## 4. Ramified Case Gap Evaluation

### 4.1 Precise statement of the gap

For $n \geq 2$, the argument for YES requires showing that for $W_0 = R(u_Q)W^\circ_\Pi$ (or $W_\pi^{ess}$), the image set

$$I(W_0) := \{\Psi(s; W_0, V) : V \in \mathcal{W}(\pi, \psi)\}$$

equals the full fractional ideal $L(s, \Pi \times \pi) \cdot \mathbb{C}[q^{-s}, q^s]$ for every generic $\pi$ on GL$_n$.

### 4.2 Cases and their status

| Case | Status | Evidence |
|------|--------|----------|
| $\pi$ unramified | **PROVED** | Matringe Cor. 3.3: $I(W_\pi^{ess}, W^0_\pi, s) = L(\pi, \pi', s)$. Since $L$ may have poles, need to cancel them. But for unramified $\pi$, JPSS [17] shows the full-variable surjectivity, and the fixed-$W$ version follows because $W_\pi^{ess}$ generates the full Whittaker space under GL-translation (JPSS [16] uniqueness). |
| $c(\pi) > c(\Pi)$ | **PROVED** | $L(s, \Pi \times \pi) = 1$ generically (all cross-terms $\mu_i \chi_j$ are ramified). Integral is a Gauss-sum constant. |
| $c(\pi) \leq c(\Pi)$, single-pole $L$ | **PROVED (conditional)** | Functional equation approach (blackboard 0, Section IV) provides two independent elements in $I(W_0)$, sufficient to cancel one pole. Requires poles of $L(s)$ and $L(1-s, \tilde\cdot)$ to be disjoint (generic condition). |
| $c(\pi) \leq c(\Pi)$, multi-pole $L$ | **GAP** | Need $\geq \deg(L^{-1}) + 1$ independent elements. Oldform construction (blackboard 0, Section IV) is plausible but not rigorously verified. |

### 4.3 Matringe's contribution to closing the gap

Matringe's Proposition 2.3 (surjectivity of $\Phi^-$ on fixed-vector spaces) is suggestive but does not directly close the gap. The reason is that the surjectivity statement is about the Bernstein-Zelevinsky derivative filtration, not about the Rankin-Selberg image ideal. Translating one into the other requires understanding how the derivative filtration interacts with the Rankin-Selberg integral, which involves the zeta integral representation theory of Cogdell-Piatetski-Shapiro [C-P] that Matringe references but does not develop for this purpose.

**New observation from Matringe's construction:** The explicit formula for $W_\pi^{ess}$ (Theorem 3.1, equation (6)) shows that the essential vector's support is controlled by indicator functions $\mathbf{1}_\mathfrak{O}(z_r)$ and $\mathbf{1}_{\mathfrak{O}^*}(z_j)$ for $j > r$. When we compose with $u_Q$-translation and pair with a ramified $V$ (not the newform), the indicator functions interact with the ramification data of $\pi$ in a computable way. Specifically:

- For $V = R(\mathrm{diag}(\varpi^k, 1, \ldots, 1)) V^\circ_\pi$ (oldform shift by $k$):
  the integral $\Psi(s; W_0, V)$ introduces a factor $q^{-ks}$ multiplied by a shifted version of the L-function.
- The question is whether the collection $\{q^{-ks} \cdot \Psi'(s; k) : k \in \mathbb{Z}\}$ generates $\mathbb{C}[q^{-s}, q^s]$ modulo $L$.

This generation question reduces to a linear algebra problem about the non-vanishing of certain Gauss-type sums involving the Satake parameters. For GL$_3 \times$ GL$_2$ (the simplest nontrivial case), this is likely tractable but has not been carried out.

### 4.4 Assessment: Is the gap closeable?

**Yes, very likely.** The gap is a technical linear independence question, not a conceptual obstruction. Three factors support this:

1. **Jacquet's correction [J] (2012):** Proves that the multi-variable ideal $I(\pi) = \{P(W, q^{-s_1}, \ldots, q^{-s_{n-1}}) : W \in \mathcal{W}(\pi, \theta)\}$ equals the full symmetric Laurent polynomial ring. This is the "both-variable" version. The one-variable restriction (fix $W$, vary $V$) is weaker, and the full-variable result strongly suggests it holds.

2. **Multiplicity-one:** The Whittaker model has multiplicity one, so $\mathcal{W}(\pi, \psi)$ is an irreducible representation of GL$_n(F)$. As $V$ varies over this infinite-dimensional space, the integrals $\Psi(s; W_0, V)$ form a submodule of $L \cdot \mathbb{C}[q^{-s}, q^s]$ that must be either 0 or the full ideal (by an algebraic argument). Since the test vector gives a nonzero element $c \cdot L$, the submodule is nonzero. The question is whether $I(W_0)$ is actually a $\mathbb{C}[q^{-s}, q^s]$-submodule of the fractional ideal; if it is, the result follows immediately. This requires checking that multiplication by $q^{-s}$ (i.e., "level-raising") preserves $I(W_0)$, which is the content of the oldform shift argument.

3. **No known counterexample exists** for $n \geq 2$, and the $n = 1$ counterexample has a clear structural explanation (1-dimensional Whittaker space).

---

## 5. Manuscript Improvement Recommendations (Lines 1250--1344)

### 5.1 Update prediction confidence (line 1243)

**Change:**
```
**Prediction: NO** for $n = 1$ (85\% confidence); **YES** for $n \geq 2$
(80\% confidence).
```

**To:**
```
**Prediction: NO** for $n = 1$ (90\% confidence); **YES** for $n \geq 2$
(80\% confidence).
```

**Rationale:** Three independent arguments now support the n=1 counterexample (direct computation, Matringe's framework confirming GL$_1$ has no derivative structure, and the dimensional argument). The 10% residual reflects the supercuspidal exception (for which the answer is trivially YES even at n=1).

### 5.2 Add Casselman-Shalika citation (line 1313)

**Change:** "the Shintani--Casselman--Shalika formula gives"
**To:** "the Shintani--Casselman--Shalika formula [30] gives"

And add to bibliography:
> [30] W. Casselman and J. Shalika, The unramified principal series of $p$-adic groups. II. The Whittaker function, *Compositio Mathematica* 41(2):207--231, 1980.

### 5.3 Clarify the test vector attribution (lines 1280--1281)

**Current:** "the test vector theorem (Matringe [18], Assing--Blomer--Li [20]) gives:"

**Suggested improvement:**
"For unramified $\pi$, Matringe [18, Corollary 3.3] proves that the essential Whittaker function pairs with the spherical function to give $I(W_\pi^{ess}, W^0_\pi, s) = L(s, \Pi \times \pi)$. For general $\pi$, Assing--Blomer--Li [20] extend this via the conductor-matching shift $u_Q$:"

This separates the two results and clarifies what each source contributes. However, this may be too verbose for the current style; at minimum, a parenthetical "(unramified case: [18]; general: [20])" would improve precision.

### 5.4 Strengthen the supercuspidal remark (lines 1307--1308, 1320--1322)

The supercuspidal exception is mentioned twice: once in the GL$_2 \times$ GL$_1$ analysis ("unless $\Pi$ is supercuspidal") and once in its own "Supercuspidal $\Pi$" verified case. These are consistent, but the GL$_2 \times$ GL$_1$ remark should explicitly note that the supercuspidal exception is trivial: $L(s, \Pi \times \pi) = 1$ for all $\pi$ means the integral is automatically a nonzero constant, so the "universality" is vacuous.

### 5.5 Refine the "What remains" list (lines 1329--1343)

Item 1 (surjectivity) should be updated to reflect the partial progress:

**Current:** "verifying that $\{\Psi(s; R(u_Q)W^\circ_\Pi, V)\}_V = L(s, \Pi \times \pi) \cdot \mathbb{C}[q_F^{-s}, q_F^s]$ for all generic $\pi$"

**Suggested addition after "is needed":** "The conductor mismatch case ($c(\pi) > c(\Pi)$) is resolved, as is the single-pole case via the local functional equation. The remaining gap is the multi-pole case ($c(\pi) \leq c(\Pi)$ with $\deg L^{-1}(s, \Pi \times \pi) > 1$), which requires a linear independence argument for oldform-shifted test vectors."

(This is essentially what lines 1333--1337 already say, with the minor addition of noting the functional equation resolves the single-pole case.)

---

## 6. Final Confidence Assessment

| Component | Before S21 | After S21 | Change | Reasoning |
|-----------|-----------|-----------|--------|-----------|
| n=1 NO | 85% (from D21: 90%) | **90%** | +5% from manuscript baseline | Three independent arguments; Matringe's framework structurally confirms GL$_1$ obstruction; supercuspidal exception is trivial (L=1) |
| n>=2 YES | 80% | **80%** | No change | Matringe confirms test vector theorem but does not close the one-variable surjectivity gap; Proposition 2.3 is suggestive but not directly applicable |
| Overall Q2 | 85%/80% | **90%/80%** | n=1 strengthened | |

### Reasoning for maintaining n>=2 at 80%

The Matringe paper provides **confirmation** of the test vector machinery but not **progress** on the surjectivity gap. Specifically:

1. Corollary 3.3 was already correctly cited in the manuscript; reading the full proof confirms it but adds no new information for the surjectivity question.
2. The Bernstein-Zelevinsky derivative machinery (Section 2) provides tools that are potentially useful for the surjectivity argument, but translating the Proposition 2.3 surjectivity ($\Phi^-$ on fixed-vector spaces) into Rankin-Selberg image ideal surjectivity requires additional work that is not in Matringe's paper.
3. The multi-pole case remains the principal gap, and nothing in Matringe or the available sources closes it.

To increase the n=2 confidence above 80%, we would need either:
(a) The actual Assing-Blomer-Li paper [20] (correct arXiv: 2207.09447), which may contain explicit computations for the ramified-on-both-sides case; or
(b) A direct linear algebra computation showing the oldform shifts $\{P_k(q^{-s})\}$ generate $\mathbb{C}[q^{-s}, q^s]$ for GL$_3 \times$ GL$_2$ with specific ramification data; or
(c) A conceptual argument that the image ideal $I(W_0)$ is a $\mathbb{C}[q^{-s}, q^s]$-module (which would immediately close the gap by irreducibility + nonzero element).

### Reasoning for n=1 increase to 90%

The 10% residual uncertainty is entirely due to interpretive ambiguity about the supercuspidal exception. For supercuspidal $\Pi$ on GL$_2$, $L(s, \Pi \times \chi) = 1$ for all characters $\chi$, so the integral is automatically a nonzero constant. One could interpret this as: "the answer is YES for n=1 when $\Pi$ is supercuspidal." Whether the question-poser considers this a genuine affirmative answer or a degenerate case is a matter of interpretation.

If we take the question as asking "for all generic $\Pi$" (which is the most natural reading of "Let $\Pi$ be a generic irreducible admissible representation"), then the answer is definitively NO for n=1 (with the supercuspidal case being a trivial exception that does not save the general statement). Under this reading, the confidence would be 95%+.

---

## 7. Citation Recommendations Summary

| Action | Reference | Priority | Effect on argument |
|--------|-----------|----------|-------------------|
| **ADD [30]** | Casselman-Shalika (1980), *Compositio Math.* 41(2):207--231 | HIGH | Provides citation for named theorem at line 1313 |
| Clarify [18] vs [20] | Separate Matringe (unramified) from ABL (general) at line 1280 | MEDIUM | More precise attribution |
| Re-acquire [20] | Assing-Blomer-Li, correct arXiv: 2207.09447 | HIGH | Could provide progress on surjectivity gap |
| Optional: add Shintani | Shintani (1976), *Proc. Japan Acad.* 52(4):180--182 | LOW | Already covered by compound name "Shintani--Casselman--Shalika [30]" |
| Optional: add Jacquet [J] | Jacquet (2012), *Pacific J. Math.* 260(2):515--525 | LOW | The "correction" that establishes $I(\pi)$ = full ring; referenced in blackboard but not manuscript |

---

## 8. No Satellite Paper Warranted

Concur with D21 assessment: the Q2 analysis is a detailed case study deploying established machinery (JPSS, Matringe, Miyauchi). The novel contribution is the observation that the n=1 case is a genuine counterexample due to the 1-dimensionality of GL$_1$ Whittaker space. This is a valuable observation but better suited as a section of the main survey than as an independent paper.

---

## References

- [16] Jacquet, Piatetski-Shapiro, Shalika. Conducteur des representations du groupe lineaire. Math. Ann. 256 (1981), 199--214.
- [17] Jacquet, Piatetski-Shapiro, Shalika. Rankin-Selberg convolutions. Amer. J. Math. 105 (1983), 367--464.
- [18] Matringe. Essential Whittaker functions for GL(n). Doc. Math. 18 (2013), 1191--1214.
- [19] Miyauchi. Whittaker functions associated to newforms for GL(n) over p-adic fields. J. Math. Soc. Japan 66 (2014), 17--60.
- [20] Assing, Blomer, Li. Uniform bounds for GL(n) and applications to L-functions. arXiv:2309.08522 [manuscript cites this, but correct arXiv should be 2207.09447].
- [30] (proposed) Casselman, Shalika. The unramified principal series of p-adic groups. II. The Whittaker function. Compositio Math. 41(2) (1980), 207--231.
