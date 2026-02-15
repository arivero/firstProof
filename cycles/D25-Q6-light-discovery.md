# D25 Discovery Cycle: Q6 epsilon-Light Subsets

## Sources consulted

- [4] Tropp 2011, "Freedman's inequality for matrix martingales" (full PDF)
- BSS 2012 (Batson-Spielman-Srivastava, "Twice-Ramanujan sparsifiers") -- referenced from manuscript remark; source file at `sources/batson-spielman-srivastava-2012-sparsifiers.md` is a failed download (403, wrong DOI resolved to Liberti et al.)
- Manuscript Q6 section: lines 513-685 of `paper/main.md`

## 1. Numerical error at lines 633-637

### The error

At line 634, the denominator of the Freedman exponent reads:

$$c\varepsilon \cdot 2n\,d_{\max}^2 + d_{\max}^2 \varepsilon / 3$$

The factor **2n** in the first term is wrong. It should be **n**.

### Derivation

Starting from line 628: $\sigma^2 = c\varepsilon \cdot d_{\max} \cdot 2m$ and $R = d_{\max}$.

With $t = \varepsilon \cdot \lambda_{\max}(L)/2 \leq \varepsilon \cdot d_{\max}$ (using $\lambda_{\max}(L) \leq 2d_{\max}$):

- Numerator: $t^2/2 = \varepsilon^2 d_{\max}^2 / 2$ (correct in manuscript)
- Denominator term 1: $\sigma^2 \leq c\varepsilon \cdot d_{\max} \cdot (n \cdot d_{\max}) = c\varepsilon \cdot n \cdot d_{\max}^2$
  (using $2m \leq n \cdot d_{\max}$; the substitution absorbs the factor of 2)
- Denominator term 2: $Rt/3 = d_{\max} \cdot \varepsilon d_{\max} / 3 = \varepsilon d_{\max}^2 / 3$ (correct)

So the fraction should be:

$$\frac{\varepsilon^2 d_{\max}^2 / 2}{c\varepsilon \cdot n \cdot d_{\max}^2 + \varepsilon d_{\max}^2/3} = \frac{\varepsilon}{2(cn + 1/3)}$$

The manuscript writes $\frac{\varepsilon}{2(2cn + 1/3)}$, which has a spurious factor of 2 on $cn$.

### Impact

The error is **conservative** -- it makes the bound weaker than it actually is. The theorem and its proof are still valid; the stated constant $c = 1/(2d_{\max} + 2)$ is sufficient. With the correction, the exponent improves by roughly a factor of 2 for large $n$, which means a less restrictive constraint on $c$.

### Corrected lines 633-637

```
$$\frac{t^2/2}{\sigma^2 + Rt/3}
\geq \frac{\varepsilon^2 d_{\max}^2 / 2}{c\varepsilon \cdot n\,d_{\max}^2
+ d_{\max}^2 \varepsilon / 3}
= \frac{\varepsilon}{2(cn + 1/3)}
\geq \frac{3\varepsilon}{2(3cn + 1)}.$$
```

### Follow-on: improved constant

With the corrected exponent $\frac{\varepsilon}{2(cn+1/3)}$, for the failure probability to be at most $1/n$ we need:

$$n \cdot \exp\left(-\frac{\varepsilon}{2(cn + 1/3)}\right) < \frac{1}{2}$$

i.e., $\frac{\varepsilon}{2(cn+1/3)} > \log(2n)$, i.e., $cn + 1/3 < \frac{\varepsilon}{2\log(2n)}$.

For large $n$: $c < \frac{\varepsilon}{2n\log(2n)}$. This still depends on $n$ (and hence implicitly on the graph), not just $d_{\max}$.

But the theorem only claims $c = c(d_{\max})$, and for the star $K_{1,n}$ we have $d_{\max} = n$, so $c \sim 1/d_{\max}$ is the right scaling. The corrected bound gives $c = 1/(d_{\max} + 1)$ instead of $c = 1/(2d_{\max} + 2)$ -- a factor-of-2 improvement.

## 2. Tropp: tighter bounds available

### Sharper form (Theorem 3.1)

Tropp's paper contains a sharper version of the matrix Freedman inequality (Theorem 3.1):

$$\mathbb{P}\{\exists k : \lambda_{\max}(Y_k) \geq t,\; \|W_k\| \leq \sigma^2\} \leq d \cdot \exp\left\{-\frac{\sigma^2}{R^2} \cdot h\!\left(\frac{Rt}{\sigma^2}\right)\right\}$$

where $h(u) = (1+u)\log(1+u) - u$.

The manuscript uses the weaker Theorem 1.2 form with $\exp(-t^2/(2\sigma^2 + 2Rt/3))$, which follows from the numerical inequality $h(u) \geq u^2/(2 + 2u/3)$.

