# D23 Discovery Cycle: Q4 Finite Free Stam Inequality

## Source Review

### [2] Marcus-Spielman-Srivastava 2015 (Interlacing Families I)

MSS I establishes the method of interlacing polynomials and proves real-rootedness
of the expected characteristic polynomial of random 2-lifts (Theorem 5.1).  The key
tools relevant to Q4 are:

- **Lemma 4.5 (real-rootedness under convex combination):** Polynomials
  $f_1,\ldots,f_k$ with positive leading coefficients have a common interlacing if and
  only if $\sum \lambda_i f_i$ is real-rooted for all convex weights $\lambda_i \geq 0$,
  $\sum \lambda_i = 1$.  This is the foundational result ensuring that finite free
  convolution $\boxplus_n$ preserves real-rootedness --- the precondition for
  $\Phi_n(p \boxplus_n q)$ to be finite.

- **Theorem 6.6 (real stability via determinantal polynomials):** Provides the
  real-stability framework that later papers (MSS II, arXiv:1306.3969) use to
  define finite free convolution via characteristic polynomials of rank-1 updates.

- **No direct content on $\Phi_n$ or Fisher-type functionals.**  MSS I does not
  introduce or study the functional $\Phi_n(p) = \sum_i A_i^2$.  The finite free
  convolution coefficient formula
  $c_k = \sum_{i+j=k} \frac{(n-i)!(n-j)!}{n!(n-k)!} a_i b_j$
  appears in MSS II, not in this paper.

**Assessment:** MSS I provides the real-rootedness guarantee that is a necessary
hypothesis for Q4 but does not contribute directly to the superadditivity proof.
The manuscript's citation "[2]" for the coefficient formula likely refers to MSS II
(or the combined MSS program).  This is acceptable shorthand.

### [3] Voiculescu 1998 (Free Probability V)

Voiculescu's paper is the foundational source for the free-probabilistic analogue
of the inequality targeted in Q4.  The key results are:

- **Definition 6.1 (free Fisher information):** For selfadjoint noncommutative
  random variables $X_1,\ldots,X_n$ relative to a subalgebra $B$,
  $$\Phi^*(X_1,\ldots,X_n : B) = \sum_{j=1}^n \|J(X_j : B\langle X_1,\ldots,\hat{X}_j,\ldots,X_n\rangle)\|_2^2$$
  where $J(X_j : \cdot)$ is the conjugate variable (noncommutative Hilbert transform).

- **Proposition 6.5 (Free Stam inequality):** If $B\langle X_1,\ldots,X_n\rangle$ and
  $C\langle Y_1,\ldots,Y_n\rangle$ are free, then
  $$\frac{1}{\Phi^*(X_1+Y_1,\ldots,X_n+Y_n : B \vee C)}
    \geq \frac{1}{\Phi^*(X_1,\ldots,X_n : B)}
     + \frac{1}{\Phi^*(Y_1,\ldots,Y_n : C)}.$$
  The proof uses the orthogonal projection structure of conditional expectations
  under freeness: $E_1 E_2 = E_2 E_1 = E_0$ when the algebras are free.  The
  key step is the Pythagorean identity
  $\|h_3\|^2 \leq \|h_1\|^2 \|h_2\|^2 / (\|h_1\|^2 + \|h_2\|^2)$
  from the decomposition $h_i = h_3 + f_i$ with $h_3 \perp f_i$ and $h_1 \perp h_2$.

- **Proposition 6.9 (Free Cramer-Rao inequality):**
  $\Phi^*(X_1,\ldots,X_n : B) \cdot \tau(X_1^2 + \cdots + X_n^2) \geq n^2$,
  with equality iff the $X_j$ are free semicircular.  This is the free analogue of the
  classical Cramer-Rao bound.

- **Corollary 6.8 (orthogonal invariance):** $\Phi^*$ is invariant under orthogonal
  changes of variables, giving $\Phi^*(Y_1,\ldots,Y_n) = \Phi^*(X_1,\ldots,X_n)$ when
  $Y = AX$ with $A$ orthogonal.

- **Scaling (Remark 6.2(b)):** $\Phi^*(kX_1,\ldots,kX_n : B) = k^{-2}\Phi^*(X_1,\ldots,X_n:B)$,
  matching the scale-covariance $\Phi_n(p(x/a)) = a^2 \Phi_n(p)$ in the finite case.

- **Proposition 7.9 (entropy bound via Stam):** The free Stam inequality is
  used to bound free entropy from below, establishing $\chi^*(X_1,\ldots,X_n:B)>-\infty$
  whenever $\Phi^*<\infty$.

**Assessment:** Voiculescu's free Stam inequality (Prop. 6.5) is the exact
$n \to \infty$ limiting statement of the Q4 target inequality.  The manuscript's
connecting formula $\Phi_n(p)/n^3 \to \Phi^*(\mu_p)$ (line 168) is correct and
provides the bridge.

## Proof Completeness Assessment

### Fully proved cases

