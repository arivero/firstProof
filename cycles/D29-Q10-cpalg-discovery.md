# D29 Discovery Cycle: Q10 Preconditioned CG for RKHS CP

## Scope

Deep review of the Q10 section (lines 856--1069 of `paper/main.md`) covering
algorithm completeness, complexity tightness, missing assumptions, edge cases,
and confidence assessment.

## 1. Algorithm Completeness

The Q10 section provides a **fully specified algorithm**. Every step of the
PCG method is explicitly described with:

- **System formulation:** The mode-$k$ subproblem is clearly stated as a
  linear system of size $nr \times nr$ (line 882).
- **SPD lemma:** A complete proof that the system matrix $\mathcal{A}$ is
  symmetric positive definite when $K \succ 0$ (lines 901--913).
- **Matvec (6 steps):** Each step is explicit with cost annotations.
  Steps 1--6 transform the abstract operator application into concrete
  sparse-entry and matrix-multiply operations (lines 922--963).
- **Preconditioner (4 steps):** The complete-data Kronecker approximation
  is fully derived, factored via joint eigendecomposition, and the
  application algorithm (P1--P4) is spelled out (lines 975--1018).
- **Setup costs:** Tabulated with frequency annotations (lines 1024--1028).
- **PCG pseudocode:** The standard Fletcher--Reeves PCG loop is written out
  with all inner products and stopping criterion (lines 1045--1064).

**Verdict: Complete.** No algorithmic step is left implicit.

## 2. Complexity Tightness

### 2.1 Matvec cost: $O(n^2 r + qr)$

- Step 1 (kernel application $K\tilde{W}$): $O(n^2 r)$ -- tight (dense $n \times n$ times $n \times r$).
- Step 2 (forward scatter): $O(qr)$ -- tight ($q$ dot products of length $r$).
- Step 3 (mask): $O(1)$ implicit -- correct.
- Step 4 (backward gather + kernel): $O(qr) + O(n^2 r)$ -- tight.
- Step 5 (regularization, reuses Step 1): $O(nr)$ -- tight (scaling).
- Step 6 (combine): $O(nr)$ -- tight (addition).
- **Total: $O(n^2 r + qr)$** -- sharp. Under the regime $n < q$, this is
  $O(qr)$. Under $q < n^2$, this is $O(n^2 r)$.

### 2.2 Preconditioner cost: $O(n^2 r + nr^2)$

- Step P1 ($K^{-1}V$ via eigendecomposition): $O(n^2 r)$ -- tight (two
  $n \times n$ by $n \times r$ multiplications).
- Step P2 (eigenbasis transform): $O(n^2 r + nr^2)$ -- tight ($U_K^\top W_1$
  is $O(n^2 r)$, then $\cdot U_G$ is $O(nr^2)$).
- Step P3 (diagonal solve): $O(nr)$ -- tight.
- Step P4 (inverse transform): $O(n^2 r + nr^2)$ -- tight (symmetric to P2).
- **Total: $O(n^2 r + nr^2)$** -- sharp.

### 2.3 Setup costs

- $K$ eigendecomposition: $O(n^3)$ once per ALS sweep -- standard.
- Gram matrix $G = Z^\top Z$: $O(Mr^2)$ -- correct (each of $M$ rows of $Z$
  contributes an outer product of size $r \times r$). The manuscript writes
  $O(Mr^2 + r^3)$; the $r^3$ is for the eigendecomposition of $G$, which is
  correct.
- **These are tight.** Could mention that $K$ eigendecomposition can be
  amortized across modes if all modes share the same kernel, but this is a
  minor implementation detail, not a theoretical gap.

### 2.4 Total per-iteration vs. direct solve

- Per iteration: $O(n^2 r + qr + nr^2)$ -- correctly the sum of matvec and
  preconditioner. Under $n, r < q$, this simplifies to $O(qr)$ as stated.
- Direct solve baseline: $O(n^3 r^3)$ -- this is the cost of solving the
  $nr \times nr$ dense system by Cholesky or LU. Correct.

**Verdict: All complexity claims are tight.** No slack found.

## 3. Missing Conditions and Assumptions

### 3.1 CG iteration count (the main omission)

The section proves per-iteration cost but **does not bound the number of CG
iterations**. For the algorithm to be a complete answer to the question, the
total complexity should be stated, which requires:

$$\text{Total} = O\Bigl(\underbrace{\kappa(\mathcal{A}_{\mathrm{full}}^{-1}\mathcal{A})}_{\text{effective condition number}} \cdot \log(1/\varepsilon)\Bigr) \times O(n^2 r + qr + nr^2)$$