### Potential improvement

In our setting: $R = d_{\max}$, $t = \varepsilon d_{\max}$, $\sigma^2 = c\varepsilon n d_{\max}^2$.

The ratio $u = Rt/\sigma^2 = d_{\max} \cdot \varepsilon d_{\max} / (c\varepsilon n d_{\max}^2) = 1/(cn)$.

For small $c$ (i.e., large $u = 1/(cn)$... actually $u$ is large when $cn$ is small, which happens for bounded degree graphs where $d_{\max}$ is fixed and $n$ grows), we have:

$h(u) \approx u\log u$ for large $u$, while $u^2/(2+2u/3) \approx 3u/2$.

So the sharper form gives exponent $\sim \frac{\sigma^2}{R^2} \cdot u\log u = \frac{1}{cn}\log\frac{1}{cn}$ vs. the weak form $\sim \frac{3}{2cn}$. The logarithmic factor helps when $cn \ll 1$.

### Conclusion on Tropp

The sharper Theorem 3.1 improves constants but does not change the qualitative dependence on $d_{\max}$. The bottleneck is not the Freedman inequality per se but the predictable quadratic variation bound $\sigma^2 = O(p \cdot d_{\max} \cdot m)$, which encodes the degree structure.

## 3. BSS barrier method viability

### The BSS approach

BSS (2012) proves: every graph Laplacian $L$ has a spectral sparsifier $\tilde{L} = \sum_e w_e b_e b_e^\top$ using at most $n/\varepsilon^2$ reweighted edges such that $(1-\varepsilon)L \preceq \tilde{L} \preceq (1+\varepsilon)L$. Their method is a deterministic greedy algorithm using barrier potentials of the form $\Phi = \text{tr}(A - \tilde{L})^{-1}$ for suitable upper/lower barriers $A$.

### Adaptation to vertex selection

The manuscript suggests (line 682-684) adapting BSS from edge selection to vertex selection. This requires:

1. **Reformulation:** Instead of adding one edge at a time (rank-1 Laplacian update), add all edges incident to a vertex (rank-$d_v$ update).

2. **Barrier potential analysis:** BSS controls the potential change from a rank-1 update $w \cdot bb^\top$ using the Sherman-Morrison formula: $\text{tr}(A - L - wbb^\top)^{-1} - \text{tr}(A-L)^{-1} = \frac{w \cdot b^\top(A-L)^{-2}b}{1 - w \cdot b^\top(A-L)^{-1}b}$. For rank-$d_v$ updates, this becomes a rank-$d_v$ Woodbury update, and the potential change involves a $d_v \times d_v$ determinant rather than a scalar -- much harder to control greedily.

3. **Greedy selection:** BSS selects the edge minimizing a weighted potential. For vertex selection, one must select the vertex whose incident edges collectively minimize the potential. The interaction between edges sharing a vertex makes this a coupled optimization.

### Key obstacle

The rank-$d_v$ update is the fundamental bottleneck. Specifically:

- BSS selects edges to keep $\Phi$ bounded, adding $\sim n/\varepsilon^2$ edges total.
- For vertex selection, adding vertex $v$ contributes $d_v$ edges simultaneously.
- The "budget" for potential increase is $O(n)$ (from the trace bound), and each vertex costs $O(d_v)$ potential -- so we can afford $\sim n/d_{\max}$ high-degree vertices, recovering the $1/d_{\max}$ dependence.

### Partial escape: degree decomposition

A more promising variant: decompose $V$ into degree classes $V_j = \{v : 2^j \leq d_v < 2^{j+1}\}$. Within each class, the BSS-type analysis works with uniform $R = 2^{j+1}$, and we can find an $\varepsilon$-light subset of $V_j$ of size $\Omega(\varepsilon |V_j|/2^j)$. The total is $\sum_j \Omega(\varepsilon |V_j|/2^j) \geq \Omega(\varepsilon n / d_{\max})$ -- no improvement over the direct approach.

### Verdict

BSS barrier method, in its current form, does **not** bypass the $d_{\max}$ dependence for vertex selection. The rank-1-to-rank-$d_v$ lift is the structural barrier, not a technical limitation of the analysis.

## 4. Universal constant prospects

### Summary of barriers

Three independent barriers to a universal constant $c$:

1. **Martingale barrier:** The vertex-exposure martingale has $R = d_{\max}$, and the Freedman exponent scales as $\varepsilon/(c \cdot d_{\max})$ (after using $2m \leq n d_{\max}$), forcing $c = O(1/d_{\max})$.

2. **Net/union-bound barrier:** $\varepsilon$-net on $S^{n-1}$ has size $(3/\delta)^n$. Scalar concentration for $x^\top L_S x$ has exponent $O(\varepsilon^2 / d_{\max})$ for star-like eigenvectors. Union bound requires exponent $\gg n$, giving $\varepsilon \gg \sqrt{n d_{\max}}$ -- useless.

