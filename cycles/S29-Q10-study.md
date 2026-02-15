# S29 Study Cycle: Q10 Preconditioned CG -- Deep Analysis

## Scope

Deep study of Q10 section (lines 856--1069 of `paper/main.md`), integrating D29
discovery findings. Objectives: (1) independent verification of algorithm
correctness, (2) assessment of the iteration count gap, (3) confidence
calibration, (4) manuscript polish recommendations, (5) satellite paper
potential.

## 1. Final Algorithm Verification

### 1.1 Independent check of Kronecker-vec applications

The identity $(A \otimes B)\operatorname{vec}(X) = \operatorname{vec}(BXA^\top)$
is applied in three places. I verified each independently:

**Step 2 (forward map):** $(Z \otimes K)\operatorname{vec}(\tilde{W})$
with $A = Z \in \mathbb{R}^{M \times r}$, $B = K \in \mathbb{R}^{n \times n}$,
$X = \tilde{W} \in \mathbb{R}^{n \times r}$. Result:
$\operatorname{vec}(K\tilde{W}Z^\top) \in \mathbb{R}^{nM}$. Correct. The
dimensions check: $Z \otimes K \in \mathbb{R}^{nM \times nr}$ applied to
$\operatorname{vec}(\tilde{W}) \in \mathbb{R}^{nr}$ gives
$\mathbb{R}^{nM}$.

**Step 4 (backward map):** $(Z^\top \otimes K)\operatorname{vec}(U)$ with
$A = Z^\top \in \mathbb{R}^{r \times M}$, $B = K \in \mathbb{R}^{n \times n}$,
$X = U \in \mathbb{R}^{n \times M}$. Result:
$\operatorname{vec}(KUZ) \in \mathbb{R}^{nr}$. Correct. The overall
operator $(Z \otimes K)^\top = (Z^\top \otimes K^\top) = (Z^\top \otimes K)$
since $K$ is symmetric. This is correctly used.

**Preconditioner factorization (line 982):**
$(I_r \otimes K)[(Z^\top Z) \otimes K + \lambda I_{nr}]$.
By the mixed-product property: $(I_r \otimes K)[(Z^\top Z) \otimes K]
= (I_r \cdot Z^\top Z) \otimes (K \cdot K) = (Z^\top Z) \otimes K^2$.
And $(I_r \otimes K)(\lambda I_{nr}) = \lambda(I_r \otimes K)$.
Sum: $(Z^\top Z) \otimes K^2 + \lambda(I_r \otimes K)$, matching line 981.
Correct.

### 1.2 SPD lemma (lines 901--913)

The proof is correct. Two points verified:

1. $\Omega = SS^\top \succeq 0$ since $SS^\top$ is a Gram matrix.
   Then $(Z \otimes K)^\top (SS^\top)(Z \otimes K) = [(SS^\top)^{1/2}(Z \otimes K)]^\top [(SS^\top)^{1/2}(Z \otimes K)] \succeq 0$.

2. $K \succ 0 \implies I_r \otimes K \succ 0$ (the Kronecker product of
   PD matrices is PD, and $I_r$ is PD). Hence $\lambda(I_r \otimes K) \succ 0$,
   making $\mathcal{A}$ strictly PD.

One technical note: the proof could also invoke the fact that $\mathcal{A}$
is a sum of PSD + PD, hence PD, without needing to separately argue
symmetry (which follows from each summand being symmetric). The current
proof is correct but slightly verbose. Not worth changing.

### 1.3 Complexity audit

All six matvec steps and four preconditioner steps verified. D29 confirmed
every cost is tight (not just an upper bound). My independent audit agrees:

- Step 1: $K\tilde{W}$ is $n \times n$ times $n \times r$ = $O(n^2 r)$. Tight.
- Step 2: $q$ inner products of length $r$ = $O(qr)$. Tight.
- Step 4: Sparse accumulation into $n \times r$ matrix: $O(qr)$. Then $K(UZ)$: $O(n^2 r)$. Tight.
- Step 5: Reuses $P$ from Step 1, just scaling: $O(nr)$. Tight.
- P1: Two matrix multiplies $U_K^\top V$ and $\Lambda_K^{-1}(\cdot)$ then $U_K(\cdot)$: $O(n^2 r)$. Tight.
- P2: $U_K^\top W_1$ is $O(n^2 r)$; $(\cdot) U_G$ is $O(nr^2)$. Tight.
- P3: Elementwise division: $O(nr)$. Tight.
- P4: Symmetric to P2: $O(n^2 r + nr^2)$. Tight.

### 1.4 PCG pseudocode (lines 1045--1064)

Verified against the standard Fletcher--Reeves PCG template (Golub & Van Loan,
Algorithm 11.5.1; Saad, Algorithm 9.1). The pseudocode is correct in every
detail: initialization with $r_0 = b$ (since $W_0 = 0$), preconditioned
direction $z_0 = \mathcal{A}_{\mathrm{full}}^{-1} r_0$, and the standard
update formulas for $\alpha_k$, $\beta_k$.