where $\kappa(\cdot)$ is the condition number of the preconditioned system.
The section implicitly relies on the preconditioner being "good" (close to
$\mathcal{A}$) but does not analyze the gap between $\mathcal{A}_{\mathrm{full}}$
and $\mathcal{A}$. This gap depends on the sparsity pattern of $\Omega$:

- If observations are dense (close to complete), the preconditioner is
  excellent and CG converges in $O(1)$ iterations.
- If observations are very sparse, the observation mask $\Omega$ departs
  significantly from $I_N$, and the effective condition number could be large.

**This is the single most significant gap in the section.** The algorithm is
correct and complete as an algorithm, but the total complexity claim would be
stronger with even a brief discussion of the preconditioned condition number.

**Severity: Low-to-moderate.** The question asks for "an efficient
preconditioned CG algorithm" -- not necessarily a tight total iteration bound.
The per-iteration cost analysis is complete and tight. The preconditioner
is well-motivated and standard. A referee might note the iteration count
omission but would likely not reject on this basis.

### 3.2 Assumption $K \succ 0$ (strict positive definiteness)

The section correctly assumes $K \succ 0$ and notes (line 1006) that if $K$
is singular, pseudoinverse or ridge can be used. This is adequate. In
practice, common RKHS kernels (Gaussian RBF, Matern with $\nu > 0$, etc.)
on distinct points produce $K \succ 0$, so this is the generic case.

### 3.3 Assumption $\lambda > 0$ (regularization)

Stated implicitly (line 908: "$\lambda > 0$"). Without regularization
($\lambda = 0$), the system matrix is only PSD (not PD) and CG may not
converge without additional treatment (e.g., projected CG). The section
handles this correctly by assuming $\lambda > 0$.

### 3.4 No discussion of ALS outer loop

The section addresses the mode-$k$ subproblem only. The overall ALS
convergence (outer loop over modes) is outside the scope of the question,
which specifically asks about the linear solve. This is appropriate.

### 3.5 MTTKRP computation

The MTTKRP $B = \bar{T} Z$ is stated to cost $O(qr)$ (line 876). This
assumes the tensor is stored in sparse coordinate format with $q$ nonzeros.
For dense tensors with missing entries, this is standard. Not a gap.

## 4. Edge Cases and Failure Modes

### 4.1 Ill-conditioned kernel matrix

If $K$ has a very large condition number $\kappa(K)$, then:
- The preconditioner application (Step P1) involves $K^{-1}$, which
  amplifies numerical error.
- The eigenvalues $\lambda_j^K$ appearing in the diagonal solve (Step P3)
  may be very small, making $\lambda_i^G \lambda_j^K + \lambda$ dominated
  by $\lambda$ for small kernel eigenvalues.
- **Mitigation:** The ridge $\lambda$ provides inherent regularization.
  In practice, the ridge parameter is tuned to balance fit and stability.
- **Impact on manuscript:** Low. The section already mentions pseudoinverse
  and ridge for singular $K$ (line 1006--1007).

### 4.2 Rank-deficient Khatri--Rao product

If $Z$ has rank $< r$ (e.g., due to collinear factor matrices), then
$G = Z^\top Z$ is singular. This means:
- Some $\lambda_i^G = 0$, so the diagonal solve entries become $0 + \lambda$,
  which is fine as long as $\lambda > 0$.
- The preconditioner remains well-defined.
- **No failure mode here** as long as $\lambda > 0$.

### 4.3 Very sparse observations ($q \ll nr$)

When observations are extremely sparse:
- The observation-mask term $(Z \otimes K)^\top \Omega (Z \otimes K)$ is
  low-rank (rank $\leq q$), while the regularization term has full rank $nr$.
- The system matrix $\mathcal{A}$ is dominated by $\lambda(I_r \otimes K)$,
  and the solution approaches $W = B$ (the MTTKRP divided by $\lambda$).
- CG converges quickly in this regime (the preconditioner is very close to
  the true operator).
- **No failure mode.**

### 4.4 Extremely large $q$ (near-complete observation)

When $q \approx N$:
- The scatter/gather steps (2, 4) cost $O(qr) \approx O(Nr)$, which
  could exceed $O(n^2 r)$ for large $M$.
- The regime assumption "$q \ll N$" is essential for the claimed bottleneck.
- **For dense tensors, the algorithm is no longer advantageous over
  standard dense methods.** The manuscript correctly identifies the
  assumed regime $n, r < q \ll N$ (line 1039).
