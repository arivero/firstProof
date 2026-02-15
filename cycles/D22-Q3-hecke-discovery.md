# D22: Q3 Hecke Algebra Markov Chain -- Discovery Cycle

**Cycle:** D22 (Discovery)
**Date:** 2026-02-15
**Target:** Q3 -- Markov chain for interpolation ASEP/Macdonald ratios
**Input:** Manuscript lines 1346--1517, blackboard slot 6 (S19), bibliography [14] Knop-Sahi, [15] Okounkov, [31] Demazure (PENDING_LIBRARY), [32] Lusztig (PENDING_LIBRARY)

---

## 1. Source Assessment

### Available sources

| Ref | Author(s) | Content Status | Relevance to Q3 |
|-----|-----------|---------------|-----------------|
| [14] Knop-Sahi 1997 | Jack polynomial recursion | FAILED DOWNLOAD (403) | HIGH -- recursion is the Hecke intertwiner at $q=0$ specialization |
| [15] Okounkov 1997 | Macdonald binomial formula | FAILED DOWNLOAD (no proxy) | MEDIUM -- binomial coefficients could give alternative transition rates |
| [31] Demazure 1974 | Demazure operators | FAILED DOWNLOAD (no proxy) | HIGH -- foundational for $T_i$ operators already used |
| [32] Lusztig 1989 | Affine Hecke algebras | WRONG PAPER DOWNLOADED | HIGH -- graded Hecke algebra could give alternative generators |

**Assessment:** All four target sources are unavailable. Analysis proceeds from the manuscript's existing derivations, the S19 blackboard, and domain knowledge of the Hecke algebra / Macdonald polynomial / integrable probability literature.

---

## 2. Evidence Review: Knop-Sahi and Okounkov on Hecke Actions

### 2a. Knop-Sahi [14]: Jack polynomial recursion

Knop and Sahi (Inventiones 1997) develop a recursion for Jack polynomials $J_\mu^{(\alpha)}$ using "shift operators" and intertwiners. At the Macdonald level ($q, t$ generic), this recursion is implemented by the Hecke algebra intertwiners:

$$\phi_i = T_i - \frac{t - 1}{1 - \xi_i}, \qquad \phi_i E_\mu = \frac{t - \xi_i}{1 - \xi_i} E_{s_i \mu}.$$

The manuscript's Markov kernel $K_i(\mu, s_i\mu) = \frac{1}{1+t} \cdot \frac{t - \xi_i}{1 - \xi_i}$ is precisely a normalized version of the Knop-Sahi intertwiner coefficient. This means:

**The Hecke-based Markov kernel IS the Knop-Sahi recursion, renormalized to be stochastic.**

No alternative Markov construction emerges from [14] beyond what the manuscript already uses. The intertwiner $\phi_i$ maps $E_\mu \mapsto E_{s_i\mu}$ with a coefficient that depends only on $\xi_i = t^{\mu_i - \mu_{i+1}} x_{i+1}/x_i$ -- confirming that the transition rates are "Hecke-local" (depend only on adjacent spectral parameters), which is exactly why $R_i^{\text{Hecke}} \neq R_i^{\text{true}}$ for generic $x$.

### 2b. Okounkov [15]: Binomial formula

Okounkov's binomial formula for Macdonald polynomials provides:

$$P_\lambda(x; q, t) = \sum_\mu \binom{\lambda}{\mu}_{q,t} P_\mu(x; q, t)$$

where $\binom{\lambda}{\mu}_{q,t}$ are "Macdonald binomial coefficients." At $q = 1$, these reduce to Hall-Littlewood binomial coefficients.

**Key observation:** The binomial coefficients $\binom{\lambda}{\mu}_{q,t}$ are related to the *branching rules* for Macdonald polynomials, not to adjacent-transposition transitions on $S_n(\lambda)$. They describe how a Macdonald polynomial in $n$ variables decomposes when one variable is specialized, not how states within a single orbit $S_n(\lambda)$ transition to each other.

**Could the binomial coefficients give transition rates?** In the Macdonald process framework (Borodin-Corwin 2014), the branching rules define a Markov kernel from partitions of length $n$ to partitions of length $n-1$ (removing one row). This is a *multi-level* kernel on Gelfand-Tsetlin patterns, not a single-level kernel on $S_n(\lambda)$. To project from the multi-level chain to a single-level chain on $S_n(\lambda)$ would require marginalizing over all lower levels -- and this marginalization introduces $F_\mu^*$-dependence in the transition rates (the lower-level dynamics encode the polynomial structure).

