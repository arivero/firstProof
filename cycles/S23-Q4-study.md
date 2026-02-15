# S23 Study Cycle: Q4 Finite Free Stam — Deep Analysis of Route 4

## Objective

Integrate D23 discovery findings (Route 4: orthogonal projection approach) and
assess whether it can prove the n=4 general case of the finite free Stam inequality.

## Background

### Current proof status
- n=2: complete (equality)
- n=3: complete (strict inequality, Cauchy--Schwarz)
- n=4 biquadratic ($e_3=0$): complete (convexity of $\phi_4(u) = u^2/(1+6u)$)
- n=5 biquadratic ($e_3=e_5=0$): complete (convexity of $\phi_5(u) = u^2/(3-10u)$)
- n=4 general ($e_3 \neq 0$): OPEN — this is the gap

### D23 Route 4 description
Voiculescu's proof of the free Stam inequality (Prop. 6.5 in [3]) uses
orthogonal projections in the $L^2$ space of the noncommutative probability
space. The key ingredients are:

1. Conjugate variables $J(X:B) \in L^2$ defined by $\tau(J(X:B) \cdot b) = \tau'(b)$
   for all $b \in B\langle X \rangle$.
2. Under freeness of $B\langle X \rangle$ and $C\langle Y \rangle$, the conditional
   expectations satisfy $E_1 E_2 = E_2 E_1 = E_0$.
3. The Pythagorean decomposition: $h_i = h_3 + f_i$ with $h_3 \perp f_i$,
   yielding $\|h_3\|^2 \leq \|h_1\|^2 \|h_2\|^2 / (\|h_1\|^2 + \|h_2\|^2)$.
4. Taking reciprocals: $1/\|h_3\|^2 \geq 1/\|h_1\|^2 + 1/\|h_2\|^2$.

The question is whether we can reproduce this structure in the finite setting.

---

## Route 4 Feasibility Analysis

### 4.1 Finite conjugate variables

For a monic polynomial $p(x) = \prod_{i=1}^n (x - \lambda_i)$ with simple
roots, the natural "conjugate variable" is the vector $J \in \mathbb{R}^n$
with components

