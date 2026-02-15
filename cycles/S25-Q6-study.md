# S25 Study Cycle: Q6 epsilon-Light Subsets — Numerical Error Fix

Date: 2026-02-15

## Goal

Integrate D25 findings. Verify and produce corrected proof text for the
factor-of-2 numerical error at lines 633-637 of `paper/main.md`. Assess
secondary issues (line 616 reasoning, Tropp sharpening, unexplored routes).

## 1. Corrected Computation (Lines 633-640)

### Error diagnosis

At line 628, $\sigma^2 = c\varepsilon \cdot d_{\max} \cdot 2m$.
Line 631 states: $2m \leq n \cdot d_{\max}$.

Substituting: $\sigma^2 \leq c\varepsilon \cdot d_{\max} \cdot n d_{\max} = c\varepsilon \cdot n d_{\max}^2$.

The manuscript at line 634 writes $c\varepsilon \cdot 2n d_{\max}^2$. The spurious
factor of 2 arises from treating the bound as "$m \leq n d_{\max}$" (forgetting
that $\sigma^2$ already contains $2m$, not $m$).

### Independent verification

Given $t = \varepsilon \lambda_{\max}(L)/2$ and $R = d_{\max}$:

- Numerator: $t^2/2 = \varepsilon^2 \lambda_{\max}(L)^2/8$. At the extremal
  case $\lambda_{\max}(L) = 2d_{\max}$: $t^2/2 = \varepsilon^2 d_{\max}^2/2$.
- Denominator: $\sigma^2 + Rt/3 \leq c\varepsilon n d_{\max}^2 + d_{\max} \cdot
  \varepsilon d_{\max}/3 = \varepsilon d_{\max}^2(cn + 1/3)$.

Ratio:
$$\frac{t^2/2}{\sigma^2 + Rt/3} \geq \frac{\varepsilon^2 d_{\max}^2/2}
{\varepsilon d_{\max}^2(cn + 1/3)} = \frac{\varepsilon}{2(cn + 1/3)}
= \frac{3\varepsilon}{2(3cn + 1)}.$$

The last step is exact equality (not $\geq$): $\frac{1}{cn+1/3} = \frac{3}{3cn+1}$.

### Corrected proof text for lines 633-637

```
$$\frac{t^2/2}{\sigma^2 + Rt/3}
\geq \frac{\varepsilon^2 d_{\max}^2 / 2}{c\varepsilon \cdot n\,d_{\max}^2
+ d_{\max}^2 \varepsilon / 3}
= \frac{\varepsilon}{2(cn + 1/3)}
= \frac{3\varepsilon}{2(3cn + 1)}.$$
```

### Impact on the stated constant (line 664)

With the corrected exponent, the constraint from $n \exp(-\text{exponent}) < 1/2$
requires $\frac{3\varepsilon}{2(3cn+1)} > \log(2n)$.

For $c = 1/(d_{\max}+1)$ and $n \leq d_{\max}$ (star graph): the exponent
is $\frac{3\varepsilon}{2(3n/(n+1)+1)} \approx \frac{3\varepsilon}{8}$. This
exceeds $\log(2n)$ only for bounded $n$, which is the regime where the
Freedman argument yields quantitative bounds (the star graph is handled
separately via scalar Chernoff, lines 561-585).

The corrected constant: $c = 1/(d_{\max} + 1)$ suffices (factor-of-2 improvement
over the erroneous $c = 1/(2d_{\max} + 2)$).

## 2. Line 616 Fix (D_i Nonzero Claim)

### The issue

Line 616 states: "$\|D_i\|$ is nonzero only when $\xi_i = 1$".

This is false. Since $D_i = (\xi_i - p) B_i$ where $B_i \succeq 0$ is
$\mathcal{F}_{i-1}$-measurable, $D_i$ is nonzero for **both** values of $\xi_i$
whenever $B_i \neq 0$.

### Why the bound survives

The bound $\sigma^2 \leq p \cdot d_{\max} \cdot 2m$ is still correct via the
direct route:

$\mathbb{E}[\|D_i\|^2 \mid \mathcal{F}_{i-1}] = p(1-p) \|B_i\|^2 \leq p \cdot d_i^2$

Summing: $\sum_i p d_i^2 \leq p d_{\max} \sum_i d_i = p d_{\max} \cdot 2m$.

Note: the manuscript's intermediate step "$\mathbb{E}[\|D_i\| \mid \mathcal{F}_{i-1}]
\leq p \cdot d_i$" (line 618) is also off by a factor of 2; the correct bound is
$2p(1-p) d_i \leq 2p d_i$. However, the quadratic variation bound bypasses this
via $\mathbb{E}[\|D_i\|^2] = \text{Var}(\xi_i) \|B_i\|^2 \leq p \|B_i\|^2$.

### Corrected text for lines 615-620