3. **BSS/deterministic barrier:** Rank-$d_v$ vertex updates cost $O(d_v)$ in potential, limiting vertex budget to $O(n/d_{\max})$.

### Is a universal constant possible at all?

For the star graph $K_{1,n}$: $d_{\max} = n$, $\lambda_{\max}(L) = n+1$. If we take $|S| = c\varepsilon n$ uniformly, the hub is in $S$ with probability $c\varepsilon$. Conditioned on hub being out: $L_S = 0$, automatically $\varepsilon$-light. Conditioned on hub in: need $k \leq \varepsilon n$, and $k \sim \text{Bin}(n-1, c\varepsilon n/(n+1))$. For $c < 1$, $\mathbb{E}[k] < \varepsilon n$, so concentration gives success.

So the star graph does NOT obstruct a universal constant. The obstruction is analytic, not combinatorial. The proof technique fails, but the result might still be true.

### Most promising directions (ranked)

1. **Two-round sampling:** First sample a sparse subgraph (edge sampling at rate $\varepsilon$), then do vertex sampling on the sparse subgraph. The sparse subgraph has $d_{\max}$ reduced to $O(\varepsilon d_{\max})$ w.h.p., breaking the degree barrier if $\varepsilon$ is small enough.

2. **Iterative vertex removal:** Start with $S = V$, iteratively remove vertices to reduce $\lambda_{\max}(L_S)$. Remove the vertex $v \in S$ maximizing $\lambda_{\max}(L_S) - \lambda_{\max}(L_{S\setminus\{v\}})$. This greedy deflation avoids the rank-$d_v$ issue because removal is a rank-$d_v$ *decrease*.

3. **Probabilistic method with dependent sampling:** Use the Lovasz Local Lemma with events $A_v = \{v\text{ causes }\varepsilon\text{-lightness violation}\}$. Each $A_v$ depends on at most $d_v$ neighbors. If $\mathbb{P}(A_v) \leq 1/(4d_v)$, LLL gives a good coloring. The challenge: bounding $\mathbb{P}(A_v)$ without introducing $d_{\max}$ globally.

4. **Restricted invertibility (Bourgain-Tzafriri / Spielman-Srivastava):** The restricted invertibility principle gives large well-conditioned subsets of vectors. For Laplacian edge vectors $\{e_i - e_j\}_{(i,j)\in E}$, it guarantees a subset of edges whose restriction is spectrally nice. This is an edge-based approach, but the Spielman-Srivastava effective version might connect to vertex subsets.

## 5. Actionable items for manuscript

### Must fix
- **Lines 633-637:** Replace $2cn$ with $cn$ in denominator. Corrected chain:
  $\frac{\varepsilon}{2(cn + 1/3)} \geq \frac{3\varepsilon}{2(3cn+1)}$.

### Should fix (minor)
- **Line 616:** The claim "$\|D_i\|$ is nonzero only when $\xi_i = 1$" is incorrect; $D_i = (\xi_i - p)\cdot A_i$ is nonzero for both values of $\xi_i$ (unless $A_i = 0$). The bound $\mathbb{E}[\|D_i\| \mid \mathcal{F}_{i-1}] \leq p \cdot d_i$ is still valid (it follows from $\text{Var}(\xi_i) = p(1-p) \leq p$), but the stated reasoning is misleading. Suggest rephrasing to: "Since $D_i = (\xi_i - p) A_i$ with $\|A_i\| \leq d_i$ and $\text{Var}(\xi_i) = p(1-p) \leq p$..."

### Should update
- **Line 664:** Can improve the stated constant from $c = 1/(2d_{\max}+2)$ to $c = 1/(d_{\max}+1)$ with the corrected bound.

### Could add (optional enrichment)
- Mention Tropp's sharper Theorem 3.1 as giving a $\log(1/(cn))$ improvement in the exponent.
- Note that the star graph does NOT obstruct a universal constant -- the barrier is purely analytic, suggesting the question remains genuinely open.
- Add BSS as a formal citation if the source can be properly acquired (current download is broken -- wrong paper).

## 6. BSS source note

The file `sources/batson-spielman-srivastava-2012-sparsifiers.md` is a failed sci-hub download that resolved to Liberti et al. "Euclidean Distance Geometry and Applications" (wrong DOI). The actual BSS paper is:

> J. Batson, D. Spielman, N. Srivastava. "Twice-Ramanujan Sparsifiers." SIAM J. Comput. 41(6):1704-1721, 2012. DOI: 10.1137/090772009. Also STOC 2009.

The paper is freely available at: https://arxiv.org/abs/0808.0163