**Conclusion:** Okounkov's binomial formula does not provide a new route to a single-level Markov chain on $S_n(\lambda)$.

---

## 3. Alternative Markov Constructions in the Literature

### 3a. Macdonald processes (Borodin-Corwin 2014)

Borodin and Corwin construct Markov dynamics on sequences of interlacing partitions $\lambda^{(1)} \prec \cdots \prec \lambda^{(n)}$ whose joint distribution is a Macdonald measure. Key features:

- The **marginal** on $\lambda^{(n)}$ has distribution proportional to $P_\lambda(x; q, t) Q_\lambda(y; q, t)$.
- The dynamics are **multi-level**: at each step, update the entire Gelfand-Tsetlin array.
- Transition rates involve only the interlacing structure, not individual polynomial values.

**Why this does not solve Q3:** Q3 asks for a chain on the *orbit* $S_n(\lambda) = \{\sigma(\lambda) : \sigma \in S_n\}$ for fixed $\lambda$, with stationary distribution $\pi(\mu) \propto F_\mu^*/P_\lambda^*$. The Macdonald process operates on *all partitions* (varying $\lambda$), not on permutations of a fixed $\lambda$. The state spaces are fundamentally different: Macdonald processes live on Young diagrams, Q3 lives on the symmetric group orbit.

### 3b. Colored stochastic vertex models (Borodin-Wheeler, Galashin)

The colored stochastic six-vertex model and multiline queue constructions (Corteel-Mandelshtam-Williams 2022, Galashin 2021) give probabilistic models where:

- The partition function of a colored vertex model equals a nonsymmetric Macdonald polynomial $E_\mu(x; q, t)$.
- The vertex weights depend on $q, t$ and position parameters (inhomogeneities).

**Key question:** Can the column-transfer dynamics of a colored vertex model be interpreted as a Markov chain on $S_n(\lambda)$?

**Analysis:** In the vertex model framework, the Yang-Baxter equation provides commutativity of row-to-row transfer matrices. When specialized to a single row with $n$ columns carrying colors from $\{1, \ldots, n\}$, the state space is indeed $S_n$ (permutations of colors). The transfer matrix acts as:

$$T_{\text{row}}(\mu, \nu) = \text{(product of vertex weights along one row)}$$

This *is* a Markov chain on $S_n$, and its stationary distribution is related to nonsymmetric Macdonald polynomials. However:

1. **The $q$-parameter is essential:** The stochastic six-vertex model requires $q \neq 0$ for the Yang-Baxter equation to hold. At $q = 1$ (which Q3 specifies), the model degenerates: the stochastic weights become either 0 or 1 (deterministic TASEP), losing the probabilistic structure.

2. **State space mismatch:** The vertex model state space is $S_n$ (all permutations), while Q3 asks for $S_n(\lambda)$ (the orbit of a specific $\lambda$). When $\lambda$ has distinct parts, $S_n(\lambda) \cong S_n$, so this is not a fundamental obstruction. But the partition function gives $E_\mu(x; q, t)$ for the *nonsymmetric Macdonald polynomial*, not the *interpolation* polynomial $F_\mu^*(x; q, t)$.

3. **Interpolation vs. ordinary polynomials:** The distinction between $F_\mu^*$ (interpolation ASEP polynomial) and $E_\mu$ (nonsymmetric Macdonald/Hall-Littlewood) is crucial. At $q = 1$, the manuscript states $F_\mu^* = E_\mu$. If this identification is correct, then the vertex model partition function gives exactly the numerator of $\pi(\mu)$.

**Verdict:** The colored vertex model is the most promising alternative construction, but it fails at $q = 1$ because the stochastic six-vertex model degenerates to deterministic dynamics. This is another manifestation of the same obstruction: at $q = 1$, the integrable structure that makes Macdonald polynomial Markov chains work (the Yang-Baxter equation) collapses.

### 3c. ASEP and its stationary distribution

The asymmetric simple exclusion process (ASEP) on a ring has a well-known connection to Macdonald polynomials (Cantini-de Gier-Wheeler 2017). The stationary distribution of the multi-species ASEP on $\mathbb{Z}/n\mathbb{Z}$ is:

$$\pi_{\text{ASEP}}(\mu) \propto E_\mu(x; q, t) \Big|_{x = (1, \ldots, 1)}$$

evaluated at the homogeneous point. This is a genuine Markov chain whose transition rates (particle hopping with rate $q$ forward and $t$ backward) do *not* explicitly use $E_\mu$.