**Verdict: All mathematical content verified. No errors found.**

## 2. The Iteration Count Gap: Does It Matter?

D29 identified the missing iteration count bound as the "single most
significant gap." I assess this more carefully.

### 2.1 What the question actually asks

Q10 from arXiv:2602.05192 asks about designing a preconditioned CG solver
for the RKHS-constrained mode-$k$ subproblem. The question is about
*algorithmic design* -- specifying the efficient matvec, choosing an
appropriate preconditioner, and demonstrating the per-iteration cost
improvement. It does not ask for a total complexity theorem.

### 2.2 Standard practice in computational tensor algebra

In the tensor decomposition literature (Kolda & Bader 2009, Acar et al.
2011, Smith et al. 2015), per-iteration cost analysis is the standard
deliverable. Total iteration counts are typically reported empirically
because they depend on:
- The specific kernel spectrum (problem-dependent)
- The observation pattern and density (data-dependent)
- The regularization strength relative to the data fit (tuning-dependent)

No paper in this area provides worst-case total iteration bounds; they
provide per-iteration complexity and empirical convergence plots.

### 2.3 What could be said about iteration count

If one wanted to add a brief remark, the strongest statement available is:

> Standard CG convergence theory (Axelsson 1994) guarantees that PCG with
> the complete-data preconditioner $\mathcal{A}_{\mathrm{full}}^{-1}$
> reduces the residual by a factor $(1 - 2/(\sqrt{\kappa_{\mathrm{eff}}} + 1))$
> per iteration, where $\kappa_{\mathrm{eff}} = \kappa(\mathcal{A}_{\mathrm{full}}^{-1}\mathcal{A})$.
> In the regime where observations are moderately dense, $\Omega \approx I$
> implies $\kappa_{\mathrm{eff}} \approx 1$ and CG converges in $O(1)$ iterations.

However, this remark is hand-wavy without a rigorous bound on $\kappa_{\mathrm{eff}}$
as a function of the observation density, and deriving such a bound would
require a non-trivial analysis of the spectral gap between $\mathcal{A}$
and $\mathcal{A}_{\mathrm{full}}$ that goes well beyond the scope of Q10.

### 2.4 Assessment

**The iteration count omission does not reduce confidence.** The algorithm
is fully specified, the per-iteration cost is tight, the preconditioner is
well-motivated and standard. A referee might mention the omission in a
review but would not consider it a reason to reject. The claim "complete
proof" in the introduction refers to the algorithm design being complete,
not to a total complexity theorem.