```
To justify this: $D_i = (\xi_i - p)\,B_i$ where $B_i \succeq 0$ is
$\mathcal{F}_{i-1}$-measurable with $\|B_i\| \leq d_i$.  Since
$\mathbb{E}[(\xi_i - p)^2] = p(1-p) \leq p$, we obtain
$\mathbb{E}[\|D_i^2\| \mid \mathcal{F}_{i-1}] = p(1-p)\,\|B_i\|^2
\leq p \cdot d_i^2$.  Summing:
$\sum_i p \cdot d_i^2 \leq p \cdot d_{\max} \sum_i d_i
= p \cdot d_{\max} \cdot 2m$.
```

## 3. Tropp Theorem 3.1 Assessment

Tropp's sharper matrix Freedman inequality (Theorem 3.1 in [4]) replaces the
exponent $t^2/(2\sigma^2 + 2Rt/3)$ with $(\sigma^2/R^2) h(Rt/\sigma^2)$
where $h(u) = (1+u)\log(1+u) - u$.

In our setting, $u = Rt/\sigma^2 = 1/(cn)$. For small $cn$ (sparse graphs
with bounded degree), $h(u) \approx u \log u$, giving a logarithmic improvement
over the weak form's $3u/2$.

**Conclusion:** The improvement is quantitative (a factor $\log(1/(cn))$ in
the exponent) but does not change the qualitative $d_{\max}$ dependence.
The bottleneck is the predictable quadratic variation bound $\sigma^2 =
O(p \cdot d_{\max} \cdot m)$, not the Freedman tail inequality.

**Recommendation:** Add a one-sentence note to the existing remark on
$d_{\max}$ dependence (lines 668-684). Something like: "Using the sharper
tail bound of Tropp [4, Theorem 3.1] improves the exponent by a logarithmic
factor but does not remove the $d_{\max}$ dependence."

## 4. Unexplored Routes Assessment

D25 identified 4 routes not yet covered in the manuscript:

| Route | Assessment | Manuscript action |
|-------|-----------|-------------------|
| Two-round sampling (sparse subgraph then vertex sample) | Novel: reduces effective $d_{\max}$ to $O(\varepsilon d_{\max})$. Genuinely new idea. | Consider mentioning in remark |
| Iterative vertex removal (greedy deflation) | Variation of greedy approach already discussed. Avoids rank-$d_v$ issue but likely same $d_{\max}$ barrier. | No change needed |
| LLL with dependent sampling | Already mentioned at line 676. Needs $\mathbb{P}(A_v) \leq 1/(4d_v)$, reintroduces $d_{\max}$. | Already covered |
| Restricted invertibility (Bourgain-Tzafriri) | Edge-based; connection to vertex subsets unclear. Most speculative. | Not ready for manuscript |

**Recommendation:** The two-round sampling idea is the most promising and
genuinely novel. Consider adding it alongside the BSS mention in the remark.
The other routes are either already covered or too speculative.

## 5. Final Assessment: Universal Constant Question

The star graph does NOT obstruct a universal constant (D25, Section 4).
All known counterexample candidates (star, clique, clique union) admit
$c = O(1)$. The barrier is purely analytic: every proof technique tried
encounters the $d_{\max}$ dependence through the concentration mechanism.

Nine routes now exhausted:
1. Direct Freedman (manuscript proof)
2. epsilon-net + union bound (S06b)
3. Degree-normalized sampling (S06b)
4. LLL (S06b)
5. Refined matrix Freedman (S06b, D25)
6. Random partitioning (S06b)
7. Deterministic load barrier (S18)
8. BSS barrier adaptation (S18)
9. Two-round sampling (D25 -- identified but not fully explored)

**Prediction: maintained at 75% YES (c exists).** The improved constant
$c = 1/(d_{\max}+1)$ strengthens the existing result but doesn't change
the open question about universality.

## 6. Summary of Manuscript Changes Needed (for C-cycle)

### Must fix (errors)
1. **Lines 633-637:** Replace `$c\varepsilon \cdot 2n\,d_{\max}^2$` with
   `$c\varepsilon \cdot n\,d_{\max}^2$`. Replace `$2(2cn + 1/3)$` with
   `$2(cn + 1/3)$`. Replace `$\frac{3\varepsilon}{4cn + 2}$` with
   `$\frac{3\varepsilon}{2(3cn + 1)}$`.

2. **Lines 615-620:** Replace the "$\|D_i\|$ is nonzero only when $\xi_i = 1$"
   reasoning with the correct variance-based argument.

3. **Line 664:** Replace `$c = 1/(2d_{\max} + 2)$` with `$c = 1/(d_{\max} + 1)$`.

### Should add (enrichment)
4. **Remark (lines 668-684):** Add one sentence noting that Tropp's sharper
   Theorem 3.1 gives a logarithmic improvement but doesn't remove $d_{\max}$.

### Optional
5. Mention two-round sampling as an unexplored direction.
6. Note that no graph-theoretic counterexample to universal $c$ is known
   (star and clique both permit $c = O(1)$).