| Case | Method | Status |
|------|--------|--------|
| $n = 2$ | Discriminant additivity | **Complete proof**, equality holds always |
| $n = 3$ | $1/\Phi_3 = 2\sigma/9 - 3\tau^2/(2\sigma^2)$, Cauchy-Schwarz | **Complete proof**, strict unless $e_3=0$ |
| $n = 4$ (biquadratic) | Cumulant decomposition, convexity of $\phi_4(u) = u^2/(1+6u)$ | **Complete proof** |
| $n = 5$ (biquadratic) | Same structure, $\phi_5(u) = u^2/(3-10u)$ convex | **Complete proof** |

### Partial / computational cases

| Case | Status |
|------|--------|
| $n = 4$ (general) | Not proved: cross-terms from $e_3 \neq 0$ not handled |
| $n = 5$ (general) | Not proved: $e_3, e_5 \neq 0$ case open |
| $n = 6$ (biquadratic, $\kappa_6 = 0$) | Explicit formula given, convexity verified numerically |
| $n = 7$ (biquadratic, $\kappa_6 = 0$) | $\phi_7''(0) = 1/5 = 4/((7-2)(7-3))$ verified, numerical convexity |
| $n = 2,\ldots,7$ (general) | Computationally verified (stated but computation not shown) |

### Proof structure quality

The n=2,3 proofs are self-contained and rigorous.  The n=3 proof is particularly
elegant: the decomposition into additive + correction terms, with the correction
controlled by Cauchy-Schwarz, is clean and complete.

The n=4,5 biquadratic proofs are also rigorous.  The key insight --- that the
correction function $\phi_n(u) = u^2/(a_n + b_n u)$ is convex with $\phi_n(0) = 0$,
and the cumulant mixing $u_r = t^2 u + (1-t)^2 v$ is a convex combination
including $0$ with weight $2t(1-t)$ --- is clean and generalizes well.

## Paths to General $n$

### Route 1: Direct cumulant decomposition (most promising)

**Current state:** Works for $n = 2,3$ (full) and $n = 4,5$ (biquadratic).  The
manuscript identifies this as Route 1.

**Obstacle for general $n$:** For $n \geq 4$ with all cumulants nonzero, $1/\Phi_n$
depends on $\kappa_2, \kappa_3, \ldots, \kappa_n$ jointly.  The correction function $Q_n$
becomes a function of $n-1$ variables (the dimensionless ratios $\kappa_k/\sigma^{k/2}$),
and proving joint convexity (or subadditivity under the cumulant mixing rule)
requires controlling all cross-terms.

**Key observation from sources:** The Voiculescu proof of the free Stam inequality
(Prop. 6.5) does NOT use cumulant decomposition.  It uses the orthogonal
decomposition of conjugate variables under freeness.  This is a fundamentally
different approach.

**Possible strengthening:** The pattern $\phi_n''(0) = 4/((n-2)(n-3))$ (i.e.,
$a_n = \binom{n-2}{2}$) verified for $n = 4,5,6,7$ strongly suggests a universal
formula for the leading correction.  If one could prove that $\phi_n(u) \geq 0$
and $\phi_n''(u) > 0$ for all $n$ on the admissible domain, even just along the
biquadratic surface, the biquadratic inequality would follow for all $n$.  The
denominators grow in algebraic complexity ($u^2/(a+bu)$ for $n=4,5$; rational
degree 4/4 for $n=6$), suggesting a pattern that might yield to generating
function methods.

### Route 2: Schur convexity

**Current state:** Mentioned in the manuscript (line 501-502) but not developed.

**Idea:** Show $1/\Phi_n$ is Schur-concave in the squared gaps
$(\lambda_i - \lambda_j)^2$ and use majorization properties of $\boxplus_n$.