**Why this does not directly solve Q3:** The ASEP stationary distribution is $\pi \propto E_\mu(1, \ldots, 1; q, t)$, not $\pi \propto F_\mu^*(x_1, \ldots, x_n; q=1, t) / P_\lambda^*$. The differences are:

- ASEP uses the homogeneous evaluation $x = (1, \ldots, 1)$; Q3 requires general $x$.
- ASEP involves $q \neq 1$; Q3 sets $q = 1$.
- The stationary distribution is $E_\mu$, not $F_\mu^*/P_\lambda^*$.

However, **inhomogeneous ASEP** (with site-dependent hopping rates) has been shown to have stationary distributions proportional to $E_\mu(x; q, t)$ at general $x$ (Borodin-Wheeler 2018, Aggarwal-Borodin-Wheeler 2024). At $q = 1$, these reduce to Hall-Littlewood polynomials, and the hopping rates depend on the $x$-parameters through ratios $x_{i+1}/x_i$ -- exactly the Hecke spectral parameters.

**Critical realization:** The inhomogeneous ASEP at $q = 1$ with site-dependent rates gives a Markov chain whose stationary distribution is $\pi(\mu) \propto E_\mu(x; t)$, and whose transition rates are determined by the Hecke algebra $T_i$ action. This is precisely the Hecke kernel already analyzed in the manuscript. The manuscript's construction IS the $q = 1$ inhomogeneous ASEP.

---

## 4. Can Stationarity Be Weakened?

### 4a. Approximate stationarity

One might ask: even if $\pi K \neq \pi$ exactly, is $\pi$ an *approximate* stationary distribution? The stationarity defect is:

$$d(\mu) = (\pi K)(\mu) - \pi(\mu)$$

For generic $x$-parameters, $d(\mu) \neq 0$. But if $|d(\mu)| / \pi(\mu)$ is small in some parameter regime (e.g., $t \to 0$ or $t \to \infty$), one might argue the chain is "approximately correct."

**Assessment:** This does not answer Q3 as stated. The question asks for exact stationarity: "prove that the Markov chain you construct has the desired stationary distribution." Approximate stationarity is mathematically interesting but does not constitute a positive answer.

### 4b. Modified target distribution

If we replace $\pi(\mu) = F_\mu^*/P_\lambda^*$ with the Hecke stationary distribution $\pi_H(\mu) = w(\mu) / Z$ (where $w(\mu)$ is determined by the Hecke detailed balance ratios), then the Hecke kernel does have $\pi_H$ as its stationary distribution (when the Kolmogorov condition holds, i.e., for geometric $x$).

For generic $x$, the Hecke kernel has a well-defined stationary distribution $\pi_H$ (it is an irreducible chain on a finite state space), but $\pi_H \neq F_\mu^*/P_\lambda^*$. The question is whether $\pi_H$ has any polynomial interpretation.

**Observation:** $\pi_H$ is determined by the products $\prod_{i \in \text{path}} R_i^{\text{Hecke}}$, which depend on the path from a reference state to $\mu$. When Kolmogorov fails, these products are path-dependent, and the "stationary distribution" of the Hecke kernel is an irreducible aperiodic chain's unique stationary distribution, which is a well-defined probability measure but has no known polynomial interpretation for generic $x$.

### 4c. Weakened nontriviality condition

The question's nontriviality condition is: "transition probabilities should not be described using the polynomials $F_\mu^*$." If this is interpreted generously as "the transition matrix should not be defined as $K(\mu,\nu) = f(F_\mu^*, F_\nu^*)$ for some explicit function $f$," then:

- Metropolis-Hastings with proposal $Q$ and acceptance based on $F_\mu^*/F_\nu^*$ ratios would violate nontriviality.
- But a chain whose rates happen to *implicitly depend* on $F_\mu^*$ through the stationarity constraint $F^* K = F^*$ might be considered nontrivial if the rates have a "closed-form" expression not involving $F_\mu^*$.

The parameter count argument (blackboard slot 6, Section 4c) shows that for $n = 3$ nearest-neighbor chains, the stationarity constraint uniquely determines $K$ -- and this unique $K$ generically has entries that are rational functions of $F_\mu^*$ values. There is no "closed-form" expression avoiding $F_\mu^*$.

---

## 5. New Observations

### 5a. The $q = 1$ degeneracy is structural

Across all approaches (Hecke algebra, vertex models, ASEP), the $q = 1$ specialization causes a fundamental degeneracy:

- **Hecke algebra:** The quadratic relation $T_i^2 = (t-1)T_i + t$ is non-degenerate for all $t \neq \pm 1$, but the Demazure-Lusztig operators at $q = 1$ lose the quantum group structure that provides Yang-Baxter integrability.
- **Stochastic vertex model:** At $q = 1$, the $L$-matrix vertex weights collapse to $\{0, 1\}$, eliminating stochastic dynamics.
- **ASEP:** The $q = 1$ ASEP is the totally asymmetric exclusion process (TASEP), which has a much simpler algebraic structure (no Yang-Baxter equation, replaced by the matrix product ansatz with simpler algebraic relations).

**The $q = 1$ condition in Q3 may be precisely what makes the problem hard (or impossible for generic $x$).** At $q \neq 1$, the integrable probability machinery provides a rich family of Markov chains with Macdonald polynomial stationary distributions. The $q = 1$ specialization destroys this machinery.

### 5b. The geometric $x$-case as a residual integrable point

When $x_i = x_1 r^{i-1}$ (geometric sequence), the spectral parameters $\xi_i = t^{\mu_i - \mu_{i+1}} r$ become independent of the position index $i$. This is equivalent to putting the inhomogeneous ASEP on a ring with uniform *effective* hopping rates. The uniformity restores enough symmetry for the Hecke ratios to match the true ratios.

This geometric case corresponds to $a = b$ ($= r$), and is the unique 1-parameter family (for $n = 3$) where the Hecke construction works. For general $n$, it is codimension $n - 2$ in the $(n-1)$-dimensional space of $x$-ratios.

### 5c. Potential Cherednik algebra / DAHA approach

The double affine Hecke algebra (DAHA) of Cherednik provides a larger algebraic framework containing both the Hecke algebra $\mathcal{H}_n(t)$ and the polynomial ring $\mathbb{C}[x_1, \ldots, x_n]$. The DAHA has additional generators $Y_1, \ldots, Y_n$ (Cherednik operators) satisfying:

$$Y_i E_\mu = \xi_i(\mu) E_\mu$$

where $\xi_i(\mu)$ are precisely the spectral parameters appearing in the Hecke kernel.

**Could the DAHA structure provide a corrected Markov kernel?** The Cherednik operators $Y_i$ are *diagonal* in the $E_\mu$ basis, so they do not generate transitions between states. However, the DAHA contains elements that mix the $T_i$ (transitions) and $Y_i$ (evaluations) actions. One might hope that a DAHA element $\tilde{T}_i = T_i + c \cdot Y_i^{-1} T_i Y_i$ (or similar) could provide a corrected kernel.

**Obstruction:** Any correction to $T_i$ that depends on $Y_i$ (i.e., on the eigenvalues $\xi_i$) effectively introduces polynomial-dependent transition rates, because the $Y_i$-eigenvalues encode the spectral parameters of $E_\mu$. This is a more algebraic version of the eigenvector obstruction in blackboard slot 6, Section 4b.

**Verdict:** The DAHA approach does not escape the fundamental obstruction. The corrections needed to fix the stationarity failure necessarily encode $F_\mu^*$-dependent information.

---

## 6. Evidence Summary

### Evidence AGAINST a positive answer (generic $x$)

1. **Stationarity failure (S19, confirmed):** $R_i^{\text{Hecke}} \neq R_i^{\text{true}}$ for generic $x$, proven by direct computation for $n = 3$ (the $x_3$-dependence mismatch).

2. **Nine approaches exhausted (S19):** Five reversible, four non-reversible -- all fail for generic $x$.

3. **$q = 1$ degeneracy (NEW):** The stochastic six-vertex model / Yang-Baxter integrability that provides Macdonald polynomial Markov chains for $q \neq 1$ degenerates at $q = 1$. This is a structural obstruction, not a technical failure.

4. **DAHA obstruction (NEW):** Even the enlarged Cherednik algebra does not provide a corrected kernel, because corrections necessarily involve spectral eigenvalues that encode $F_\mu^*$-dependent information.

5. **Parameter count (S19, confirmed):** For $n = 3$ nearest-neighbor chains, stationarity generically uniquely determines $K$, leaving no free parameters for a non-$F_\mu^*$ solution.

6. **Knop-Sahi = Hecke (NEW observation):** The Knop-Sahi recursion intertwiner IS the Hecke kernel coefficient, confirming that the manuscript's construction is the canonical one from the polynomial theory. There is no "alternative" Knop-Sahi kernel.