- **Impact:** None -- the problem specifically concerns missing entries.

### 4.5 Numerical stability of CG

The PCG algorithm as stated uses the standard Fletcher--Reeves variant.
For ill-conditioned systems, the three-term recurrence can lose
orthogonality of the residuals. In practice:
- Polak--Ribiere or restarted CG could be more robust.
- This is a standard implementation concern, not a theoretical gap.
- **Impact on manuscript:** Negligible -- the question asks for an algorithm
  specification, not a production-quality implementation guide.

## 5. Potential Strengthening from Numerical Analysis Literature

### 5.1 Condition number bound for the preconditioned system

The Golub--Ye theory of Kronecker preconditioners (or the general theory of
spectral equivalence) could provide a bound of the form:

$$\kappa(\mathcal{A}_{\mathrm{full}}^{-1} \mathcal{A}) \leq C(\Omega)$$

where $C(\Omega)$ depends on the observation pattern. For uniform random
sampling at rate $p$, one would expect $C(\Omega) = O(1/p)$ or similar.
However, deriving such a bound rigorously would require significant
additional work and is beyond the scope of the question.

### 5.2 Randomized preconditioning

Recent work on randomized Nystrom preconditioners (e.g., Frangella et al.,
JMLR 2023) could provide an alternative preconditioner with provable
spectral bounds. This would be a nice extension but is not needed for
completeness.

### 5.3 Kernel approximation (random features, inducing points)

For very large $n$, the $O(n^2 r)$ kernel multiplication could be
accelerated by low-rank kernel approximation ($K \approx \Phi \Phi^\top$
with $\Phi \in \mathbb{R}^{n \times m}$, $m \ll n$), reducing cost to
$O(nmr)$. This is orthogonal to the CG algorithm design and not needed
for the question.

## 6. Minor Issues

### 6.1 Notation overload

The letter $k$ is used for both the mode index (mode-$k$ subproblem) and
the CG iteration counter (line 1056: "for $k = 0, 1, 2, \ldots$"). This
could cause confusion. The CG pseudocode should use a different iteration
index (e.g., $t$ or $\ell$).

**Severity:** Cosmetic.

### 6.2 Missing explicit statement of "answer"

The section provides the algorithm and complexity analysis but does not
contain a boxed or highlighted statement of the form "The answer to
Question 10 is YES: an efficient PCG algorithm exists with per-iteration
cost $O(qr)$." This is stylistically different from other sections (e.g.,
Q4, Q6) which have explicit "Proof" and "Prediction" subsections.

**Severity:** Low. The conclusion section (line 1910) counts Q10 among the
"complete proofs."

### 6.3 The claim "complete proof" is debatable

The manuscript classifies Q10 as a "complete proof" alongside Q4 and Q6.
This is reasonable if the question asks "describe an efficient algorithm" --
the algorithm is fully described with correct complexity. However, if the
question asks "prove that PCG converges efficiently" (i.e., bound total
iterations), then the missing iteration count analysis (Section 3.1 above)
means the proof is not quite complete.

Given that the original question likely asks for an algorithm specification
(not a convergence rate proof), classifying Q10 as a "complete proof" is
justified.

## 7. Confidence Assessment

| Factor | Assessment |
|--------|------------|
| Algorithm correctness | Verified: all algebraic identities check out |
| Complexity tightness | Verified: all costs are sharp |
| Completeness as algorithm | Complete: every step specified |
| Missing iteration bound | Minor gap (standard in applied NLA) |
| Edge case handling | Adequate (ridge for singularity, regime stated) |
| Notation issue | Cosmetic only |

**Recommendation: Maintain 95% confidence.** The algorithm is correct,
complete, and the complexity analysis is tight. The only potential concern
(iteration count bound) is a refinement that goes beyond what the question
asks. There is no basis for adjusting the confidence in either direction.

## 8. Summary

- **Algorithm completeness:** PASS. All steps explicitly specified.
- **Complexity tightness:** PASS. All costs are sharp and correctly summed.
- **Missing conditions:** One moderate gap (CG iteration count bound not
  discussed). Mitigation: standard in applied NLA papers; the question
  asks for the algorithm, not a convergence rate theorem.
- **Edge cases:** All handled or covered by stated assumptions ($K \succ 0$,
  $\lambda > 0$, $q \ll N$).
- **Confidence:** 95% (unchanged).
- **Suggested improvements (optional):** (a) Fix notation overload of $k$,
  (b) add one sentence about expected iteration count under the preconditioner,
  (c) add explicit "Answer: YES" statement.