**Assessment:** This would require understanding the majorization structure of
finite free convolution, which is related to interlacing (MSS I's core machinery).
However, the connection between interlacing and Schur-concavity of $1/\Phi_n$ is
not obvious.  This route is speculative.

### Route 3: Free-probabilistic limit argument (NEW, from Voiculescu)

**Idea:** Use the fact that $\Phi_n/n^3 \to \Phi^*$ and the free Stam inequality
(Voiculescu Prop. 6.5) to deduce the finite inequality for large $n$.

**Details:** If $p_n, q_n$ are sequences of degree-$n$ monic real-rooted polynomials
whose empirical root distributions converge to measures $\mu, \nu$, then:
- $\Phi_n(p_n)/n^3 \to \Phi^*(\mu)$
- $p_n \boxplus_n q_n$ has empirical root distribution converging to $\mu \boxplus \nu$
- $\Phi_n(p_n \boxplus_n q_n)/n^3 \to \Phi^*(\mu \boxplus \nu)$

The free Stam inequality gives
$1/\Phi^*(\mu \boxplus \nu) \geq 1/\Phi^*(\mu) + 1/\Phi^*(\nu)$.

**Limitation:** This gives the inequality only in the $n \to \infty$ limit, not for
each fixed $n$.  A quantitative convergence rate
$|\Phi_n/n^3 - \Phi^*| \leq C/n$ plus the free Stam inequality might give the
finite inequality for $n \geq N_0$, but establishing the rate $C/n$ with explicit
constants is itself a substantial problem.

**Assessment:** This route does not close the problem but provides conceptual
support.  It confirms that the inequality is true "generically" and suggests
that counterexamples, if any, would have to exploit finite-$n$ deviations from
free behavior.

### Route 4: Orthogonal projection approach (NEW, inspired by Voiculescu)

**Idea:** Find a finite-dimensional analogue of Voiculescu's orthogonal projection
argument (Prop. 6.5 proof).  In the free case, the key identity is
$h_{3,j} = E_3 h_{1,j} = E_3 h_{2,j}$ where $E_3$ is the conditional expectation
onto the sum algebra, and freeness gives $E_1 E_2 = E_0$.

In the finite case, the "algebra" generated by a polynomial $p$ of degree $n$
is the space of functions on its root set $\{\lambda_1,\ldots,\lambda_n\}$, which is
$\mathbb{R}^n$.  The "conjugate variable" is
$J_i = p''(\lambda_i)/(2p'(\lambda_i))$, which lives in $\mathbb{R}^n$.

**Key question:** Is there a natural inner product on $\mathbb{R}^n$ (perhaps
weighted by the empirical measure $\mu_p = \frac{1}{n}\sum \delta_{\lambda_i}$)
under which the "conjugate variables" of $p$ and $q$ are orthogonal in a sense
that reproduces the Voiculescu projection argument?

**Assessment:** This is the most promising new route.  It would provide a
genuinely different proof strategy from the cumulant decomposition.  The
finite free convolution has the property that the roots of $p \boxplus_n q$ are
"mixed" from both $p$ and $q$ via interlacing, which is reminiscent of the
free independence condition $E_1 E_2 = E_0$.  This deserves a dedicated
S-cycle.

## Confidence Adjustment

### Current confidence: 93%

### Evidence review:

**Strengthening factors:**
1. The $n \to \infty$ limit is proved (Voiculescu Prop. 6.5), confirming the inequality
   holds asymptotically.
2. The cumulant decomposition strategy has succeeded for all cases attempted
   ($n = 2,3,4,5$ biquadratic), with no failures.
3. Computational verification through $n = 7$ (general, not just biquadratic).
4. The structural pattern ($\phi_n''(0) = 4/\binom{n-2}{2}$) is clean and suggests
   an underlying universal mechanism.
5. The free Stam inequality proof (Voiculescu) uses an orthogonal decomposition
   that does not depend on specific degree, suggesting the finite analogue should
   also hold for all $n$.

**Weakening factors:**
1. The general (non-biquadratic) case for $n \geq 4$ remains unproved.
2. The algebraic complexity of $\phi_n$ grows with $n$ (simple rational for $n=4,5$;
   degree-4/4 for $n=6$), making a uniform convexity proof harder.
3. There is no finite-dimensional analogue of Voiculescu's conjugate variable
   / projection argument yet.
4. The discrepancy between the finite de Bruijn identity ($J_n \neq c \cdot \Phi_n$
   for $n \geq 4$) means the entropy route is closed, removing one potential
   proof strategy.

### Adjusted confidence: 94% (marginal increase)

**Rationale:** The Voiculescu source confirms the asymptotic truth of the
inequality and provides a clean proof structure (orthogonal projections) that
could potentially be finitized.  The computational evidence through $n=7$ and
the clean structural pattern add incremental confidence.  However, the gap
between biquadratic proofs and the general case remains the same, preventing
a larger increase.

The 1% increase reflects: (a) the new Route 4 (orthogonal projection) as a
viable alternative proof strategy, and (b) the confirmation that no obstructions
have been found in any tested case.

## Recommended Next Steps

1. **S-cycle (high priority):** Attempt the orthogonal projection approach
   (Route 4) for $n = 4$ general case.  Define finite conjugate variables
   $J_i^{(p)} = p''(\lambda_i)/(2p'(\lambda_i))$ and study their behavior under
   $\boxplus_n$ using the inner product $\langle f, g \rangle = \frac{1}{n}\sum f(\lambda_i)g(\lambda_i)$.

2. **S-cycle (medium priority):** Prove $\phi_n''(0) = 4/\binom{n-2}{2}$ for
   general $n$ by computing the second-order Taylor expansion of $1/\Phi_n$
   in cumulant coordinates at the Gaussian point $\kappa_k = 0$ for $k \geq 3$.

3. **S-cycle (medium priority):** Investigate whether the MSS interlacing
   / real stability machinery (Theorem 6.6, Lemma 4.5) can be used to
   establish monotonicity or convexity properties of $1/\Phi_n$ directly.

4. **B-cycle:** Search for post-2015 literature on finite free cumulants and
   finite free Fisher information.  Marcus-Spielman-Srivastava have
   subsequent papers (Interlacing Families II, IV) that may contain relevant
   results.  Also check work by Arizmendi, Perales, and others on finite
   free probability.