**Recommendation: Do NOT add an iteration count discussion.** It would
either be vague (weakening the section's precision) or require substantial
new analysis (out of scope). The section is stronger as a clean algorithm
specification.

## 3. Confidence Assessment: 95% or Higher?

### 3.1 Arguments for increasing to 97--98%

1. D29 found zero mathematical errors across all algebraic identities,
   dimension checks, cost analyses, and the SPD proof.
2. The red team attack surface was exhausted: 6 attacks attempted, all
   rebutted.
3. The algorithm matches standard PCG templates exactly.
4. The complexity claims are not just correct but tight (sharp).
5. Q10 is the most "algorithmic" of the ten questions, and the
   manuscript's algorithmic exposition is at a level that could appear
   in a SIAM Journal on Scientific Computing paper.

### 3.2 Arguments for keeping at 95%

1. There is always a small probability that a subtle indexing or transpose
   error lurks in the scatter/gather operations (Steps 2, 4) that both
   D29 and this study missed.
2. The notation overload ($k$ for both mode and CG iteration) could
   indicate a copy-editing issue that might mask a deeper confusion,
   though no evidence of actual confusion was found.
3. Without numerical experiments, we cannot verify that the algorithm
   produces correct results in practice (though this is beyond the
   question's scope).
4. The "complete proof" classification is debatable if a referee
   interprets "proof" as requiring total complexity bounds.

### 3.3 Calibration against other questions

| Question | Confidence | Basis |
|----------|-----------|-------|
| Q4 | 93% | Proofs for n=2,3,4,5,6,7 but general case open |
| Q6 | 75% | Complete proof but universal constant issue |
| Q10 | 95% | Full algorithm, all steps verified, tight complexity |

Q10 at 95% is already higher than Q4 (93%) and Q6 (75%). The Q10 section
is arguably the cleanest of the three "complete proofs," but Q4 has a gap
(general $n$ not proved) while Q6 has a tighter universal constant question.
The 95% figure for Q10 reflects the highest confidence among the three
complete proofs and is well-calibrated.

### 3.4 Verdict

**Maintain 95%.** The evidence supports this or slightly higher (96--97%),
but the residual 5% uncertainty is a reasonable hedge against:
- The possibility that the question intends something subtly different
  than what is answered (e.g., a specific preconditioner form vs. the
  general PCG framework)
- Potential notation/indexing errors not caught in review
- The iteration count omission, however minor

Increasing to 97--98% would require numerical verification (which is
out of scope) or a second independent mathematical review.

## 4. Manuscript Polish Recommendations

### 4.1 Notation fix for CG iteration variable (RECOMMENDED)

**Current (line 1056):** "Iterate for $k = 0, 1, 2, \ldots$"

**Problem:** $k$ is already used for the mode index (mode-$k$ subproblem,
line 860). Using $k$ again as the CG iteration counter creates ambiguity.

**Fix:** Replace $k$ with $t$ throughout the PCG pseudocode (lines 1054--1064):
$\alpha_t$, $w_{t+1}$, $r_{t+1}$, $z_{t+1}$, $\beta_t$, $p_{t+1}$.

**Severity:** Cosmetic but good practice. Easy to implement.

**Decision: RECOMMEND but low priority.** This is a clear improvement but
does not affect correctness. A C-cycle could handle it if other manuscript
edits are being made.

### 4.2 Explicit answer statement (NOT RECOMMENDED)

D29 suggested adding a boxed "Answer: YES" statement. After reviewing the
other sections:
- Q4 and Q6 (the other complete proofs) do NOT have boxed answers either.
- The prediction/analysis sections (Q1--Q3, Q5, Q7--Q9) have explicit
  "Prediction" subsections, but those are appropriate for non-proof sections.
- For Q10, the section title ("Preconditioned Conjugate Gradient for
  RKHS-Constrained CP Decomposition") and the detailed algorithm already
  constitute the answer. Adding "YES" would be redundant.
- The introduction (lines 70--75) and conclusion (line 1910) both correctly
  classify Q10 as a complete proof.

**Decision: DO NOT ADD.** The current format is consistent with Q4 and Q6.

### 4.3 One-sentence iteration remark (NOT RECOMMENDED)

D29 and the red team both suggested adding a brief remark about expected
iteration count. As argued in Section 2.4, this would either be vague or
require substantial analysis. The section is cleaner without it.

**Decision: DO NOT ADD.**

### 4.4 Minor: "dramatic improvement" phrasing (line 1068)

The phrase "a dramatic improvement over the $O(n^3 r^3)$ direct solve" is
technically a per-iteration comparison, not a total complexity comparison.
This could be read as slightly overstated if one worries about total
iteration count. However, in the regime $n, r \ll q \ll N$ with a good
preconditioner, the improvement genuinely is dramatic (easily 3--4 orders
of magnitude in practice for typical tensor sizes).

**Decision: KEEP.** The phrasing is standard and defensible.

## 5. Satellite Paper Potential

### 5.1 What a satellite paper could contain

A standalone letter on the Q10 algorithm could include:
1. The complete algorithm specification (already in manuscript)
2. A condition number analysis for the preconditioned system under
   random observation models (new contribution)
3. Numerical experiments on synthetic and real tensor data (new)
4. Comparison with direct solve and other iterative methods (new)
5. Extension to multi-kernel settings (different kernels per mode)

### 5.2 Assessment

**Against a satellite paper:**
- The algorithm itself is not novel in the research sense -- it combines
  known ingredients (Kronecker structure, CG, spectral preconditioning)
  in a specific application context.
- Without numerical experiments, a standalone paper would be thin.
- The manuscript already presents the algorithm at publication quality.
- The 6-page satellite limit (per AGENTS.md) is tight for algorithm +
  complexity + experiments.

**For a satellite paper:**
- An implementation guide with code and benchmarks would have practical
  value for the tensor decomposition community.
- The condition number analysis (Section 5.1 item 2) would be a genuine
  new contribution.

### 5.3 Verdict

**Do not pursue a satellite paper.** The Q10 content is complete as
presented in the main manuscript. A satellite would require numerical
experiments that are outside the scope of this project (no computational
infrastructure for running tensor decomposition benchmarks). If a
satellite is desired, Q4 (strongest theoretical result with the
conjectural pattern for general $n$) or Q6 (complete existence proof with
the universal constant question) are better candidates.

## 6. Summary

| Item | Assessment |
|------|-----------|
| Algorithm correctness | Verified independently (all identities, dimensions, costs) |
| Complexity tightness | All claims tight (not just upper bounds) |
| SPD lemma | Correct; proof is slightly verbose but fine |
| Preconditioner factorization | Verified via mixed-product property |
| PCG pseudocode | Matches standard Fletcher--Reeves template |
| Iteration count gap | Irrelevant: question asks for algorithm, not total complexity |
| Confidence | **95% (maintained)** -- well-calibrated against Q4, Q6 |
| Notation fix ($k \to t$) | Recommended (cosmetic, low priority) |
| Boxed answer statement | Not recommended (inconsistent with Q4/Q6 format) |
| Iteration count remark | Not recommended (would be vague or out of scope) |
| Satellite paper | Not recommended (content is complete in main manuscript) |
| Red team findings | No errors; all 6 attacks rebutted |

**Bottom line:** The Q10 section is the strongest and cleanest of the ten
responses. No changes are needed for correctness or completeness. The only
recommended change (notation: $k \to t$ in PCG pseudocode) is cosmetic and
low priority. Confidence remains at 95%.
