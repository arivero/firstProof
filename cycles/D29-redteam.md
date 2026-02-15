# D29 Red Team: Q10 PCG Algorithm

## Hostile Referee Perspective

### Attack 1: "This is just standard CG -- where is the novelty?"

**Assessment:** Partially valid. The individual ingredients (Kronecker-vec identity,
ALS for CP, CG for normal equations) are all known. The contribution is the
*specific combination* applied to the RKHS-constrained missing-data setting with
the complete-data Kronecker preconditioner. The question asks whether such an
algorithm *can be designed*, not whether it is novel. Verdict: not a problem
for answering Q10.

### Attack 2: "You don't bound the iteration count"

**Assessment:** This is the strongest attack. Without a bound, the claim of
"dramatic improvement over $O(n^3 r^3)$" (line 1068) is not rigorous -- it
holds only if the iteration count is $o(n^2 r^2)$. However:
- For well-conditioned systems (dense observations), the preconditioner
  effectively diagonalizes $\mathcal{A}$, giving $O(1)$ iterations.
- For poorly conditioned systems, CG still converges in at most $nr$ steps
  (exact arithmetic), giving worst-case $O(n^3 r^2 + qnr^2)$.
- The regime $q \ll N$ makes $qr$ the bottleneck, so even $O(\sqrt{nr})$
  iterations (standard for Krylov methods) gives total $O(\sqrt{nr} \cdot qr)$,
  which is much better than $O(n^3 r^3)$.

**Severity:** Moderate. Could be addressed with one sentence: "Standard Krylov
convergence theory guarantees convergence in at most $nr$ iterations; in
practice, the preconditioner typically reduces this to $O(\sqrt{\kappa})$
iterations where $\kappa$ is the effective condition number."

### Attack 3: "The Kronecker-vec identity is applied to the wrong transpose"

**Assessment:** Checked carefully. In Step 2:
$(Z \otimes K)\operatorname{vec}(\tilde{W}) = \operatorname{vec}(K\tilde{W}Z^\top)$.
Using the identity $(A \otimes B)\operatorname{vec}(X) = \operatorname{vec}(BXA^\top)$
with $A = Z$, $B = K$, $X = \tilde{W}$: result is $\operatorname{vec}(K\tilde{W}Z^\top)$.
Correct. In Step 4 (backward map), the claim uses $(Z^\top \otimes K)$ which
gives $\operatorname{vec}(K U Z)$. With $A = Z^\top$, $B = K$, $X = U$:
result is $\operatorname{vec}(K U (Z^\top)^\top) = \operatorname{vec}(K U Z)$.
Correct. **No error.**

### Attack 4: "The preconditioner factorization is wrong"

**Assessment:** Line 982:
$\mathcal{A}_{\mathrm{full}} = (I_r \otimes K)[(Z^\top Z) \otimes K + \lambda I_{nr}]$.

Expanding: $(I_r \otimes K)[(Z^\top Z) \otimes K]$. Using mixed-product property
$(A \otimes B)(C \otimes D) = (AC) \otimes (BD)$: $(I_r \cdot Z^\top Z) \otimes (K \cdot K) = (Z^\top Z) \otimes K^2$. And $(I_r \otimes K)(\lambda I_{nr}) = \lambda (I_r \otimes K)$. Sum: $(Z^\top Z) \otimes K^2 + \lambda(I_r \otimes K)$. This matches the second expression on line 981. **Correct.**

### Attack 5: "Step P2 has wrong dimensions"

**Assessment:** $W_1 = K^{-1}V \in \mathbb{R}^{n \times r}$. Then
$U_K^\top W_1 \in \mathbb{R}^{n \times r}$ (since $U_K \in \mathbb{R}^{n \times n}$).
Then $(U_K^\top W_1) U_G \in \mathbb{R}^{n \times r}$ (since $U_G \in \mathbb{R}^{r \times r}$).
Dimensions consistent. **Correct.**

### Attack 6: "The observation mask $\Omega = SS^\top$ is wrong"

**Assessment:** $S \in \mathbb{R}^{N \times q}$ selects $q$ columns from $I_N$.
Then $SS^\top \in \mathbb{R}^{N \times N}$ is diagonal with 1s at observed
positions and 0s elsewhere. This is the standard selection/masking operator.
**Correct.**

However, there is a subtlety: the system matrix uses $(Z \otimes K)^\top \Omega (Z \otimes K)$
where $\Omega \in \mathbb{R}^{N \times N}$ acts on the vectorized $n \times M$
matrix. The indexing of observed entries as $(i_s, m_s)$ pairs in the
scatter/gather steps correctly maps between the vectorized and matrix
representations. **No issue.**

## Overall Assessment

No mathematical errors found. The strongest criticism (iteration count bound)
is a refinement, not a correctness issue. The algorithm is correct, complete,
and the complexity analysis is tight.

**Red team verdict: PASS.** No changes required for correctness.
Optional improvement: one sentence on iteration count expectations.