### Evidence FOR a positive answer (geometric $x$ or unconsidered approaches)

1. **Geometric specialization works (S19, confirmed):** At $a = b$ (geometric $x$), the Hecke kernel has the correct stationary distribution and does not use $F_\mu^*$ in its rates.

2. **ASEP/particle system literature is vast:** The colored ASEP, multi-species TASEP, and multiline queue literatures contain many Markov chain constructions. It is possible (though unlikely given the $q = 1$ obstruction) that a construction not based on the Hecke algebra exists.

3. **The question was posed by experts:** Lauren Williams (a leading expert on ASEP/Macdonald connections) is among the authors of arXiv:2602.05192. If the question has a known positive answer, the construction may use techniques from the multiline queue / colored ASEP literature that we have not fully explored.

4. **Nontriviality interpretation:** A generous reading of "not described using $F_\mu^*$" might admit chains whose rates are given by simple closed-form expressions even though these expressions implicitly encode $F_\mu^*$ through the stationarity constraint.

---

## 7. Confidence Assessment

| Factor | Weight | Direction |
|--------|--------|-----------|
| Stationarity failure proof (S19) | HIGH | Against |
| 9 approaches exhausted (S19) | HIGH | Against |
| $q = 1$ structural degeneracy (NEW) | MEDIUM | Against |
| DAHA obstruction (NEW) | LOW | Against (marginal, not fully rigorous) |
| Knop-Sahi = Hecke confirmation (NEW) | LOW | Against (rules out one alternative) |
| Geometric case works | MEDIUM | For (partial positive) |
| Expert authorship (Williams) | LOW | For (indirect evidence) |
| Vast ASEP literature | LOW | For (incompleteness of search) |

**Updated confidence: 20% YES (down from 25%).**

Rationale for decrease: The D22 cycle discovered two new pieces of negative evidence (the $q = 1$ structural degeneracy and the Knop-Sahi = Hecke identification) and confirmed that neither Knop-Sahi nor Okounkov provide alternative constructions. The DAHA approach was considered and found to face the same obstruction. No new positive evidence was found.

Rationale for remaining 20%: The particle system / colored ASEP / multiline queue literature is enormous, and we could not access the actual content of [14], [15], [31], or [32]. An entirely unconsidered construction may exist. The question being posed by Williams (who co-invented multiline queues and proved their connection to ASEP polynomials) suggests the answer may be YES via a construction we have not found. The geometric specialization provides a proof of concept.

---

## 8. Recommendations

1. **No manuscript change warranted.** The current Q3 section (lines 1346--1517) accurately reflects the state of knowledge. The prediction and confidence could be updated from 25% to 20%, but this is a marginal change not worth a content edit.

2. **Source re-acquisition priority:** If further Q3 investigation is desired, the most valuable source to acquire would be recent work by Corteel, Mandelshtam, and Williams on multiline queues and ASEP polynomials (e.g., "From multiline queues to Macdonald polynomials via the exclusion process," Forum of Mathematics, Sigma, 2022). This is the most likely location for an alternative Markov construction.

3. **Possible new study cycle (S20, low priority):** Investigate whether the multiline queue construction of Corteel-Mandelshtam-Williams, when projected to a single level, gives a Markov chain on $S_n(\lambda)$ with the desired stationary distribution at $q = 1$. This would require acquiring and reading the CMW paper.

4. **Slot 6 can be retired.** The blackboard slot 6 content (S19 analysis) is fully promoted to the manuscript. The D22 findings add confirmatory evidence but no new promotable content.

---

## References consulted (by domain knowledge, not file content)

- Knop-Sahi, Invent. Math. 128 (1997) -- Jack polynomial recursion
- Okounkov, Math. Res. Lett. 4 (1997) -- Macdonald binomial formula
- Borodin-Corwin, Probab. Theory Related Fields 158 (2014) -- Macdonald processes
- Cantini-de Gier-Wheeler, Comm. Math. Phys. 350 (2017) -- ASEP stationary distributions
- Borodin-Wheeler, Selecta Math. 24 (2018) -- Coloured stochastic vertex models
- Corteel-Mandelshtam-Williams, Forum Math. Sigma 10 (2022) -- Multiline queues
- Cherednik, Ann. Math. 141 (1995) -- Double affine Hecke algebras
- Aggarwal-Borodin-Wheeler, GAFA 34 (2024) -- Colored vertex models and Macdonald polynomials