$$J_i = \frac{p''(\lambda_i)}{2p'(\lambda_i)} = \sum_{j \neq i} \frac{1}{\lambda_i - \lambda_j}.$$

The finite Fisher-type functional is $\Phi_n(p) = \sum_i J_i^2 = \|J\|^2$
in the standard inner product on $\mathbb{R}^n$.

**Observation 1.** The $J_i$ satisfy two Lagrange identities:
- $\sum_i J_i = 0$ (the "centering" identity)
- $\sum_i J_i \lambda_i = \binom{n}{2}$ (the "moment" identity)

These hold for all $n \geq 2$ and all monic real-rooted degree-$n$ polynomials.

### 4.2 The finite inner product structure

In Voiculescu's setting, the relevant norm is the $L^2(\tau)$ norm on the
noncommutative probability space. In the finite case, we work on the root
set $\{\lambda_1, \ldots, \lambda_n\}$, and there are several natural inner
products:

**(a) Unweighted inner product:** $\langle f, g \rangle = \sum_i f_i g_i$.
Then $\Phi_n = \|J\|^2$.

**(b) Empirical-measure inner product:** $\langle f, g \rangle_\mu = \frac{1}{n}\sum_i f_i g_i$.
Then $\Phi_n = n \|J\|_\mu^2$.

**(c) Christoffel--Darboux inner product:** Weighted by $1/p'(\lambda_i)^2$,
natural from the Lagrange interpolation perspective.

For the orthogonal projection argument, we need inner product (a) or (b),
since $\Phi_n$ is defined as $\sum J_i^2$.

### 4.3 Attempting the Voiculescu decomposition

**Setup.** Let $p, q$ be monic real-rooted polynomials of degree $n$ with
simple roots. Set $r = p \boxplus_n q$. Let the roots be:
- $p$: $\lambda_1, \ldots, \lambda_n$
- $q$: $\mu_1, \ldots, \mu_n$
- $r$: $\rho_1, \ldots, \rho_n$

The conjugate variables are:
- $J^{(p)}_i = \sum_{j \neq i} 1/(\lambda_i - \lambda_j) \in \mathbb{R}^n$
  (lives on the root set of $p$)
- $J^{(q)}_i = \sum_{j \neq i} 1/(\mu_i - \mu_j) \in \mathbb{R}^n$
  (lives on the root set of $q$)
- $J^{(r)}_i = \sum_{j \neq i} 1/(\rho_i - \rho_j) \in \mathbb{R}^n$
  (lives on the root set of $r$)

**Critical obstacle 1: Different ambient spaces.**
The three vectors $J^{(p)}$, $J^{(q)}$, $J^{(r)}$ live in DIFFERENT copies
of $\mathbb{R}^n$ (indexed by different root sets). There is no canonical
embedding of all three into a single Hilbert space where orthogonality
can be tested.

In Voiculescu's free setting, ALL conjugate variables live in the single
$L^2(\tau)$ space of the ambient noncommutative probability space. The
freeness condition provides the orthogonal decomposition. In the finite
setting, there is no ambient space containing all root sets simultaneously.

**This is the fundamental structural gap between the finite and free settings.**

### 4.4 Possible bridges across the gap

**Attempt 4.4a: Polynomial representation.**
Instead of working in $\mathbb{R}^n$ indexed by roots, represent
conjugate variables as polynomials of degree $\leq n-1$:

$$J^{(p)}(x) = \sum_i J^{(p)}_i \prod_{j \neq i} \frac{x - \lambda_j}{\lambda_i - \lambda_j}$$

This is the Lagrange interpolant of the $J$-values, a polynomial in $x$
of degree $\leq n-1$. Now $J^{(p)}(x)$, $J^{(q)}(x)$, and $J^{(r)}(x)$
all live in $\mathbb{R}_{n-1}[x]$ (polynomials of degree $\leq n-1$).

We need an inner product on $\mathbb{R}_{n-1}[x]$. Natural candidates:
- The inner product induced by the empirical measure of $r$:
  $\langle f, g \rangle_r = \frac{1}{n}\sum_i f(\rho_i) g(\rho_i)$.
  Then $\|J^{(r)}\|_r^2 = \Phi_n(r)/n$.

**Problem:** Under this inner product, $\|J^{(p)}\|_r^2 \neq \Phi_n(p)/n$
in general, because $J^{(p)}$ is being evaluated at the roots of $r$, not
of $p$. The norms depend on the choice of measure, destroying the clean
relationship to Fisher information.

**Attempt 4.4b: Coefficient-space representation.**
Express $J^{(p)}(x)$ in the monomial basis: $J^{(p)}(x) = \sum_{k=0}^{n-1} c_k x^k$.
Use the standard inner product on coefficient vectors.

**Problem:** The map from root data to coefficients is highly nonlinear, and
$\Phi_n = \|J\|^2$ in root space does NOT equal $\|c\|^2$ in coefficient
space (the two norms are related by the Vandermonde matrix of the roots).

**Attempt 4.4c: Canonical lift to large space.**
Embed the degree-$n$ problem into a matrix algebra $M_N(\mathbb{C})$ with
$N \gg n$ by choosing random matrices $A, B$ with characteristic polynomials
asymptotically related to $p, q$. Then use the matrix-algebraic version of
Voiculescu's argument.

**Problem:** This requires the $N \to \infty$ limit and does not give a
finite-$n$ result. It recovers Route 3 (the asymptotic argument from D23)
rather than providing a new finite proof.

### 4.5 A closer look at what Voiculescu's proof actually uses

Let us be precise about Voiculescu's proof of Prop 6.5. The setting is:
- $(M, \tau)$ a $W^*$-probability space
- $X \in M$ selfadjoint with conjugate variable $\xi = J(X:B) \in L^2(M,\tau)$
- $Y \in M$ selfadjoint with conjugate variable $\eta = J(Y:C) \in L^2(M,\tau)$
- $B\langle X \rangle$ and $C\langle Y \rangle$ are free

The key is that freeness implies:
$$E_{B\langle X \rangle} \circ E_{C\langle Y \rangle} = E_{B \vee C}$$

This gives, for the conjugate variable $\zeta = J(X+Y : B \vee C)$:
$$\zeta = E_{B\vee C \langle X+Y \rangle} (f)$$
where $f$ is a specific element. The Pythagorean theorem in Hilbert space gives
$$\|\zeta\|^2 + \|f - \zeta\|^2 = \|f\|^2$$
and a second application with the other conditional expectation gives
$$\frac{1}{\|\zeta\|^2} \geq \frac{1}{\|\xi\|^2} + \frac{1}{\|\eta\|^2}$$

The algebraic core is: **given projections $P_1, P_2$ onto subspaces $V_1, V_2$
with $P_1 P_2 = P_0$ (projection onto $V_1 \cap V_2$), and a vector $h$ with
$h_i = P_i h$, $h_3 = P_0 h$, we have**
$$\frac{1}{\|h_3\|^2} \geq \frac{1}{\|h_1\|^2} + \frac{1}{\|h_2\|^2}.$$

This is a pure Hilbert-space fact (projection inequality).

### 4.6 What would a finite analogue require?

To finitize this, we would need:

1. A Hilbert space $\mathcal{H}$ of dimension $\geq 2n$.
2. Two subspaces $V_p, V_q \subset \mathcal{H}$ associated to $p$ and $q$.
3. A vector $h \in \mathcal{H}$ such that:
   - $\|P_p h\|^2 = c/\Phi_n(p)$
   - $\|P_q h\|^2 = c/\Phi_n(q)$
   - $\|P_r h\|^2 = c/\Phi_n(r)$ where $P_r = P_p P_q$ (or similar)

**The fundamental difficulty:** $1/\Phi_n$ is the quantity that must be
superadditive, but $\Phi_n = \|J\|^2$ is a SQUARED NORM. So $1/\Phi_n$ is
the reciprocal of a squared norm. To get $1/\Phi_n$ as a squared norm
(which is what the projection argument needs), we would need a "dual"
conjugate variable $\tilde{J}$ with $\|\tilde{J}\|^2 = 1/\Phi_n$.

In Voiculescu's infinite-dimensional setting, the conjugate variable IS
in $L^2$ and its norm squared IS $\Phi^*$. The magic is that the projection
reduces the norm, giving $\|\text{projected } J\|^2 \leq \|J\|^2$, and
the reciprocal inequality follows from a particular algebraic structure
of the projections.

In the finite case, one could try to define $\tilde{J}_i = J_i / \|J\|^2$,
but $\|\tilde{J}\|^2 = 1/\|J\|^2 = 1/\Phi_n$, and now we need this
to be SUPERadditive. But $\tilde{J}$ is not a linear function of $p$,
so the projection argument does not apply.

### 4.7 Verdict on Route 4

**Route 4 does not close the n=4 general case.** The fundamental obstruction
is the absence of a shared ambient Hilbert space for the conjugate variables
of different polynomials, and the impossibility of expressing $1/\Phi_n$
as a squared norm in a way that is compatible with orthogonal projections.

The Voiculescu projection argument relies essentially on infinite-dimensional
features (a single ambient $L^2$ space, freeness giving orthogonal conditional
expectations) that have no direct finite-$n$ analogue.

**However, Route 4 provides important conceptual insight:**
- It confirms that the inequality is "natural" from the free-probabilistic
  perspective.
- The projection inequality $1/\|h_3\|^2 \geq 1/\|h_1\|^2 + 1/\|h_2\|^2$
  is the abstract skeleton of ALL the finite proofs (n=2,3,4,5 biquadratic),
  where the "projection" is implemented concretely via Cauchy--Schwarz or
  convexity of the correction function.
- Route 4 suggests that a proof for general $n$ should be sought by finding
  the right "Hilbert space structure" on the cumulant parameters, rather
  than by brute-force algebraic computation.

---

## Detailed Analysis of n=4 General Case

### 5.1 Setup

$p(x) = x^4 - \sigma x^2 + \tau x + e_4$ (centered: $e_1 = 0$), with
$\sigma = -e_2 > 0$, $\tau = -e_3$, $e_4 > 0$.

Roots: $\lambda_1, \lambda_2, \lambda_3, \lambda_4$ satisfying:
- $\sum \lambda_i = 0$ (centering)
- $\sum_{i<j} \lambda_i \lambda_j = -\sigma$
- $\sum_{i<j<k} \lambda_i \lambda_j \lambda_k = \tau$
- $\lambda_1 \lambda_2 \lambda_3 \lambda_4 = e_4$

Additive cumulants under $\boxplus_4$:
- $\kappa_2 = \sigma$ (additive)
- $\kappa_3 = \tau$ (additive)
- $\kappa_4 = e_4 - \sigma^2/12$ (additive)

### 5.2 The Fisher functional for general n=4

$g(x) = p''(x)/2 = 6x^2 - \sigma$.

$J_i = g(\lambda_i)/p'(\lambda_i) = (6\lambda_i^2 - \sigma)/p'(\lambda_i)$.

$\Phi_4 = \sum_{i=1}^4 J_i^2 = \sum_i \frac{(6\lambda_i^2 - \sigma)^2}{p'(\lambda_i)^2}$.

This is a rational function $N_4(\sigma, \tau, e_4) / \Delta_4(\sigma, \tau, e_4)$
where $\Delta_4$ is the degree-4 discriminant.

### 5.3 Structure of $1/\Phi_4$ in cumulant coordinates

By the established pattern, in the general case:

$$\frac{1}{\Phi_4} = \frac{\sigma}{18} - 4\sigma \cdot \psi_4\!\left(\frac{\tau}{\sigma^{3/2}}, \frac{\kappa_4}{\sigma^2}\right)$$

where $\psi_4(s, u) \geq 0$ is a correction function with:
- $\psi_4(0, u) = \phi_4(u) = u^2/(1+6u)$ (biquadratic case)
- $\psi_4(s, 0)$ captures the $\tau$-dependent correction
- $\psi_4(0, 0) = 0$

The inequality requires:
$$\sigma_r \cdot \psi_4(s_r, u_r) \leq \sigma_p \cdot \psi_4(s_p, u_p) + \sigma_q \cdot \psi_4(s_q, u_q)$$

where the cumulant mixing rules are:
$$\sigma_r = \sigma_p + \sigma_q$$
$$\tau_r = \tau_p + \tau_q, \quad s_r = \frac{\tau_p + \tau_q}{(\sigma_p + \sigma_q)^{3/2}}$$
$$\kappa_{4,r} = \kappa_{4,p} + \kappa_{4,q}, \quad u_r = \frac{\kappa_{4,p} + \kappa_{4,q}}{(\sigma_p + \sigma_q)^2}$$

### 5.4 Why the two-variable case is harder

For the biquadratic case ($s = 0$), the correction reduces to one variable
and the convexity argument works cleanly. For the general case, we need
to prove subadditivity of $\sigma \cdot \psi_4(s, u)$ under the mixing
rules above. The difficulty is:

1. The mixing rule for $s$ involves $\sigma^{3/2}$, which is NOT linear
   in $\sigma$. So $s_r$ is not a convex combination of $s_p, s_q, 0$.
   Instead:
   $$s_r = t^{3/2} s_p + (1-t)^{3/2} s_q$$
   where $t = \sigma_p/\sigma_r$, and $t^{3/2} + (1-t)^{3/2} \leq 1$
   but the weight structure is more complex.

2. The function $\psi_4(s, u)$ is a two-variable rational function and
   proving joint convexity (or the required subadditivity) requires
   controlling the Hessian on a two-dimensional domain, not just a
   one-dimensional curve.

### 5.5 The n=3 case as a model

The n=3 proof handles $\tau \neq 0$ via the identity:
$$\frac{1}{\Phi_3} = \frac{2\sigma}{9} - \frac{3\tau^2}{2\sigma^2}$$

The correction is $\frac{3}{2} \cdot \tau^2/\sigma^2$, and the subadditivity
follows from:
$$\frac{(\tau_p + \tau_q)^2}{(\sigma_p + \sigma_q)^2} \leq \frac{\tau_p^2}{\sigma_p^2} + \frac{\tau_q^2}{\sigma_q^2}$$

which is exactly the Cauchy--Schwarz inequality. The exponents match:
$\tau$ mixes linearly and $\sigma^2$ appears in the denominator.

For n=4, the analogous term would be $\tau^2/\sigma^{k}$ for some power $k$.
Since $\tau$ is additive (like $\kappa_3$) and $\sigma$ is additive, the
same Cauchy--Schwarz argument applies to any term of the form $\tau^2/\sigma^k$:
$$\frac{(\tau_p+\tau_q)^2}{(\sigma_p+\sigma_q)^k} \leq \frac{\tau_p^2}{\sigma_p^k} + \frac{\tau_q^2}{\sigma_q^k}$$
holds for $k \geq 2$ by the power-mean inequality (it is $\sum w_i x_i^2 \geq (\sum w_i x_i)^2$ in disguise with appropriate weights).

### 5.6 What would close n=4 general

The explicit computation of $1/\Phi_4$ in full cumulant coordinates
$(\sigma, \tau, \kappa_4)$ has the form (from blackboard 1, Section 7):

$$\frac{1}{\Phi_4} = \frac{\sigma}{18} - \sigma \cdot \psi_4\!\left(\frac{\tau}{\sigma^{3/2}}, \frac{\kappa_4}{\sigma^2}\right)$$

If $\psi_4$ can be decomposed as:
$$\psi_4(s, u) = f(s) + g(u) + h(s, u)$$
where:
- $f(s) = c_1 s^2$ is the purely odd-cumulant correction
- $g(u) = u^2/(1+6u)$ is the purely even-cumulant correction (known)
- $h(s, u)$ is a cross-term with $h(0, u) = h(s, 0) = 0$

Then the subadditivity of $\sigma \cdot f(s)$ follows from Cauchy--Schwarz
(as in n=3), the subadditivity of $\sigma \cdot g(u)$ is proved (biquadratic
case), and the cross-term $\sigma \cdot h(s, u)$ would need separate analysis.

**This is a concrete computational task** that could be carried out:
1. Compute $\Phi_4$ explicitly as $N_4/\Delta_4$ in terms of $(\sigma, \tau, e_4)$.
2. Invert to get $1/\Phi_4 = \Delta_4/N_4$.
3. Substitute $e_4 = \kappa_4 + \sigma^2/12$.
4. Expand in $\tau/\sigma^{3/2}$ and $\kappa_4/\sigma^2$.
5. Verify the decomposition and the subadditivity of each piece.

**Assessment:** This is feasible but involves substantial symbolic algebra.
It would close the n=4 general case but would not generalize to arbitrary $n$
(each degree would need its own computation). Still, n=4 general is the
most important open case and would raise confidence significantly.

---

## Citation Integration

### Voiculescu [3] Proposition 6.5

The D23 cycle correctly identified Prop 6.5 as the asymptotic analogue of
the target inequality. The manuscript already cites [3] in lines 151--152
and 168--169:

> "as $n \to \infty$ with appropriate scaling, it converges to Voiculescu's
> free convolution $\boxplus$ [3]"

> "In the large-$n$ limit, $\Phi_n(p)/n^3$ converges to Voiculescu's free
> Fisher information $\Phi^*(\mu_p)$, connecting the target inequality to
> the free Cramér--Rao inequality of Voiculescu [3]."

**No additional citations needed.** The Voiculescu reference is already
well-integrated. If Route 4 were to succeed, we would want to cite Prop 6.5
specifically, but since Route 4 does not close the problem, the current
citation level is appropriate.

---

## Confidence Assessment

### Starting confidence: 93% (pre-D23), 94% (post-D23)

### Evidence from S23:

**Strengthening factors:**
1. Route 4 analysis confirms the free Stam inequality is the correct
   asymptotic target and Voiculescu's proof structure is conceptually
   sound (even if it cannot be directly finitized).
2. The n=3 proof structure (Cauchy--Schwarz on $\tau^2/\sigma^k$) suggests
   the same technique handles the odd-cumulant correction for general n=4.
3. The decomposition $\psi_4 = f(s) + g(u) + h(s,u)$ provides a concrete
   roadmap for the n=4 general proof.
4. No counterexamples or obstructions found in any tested case.

**Weakening factors:**
1. Route 4 does NOT close the problem (the fundamental ambient-space gap).
2. The n=4 general computation has not been carried out (it is a substantial
   symbolic algebra task).
3. Even if n=4 general is proved, the approach does not automatically
   extend to n=5 general or higher.

### Final confidence: 94% (maintained)

**Rationale:** Route 4 provides conceptual support but no new proofs.
The D23 increase from 93% to 94% is justified by the additional routes
identified, but S23 does not add further probabilistic evidence. The
main open task remains the explicit computation of $1/\Phi_4$ in full
cumulant coordinates.

The confidence stays at 94% rather than decreasing because:
- No negative evidence was found (Route 4 failing to close the problem
  is a limitation of the approach, not evidence against the conjecture).
- The decomposition strategy for n=4 general remains viable via Route 1
  (direct cumulant computation), which has succeeded for every case
  where it has been attempted.

---

## Satellite Paper Recommendation

### "Finite Free Stam via Orthogonal Projection"

**Recommendation: NOT VIABLE as a standalone paper.**

Route 4 does not produce a new proof. The orthogonal projection approach
fails to finitize due to the ambient-space obstruction (Section 4.3).
There is no theorem to report.

### Alternative satellite paper recommendations:

**Option A: "Superadditivity of Inverse Fisher Information under Finite Free Convolution" (6pp letter)**

This could present:
- Clean proofs for n=2,3 (complete)
- Biquadratic proofs for n=4,5 (complete)
- The universal Cauchy--Schwarz bound (Proposition)
- The pattern $\phi_n''(0) = 4/\binom{n-2}{2}$ (conjecture + evidence)
- The n=6 formula on the $\kappa_6 = 0$ surface

**Strength:** All results are rigorous and complete. The conjecture is
well-supported by computation. The connection to Voiculescu's free Stam
inequality provides a compelling narrative.

**Weakness:** The general case is not proved. The paper would be a
"partial results + conjecture" paper.

**Feasibility:** HIGH. All material already exists in the manuscript.
Extracting it into a self-contained 6pp letter requires only editorial
work.

**Option B: Same as Option A but with n=4 general case proved**

If the explicit computation of $\psi_4(s, u)$ succeeds (Section 5.6),
this would be a significantly stronger paper: complete proof for n $\leq$ 4,
partial for n=5, and a clean conjecture for general n.

**Recommended next step:** Attempt the n=4 general computation (an S-cycle
or blackboard task) before deciding on the satellite paper scope.

---

## Recommended Follow-Up Actions

1. **S24 (high priority):** Compute $1/\Phi_4$ explicitly in full cumulant
   coordinates $(\sigma, \tau, \kappa_4)$. This involves:
   - Express $N_4 = \sum_i (6\lambda_i^2 - \sigma)^2 \prod_{j \neq i}(\lambda_j - \lambda_k)^2$
     in terms of elementary symmetric polynomials
   - Compute $\Delta_4 = 256 e_4^3 - 128 \sigma^2 e_4^2 + 144 \sigma \tau^2 e_4
     + 16 \sigma^4 e_4 - 4 \sigma^3 \tau^2 - 27 \tau^4$ (known formula)
   - Substitute $e_4 = \kappa_4 + \sigma^2/12$
   - Decompose $1/\Phi_4 = \sigma/18 - \sigma \psi_4(s, u)$
   - Verify subadditivity of $\sigma \psi_4$ under cumulant mixing

2. **S25 (medium priority):** Prove $\phi_n''(0) = 4/\binom{n-2}{2}$ for
   general $n$ by second-order Taylor expansion at the "Gaussian" point
   ($\kappa_k = 0$ for $k \geq 3$). This would strengthen the conjectural
   pattern to a theorem.

3. **B-cycle:** Search for post-2015 work on finite free cumulants by
   Arizmendi, Perales, and others. Their work on free cumulant transforms
   may provide tools for the general-$n$ correction function.

---

## Summary

Route 4 (orthogonal projection) from D23 was investigated in depth. The
approach cannot be directly finitized due to the fundamental obstruction
that conjugate variables of different polynomials live in different copies
of $\mathbb{R}^n$ with no shared ambient Hilbert space. Voiculescu's proof
of the free Stam inequality (Prop. 6.5 in [3]) relies on infinite-dimensional
features (a single $L^2$ space, freeness giving orthogonal conditional
expectations) that have no direct finite analogue.

However, the analysis clarifies the abstract structure underlying all
existing proofs: they all implement a version of the projection inequality
$1/\|h_3\|^2 \geq 1/\|h_1\|^2 + 1/\|h_2\|^2$ through concrete
Cauchy--Schwarz or convexity arguments.

The most promising path to the n=4 general case remains Route 1 (direct
cumulant decomposition): explicitly compute $\psi_4(\tau/\sigma^{3/2}, \kappa_4/\sigma^2)$
and verify subadditivity. Confidence stays at 94%.
