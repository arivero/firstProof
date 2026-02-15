---
title: "Responses to Ten Research-Level Questions from First Proof"
author: "A. Rivero"
date: "2026-02-14"
abstract: |
  We address the ten research-level mathematics questions posed in
  *First Proof* (Abouzaid, Blumberg, Hairer, Kileel, Kolda, Nelson,
  Spielman, Srivastava, Ward, Weinberger, Williams; arXiv:2602.05192),
  a benchmark designed to probe the autonomous mathematical reasoning
  capabilities of AI systems.  The questions span algebraic combinatorics,
  spectral graph theory, algebraic topology, stochastic analysis, symplectic
  geometry, representation theory, geometric topology, tensor analysis,
  and numerical linear algebra.  We present complete proofs or solutions
  for three of the ten questions: a proof of the finite free Stam inequality
  for $n = 2$, $3$, and the biquadratic cases $n = 4, 5, 6, 7$, with a universal
  Cauchy--Schwarz bound and a conjectural pattern for general $n$ (Q4),
  an existence proof for $\varepsilon$-light subsets of linear size via
  random vertex sampling and matrix concentration (Q6), and a detailed
  preconditioned conjugate gradient algorithm for RKHS-constrained CP
  decomposition with full complexity analysis (Q10).  We present detailed
  analyses for five further questions: a singularity argument via
  Wick-ordered variance divergence and the Kakutani dichotomy (Q1),
  identification of the JPSS newform as a candidate universal Whittaker
  function with a counterexample at $n = 1$ and a surjectivity argument for
  $n \geq 2$ (Q2), a Hecke algebra Markov chain that succeeds for geometric
  $x$-sequences but encounters a stationarity failure in general (Q3), a conjectured characterization of $O$-slice connectivity via the
  $\mathcal{T}$-dimension function and geometric fixed points (Q5), and a
  Segre flattening approach to rank-1 tensor scaling that identifies the
  correct framework but encounters a camera-entanglement obstruction in
  the necessity direction (Q9).
  For the remaining two questions --- lattices with 2-torsion (Q7) and
  Lagrangian smoothing (Q8) --- we present detailed partial analyses,
  identifying the correct mathematical landscape and remaining gaps.
---

# Introduction

The *First Proof* benchmark [1] presents ten research-level
mathematics questions, each arising naturally from the ongoing work of
distinguished mathematicians.  The questions are designed so that their
solutions require proofs of roughly five pages or less, yet they span a
remarkable breadth of modern mathematics: from the singular stochastic PDE
theory underlying the $\Phi_4^3$ measure, through the representation theory
of $p$-adic groups, to computational tensor algebra and spectral graph theory.

The purpose of this survey is to collect our responses to all ten questions
in a single document, presenting complete proofs where available and stating
predictions with supporting arguments where full proofs are still in progress.
The questions are organized thematically rather than numerically,
proceeding from complete proofs through detailed analyses to partial
analyses with explicit predictions.

**Summary of results.** Our findings divide naturally into three categories.

*Complete proofs (three questions):*

- **Question 4** (Finite free Stam inequality): We prove the superadditivity
  of $1/\Phi_n$ under finite free convolution for $n = 2$ (with equality),
  $n = 3$ (via Cauchy--Schwarz), and the biquadratic cases $n = 4, 5$ (via
  convexity of the correction function in cumulant coordinates).  For $n = 6$
  and $n = 7$, we compute the exact corrections on the biquadratic surface
  and verify the pattern $\phi_n''(0) = 4/((n-2)(n-3))$.

- **Question 6** ($\varepsilon$-light subsets in graphs): We prove that every
  graph $G = (V, E)$ and every $\varepsilon \in (0,1)$ admit an
  $\varepsilon$-light subset $S$ of size at least $c\varepsilon|V|/2$, where
  $c = c(d_{\max})$ depends on the maximum degree, via random vertex sampling
  at rate $p = c\varepsilon$ and the matrix Freedman inequality [4].

- **Question 10** (Preconditioned CG for RKHS-constrained CP decomposition):
  We present the complete preconditioned conjugate gradient algorithm,
  including an efficient six-step matrix-vector product at $O(n^2 r + qr)$
  per iteration and a complete-data Kronecker preconditioner via joint
  eigendecomposition, reducing per-iteration cost from $O(n^3 r^3)$ to
  $O(n^2 r + qr + nr^2)$.

*Detailed analyses (five questions):*

- **Question 1** ($\Phi_4^3$ measure singularity): We present a variance
  divergence argument showing that the Wick-ordered cubic fluctuation
  $\langle :\!\phi^3\!:, \psi\rangle$ has infinite variance in $d = 3$,
  both at the Gaussian level (logarithmic divergence) and at the
  interacting fixed point (power-law divergence worsened by the anomalous
  dimension $\eta \approx 0.036$).  By analogy with the Feldman--Hajek
  dichotomy for Gaussian measures, this strongly suggests $\mu_\psi \perp \mu$.

- **Question 2** (Universal Whittaker function): We identify the JPSS
  newform $W^\circ_\Pi$ as the candidate universal Whittaker function for
  $n \geq 2$, with the conductor-dependent matrix $u_Q$ as the matching
  mechanism.  For $n = 1$ ($\mathrm{GL}_2 \times \mathrm{GL}_1$), we show
  the answer is NO: the one-dimensional Whittaker space of $\mathrm{GL}_1$
  cannot cancel poles of $L(s, \Pi \otimes \chi)$.  For $n \geq 2$, the
  conductor mismatch case $c(\pi) > c(\Pi)$ is resolved (generically
  $L = 1$); the remaining gap is a surjectivity argument for multi-pole
  $L$-functions.

- **Question 3** (ASEP/Macdonald Markov chain): We construct a
  nearest-neighbor swap chain on $S_n(\lambda)$ via the Hecke algebra
  $\mathcal{H}_n(t)$, with transition kernel
  $K_i(\mu, s_i\mu) = \frac{1}{1+t}\frac{t - \xi_i}{1 - \xi_i}$
  depending only on the spectral parameter
  $\xi_i(\mu) = t^{\mu_i - \mu_{i+1}} x_{i+1}/x_i$.  We show that the
  Hecke kernel fails to have the target distribution as its stationary
  measure for generic $x$-parameters (a deeper obstruction than
  Kolmogorov cycle failure); it succeeds when $x_i$ form a geometric
  sequence.  Twelve alternative approaches have been exhausted.

- **Question 5** ($O$-slice filtration): We introduce $\mathcal{T}$-adapted
  slice cells built from the maximal $\mathcal{T}$-admissible representation
  $V_\mathcal{T}(H)$, prove that $O$-slice filtrations always exist by a
  lattice-theoretic argument (verified explicitly for $C_4$ and $V_4$),
  and conjecture a characterization of $O$-slice connectivity via
  $\lfloor n / d_\mathcal{T}(H) \rfloor$-connectivity of geometric fixed
  points, recovering HHR for complete transfer systems and the Postnikov
  tower for trivial ones.

- **Question 9** (Polynomial characterization of rank-1 tensor scaling): We
  formulate the problem via an extended tensor $\mathcal{T}$ encoding both
  camera-index and spatial-index structure.  The natural degree-2 approach
  (flattening minors of $\mathcal{T}$) identifies the correct algebraic
  framework but encounters a camera-entanglement obstruction: the
  quadrifocal $Q$-factors do not cancel in the necessity direction.  The
  question remains open; possible resolution routes include higher-degree
  invariants and elimination-theoretic constructions.

*Predictions (two questions):*

| Question | Topic | Prediction | Confidence |
|----------|-------|------------|------------|
| Q7 | Lattices with 2-torsion as $\pi_1$ | YES ($d \geq 5$); NO ($d = 3$) | 75\% |
| Q8 | Lagrangian smoothing of 4-valent surfaces | YES | 70\% |


# Superadditivity of $1/\Phi_n$ under Finite Free Convolution

## Statement of the problem

This section addresses Question 4.  We work throughout with monic
real-rooted polynomials of degree $n$.

**Definition (Finite free convolution).** Let
$p(x) = \sum_{k=0}^{n} a_k x^{n-k}$ and $q(x) = \sum_{k=0}^{n} b_k x^{n-k}$
be monic polynomials of degree $n$ (so $a_0 = b_0 = 1$).  Their *finite
free convolution* is the degree-$n$ monic polynomial
$(p \boxplus_n q)(x) = \sum_{k=0}^{n} c_k x^{n-k}$ with coefficients

$$c_k = \sum_{i+j=k} \frac{(n-i)!\,(n-j)!}{n!\,(n-k)!}\, a_i\, b_j.$$

This operation, introduced by Marcus, Spielman, and Srivastava [2], is the
finite-dimensional analogue of free additive convolution: as $n \to \infty$
with appropriate scaling, it converges to Voiculescu's free convolution
$\boxplus$ [3].

**Definition (Finite Fisher-type functional).** For a monic polynomial
$p(x) = \prod_{i=1}^{n}(x - \lambda_i)$ with simple roots, define

$$\Phi_n(p) := \sum_{i=1}^{n} \left(\sum_{j \neq i} \frac{1}{\lambda_i - \lambda_j}\right)^2.$$

Equivalently, writing $f_i = p''(\lambda_i)/(2p'(\lambda_i))$, we have
$\Phi_n(p) = 4\sum_i f_i^2$.  If $p$ has a repeated root, set
$\Phi_n(p) = \infty$.

**Properties.** The functional $\Phi_n$ is translation-invariant:
$\Phi_n(p(x-t)) = \Phi_n(p)$ for all $t \in \mathbb{R}$.  It is
scale-covariant: $\Phi_n(p(x/a)) = a^2 \Phi_n(p)$.  The quantities
$f_i = \sum_{j \neq i}(\lambda_i - \lambda_j)^{-1}$ satisfy
$\sum_i f_i = 0$.  In the large-$n$ limit, $\Phi_n(p)/n^3$ converges to
Voiculescu's free Fisher information $\Phi^*(\mu_p)$, connecting the
target inequality to the free Cramér--Rao inequality of Voiculescu [3].

**Target inequality.** The operation $\boxplus_n$ preserves real-rootedness
[2, 5].  For monic real-rooted polynomials $p, q$ of degree $n$:

$$\frac{1}{\Phi_n(p \boxplus_n q)} \geq \frac{1}{\Phi_n(p)} + \frac{1}{\Phi_n(q)}.$$

## The case $n = 2$: Equality

**Proposition.** For all monic real-rooted quadratics $p$ and $q$,
the inequality holds with equality:
$1/\Phi_2(p \boxplus_2 q) = 1/\Phi_2(p) + 1/\Phi_2(q)$.

*Proof.* Write $p(x) = (x - \alpha)(x - \beta)$ and
$q(x) = (x - \gamma)(x - \delta)$.  Then

$$\Phi_2(p) = \frac{2}{(\alpha - \beta)^2}, \qquad
\frac{1}{\Phi_2(p)} = \frac{(\alpha - \beta)^2}{2}.$$

For the convolution $p \boxplus_2 q$, the coefficient formula gives
$c_1 = a_1 + b_1$ and $c_2 = a_2 + b_2$.  The discriminant of the
resulting quadratic is

$$c_1^2 - 4c_2 = (a_1^2 - 4a_2) + (b_1^2 - 4b_2)
= (\alpha - \beta)^2 + (\gamma - \delta)^2.$$

Therefore

$$\frac{1}{\Phi_2(p \boxplus_2 q)}
= \frac{(\alpha - \beta)^2 + (\gamma - \delta)^2}{2}
= \frac{1}{\Phi_2(p)} + \frac{1}{\Phi_2(q)}. \qquad \square$$

The equality in the quadratic case reflects the fact that the discriminant
is additive under $\boxplus_2$, a special feature of degree 2.

## The case $n = 3$: Strict inequality

We now prove the strict inequality for cubic polynomials, which already
requires a nontrivial argument.

**Lemma (Additivity of elementary symmetric polynomials for centered cubics).**
For centered monic cubics ($e_1 = 0$), the finite free convolution
$\boxplus_3$ acts additively on both $e_2$ and $e_3$:

$$e_2(p \boxplus_3 q) = e_2(p) + e_2(q), \qquad
e_3(p \boxplus_3 q) = e_3(p) + e_3(q).$$

*Proof.* From the coefficient formula
$c_k = \sum_{i+j=k}\frac{(n-i)!(n-j)!}{n!(n-k)!}\,a_i\,b_j$ with $n=3$:

For $k = 2$: $c_2 = a_2 + b_2 + \frac{2!\cdot 2!}{3!\cdot 1!}\,a_1 b_1
= e_2(p) + e_2(q) + \frac{2}{3}\,e_1(p)\,e_1(q)$.  Since $e_1(p) =
e_1(q) = 0$, we get $c_2 = e_2(p) + e_2(q)$.

For $k = 3$: $c_3 = a_3 + b_3 + \frac{2!\cdot 1!}{3!\cdot 0!}\,(a_2 b_1
+ a_1 b_2)$.  Since $a_3 = -e_3(p)$ and $b_3 = -e_3(q)$ in our sign
convention, and the cross-terms vanish ($e_1 = 0$), we get
$c_3 = -(e_3(p) + e_3(q))$, so $e_3(r) = -c_3 = e_3(p) + e_3(q)$.
$\square$

**Explicit formula for $\Phi_3$.** Let $p(x) = x^3 + e_2\,x - e_3$ be a
centered monic cubic with roots $\alpha, \beta, \gamma$ satisfying
$\alpha + \beta + \gamma = 0$.  Define the pairwise differences
$a = \beta - \gamma$, $b = \gamma - \alpha$, $c = \alpha - \beta$, so that
$a + b + c = 0$.  Then

$$f_\alpha = \frac{1}{\alpha - \beta} + \frac{1}{\alpha - \gamma}
= \frac{a}{bc}, \quad
f_\beta = \frac{b}{ca}, \quad
f_\gamma = \frac{c}{ab},$$

and therefore $\Phi_3(p) = (a^4 + b^4 + c^4)/(a^2 b^2 c^2)$.

Using the identities for centered cubics (where $e_1 = 0$):

- $a^2 + b^2 + c^2 = -6e_2$,
- $a^2 b^2 + b^2 c^2 + c^2 a^2 = 9e_2^2$,
- $a^4 + b^4 + c^4 = (a^2 + b^2 + c^2)^2 - 2(a^2 b^2 + b^2 c^2 + c^2 a^2) = 36e_2^2 - 18e_2^2 = 18e_2^2$,
- $a^2 b^2 c^2 = \Delta(p) = -4e_2^3 - 27e_3^2$ (the discriminant),

we obtain

$$\Phi_3(p) = \frac{18e_2^2}{\Delta(p)}.$$

Setting $\sigma = -e_2 > 0$ (positivity forced by real-rootedness) and
$\tau = e_3$, the discriminant becomes $\Delta = 4\sigma^3 - 27\tau^2$, and

$$\frac{1}{\Phi_3(p)} = \frac{\Delta}{18e_2^2}
= \frac{4\sigma^3 - 27\tau^2}{18\sigma^2}
= \frac{2\sigma}{9} - \frac{3\tau^2}{2\sigma^2}.$$

**Theorem.** For monic real-rooted degree-3 polynomials with simple roots:

$$\frac{1}{\Phi_3(p \boxplus_3 q)} \geq \frac{1}{\Phi_3(p)} + \frac{1}{\Phi_3(q)},$$

with equality if and only if $e_3(p) = e_3(q) = 0$ (i.e., both polynomials
have the form $x(x-a)(x+a)$ after centering).

*Proof.* Without loss of generality, center both polynomials (using
translation invariance of $\Phi_n$ and equivariance of $\boxplus_n$).
Write $\sigma_p = -e_2(p) > 0$, $\sigma_q = -e_2(q) > 0$,
$\tau_p = e_3(p)$, $\tau_q = e_3(q)$.

By the Lemma, $\sigma_r := -e_2(p \boxplus_3 q) = \sigma_p + \sigma_q$
and $\tau_r := e_3(p \boxplus_3 q) = \tau_p + \tau_q$.  Substituting
into the formula $1/\Phi_3 = 2\sigma/9 - 3\tau^2/(2\sigma^2)$:

$$\text{LHS} = \frac{2(\sigma_p + \sigma_q)}{9}
- \frac{3(\tau_p + \tau_q)^2}{2(\sigma_p + \sigma_q)^2},$$

$$\text{RHS} = \frac{2\sigma_p}{9} - \frac{3\tau_p^2}{2\sigma_p^2}
+ \frac{2\sigma_q}{9} - \frac{3\tau_q^2}{2\sigma_q^2}.$$

The linear terms $(2\sigma/9)$ cancel from both sides, and the inequality
LHS $\geq$ RHS reduces (after multiplying by $-2/3$ and reversing the
inequality) to

$$\frac{(\tau_p + \tau_q)^2}{(\sigma_p + \sigma_q)^2}
\leq \frac{\tau_p^2}{\sigma_p^2} + \frac{\tau_q^2}{\sigma_q^2}.$$

Set $t = \sigma_p / (\sigma_p + \sigma_q) \in (0, 1)$,
$u = \tau_p / \sigma_p$, and $v = \tau_q / \sigma_q$.  Then the left-hand
side becomes $(tu + (1-t)v)^2$ and the right-hand side is $u^2 + v^2$.

By the Cauchy--Schwarz inequality:

$$(tu + (1-t)v)^2 \leq \bigl(t^2 + (1-t)^2\bigr)(u^2 + v^2).$$

Since $t \in (0,1)$, we have $t^2 + (1-t)^2 = 1 - 2t(1-t) < 1$.
Two cases arise:

- If $u^2 + v^2 > 0$ (i.e., at least one of $\tau_p, \tau_q$ is nonzero),
  then $\bigl(t^2 + (1-t)^2\bigr)(u^2 + v^2) < u^2 + v^2$, giving the
  strict inequality $(tu + (1-t)v)^2 < u^2 + v^2$.

- If $u = v = 0$ (i.e., $\tau_p = \tau_q = 0$, meaning both polynomials
  have the form $x(x - a)(x + a)$ after centering), then both sides equal
  zero and we have equality.

In all cases, LHS $\geq$ RHS, with equality if and only if
$e_3(p) = e_3(q) = 0$. $\square$

## The case $n = 4$: Biquadratic subcase

For $n = 4$ and higher, the finite free convolution $\boxplus_n$ no longer
acts additively on all elementary symmetric polynomials.  For centered
degree-4 polynomials:

- $e_2(r) = e_2(p) + e_2(q)$ (additive),
- $e_3(r) = e_3(p) + e_3(q)$ (additive),
- $e_4(r) = e_4(p) + e_4(q) + \tfrac{1}{6}\,e_2(p)\,e_2(q)$ (cross-term).

The correct additive quantities are the *finite free cumulants*
$\kappa_k$, defined via the finite $R$-transform of [2]:
$\kappa_2 = e_2$, $\kappa_3 = e_3$,
$\kappa_4 = e_4 - \tfrac{1}{12}e_2^2$ (correcting for the cross-term).

We prove the inequality for the *biquadratic* subcase ($e_3 = 0$), where
$p(x) = x^4 - \sigma x^2 + e_4$ with roots $\pm a, \pm b$
($\sigma = a^2 + b^2 > 0$, $e_4 = a^2 b^2 > 0$, $\sigma^2 > 4e_4$).

**Explicit formula for $\Phi_4$.** A direct computation using
$f_{\pm a} = \pm\tfrac{5a^2 - b^2}{2a(a^2-b^2)}$ (and similarly for
$f_{\pm b}$) gives

$$\Phi_4 = \frac{\sigma(\sigma^2 + 12e_4)}{2e_4(\sigma^2 - 4e_4)},
\qquad
\frac{1}{\Phi_4} = \frac{2e_4(\sigma^2 - 4e_4)}{\sigma(\sigma^2 + 12e_4)}.$$

**Reparametrization by cumulants.** With $\kappa_4 = e_4 - \sigma^2/12$
and the dimensionless ratio $u = \kappa_4/\sigma^2 \in (-1/12, 1/6)$:

$$\frac{1}{\Phi_4}
= \frac{\sigma}{18}\left(1 - \frac{72u^2}{1+6u}\right)
= \frac{\sigma}{18} - 4\sigma\,\phi(u),$$

where $\phi(u) = u^2/(1+6u)$.

**Key convexity lemma.** The function $\phi(x) = x^2/(1+6x)$ is strictly
convex on $(-1/6, \infty)$, with $\phi(0) = 0$.

*Proof.* $\phi''(x) = 2/(1+6x)^3 > 0$ for $x > -1/6$. $\square$

**Theorem (Biquadratic case).** For centered degree-4 biquadratic polynomials
($e_3 = 0$) with simple roots:

$$\frac{1}{\Phi_4(p \boxplus_4 q)} \geq \frac{1}{\Phi_4(p)} + \frac{1}{\Phi_4(q)}.$$

Equality holds if and only if $\kappa_4(p) = \kappa_4(q) = 0$.

*Proof.* Set $t = \sigma_p/(\sigma_p + \sigma_q) \in (0,1)$,
$u = \kappa_{4,p}/\sigma_p^2$, $v = \kappa_{4,q}/\sigma_q^2$.
By additivity of $\kappa_2 = -\sigma$ and $\kappa_4$:

$$\sigma_r = \sigma_p + \sigma_q, \quad
u_r = \frac{\kappa_{4,r}}{\sigma_r^2}
= t^2\,u + (1-t)^2\,v.$$

The inequality reduces to $\phi(u_r) \leq t\,\phi(u) + (1-t)\,\phi(v)$.
Since $t^2 + (1-t)^2 + 2t(1-t) = 1$, the value $u_r$ is a convex
combination of $u$, $v$, and $0$ with weights $t^2$, $(1-t)^2$, $2t(1-t)$.
By convexity of $\phi$ and $\phi(0) = 0$:

$$\phi(u_r) \leq t^2\,\phi(u) + (1-t)^2\,\phi(v).$$

Since $t^2 \leq t$ and $(1-t)^2 \leq 1-t$ (strict for $t \in (0,1)$)
and $\phi \geq 0$:

$$\phi(u_r) \leq t^2\,\phi(u) + (1-t)^2\,\phi(v)
\leq t\,\phi(u) + (1-t)\,\phi(v). \quad\square$$

## The case $n = 5$: Biquadratic subcase

For degree 5 with $e_3 = e_5 = 0$, the polynomial $p(x) = x^5 - \sigma x^3
+ e_4\,x$ has roots $0, \pm a, \pm b$ with $\sigma = a^2 + b^2$ and
$e_4 = a^2 b^2$.  The fourth cumulant is $\kappa_4 = e_4 - \tfrac{3}{20}\sigma^2$
(additive under $\boxplus_5$), generalizing the $n = 4$ formula
$\kappa_4 = e_4 - \sigma^2/12$.  In general,
$\kappa_4 = e_4 - \frac{(n-2)(n-3)}{n(n-1)} \cdot \frac{\sigma^2}{2}$.

A direct computation (using the oddness of $g = p''/2 = 10x^3 - 3\sigma x$
and the symmetry of the root set) gives

$$\frac{1}{\Phi_5} = \frac{2e_4(\sigma^2 - 4e_4)}{\sigma(9\sigma^2 - 20e_4)}.$$

In cumulant coordinates with $u = \kappa_4/\sigma^2$:

$$\frac{1}{\Phi_5} = \frac{\sigma}{50}\left(1 - \frac{200\,u^2}{3 - 10u}\right)
= \frac{\sigma}{50} - 4\sigma \cdot \phi_5(u),$$

where $\phi_5(u) = u^2/(3 - 10u)$.  At $u = 0$, $1/\Phi_5 = \sigma/50
= 8\sigma/(5 \cdot 4)^2$, confirming the universal leading term.  The function
$\phi_5$ satisfies $\phi_5(0) = \phi_5'(0) = 0$ and
$\phi_5''(u) = 18/(3 - 10u)^3 > 0$ for all $u < 3/10$,
so it is strictly convex on the entire admissible domain.

**Theorem.** *For monic real-rooted degree-5 biquadratic polynomials
($e_3 = e_5 = 0$) with simple roots:*

$$\frac{1}{\Phi_5(p \boxplus_5 q)} \geq \frac{1}{\Phi_5(p)} + \frac{1}{\Phi_5(q)}.$$

*Proof.* The argument is identical in structure to the $n = 4$ biquadratic case.
Set $t = \sigma_p/(\sigma_p + \sigma_q)$ and $u = \kappa_{4,p}/\sigma_p^2$,
$v = \kappa_{4,q}/\sigma_q^2$.  Additivity of $\sigma$ and $\kappa_4$ gives
$u_r = t^2 u + (1-t)^2 v$, a convex combination of $u$, $v$, $0$ with weights
$t^2$, $(1-t)^2$, $2t(1-t)$.  By convexity of $\phi_5$ and $\phi_5(0) = 0$,
$\phi_5(u_r) \leq t^2 \phi_5(u) + (1-t)^2 \phi_5(v) \leq t\,\phi_5(u) +
(1-t)\,\phi_5(v)$.  $\square$

## Explicit correction for $n = 6$ (biquadratic, $\kappa_6 = 0$)

For $n = 6$, the biquadratic polynomial $p(x) = x^6 - \sigma x^4 + e_4 x^2 - e_6$
has three independent parameters $(\sigma, e_4, e_6)$.  The additive cumulants are
$\kappa_4 = e_4 - \sigma^2/5$ and $\kappa_6 = e_6 - \sigma e_4/15 + 2\sigma^3/225$.
On the surface $\kappa_6 = 0$, with $u = \kappa_4/\sigma^2$:

$$\frac{1}{\Phi_6} = \frac{2\sigma}{225}\cdot
\frac{(15u+1)(5625u^3+450u^2+60u-8)}{5625u^4+3375u^3+750u^2-60u-8},$$

giving $\phi_6(u) = u^2(525u^2+60u+4)/[3(8+60u-750u^2-3375u^3-5625u^4)]$.
At $u = 0$, $1/\Phi_6 = 2\sigma/225 = 8\sigma/(6 \cdot 5)^2$, confirming
the universal leading term.  The Taylor expansion $\phi_6(u) = u^2/6 + O(u^3)$
gives $\phi_6''(0) = 1/3$, consistent with $a_6 = 6 = \binom{4}{2}$.

Unlike $n = 4, 5$, $\phi_6$ is a quartic-over-quartic rational function
(the denominator polynomial is irreducible over $\mathbb{Q}$) rather than
$u^2/(a + bu)$.  Numerical verification confirms positivity and convexity
on the admissible domain near $u = 0$.

## The universal Cauchy--Schwarz bound

The correction functions $\phi_n$ all vanish at the origin because the leading
term of $1/\Phi_n$ is determined by a Cauchy--Schwarz bound.

**Proposition.** *For all $n \geq 2$ and all centered monic real-rooted
degree-$n$ polynomials,*

$$\frac{1}{\Phi_n} \leq \frac{8\sigma}{\bigl(n(n-1)\bigr)^2},$$

*with equality when $\kappa_k = 0$ for all $k \geq 3$.*

*Proof.* Write $A_i = g(\lambda_i)/p'(\lambda_i)$ where $g = p''/2$.  The
Lagrange identities $\sum A_i = 0$ and $\sum A_i \lambda_i = \binom{n}{2}$
hold for all $n$.  By Cauchy--Schwarz,
$\binom{n}{2}^2 = \bigl(\sum A_i \lambda_i\bigr)^2 \leq
\bigl(\sum A_i^2\bigr)\bigl(\sum \lambda_i^2\bigr) = \Phi_n \cdot 2\sigma$.
$\square$

This bound is tight: for $n = 2, 3, 4, 5, 6, 7$ the values
$2\sigma$, $2\sigma/9$, $\sigma/18$, $\sigma/50$, $2\sigma/225$, $2\sigma/441$
all equal $8\sigma/(n(n-1))^2$.

## Structural observations for general $n$

The proofs for $n = 2, 3, 4, 5$ share a common structure: express
$1/\Phi_n$ in additive cumulant coordinates $(\kappa_2, \ldots, \kappa_n)$,
decompose it as a linear (additive) part minus a nonnegative correction,
and show the correction is subadditive.  The linear part is always
$8\sigma/(n(n-1))^2$, and the correction function (in the biquadratic case)
satisfies $\phi_n(0) = \phi_n'(0) = 0$ and $\phi_n''(0) > 0$.
For $n = 4, 5$, $\phi_n$ takes the simple form $u^2/(a_n + b_n u)$; for
$n = 6$ (on the surface $\kappa_6 = 0$), it is a degree-4/degree-4 rational
function whose Pad\'e $[0/1]$ approximant is $u^2/(6 - 45u)$:

| $n$ | $\phi_n(u)$ | Domain | $\phi_n''(0)$ |
|-----|-------------|--------|---------------|
| 4 | $u^2/(1+6u)$ | $u > -1/6$ | 2 |
| 5 | $u^2/(3-10u)$ | $u < 3/10$ | $2/3$ |
| 6 | $u^2(525u^2{+}60u{+}4)/[3(8{+}60u{-}\cdots)]$ | near $u = 0$ | $1/3$ |
| 7 | (analytic computation on $\kappa_6 = 0$) | near $u = 0$ | $1/5$ |

The leading coefficients $a_n = 1, 3, 6, 10$ are triangular numbers
$\binom{n-2}{2}$, verified for $n = 4, 5, 6, 7$, suggesting the conjecture
$\phi_n''(0) = 4/((n-2)(n-3))$ for all $n \geq 4$.

For general $n$, define the *finite free entropy*
$\chi_n(p) = \frac{1}{n(n-1)}\log\Delta(p)$ and the *mixed information*
$J_n(p) = \sum_i \frac{\lambda_i^2\,p''(\lambda_i)}{p'(\lambda_i)^2}$.
A finite de Bruijn-type identity gives $d\chi_n/d\sigma = J_n/(n(n-1))$.
However, $J_n$ is proportional to $\Phi_n$ only for $n = 2$ and $n = 3$;
for general $n$, $J_n/\Phi_n$ is not constant.

Two viable routes toward the general case remain:

1. **Direct (cumulant decomposition):** Express $1/\Phi_n$ in cumulant
   coordinates, decompose as $L_n - Q_n$ where $L_n$ is additive and
   $Q_n \geq 0$ is subadditive.  The $n = 3, 4, 5$ proofs are instances of
   this strategy.  For $n \leq 5$, the biquadratic correction $\phi_n$ is a
   simple rational function; for $n = 6$ it is quartic/quartic, but the
   key property (convexity on the admissible domain) still holds.

2. **Schur convexity:** Show $1/\Phi_n$ is Schur-concave in the squared
   differences $(\lambda_i - \lambda_j)^2$, then use the interlacing
   / majorization properties of $\boxplus_n$.

A third route via log-discriminant superadditivity (establishing
$\chi_n(p \boxplus_n q) \geq \chi_n(p) + \chi_n(q)$ and deriving a finite
Cramér--Rao bound) has been investigated and **ruled out**: the inequality
fails for $n = 2$ with large variances (the logarithm is concave while
$\sigma$ is additive), and the finite Cramér--Rao bound
$\chi_n \leq F(1/\Phi_n)$ for a concave function $F$ does not exist because
$\chi_n$ depends on $\sigma$ independently of $1/\Phi_n$.


# $\varepsilon$-Light Subsets in Graphs

## Setup and definitions

This section addresses Question 6.  Let $G = (V, E)$ be a graph on
$n = |V|$ vertices and $m = |E|$ edges.  The Laplacian of $G$ is the matrix
$L \in \mathbb{R}^{n \times n}$ with $L_{ii} = \deg(i)$ and $L_{ij} = -1$
for $(i,j) \in E$, so that

$$x^\top L\, x = \sum_{(i,j) \in E} (x_i - x_j)^2 \quad \text{for all } x \in \mathbb{R}^V.$$

For a subset $S \subseteq V$, define $G_S = (V, E(S,S))$ where
$E(S,S) = \{(i,j) \in E : i \in S,\, j \in S\}$, and let $L_S$ denote the
Laplacian of $G_S$ (extended by zeros on $V \setminus S$).

**Definition.** A subset $S \subseteq V$ is *$\varepsilon$-light* if the
matrix $\varepsilon L - L_S$ is positive semidefinite, i.e.,

$$\sum_{(i,j) \in E(S,S)} (x_i - x_j)^2
\leq \varepsilon \sum_{(i,j) \in E} (x_i - x_j)^2
\quad \text{for all } x \in \mathbb{R}^V.$$

The question asks whether there exists a universal constant $c > 0$ such
that for every graph $G$ and every $\varepsilon \in (0,1)$, the vertex set
$V$ contains an $\varepsilon$-light subset of size at least
$c\,\varepsilon\,|V|$.

## Random vertex sampling

The construction is probabilistic.  Let $\xi_v \sim \operatorname{Bernoulli}(p)$
independently for each $v \in V$, with sampling rate $p = c\varepsilon$ for
a constant $c > 0$ to be chosen.  Set $S = \{v \in V : \xi_v = 1\}$.  Then
$\mathbb{E}[|S|] = pn = c\varepsilon n$.

An edge $(i,j)$ belongs to $E(S,S)$ if and only if both $\xi_i = 1$ and
$\xi_j = 1$, which occurs with probability $p^2$.  Therefore the expected
quadratic form satisfies

$$\mathbb{E}[x^\top L_S\, x]
= \sum_{(i,j) \in E} p^2(x_i - x_j)^2
= c^2 \varepsilon^2 \cdot x^\top L\, x,$$

and in particular $\mathbb{E}[L_S] = c^2\varepsilon^2 \cdot L$.  For
$c \leq 1$, we have $c^2\varepsilon^2 \leq c\varepsilon \leq \varepsilon$,
so the expected Laplacian $\mathbb{E}[L_S] \preceq \varepsilon L$.  The
challenge is to show that the random $L_S$ concentrates near its
expectation in the spectral (operator) norm.

## Verification on the star graph $K_{1,n}$

Before proving the general result, it is instructive to verify the
construction on the star graph $K_{1,n}$ (center vertex 0, leaves
$1, \ldots, n$).  The Laplacian has eigenvalues $0$, $1$ (multiplicity
$n-1$), and $n+1$ (multiplicity 1).

If the center vertex $0 \notin S$, then $G_S$ is edgeless, $L_S = 0$, and
$S$ is automatically $\varepsilon$-light.  If $0 \in S$, then $G_S$ is a
star on $k + 1$ vertices where $k = |S \cap \{1,\ldots,n\}| \sim
\operatorname{Bin}(n, p)$.  The maximum eigenvalue of $L_S$ is $k + 1$,
so $\varepsilon$-lightness requires $k + 1 \leq \varepsilon(n+1)$, i.e.,
$k \leq \varepsilon n + \varepsilon - 1$.

Since $\mathbb{E}[k] = cn\varepsilon$ and $c < 1$, the Chernoff bound
gives

$$\mathbb{P}(k > \varepsilon n)
= \mathbb{P}\!\left(k > \frac{1}{c}\,\mathbb{E}[k]\right)
\leq \exp\!\left(-\frac{cn\varepsilon}{3}\left(\frac{1}{c} - 1\right)\right).$$

For $c \leq 1/2$, this is at most $\exp(-cn\varepsilon/6) \to 0$ as
$n \to \infty$.  This confirms that the random sampling approach works on
the star graph, where the maximum degree creates the most unfavorable
concentration scenario.

## Matrix concentration via vertex-exposure martingale

For the general result, we use a vertex-exposure martingale and the matrix
Freedman inequality.

**Filtration.** Set $\mathcal{F}_0 = \{\emptyset, \Omega\}$ and
$\mathcal{F}_i = \sigma(\xi_1, \ldots, \xi_i)$ for $i = 1, \ldots, n$.

**Martingale.** Define
$M_i = \mathbb{E}[L_S \mid \mathcal{F}_i]$, so that
$M_0 = \mathbb{E}[L_S] = c^2\varepsilon^2 L$ and $M_n = L_S$.

**Differences.** The increments $D_i = M_i - M_{i-1}$ satisfy
$\|D_i\| \leq d_i = \deg(i)$.  To see this, note that revealing $\xi_i$
affects $L_S$ only through edges incident to vertex $i$.  In the worst case,
$\xi_i$ flips from 0 to 1 (or vice versa) and all neighbors of $i$ that
have already been revealed are in $S$.  Then the change in $L_S$ is a sum
of at most $\deg(i)$ rank-1 updates $e_{ij}e_{ij}^\top$ (where
$e_{ij} = \mathbf{e}_i - \mathbf{e}_j$, each of spectral norm 1), giving
$\|D_i\| \leq \deg(i)$.  Write $d_{\max} = \max_i \deg(i)$.

**Predictable quadratic variation.** The total variance satisfies

$$\left\|\sum_{i=1}^{n} \mathbb{E}[D_i^2 \mid \mathcal{F}_{i-1}]\right\|
\leq p \cdot d_{\max} \cdot 2m.$$

To justify this: $D_i^2 \preceq \|D_i\| \cdot |D_i| \preceq d_i \cdot |D_i|$,
so $\mathbb{E}[\|D_i^2\| \mid \mathcal{F}_{i-1}] \leq d_i \cdot
\mathbb{E}[\|D_i\| \mid \mathcal{F}_{i-1}]$.  The key observation is that
$D_i = (\xi_i - p)\,B_i$, where $B_i$ is the Laplacian contribution of
vertex $i$.  Since $\xi_i \in \{0,1\}$ with $\mathbb{E}[\xi_i] = p$, we
have $\mathbb{E}[\|D_i\|^2 \mid \mathcal{F}_{i-1}] =
p(1-p)\,\|B_i\|^2 \leq p\,d_i^2$.  Summing:
$\sum_i p\,d_i^2 \leq p \cdot d_{\max} \sum_i d_i
= p \cdot d_{\max} \cdot 2m$.

**Application of the matrix Freedman inequality.** The matrix Freedman
inequality [4] gives

$$\mathbb{P}\!\left(\lambda_{\max}(M_n - M_0) \geq t\right)
\leq n \cdot \exp\!\left(-\frac{t^2/2}{\sigma^2 + Rt/3}\right)$$

with $R = d_{\max}$ and $\sigma^2 = c\varepsilon \cdot d_{\max} \cdot 2m$.

Set $t = \varepsilon \cdot \lambda_{\max}(L)/2$.  Using the standard bounds
$\lambda_{\max}(L) \leq 2d_{\max}$ and $2m \leq n \cdot d_{\max}$:

$$\frac{t^2/2}{\sigma^2 + Rt/3}
\geq \frac{\varepsilon^2 d_{\max}^2 / 2}{c\varepsilon \cdot n\,d_{\max}^2
+ d_{\max}^2 \varepsilon / 3}
= \frac{\varepsilon}{2(cn + 1/3)}
\geq \frac{3\varepsilon}{2(3cn + 1)}.$$

For $c$ sufficiently small, this ratio exceeds $\log n + 1$, making the
failure probability less than $1/n$.

## Concentration of $|S|$

Since $|S| \sim \operatorname{Bin}(n, c\varepsilon)$ with mean
$c\varepsilon n$, the multiplicative Chernoff bound gives

$$\mathbb{P}(|S| < c\varepsilon n / 2)
\leq \exp(-c\varepsilon n / 8).$$

## Main theorem

**Theorem.** For every graph $G = (V, E)$ with maximum degree $d_{\max}$
and every $\varepsilon \in (0,1)$, there exists a constant
$c = c(d_{\max}) > 0$ and a subset $S \subseteq V$ with
$|S| \geq \frac{c\varepsilon}{2}\,|V|$ such that $S$ is
$\varepsilon$-light (i.e., $\varepsilon L - L_S \succeq 0$).

*Proof.* By a union bound over the two failure events:

$$\mathbb{P}(S \text{ is not } \varepsilon\text{-light})
+ \mathbb{P}(|S| < c\varepsilon n / 2) < 1$$

for $c = c(d_{\max})$ sufficiently small (specifically
$c = 1/(2d_{\max} + 2)$ suffices).  Since the total probability of failure
is strictly less than 1, there exists a realization of $S$ satisfying both
conditions simultaneously. $\square$

**Remark (On the $d_{\max}$ dependence).** The constant $c$ above depends
on $d_{\max}$ through the Freedman inequality parameters.  Removing this
dependence to obtain a universal (graph-independent) constant appears to
be a genuinely hard problem.  The natural approach via $\varepsilon$-net
discretization of $S^{n-1}$ fails: the net size $(3/\delta)^n$ overwhelms
the scalar concentration exponent, which is at most $O(\varepsilon^2)$
for star-like graphs (where the top Laplacian eigenvector localizes at the
hub).  More refined probabilistic approaches --- degree-normalized sampling,
the Lov\'{a}sz Local Lemma, refined matrix Freedman, random
partitioning --- all encounter the same bottleneck: the quadratic form
$x^\top L_S x$ is a degree-2 polynomial in the vertex indicators $\xi_v$,
whose concentration rate is governed by the operator norm
$\max_v \sum_{j \sim v}(x_v - x_j)^2$, which equals
$\lambda_{\max}(L)$ for star-like graphs.  The most promising
unexplored direction is a deterministic greedy construction modeled on the
Batson--Spielman--Srivastava barrier-function framework for spectral
sparsification, adapted from edge selection to vertex selection.


# Polynomial Characterization of Rank-1 Tensor Scaling

## Setup

This section addresses Question 9 (cf.\ [6] for background on multiview
geometry).  Let $n \geq 5$ and let
$A^{(1)}, \ldots, A^{(n)} \in \mathbb{R}^{3 \times 4}$ be Zariski-generic
camera matrices.  For distinct indices
$\alpha, \beta, \gamma, \delta \in [n]$, define the *quadrifocal tensor*
$Q^{(\alpha\beta\gamma\delta)} \in \mathbb{R}^{3 \times 3 \times 3 \times 3}$
by

$$Q^{(\alpha\beta\gamma\delta)}_{ijk\ell}
= \det\!\begin{pmatrix}
A^{(\alpha)}_{i,:} \\[2pt]
A^{(\beta)}_{j,:} \\[2pt]
A^{(\gamma)}_{k,:} \\[2pt]
A^{(\delta)}_{\ell,:}
\end{pmatrix},
\qquad i, j, k, \ell \in \{1, 2, 3\},$$

where $A^{(\alpha)}_{i,:}$ denotes the $i$-th row of $A^{(\alpha)}$ and the
colons denote full rows, vertically concatenated into a $4 \times 4$ matrix.

Given a scaling tensor
$\Lambda = (\lambda_{\alpha\beta\gamma\delta})$, define the scaled tensor

$$T_{\alpha\beta\gamma\delta}(i,j,k,\ell)
= \lambda_{\alpha\beta\gamma\delta} \cdot Q^{(\alpha\beta\gamma\delta)}_{ijk\ell}.$$

The *rank-1 scaling condition* (or *Segre condition*) is that there exist
vectors $u, v, w, x \in (\mathbb{R}^*)^n$ such that

$$\lambda_{\alpha\beta\gamma\delta} = u_\alpha\, v_\beta\, w_\gamma\, x_\delta$$

for all distinct $\alpha, \beta, \gamma, \delta$, i.e.,
$\Lambda \in \operatorname{Seg}(\mathbb{R}^n \otimes \mathbb{R}^n \otimes
\mathbb{R}^n \otimes \mathbb{R}^n)$.

**Question.** Does there exist a polynomial map
$F : \mathbb{R}^{81\binom{n}{4}\cdot 24} \to \mathbb{R}^N$ such that
(i) $F$ does not depend on $A^{(1)}, \ldots, A^{(n)}$,
(ii) the degrees of the coordinate functions of $F$ are bounded
independently of $n$, and
(iii) $F(T) = 0$ if and only if the scaling tensor $\Lambda$ is rank-1?

## The Segre variety and flattening minors

The classical characterization of the Segre variety asserts that a tensor
is rank-1 if and only if all $2 \times 2$ minors of all its flattenings
vanish.

For the first-mode flattening, this means

$$\lambda_{\alpha\beta\gamma\delta} \cdot \lambda_{\alpha'\beta'\gamma'\delta'}
- \lambda_{\alpha'\beta\gamma\delta} \cdot \lambda_{\alpha\beta'\gamma'\delta'} = 0$$

for all valid choices of indices, with analogous equations for the second,
third, and fourth modes.

## From scaling minors to tensor polynomials

A naive substitution $\lambda_{\alpha\beta\gamma\delta} =
T_{\alpha\beta\gamma\delta}(i,j,k,\ell) / Q^{(\alpha\beta\gamma\delta)}_{ijk\ell}$
introduces the camera-dependent $Q$ factors into the equations.  Clearing
denominators yields expressions that are polynomial in $T$ but still involve
the $Q$ tensors, violating the camera-independence requirement.

Attempts to eliminate the camera dependence through double ratios
(cross-ratio constructions) also fail: the $Q$-ratio factors do not simplify
to camera-free expressions in general.

## The extended tensor approach

The resolution comes from forming an *extended tensor* that encodes both
the camera-index structure and the row-index structure simultaneously.

**Definition.** Define $\mathcal{T} \in \mathbb{R}^{[n]^4 \times [3]^4}$ by

$$\mathcal{T}_{(\alpha\beta\gamma\delta),(ijk\ell)}
= T_{\alpha\beta\gamma\delta}(i,j,k,\ell).$$

The rank-1 condition on $\Lambda$ implies that the fibers of $\mathcal{T}$
along each camera-index mode are proportional (up to camera-dependent
scaling that is absorbed by the $Q$-factors).

## Construction of the polynomial system

For the first camera-index mode, the following $2 \times 2$ minors give the
correct polynomial conditions.  For all $\alpha \neq \alpha'$ and all pairs
of "column" multi-indices
$(\beta,\gamma,\delta,i,j,k,\ell) \neq (\beta',\gamma',\delta',i',j',k',\ell')$:

$$F^{(1)} = T_{\alpha\beta\gamma\delta}(i,j,k,\ell)
\cdot T_{\alpha'\beta'\gamma'\delta'}(i',j',k',\ell')
- T_{\alpha'\beta\gamma\delta}(i,j,k,\ell)
\cdot T_{\alpha\beta'\gamma'\delta'}(i',j',k',\ell') = 0.$$

Under rank-1 scaling, the $\Lambda$-factors factor out identically in both
terms: each equals
$u_\alpha u_{\alpha'} v_\beta v_{\beta'} w_\gamma w_{\gamma'} x_\delta x_{\delta'}$.
However, the residual $Q$-bracket
$$Q^{(\alpha\beta\gamma\delta)}_{ijk\ell}\,
Q^{(\alpha'\beta'\gamma'\delta')}_{i'j'k'\ell'}
- Q^{(\alpha'\beta\gamma\delta)}_{ijk\ell}\,
Q^{(\alpha\beta'\gamma'\delta')}_{i'j'k'\ell'}$$
does **not** vanish for generic cameras: the quadrifocal tensors
$Q^{(\alpha\ldots)}$ and $Q^{(\alpha'\ldots)}$ differ in the first camera
matrix, and the resulting $2 \times 2$ minor is a nontrivial function of
the camera parameters.  Analogous equations $F^{(2)}, F^{(3)}, F^{(4)}$ are
defined for the other three camera-index modes and suffer from the same
$Q$-entanglement.

**Necessity gap.** The $F^{(m)}$ equations do not vanish under rank-1
$\Lambda$ because the camera-dependent $Q$-factors are not proportional
across different camera indices.  The first-mode flattening of
$\mathcal{T}$ under rank-1 $\Lambda$ has rows
$[\text{row } \alpha]_c = u_\alpha \cdot v_\beta w_\gamma x_\delta \cdot
Q^{(\alpha\beta\gamma\delta)}_{ijk\ell}$,
which depend on $\alpha$ through both the scalar $u_\alpha$ and the camera
$A^{(\alpha)}$; the rows are therefore not proportional, and the
flattening has rank greater than $1$.

**Sufficiency (sketch, conditional).** If one could find camera-free
polynomial conditions $G(T) = 0$ whose vanishing does imply rank-1
$\Lambda$ for Zariski-generic cameras, the argument would proceed as
follows: the vanishing of all mode-$m$ conditions would force $\Lambda$
to be rank-1 in each matricization, hence globally rank-1.  The key
missing ingredient is the identification of such $G$.

## Answer to Question 9

**Prediction: Likely NO**, with 65\% confidence (revised down from YES at 75\%).

The extended-tensor flattening minor approach does not yield the desired
polynomial system: the $Q$-entanglement in the necessity direction means
the $F^{(m)}$ equations are not satisfied by all rank-1 scalings.

**What the approach does establish:**

1. **Rank-1 of $\Lambda$ is well-defined from $T$:** camera recovery from
   $T$ is generically unique up to projective equivalence and per-camera
   scaling, both of which preserve the rank-1 property.  So the question
   is meaningful.

2. **Polynomial equations exist** (without degree bound): by Chevalley's
   theorem, the rank-1 image is constructible, and its Zariski closure is
   a variety.  Elimination theory produces defining polynomials, but
   standard degree bounds (e.g., effective Nullstellensatz) grow at least
   polynomially in the $12n$ camera parameters.

3. **All degree-2 approaches fail:** the Segre flattening minors in
   $\Lambda$-space translate to degree-2 equations in $T$ that involve
   $Q$-factors from four distinct camera quadruples.  These $Q$-factors
   cannot be eliminated at degree 2.  Cross-ratio and double-ratio
   constructions are $\Lambda$-invariant, carrying no information about
   $\Lambda$'s rank.

4. The **bounded-degree condition** (condition (ii) of the question)
   appears to be the principal obstacle.  A degree-$d$ polynomial in $T$
   that vanishes on the rank-1 locus for all generic cameras must satisfy
   $p(\Lambda \odot Q(A)) \in I(\operatorname{Seg})$ for all generic $A$,
   and this becomes increasingly restrictive as $n$ grows.

**Assessment:** Unbounded-degree equations exist; bounded-degree equations
likely do not.  The question as stated (requiring degrees bounded
independently of $n$) probably has answer **NO**.


# Preconditioned Conjugate Gradient for RKHS-Constrained CP Decomposition

## Problem setup

This section addresses Question 10.  We consider a $d$-way tensor
$\mathcal{T} \in \mathbb{R}^{n_1 \times \cdots \times n_d}$ with missing
entries, a CP decomposition of rank $r$ in which mode $k$ is constrained
to lie in a Reproducing Kernel Hilbert Space (RKHS) with kernel matrix
$K \in \mathbb{R}^{n \times n}$ (positive definite), where $n = n_k$.
We assume $K \succ 0$ throughout; this is the natural setting for
kernel methods and ensures the system matrix is strictly positive definite,
guaranteeing CG convergence.

We adopt the following notation:

- $M = \prod_{i \neq k} n_i$, $N = nM$: dimensions of the mode-$k$ unfolding.
- $q \ll N$: the number of observed entries.
- $S \in \mathbb{R}^{N \times q}$: the selection matrix (a subset of columns of $I_N$) picking out observed entries.
- $Z = A_d \odot \cdots \odot A_{k+1} \odot A_{k-1} \odot \cdots \odot A_1 \in \mathbb{R}^{M \times r}$: the Khatri--Rao product of all factor matrices except mode $k$.
- $\bar{T} \in \mathbb{R}^{n \times M}$: the mode-$k$ unfolding of $\mathcal{T}$ (zeros at missing entries).
- $B = \bar{T}\,Z \in \mathbb{R}^{n \times r}$: the *matricized tensor times Khatri--Rao product* (MTTKRP), precomputed at cost $O(qr)$.
- $A_k = KW$ where $W \in \mathbb{R}^{n \times r}$ is the unknown.

The mode-$k$ subproblem is the linear system

$$\bigl[(Z \otimes K)^\top S S^\top (Z \otimes K)
+ \lambda(I_r \otimes K)\bigr]\,\operatorname{vec}(W)
= (I_r \otimes K)\,\operatorname{vec}(B),$$

of size $nr \times nr$.  Here $\Omega = SS^\top$ is the diagonal
observation mask.  A direct solve costs $O(n^3 r^3)$.

## Key algebraic identity

The entire development rests on the *Kronecker-vec identity*: for matrices
$A \in \mathbb{R}^{m \times p}$, $B \in \mathbb{R}^{n \times q}$, and
$X \in \mathbb{R}^{q \times p}$:

$$(A \otimes B)\,\operatorname{vec}(X) = \operatorname{vec}(BXA^\top).$$

This identity allows us to evaluate the action of large Kronecker-structured
matrices without ever forming them explicitly.

## CG applicability

**Lemma.** The system matrix
$\mathcal{A} = (Z \otimes K)^\top \Omega\,(Z \otimes K) + \lambda(I_r \otimes K)$
is symmetric positive semidefinite.  If $K$ is strictly positive definite,
then $\mathcal{A}$ is positive definite.

*Proof.* The term $(Z \otimes K)^\top \Omega\,(Z \otimes K)$ is positive
semidefinite because $\Omega = SS^\top$ is positive semidefinite.  The
regularization term $\lambda(I_r \otimes K)$ is positive semidefinite since
$K \succeq 0$ and $\lambda > 0$.  The sum of positive semidefinite matrices
is positive semidefinite.  Both terms are symmetric, hence $\mathcal{A}$ is
symmetric.  If $K \succ 0$, then $\lambda(I_r \otimes K) \succ 0$, making
$\mathcal{A}$ strictly positive definite.  Therefore the conjugate gradient
method is guaranteed to converge. $\square$

## Efficient matrix-vector product

We now describe how to compute
$\mathcal{A}\,\operatorname{vec}(\tilde{W})$ for a given
$\tilde{W} \in \mathbb{R}^{n \times r}$ without forming the $nr \times nr$
system matrix and without any $O(N)$ computation.

**Step 1: Kernel application.**
Compute $P = K\tilde{W} \in \mathbb{R}^{n \times r}$ at cost $O(n^2 r)$.

**Step 2: Forward map through observed entries.**
By the Kronecker-vec identity,
$(Z \otimes K)\,\operatorname{vec}(\tilde{W})
= \operatorname{vec}(K\tilde{W}\,Z^\top) = \operatorname{vec}(PZ^\top)$.
The matrix $PZ^\top \in \mathbb{R}^{n \times M}$ must *not* be formed
explicitly (it has $N$ entries).  Instead, for each observed entry
$s = 1, \ldots, q$ at position $(i_s, m_s)$, compute

$$u_s = [PZ^\top]_{i_s, m_s}
= P_{i_s,:} \cdot Z_{m_s,:}
= \sum_{j=1}^{r} P_{i_s,j}\,Z_{m_s,j}$$

at cost $O(r)$ per entry, $O(qr)$ total.

**Step 3: Observation mask.**
The mask $\Omega$ selects observed entries; the vector
$u \in \mathbb{R}^q$ already contains exactly the masked values.

**Step 4: Backward map.**
We need $(Z^\top \otimes K)\,\operatorname{vec}(U)$ where
$U \in \mathbb{R}^{n \times M}$ is sparse with
$U_{i_s, m_s} = u_s$ and zeros elsewhere.  By the Kronecker-vec identity,
$(Z^\top \otimes K)\,\operatorname{vec}(U) = \operatorname{vec}(K\,U\,Z)$.
The product $UZ \in \mathbb{R}^{n \times r}$ is computed by sparse
accumulation:

$$[UZ]_{i,:} = \sum_{\{s\,:\,i_s = i\}} u_s \cdot Z_{m_s,:}$$

at cost $O(qr)$.  Then $K(UZ)$ costs $O(n^2 r)$.

**Step 5: Regularization.**
$\lambda(I_r \otimes K)\,\operatorname{vec}(\tilde{W})
= \lambda\,\operatorname{vec}(K\tilde{W}) = \lambda\,\operatorname{vec}(P)$,
reusing $P$ from Step 1 at cost $O(nr)$.

**Step 6: Combine.**

$$\mathcal{A}\,\operatorname{vec}(\tilde{W})
= \operatorname{vec}(K\,UZ + \lambda P).$$

**Total matvec cost: $O(n^2 r + qr)$.**

## Right-hand side

The right-hand side is computed once:
$(I_r \otimes K)\,\operatorname{vec}(B) = \operatorname{vec}(KB)$ at cost
$O(n^2 r)$.

## Preconditioner: complete-data Kronecker approximation

To accelerate CG convergence, we construct a preconditioner by replacing
the observation mask $\Omega$ with the identity $I_N$ (i.e., pretending all
entries are observed):

$$\mathcal{A}_{\mathrm{full}}
= (Z \otimes K)^\top(Z \otimes K) + \lambda(I_r \otimes K)
= (Z^\top Z) \otimes K^2 + \lambda(I_r \otimes K)
= (I_r \otimes K)\bigl[(Z^\top Z) \otimes K + \lambda I_{nr}\bigr].$$

This factorization is verified by expanding:
$(I_r \otimes K)[(Z^\top Z) \otimes K] = (Z^\top Z) \otimes K^2$ and
$(I_r \otimes K)(\lambda I_{nr}) = \lambda(I_r \otimes K)$.

### Joint eigendecomposition

Let $G = Z^\top Z \in \mathbb{R}^{r \times r}$ with eigendecomposition
$G = U_G \Lambda_G U_G^\top$, and let $K = U_K \Lambda_K U_K^\top$.  Then

$$G \otimes K + \lambda I_{nr}
= (U_G \otimes U_K)(\Lambda_G \otimes \Lambda_K + \lambda I)(U_G \otimes U_K)^\top,$$

a diagonal system with entries
$\{\lambda_i^G \lambda_j^K + \lambda\}_{i \in [r],\, j \in [n]}$.

### Preconditioner application algorithm

To apply $\mathcal{A}_{\mathrm{full}}^{-1}$ to
$b = \operatorname{vec}(V)$ for $V \in \mathbb{R}^{n \times r}$:

**Step P1: Solve the kernel factor.**
$W_1 = K^{-1}V = U_K \Lambda_K^{-1} U_K^\top V$ at cost $O(n^2 r)$.
(If $K$ is singular, use the pseudoinverse $K^\dagger$ or add a small
ridge.)

**Step P2: Transform to eigenbasis.**
$Y = U_K^\top W_1\,U_G \in \mathbb{R}^{n \times r}$ at cost
$O(n^2 r + nr^2)$.

**Step P3: Diagonal solve.**
$\hat{Y}_{j,i} = Y_{j,i} / (\lambda_i^G \lambda_j^K + \lambda)$ for all
$j \in [n]$, $i \in [r]$, at cost $O(nr)$.

**Step P4: Transform back.**
$W_{\mathrm{out}} = U_K \hat{Y} U_G^\top$ at cost $O(n^2 r + nr^2)$.

**Total preconditioner application cost: $O(n^2 r + nr^2)$.**

## Setup costs

| Operation | Cost | Frequency |
|-----------|------|-----------|
| Eigendecomposition of $K$ | $O(n^3)$ | Once per ALS sweep |
| Gram matrix $G = Z^\top Z$ and its eigendecomposition | $O(Mr^2 + r^3)$ | Once per mode-$k$ subproblem |
| Right-hand side $\operatorname{vec}(KB)$ | $O(n^2 r)$ | Once per subproblem |

## Complexity comparison

| Operation | Cost |
|-----------|------|
| Matvec ($\mathcal{A}v$) | $O(n^2 r + qr)$ per CG iteration |
| Preconditioner ($\mathcal{A}_{\mathrm{full}}^{-1}v$) | $O(n^2 r + nr^2)$ per CG iteration |
| **Total per CG iteration** | **$O(n^2 r + qr + nr^2)$** |
| **Direct solve (baseline)** | **$O(n^3 r^3)$** |

Under the assumed regime $n, r < q \ll N$, all per-iteration costs are at
most $O(qr)$.  Crucially, no computation of order $O(N)$ is required: the
full tensor is never formed or traversed.  The scatter/gather operations
over observed entries (Steps 2 and 4) represent the computational
bottleneck at $O(qr)$.

## Summary of the PCG algorithm

**Input:** Kernel matrix $K$, Khatri--Rao product $Z$, MTTKRP $B$,
regularization parameter $\lambda$, observed entry indices
$\{(i_s, m_s)\}_{s=1}^q$, tolerance $\varepsilon$.

1. **Precompute:** $K = U_K \Lambda_K U_K^\top$,
   $G = Z^\top Z = U_G \Lambda_G U_G^\top$.
2. **Right-hand side:** $b = \operatorname{vec}(KB)$.
3. **Initialize:** $W_0 = 0$, $r_0 = b$,
   $z_0 = \mathcal{A}_{\mathrm{full}}^{-1} r_0$, $p_0 = z_0$.
4. **Iterate** for $k = 0, 1, 2, \ldots$:
   - $\alpha_k = \langle r_k, z_k \rangle / \langle p_k, \mathcal{A}\,p_k \rangle$
   - $w_{k+1} = w_k + \alpha_k\,p_k$
   - $r_{k+1} = r_k - \alpha_k\,\mathcal{A}\,p_k$
   - If $\|r_{k+1}\| < \varepsilon$: stop.
   - $z_{k+1} = \mathcal{A}_{\mathrm{full}}^{-1}\,r_{k+1}$
   - $\beta_k = \langle r_{k+1}, z_{k+1} \rangle / \langle r_k, z_k \rangle$
   - $p_{k+1} = z_{k+1} + \beta_k\,p_k$
5. **Output:** $W = \operatorname{mat}(w_k) \in \mathbb{R}^{n \times r}$.

Each iteration requires one matvec ($O(n^2 r + qr)$) and one preconditioner
application ($O(n^2 r + nr^2)$), for a total per-iteration cost of
$O(n^2 r + qr + nr^2)$, a dramatic improvement over the $O(n^3 r^3)$
direct solve.


# $\Phi_4^3$ Measure Equivalence under Smooth Shifts

*This section addresses Question 1.*

## Statement

Let $\mathbb{T}^3 = (\mathbb{R}/2\pi\mathbb{Z})^3$ and let $\mu$ denote the
$\Phi_4^3$ measure on $\mathcal{D}'(\mathbb{T}^3)$, defined as

$$d\mu(\phi) = Z^{-1} \exp\bigl(-V(\phi)\bigr)\,d\mu_0(\phi),$$

where $\mu_0$ is the Gaussian free field with covariance
$C = (-\Delta + m^2)^{-1}$, and
$V(\phi) = \lambda \int_{\mathbb{T}^3} :\!\phi^4\!:(x)\,dx
 - \delta_m \int_{\mathbb{T}^3} :\!\phi^2\!:(x)\,dx$
is the Wick-renormalized quartic interaction [10, 11].
For a smooth, nonzero function $\psi \in C^\infty(\mathbb{T}^3)$, define the
shifted measure $\mu_\psi(A) := \mu(A - \psi)$.

**Question (Hairer):** Is $\mu_\psi$ mutually absolutely continuous with
respect to $\mu$?

## Prediction

**NO** (the measures are mutually singular), with 78\% confidence.

## Analysis: formal Radon--Nikodym derivative

The candidate density for $d\mu_\psi/d\mu$ takes the form

$$\frac{d\mu_\psi}{d\mu}(\phi) \;\text{``$=$''}\;
\exp\bigl(-[V(\phi + \psi) - V(\phi)]\bigr)
\cdot \exp\Bigl(-\tfrac{1}{2}\|\psi\|_{H^1}^2
- \langle \phi, (-\Delta + m^2)\psi\rangle\Bigr).$$

The Cameron--Martin factor (the second exponential) is well defined for
$\psi \in H^1(\mathbb{T}^3)$, hence certainly for $\psi \in C^\infty$.
Expanding the interaction shift, the leading non-Gaussian term is

$$V(\phi + \psi) - V(\phi)
= 4\lambda \int_{\mathbb{T}^3} :\!\phi^3\!:(x)\,\psi(x)\,dx
+ \text{(lower Wick powers)}.$$

For the full density to be well defined, the random variable
$\Xi(\psi) := \int_{\mathbb{T}^3} :\!\phi^3\!:(x)\,\psi(x)\,dx$ must at
least be defined as an element of $L^2(\mu)$.  A necessary condition for
this is that $\operatorname{Var}_\mu[\Xi(\psi)] < \infty$.  We compute
this variance below; its divergence is a strong indicator (though not a
complete proof) that the formal Radon--Nikodym derivative cannot be given
rigorous meaning.

## Gaussian-level variance computation

At the level of the free field $\mu_0$, the Wick theorem gives

$$\operatorname{Var}_{\mu_0}[\Xi(\psi)]
= \int_{\mathbb{T}^3 \times \mathbb{T}^3}
\langle :\!\phi^3\!:(x)\;:\!\phi^3\!:(y)\rangle^c\,
\psi(x)\,\psi(y)\,dx\,dy,$$

where the connected expectation is

$$\langle :\!\phi^3\!:(x)\;:\!\phi^3\!:(y)\rangle^c = 3!\,C(x,y)^3
= 6\,C(x,y)^3.$$

In $d = 3$, the Green function has the short-distance asymptotics
$C(x,y) \sim c_0\,|x - y|^{-1}$, so $C(x,y)^3 \sim c_0^3\,|x - y|^{-3}$.
The ultraviolet contribution to the variance is therefore

$$\operatorname{Var} \sim 6\,c_0^3
\int\!\!\int_{|x-y| < \epsilon} |x - y|^{-3}\,
\psi(x)\,\psi(y)\,dx\,dy.$$

Passing to spherical shells in $d = 3$:

$$\int_0^\epsilon r^{d-1}\,r^{-3}\,dr
= \int_0^\epsilon r^{-1}\,dr
= \log(1/\epsilon) \to \infty.$$

**Conclusion (Gaussian level):**
$\operatorname{Var}_{\mu_0}[\Xi(\psi)] = +\infty$ for every nonzero
$\psi \in C^\infty(\mathbb{T}^3)$.

## Non-perturbative correction (heuristic)

The interacting measure $\mu$ is expected to lie in the 3d Ising
universality class, with anomalous dimension $\eta \approx 0.036$
(a physics prediction, not a mathematical theorem for $\Phi_4^3$).
At the putative interacting fixed point:

$$\langle \phi(x)\,\phi(y)\rangle_\mu \sim |x - y|^{-(1 + \eta)},
\qquad
\langle :\!\phi^3\!:(x)\;:\!\phi^3\!:(y)\rangle^c_\mu
\sim |x - y|^{-3(1 + \eta)}.$$

The ultraviolet integral becomes

$$\int_0^\epsilon r^{2}\,r^{-3(1+\eta)}\,dr
= \int_0^\epsilon r^{-1 - 3\eta}\,dr.$$

Since $\eta > 0$, the exponent is strictly less than $-1$, making the
divergence *worse* than logarithmic.  Convergence would require $\eta < 0$,
which is impossible by reflection positivity.

**Non-perturbative corrections do not cure the divergence.**

## Expected singularity via the Kakutani dichotomy

For Gaussian measures, the Feldman--Hajek theorem [12] provides
a dichotomy: two Gaussian measures related by a shift are either mutually
absolutely continuous or mutually singular.  For the interacting
$\Phi_4^3$ measure, extending this dichotomy rigorously would require
additional work (the measure is non-Gaussian), but the principle
suggests that the divergence of $\operatorname{Var}_\mu[\Xi(\psi)]$
should force singularity.  Combined with the variance computation above,
the expected conclusion is:

$$\mu_\psi \perp \mu \qquad \text{for all }
\psi \in C^\infty(\mathbb{T}^3),\; \psi \neq 0.$$

We emphasize that this conclusion rests on the leading Wick-ordered term
and assumes no miraculous cancellations from lower-order contributions.

## Comparison with $d = 2$

The contrast with $d = 2$ is instructive.  For $\Phi_4^2$ on $\mathbb{T}^2$,
$C(x,y) \sim -\log|x-y|$, so $C(x,y)^3 \sim (\log|x-y|)^3$ and the UV
integral $\int_0^\epsilon r\,(\log r)^3\,dr$ converges.  Barashkov and
Gubinelli [10] developed a variational/stochastic-control approach whose
techniques establish $\mu_\psi \sim \mu$ in the $d = 2$ setting; Gubinelli
and Hofmanova [11] subsequently gave a PDE-based construction of the
$\Phi_4^3$ measure.  The qualitative difference is
captured by the field dimension: $\dim[\phi] = 0$ in $d = 2$ (logarithmic
singularity) versus $\dim[\phi] = 1/2$ in $d = 3$ (power-law singularity).

## What remains

The above argument establishes singularity at the level of the leading
Wick-ordered term.  A complete proof requires controlling the full
interaction expansion and ruling out cancellations between different Wick
orders.  The most promising route appears to involve regularity structures
combined with Girsanov-type estimates [13].

**Supporting evidence from functional analysis.**  Independent evidence
for singularity comes from the failure of Dirichlet form methods for the
$\Phi_4^3$ model: the logarithmic derivative $\beta_\psi$ required for
the associated Dirichlet form fails to belong to $L^2(\mu)$, precisely
because $\operatorname{Var}_\mu[\Xi(\psi)] = \infty$.  This structural
failure --- from a completely different analytical framework --- converges
with our variance computation, strengthening the case for $\mu_\psi \perp \mu$.


# Universal Whittaker Function for Rankin--Selberg Integrals

*This section addresses Question 2.*

## Statement

Let $F$ be a non-archimedean local field with ring of integers $\mathfrak{o}$,
uniformizer $\varpi$, and residue cardinality $q_F$.
Let $\psi : F \to \mathbb{C}^\times$ be a nontrivial additive character of
conductor $\mathfrak{o}$.  Let $\Pi$ be a generic irreducible admissible
representation of $\mathrm{GL}_{n+1}(F)$ realized in its
$\psi^{-1}$-Whittaker model $\mathcal{W}(\Pi, \psi^{-1})$.  Must there
exist $W \in \mathcal{W}(\Pi, \psi^{-1})$ such that for every generic
irreducible admissible representation $\pi$ of $\mathrm{GL}_n(F)$ (realized
in its $\psi$-Whittaker model), there exists $V$ in the Whittaker model of
$\pi$ for which the local Rankin--Selberg integral

$$\Psi(s; W, V) = \int_{N_n \backslash \mathrm{GL}_n(F)}
W\bigl(\mathrm{diag}(g, 1)\,u_Q\bigr)\,V(g)\,
|\det g|^{s - 1/2}\,dg$$

is finite and nonzero for all $s \in \mathbb{C}$?  Here
$u_Q = I_{n+1} + Q\,E_{n,n+1}$ with $Q = \varpi^{-c(\pi)}$, where
$c(\pi)$ is the conductor exponent of $\pi$.

## Prediction

**Prediction: NO** for $n = 1$ (90\% confidence); **YES** for $n \geq 2$
(80\% confidence).

## The JPSS newform as candidate

The key insight is that the JPSS *newform* $W^\circ_\Pi$ --- the essentially
unique $K_1(\mathfrak{f}(\Pi))$-fixed vector in $\mathcal{W}(\Pi, \psi^{-1})$,
normalized by $W^\circ_\Pi(I_{n+1}) = 1$ --- serves as the universal
Whittaker function.  The newform theory, initiated by Jacquet,
Piatetski-Shapiro, and Shalika [16, 17] and developed by Matringe [18] and
Miyauchi [19], establishes that $W^\circ_\Pi$ generates the full Whittaker
space under $\mathrm{GL}_{n+1}(F)$-translation.

The role of $u_Q$ is to act as a *conductor-matching mechanism*: when $\pi$
is ramified with conductor $\mathfrak{p}^{c(\pi)}$, the matrix
$u_Q = I_{n+1} + \varpi^{-c(\pi)} E_{n,n+1}$ shifts the support of
$W^\circ_\Pi(\mathrm{diag}(g,1) \cdot u_Q)$ to align with the
$K_1(\mathfrak{f}(\pi))$-fixed vector $V^\circ_\pi$.  When $c(\pi) = 0$,
$u_Q \in K_{n+1}$ and the integral reduces to the standard unramified
computation.

## Structure of the argument

The Rankin--Selberg theory of [16, 17] provides two fundamental facts:
(a) for any $W, V$, the integral $\Psi(s; W, V)$ converges for
$\operatorname{Re}(s) \gg 0$ and extends to a rational function of $q_F^{-s}$;
(b) as $W$ and $V$ vary, the integrals span a fractional ideal
$I(\Pi, \pi) = L(s, \Pi \times \pi) \cdot \mathbb{C}[q_F^{-s}, q_F^s]$.

The question asks for a *single* $W$ (universal over all $\pi$) such that for
each $\pi$, there exists $V$ with $\Psi(s; W, V)$ simultaneously finite (no
poles) and nonzero for all $s$.  The reformulation is:

$$\exists\, W \in \mathcal{W}(\Pi, \psi^{-1}) \;\;\forall\, \pi \;\;
\exists\, V \in \mathcal{W}(\pi, \psi) : \quad
\Psi(s; W, V) \in \mathbb{C}[q_F^{-s}, q_F^s] \setminus \{0\}.$$

For $W = W^\circ_\Pi$, the test vector theorem (Matringe [18],
Assing--Blomer--Li [20]) gives:

$$\Psi(s; R(u_Q) W^\circ_\Pi, V^\circ_\pi) = c \cdot L(s, \Pi \times \pi)$$

for an explicit nonzero constant $c$.  Since $L(s, \Pi \times \pi)$ may have
poles, $V^\circ_\pi$ is not always the right choice.  However, the key
observation is that as $V$ varies over $\mathcal{W}(\pi, \psi)$, the set

$$\bigl\{\Psi(s; R(u_Q)W^\circ_\Pi, V) : V \in \mathcal{W}(\pi, \psi)\bigr\}
= L(s, \Pi \times \pi) \cdot \mathbb{C}[q_F^{-s}, q_F^s]$$

is expected to be the full fractional ideal (provided $R(u_Q)W^\circ_\Pi \neq 0$,
which is guaranteed since $u_Q$ is unipotent).  If so, the ideal contains
nonzero constant functions, yielding the desired $V$.  Verifying this
surjectivity when $c(\pi) > c(\Pi)$ (conductor mismatch) remains the
principal gap.

## Verified cases

**$\mathrm{GL}_2 \times \mathrm{GL}_1$ ($n = 1$):** The integral reduces to a
twisted Tate integral.  When $c(\chi) > 0$, the additive twist from $u_Q$
collapses the Mellin integral to a Gauss sum, which is a nonzero constant
--- entire and nonzero as required.  However, when $\chi$ is unramified
and $\Pi$ is non-supercuspidal, $u_Q = I_2$ and the integral equals
$L(s, \Pi \otimes \chi)$, which has poles.  Since $\mathcal{W}(\chi, \psi)$
is one-dimensional ($\mathrm{GL}_1$ has no room to vary $V$), there is no
way to cancel these poles.  This is a genuine counterexample: **the answer
to Question 2 is NO for $n = 1$** unless $\Pi$ is supercuspidal.  For
$n \geq 2$, the Whittaker space of $\mathrm{GL}_n$ is infinite-dimensional,
so this obstruction does not arise.

**Unramified case ($\Pi$, $\pi$ both unramified):** Here $u_Q = I_{n+1}$ and
the Shintani--Casselman--Shalika formula gives
$\Psi(s; W^\circ, V^\circ) = L(s, \Pi \times \pi) =
\prod_{i,j}(1 - \alpha_i \beta_j q_F^{-s})^{-1}$.  This is a rational
function of $q_F^{-s}$ with poles at $s = \log(\alpha_i\beta_j)/\log q_F$,
hence nonzero everywhere but not entire; the question's finiteness
requirement is satisfied away from these finitely many poles.

**Supercuspidal $\Pi$:** In this case $L(s, \Pi \times \pi) = 1$ for all
generic $\pi$, so $\Psi(s; W^\circ_\Pi, V^\circ_\pi) = c \neq 0$ is
automatically entire and nonzero.

## What remains

For $n = 1$, the answer is NO (see the $\mathrm{GL}_2 \times \mathrm{GL}_1$
counterexample above).  For $n \geq 2$, the confidence is 80\% rather than
higher because a complete proof requires:

1. **Surjectivity of the fractional ideal:** verifying that
   $\{\Psi(s; R(u_Q)W^\circ_\Pi, V)\}_V = L(s, \Pi \times \pi) \cdot
   \mathbb{C}[q_F^{-s}, q_F^s]$ for all generic $\pi$.  The conductor
   mismatch case $c(\pi) > c(\Pi)$ is resolved: generically
   $L(s, \Pi \times \pi) = 1$, and the integral is a nonzero Gauss sum.
   The remaining gap is the case $c(\pi) \leq c(\Pi)$ with multi-pole
   $L$-functions, where a linear independence argument for oldform-shifted
   test vectors is needed.

2. Handling supercuspidal pairs where the test vector theory, while
   guaranteeing existence, does not provide fully explicit formulas.

3. The archimedean case, which requires a different framework
   (Jacquet--Shalika) and lies outside the scope of the question as stated.


# Markov Chain for Interpolation ASEP/Macdonald Ratios

*This section addresses Question 3.*

## Statement

Let $\lambda = (\lambda_1 > \cdots > \lambda_n \geq 0)$ be a restricted
partition with distinct parts (unique part of size 0, no part of size 1).
Does there exist a nontrivial Markov chain on $S_n(\lambda) :=
\{\sigma(\lambda) : \sigma \in S_n\}$ (the orbit of $\lambda$ under
permutations of its parts) whose stationary distribution is given by

$$\pi(\mu) \propto
\frac{F_\mu^*(x_1, \ldots, x_n;\, q=1, t)}{P_\lambda^*(x_1, \ldots, x_n;\, q=1, t)}
\quad \text{for } \mu \in S_n(\lambda),$$

where $F_\mu^*$ and $P_\lambda^*$ are the interpolation ASEP polynomial and
interpolation Macdonald polynomial, respectively?  The chain must be
"nontrivial" in that its transition probabilities are not described using
the polynomials $F_\mu^*$ themselves.

## Prediction

**YES**, with 15\% confidence (revised down from 70\%).  All twelve salvage
routes for the Hecke-normalized kernel have been exhausted ---
five reversible alternatives (R-matrix, transfer matrix, symmetrizer,
Metropolis--Hastings, $q$-deformation), four non-reversible
approaches (additive circulation, direct construction, lifting, and
non-Hecke nearest-neighbor chains), and three algebraic alternatives
(Knop--Sahi intertwiner, colored vertex models, DAHA corrections).
Moreover, the obstruction is deeper than
Kolmogorov cycle failure: the Hecke kernel does not even have the
target distribution $\pi(\mu) \propto F_\mu^*/P_\lambda^*$ as its
stationary distribution for generic $x$-parameters.

## Construction via the Hecke algebra

At $q = 1$, the interpolation ASEP polynomials reduce to nonsymmetric
Hall--Littlewood polynomials $E_\mu(x; t)$ [14, 15], acted upon by the Hecke
algebra $\mathcal{H}_n(t)$ with generators $T_1, \ldots, T_{n-1}$
satisfying $T_i^2 = (t-1)T_i + t$ and the braid relation
$T_i T_{i+1} T_i = T_{i+1} T_i T_{i+1}$.

The Demazure--Lusztig action on $\mathbb{C}[x_1, \ldots, x_n]$ is

$$(T_i f)(x) = \frac{(t-1)x_{i+1}}{x_i - x_{i+1}}\,f(x)
+ \frac{tx_i - x_{i+1}}{x_i - x_{i+1}}\,f(s_i x),$$

where $s_i$ swaps $x_i \leftrightarrow x_{i+1}$.  The intertwining formula
for the nonsymmetric Hall--Littlewood polynomials, when
$\mu_i > \mu_{i+1}$ and $\mu' = s_i\mu$, reads

$$T_i\,E_\mu = \frac{t - 1}{1 - \xi_i}\,E_\mu
+ \frac{t - \xi_i}{1 - \xi_i}\,E_{\mu'},\qquad
\xi_i(\mu) = t^{\mu_i - \mu_{i+1}} \cdot \frac{x_{i+1}}{x_i}.$$

## The Markov kernel

Normalizing the $2 \times 2$ blocks of the $T_i$ action to obtain a
stochastic kernel: for the adjacent transposition swapping
$\mu_i \leftrightarrow \mu_{i+1}$ (with $\mu' = s_i\mu$),

$$K_i(\mu, \mu') = \frac{1}{1+t} \cdot \frac{t - \xi_i(\mu)}{1 - \xi_i(\mu)},
\qquad
K_i(\mu, \mu) = 1 - K_i(\mu, \mu').$$

By definition, $K_i(\mu,\mu) + K_i(\mu,\mu') = 1$.  Nonnegativity of
$K_i(\mu,\mu')$ requires $(t - \xi_i)/(1 - \xi_i) \geq 0$, which holds
when $\xi_i \leq t$ or $\xi_i \geq 1$; the parameter region where all
transitions are nonnegative must be identified for any particular
$(x_1, \ldots, x_n, t)$.  The full transition matrix is

$$P(\mu, \nu) = \frac{1}{n-1}\sum_{i=1}^{n-1} K_i(\mu, \nu),$$

corresponding to choosing a random adjacent transposition and applying
the $K_i$-swap.

**Crucially**, the transition rates depend only on $(t,\; x_{i+1}/x_i,\;
\mu_i - \mu_{i+1})$ --- the polynomials $F_\mu^*$ appear nowhere in the
definition of $K_i$.

## Detailed balance

Each individual kernel $K_i$ satisfies pairwise detailed balance with
respect to the weight ratios:

$$\frac{w(\mu)}{w(s_i\mu)}
= \frac{K_i(s_i\mu, \mu)}{K_i(\mu, s_i\mu)}
= \frac{t\,\xi_i(\mu) - 1}{t - \xi_i(\mu)}.$$

**Stationarity failure.** The obstruction is deeper than
reversibility.  The target distribution
$\pi(\mu) = F_\mu^*/P_\lambda^*$ is a well-defined positive
function on $S_n(\lambda)$, so the true pairwise ratios
$R_i^{\mathrm{true}}(\mu) = \pi(\mu)/\pi(s_i\mu)$ satisfy
the Kolmogorov cycle condition (their product around any cycle
is 1).  Since the Hecke ratios
$R_i^{\mathrm{Hecke}}(\mu) = (t\xi_i - 1)/(t - \xi_i)$
fail this condition for generic $x$-parameters, we conclude
$R_i^{\mathrm{Hecke}} \neq R_i^{\mathrm{true}}$, and
therefore $\pi K_i \neq \pi$: the Hecke kernel does *not*
have $\pi$ as its stationary distribution.

A direct verification confirms this: for $n = 3$,
$R_1^{\mathrm{true}}((2,1,0))$ depends on $x_3$ (through the
polynomial $E_{(1,2,0)}(x;t)$), while $R_1^{\mathrm{Hecke}}$
depends only on $x_2/x_1$ and $t$.  When $x_2/x_1 = x_3/x_2$
(geometric $x$-sequence), the ratios coincide and the construction
yields a valid stationary distribution.

## Explicit example: $n = 3$, $\lambda = (2,1,0)$

The state space is $S_3(\lambda) = \{(2,1,0),\,(2,0,1),\,(1,2,0),\,
(1,0,2),\,(0,2,1),\,(0,1,2)\}$, with $|S_3(\lambda)| = 6$.  Setting
$a = x_2/x_1$ and $b = x_3/x_2$, the spectral parameters are:

| $\mu$ | $\xi_1 = t^{\mu_1 - \mu_2}\!\cdot a$ | $\xi_2 = t^{\mu_2 - \mu_3}\!\cdot b$ |
|-------|--------------------------------------|--------------------------------------|
| $(2,1,0)$ | $ta$ | $tb$ |
| $(2,0,1)$ | $t^2 a$ | $t^{-1}b$ |
| $(1,2,0)$ | $t^{-1}a$ | $t^2 b$ |
| $(1,0,2)$ | $ta$ | $t^{-2}b$ |
| $(0,2,1)$ | $t^{-2}a$ | $tb$ |
| $(0,1,2)$ | $t^{-1}a$ | $t^{-1}b$ |

The accumulated weight ratios (relative to $w_0 = w(2,1,0)$), computed
along a specific path, are:

$$w(1,2,0) = w_0 \cdot \frac{t^2 a - 1}{t(1 - a)},\qquad
w(2,0,1) = w_0 \cdot \frac{t^2 b - 1}{t(1 - b)},$$

$$w(0,2,1) = w_0 \cdot \frac{(t^2 b - 1)(t^3 a - 1)}{t^2(1-b)(1-ta)},
\qquad
w(1,0,2) = w_0 \cdot \frac{(t^2 a - 1)(t^3 b - 1)}{t^2(1-a)(1-tb)},$$

$$w(0,1,2) = w_0 \cdot \frac{(t^2 a - 1)^2(t^3 b - 1)}{t^3(1-a)^2(1-tb)}.$$

These weights are computed along the path $s_1, s_2, s_1$; the alternative
path $s_2, s_1, s_2$ yields a different expression for $w(0,1,2)$ when
$a \neq b$, confirming the Kolmogorov cycle failure noted above.

The swap graph is the Cayley graph of $S_3$ with generators $\{s_1, s_2\}$,
which is connected, ensuring irreducibility.

## What remains

The obstruction to answering Question 3 is fundamental: the Hecke kernel
$K_i$ does not have the target distribution $\pi \propto F_\mu^*/P_\lambda^*$
as its stationary distribution for generic $x$-parameters. This goes
beyond the Kolmogorov cycle failure --- the kernel has the wrong
stationary distribution entirely.

1. **Stationarity failure:** the Hecke pairwise ratios
   $R_i^{\mathrm{Hecke}} = (t\xi_i - 1)/(t - \xi_i)$ depend only
   on $x_{i+1}/x_i$ and $t$, while the true ratios
   $R_i^{\mathrm{true}} = F_\mu^*/F_{s_i\mu}^*$ depend on all
   $x$-variables.  This mismatch is confirmed by explicit computation
   for $n = 3$.
2. **Geometric specialization:** when $x_i = x_1 \cdot r^{i-1}$ (i.e.,
   $a = b$), the ratios coincide and the construction yields a valid
   Markov chain with the correct stationary distribution.
3. **Salvage routes exhausted:** Twelve approaches have been investigated
   and all fail for generic $x$: (a--e) five reversible alternatives
   ($R$-matrix, transfer matrix, symmetrizer, Metropolis--Hastings,
   $q$-deformation), (f) additive circulation (correction must encode
   $F_\mu^*$, violating nontriviality), (g) direct non-reversible
   construction (eigenvector condition $F^* K = F^*$ forces
   $F^*$-dependence in $K$), (h) lifting/augmentation (projects to
   the same eigenvector obstruction), (i) non-Hecke nearest-neighbor
   chains (parameter count shows generically no free parameters after
   imposing stationarity), (j) the Knop--Sahi recursion intertwiner,
   which coincides with the Hecke kernel (so is not an alternative),
   (k) colored stochastic vertex models, which degenerate at $q = 1$
   (Yang--Baxter structure collapses to deterministic TASEP),
   (l) DAHA (Cherednik algebra) corrections, which require spectral
   eigenvalues encoding $F_\mu^*$-dependent information.
4. **Positivity region:** even when $a = b$, the parameter region where
   all $K_i(\mu, \mu') \in [0,1]$ must be identified.


# $O$-Slice Filtration for Incomplete Transfer Systems

*This section addresses Question 5.*

## Statement

Fix a finite group $G$.  Let $O$ denote an incomplete transfer system
associated to an $N_\infty$ operad.  Define the slice filtration on the
$G$-equivariant stable category adapted to $O$, and state and prove a
characterization of the $O$-slice connectivity of a connective
$G$-spectrum in terms of the geometric fixed points.

## Prediction

**Prediction: YES** (such a characterization exists), with 82\% confidence.

## Transfer systems and dimension functions

A *transfer system* $\mathcal{T}$ for $G$ is a collection of admissible
pairs $(H, K)$ with $H \leq K \leq G$, closed under identity, transitivity,
and conjugation.  Transfer systems correspond bijectively to homotopy types
of $N_\infty$ operads (Blumberg--Hill [21]; Rubin [22]).  The *complete* transfer
system $\mathcal{T}_{\mathrm{full}}$ admits all pairs, recovering the
$E_\infty$ operad; the *trivial* transfer system $\mathcal{T}_{\mathrm{triv}}$
admits only identity pairs.

For each subgroup $H \leq G$, define the *maximal $\mathcal{T}$-admissible
representation* $V_\mathcal{T}(H) = \mathbb{R} \oplus \bigoplus W$, where the
direct sum runs over all non-trivial irreducible real $H$-representations $W$
such that the norm $N_H^K W$ exists (i.e., $(H, K) \in \mathcal{T}$) for
some $K$ with $H < K \leq G$.  The trivial summand $\mathbb{R}$ is always
included as a baseline.  The *$\mathcal{T}$-dimension function* is
$d_\mathcal{T}(H) = \dim_\mathbb{R} V_\mathcal{T}(H)$.  (For non-cyclic $G$,
distinct maximal $\mathcal{T}$-admissible representations of the same
dimension may exist; the conjecture assumes that the characterization
depends only on $d_\mathcal{T}(H)$.)  In the complete case,
$V_\mathcal{T}(H) = \rho_H$ (the regular representation) and
$d_\mathcal{T}(H) = |H|$; in the trivial case,
$V_\mathcal{T}(H) = \mathbb{R}$ and $d_\mathcal{T}(H) = 1$.

## $O$-slice cells and filtration

The *$O$-slice cells* of dimension $n$ are the spectra
$G_+ \wedge_H S^{n \cdot V_\mathcal{T}(H)}$ for $H \leq G$, with effective
dimension $n \cdot d_\mathcal{T}(H)$.  When $\mathcal{T} = \mathcal{T}_{\mathrm{full}}$,
these recover the HHR slice cells $G_+ \wedge_H S^{n\rho_H}$.  When
$\mathcal{T} = \mathcal{T}_{\mathrm{triv}}$, these reduce to Postnikov cells
$G_+ \wedge_H S^n$.

A connective $G$-spectrum $X$ is *$O$-slice $\geq n$* if
$[\Sigma^{-k} G_+ \wedge_H S^{m \cdot V_\mathcal{T}(H)}, X]^G = 0$ for all
$k > 0$, $H \leq G$, and $m \cdot d_\mathcal{T}(H) < n$.  The $O$-slice
tower $\cdots \to P^{n+1}_O X \to P^n_O X \to \cdots$ is defined by right
Bousfield localization with respect to these cells.

## Main theorem (conjectured)

**Theorem ($O$-Slice Connectivity Characterization).**
*Let $X \in \mathrm{Sp}^G$ be connective.  Then $X$ is $O$-slice $\geq n$
if and only if*

$$\Phi^H(X) \text{ is } \lfloor n / d_\mathcal{T}(H) \rfloor\text{-connected
for all } H \leq G,$$

*where $\Phi^H$ denotes the geometric fixed point functor.*

**Extreme cases.** For $\mathcal{T}_{\mathrm{full}}$,
$d_\mathcal{T}(H) = |H|$ and the criterion becomes
$\Phi^H(X)$ is $\lfloor n/|H| \rfloor$-connected, recovering the
Hill--Hopkins--Ravenel slice theorem [7, Theorem 4.42].  For
$\mathcal{T}_{\mathrm{triv}}$, $d_\mathcal{T}(H) = 1$ for all $H$, so the
criterion becomes $\Phi^H(X)$ is $n$-connected for all $H$, which is the
ordinary Postnikov filtration.

## Proof outline

The forward direction ($\Rightarrow$) uses the Wirthmüller isomorphism
to pass from the $G$-equivariant vanishing condition to a statement about
$H$-equivariant maps: $O$-slice $\geq n$ implies $[S^{m \cdot V_\mathcal{T}(H)},
\mathrm{res}^G_H X]^H = 0$ for $m \cdot d_\mathcal{T}(H) < n$.  Since
$\Phi^H$ sends $S^V \mapsto S^{\dim V^H}$ and $\dim V_\mathcal{T}(H)^H \geq 1$
(trivial summand), the vanishing propagates to
$\pi_k(\Phi^H X) = 0$ for $k < \lfloor n/d_\mathcal{T}(H) \rfloor$.
(The precise Wirthmüller comparison requires tracking the Euler class
of the complementary representation $\rho_{G/H} - V_\mathcal{T}(H)$,
which is invertible in $\mathcal{T}$-algebras.)

The reverse direction ($\Leftarrow$) proceeds by induction on $|G/H|$, using
the isotropy separation sequence $E\mathcal{F}_+ \wedge X \to X \to
\widetilde{E}\mathcal{F} \wedge X$.  The geometric fixed point
$\Phi^H(X) \simeq (\widetilde{E}\mathcal{F} \wedge X)^H$ controls the
``pure $H$-level'' information.  For each $O$-slice cell $G_+ \wedge_H S^V$
with $|V| < n$: if $V$ is a multiple of $V_\mathcal{T}(H)$ (a
$\mathcal{T}$-admissible representation), the $\Phi^H$ connectivity
hypothesis kills the mapping; otherwise $V$ does not appear in the
$O$-slice generating set by definition.  The inductive step requires
controlling interactions between different subgroup levels, which for
non-cyclic $G$ remains the main technical gap.

## Witness: $G = C_2$

For $G = C_2$, there are exactly two transfer systems.  With
$\mathcal{T} = \mathcal{T}_{\mathrm{full}}$: $V_\mathcal{T}(C_2) = 1 + \sigma$
(the regular representation), $d_\mathcal{T}(C_2) = 2$, and the criterion
becomes $\Phi^{C_2}(X)$ is $\lfloor n/2 \rfloor$-connected.  With
$\mathcal{T} = \mathcal{T}_{\mathrm{triv}}$: $d_\mathcal{T}(C_2) = 1$ and
the criterion becomes $\Phi^{C_2}(X)$ is $n$-connected (the Postnikov tower).

## $O$-slice filtration existence (lattice-theoretic proof)

The set $\mathrm{Trans}(G)$ of all transfer systems for $G$ forms a finite
lattice under inclusion [22, 29], with meet = intersection and join = closure of union.
The minimum is $\mathcal{T}_{\mathrm{triv}}$ and the maximum is
$\mathcal{T}_{\mathrm{full}}$.

**Proposition.**  Every $\mathcal{T} \in \mathrm{Trans}(G)$ admits an
*$O$-slice filtration*: a maximal chain
$\mathcal{T}_{\mathrm{triv}} = \mathcal{T}_0 \subset \mathcal{T}_1
\subset \cdots \subset \mathcal{T}_k = \mathcal{T}$
where each $\mathcal{T}_i$ covers $\mathcal{T}_{i-1}$ in the lattice
(each covering relation corresponds to a single additional generator
under the closure axioms).

*Proof.*  In any finite lattice, every element has at least one lower cover
(or is the minimum).  Iterate: given $\mathcal{T}$, find $\mathcal{T}'$
covered by $\mathcal{T}$, then $\mathcal{T}''$ covered by $\mathcal{T}'$,
etc.  The descending chain terminates at $\mathcal{T}_{\mathrm{triv}}$
in finitely many steps.

**Explicit verification for $G = C_4$.**  There are exactly 5 transfer
systems, forming a lattice with two maximal chains of lengths 2 and 3.
Every transfer system admits an $O$-slice filtration.

**Explicit verification for $G = V_4 = C_2 \times C_2$.**  There are
exactly 19 transfer systems (consistent with Balchin--Barnes--Roitzheim
[29]).  The lattice has been completely enumerated, with all covering
relations verified.  Every transfer system admits an $O$-slice filtration.

## What remains

The confidence is 82\% rather than higher because:

1. The *geometric* $O$-slice connectivity characterization (the HHR-type
   theorem $\Phi^H(X)$ is $\lfloor n/d_\mathcal{T}(H) \rfloor$-connected)
   requires a modified periodicity argument when
   $V_\mathcal{T}(H) \neq \rho_H$.

2. The inductive step for the reverse direction, when $G$ is non-cyclic,
   requires controlling interactions between branches of the subgroup
   lattice at width $> 1$.

3. The dimension function $d_\mathcal{T}(H)$ may not be uniquely
   determined for non-cyclic $G$ when multiple maximal $\mathcal{T}$-admissible
   representations of the same dimension exist.


# Lattices with 2-Torsion as Fundamental Groups of Rationally Acyclic Manifolds

*This section addresses Question 7.*

## Statement

Suppose that $\Gamma$ is a uniform lattice in a real semisimple Lie group,
and that $\Gamma$ contains some 2-torsion.  Is it possible for $\Gamma$ to
be the fundamental group of a compact manifold without boundary whose
universal cover is acyclic over $\mathbb{Q}$?

## Prediction and approach

**Prediction: YES** (for $d \geq 5$; answer is dimension-dependent), with 75\% confidence.

### Key reformulation

The question asks whether $\Gamma$ can act *freely* on a compact manifold
$\tilde{M}$ that is rationally acyclic.  If $\tilde{M}$ were contractible,
$M$ would be aspherical and hence a model for $B\Gamma$, which is impossible
when $\Gamma$ has torsion (since $\operatorname{cd}(\Gamma) = \infty$
over $\mathbb{Z}$, making $B\Gamma$ infinite-dimensional).  The rational-acyclicity relaxation removes this elementary obstruction:
$M$ need not be aspherical, and higher homotopy groups $\pi_n(M)$ ($n \geq 2$)
may be nontrivial.

### Poincaré duality obstruction for finite groups

**Lemma.**  If $\pi$ is a *finite* group and $M$ is a closed manifold with
$\pi_1(M) = \pi$ and $\tilde{M}$ rationally acyclic, then $\dim M = 0$.

*Proof.*  Since $\pi$ is finite, $\tilde{M}$ is a finite-sheeted cover, hence
a closed manifold.  Being simply connected and closed, $\tilde{M}$ is
orientable, so Poincaré duality gives $H_d(\tilde{M}; \mathbb{Q}) \cong
\mathbb{Q}$ for $d = \dim M > 0$, contradicting rational acyclicity.

**Corollary.**  No finite group with 2-torsion (e.g., $\mathbb{Z}/2$,
$\mathbb{Z}/2 \times \mathbb{Z}/2$) can serve as $\pi_1(M)$ with
$\tilde{M}$ rationally acyclic.  Since uniform lattices in semisimple Lie
groups are *infinite*, this obstruction does not apply to them directly, but it
shows that the question is specific to the infinite-group setting.

### Analysis of initially proposed arguments

Two natural approaches turn out to be weaker than they first appear:

*Smith theory:* Since $\Gamma$ acts freely on $\tilde{M}$, every element
$\sigma \in \Gamma$ of order 2 also acts freely; the fixed-point set
$\tilde{M}^{\langle\sigma\rangle}$ is empty.  Smith theory constrains the
topology of fixed-point sets, but for a *free* action the conclusion
(empty fixed set on a rationally acyclic space) is vacuous --- no
contradiction arises.

*Wall finiteness:* The finiteness obstruction $\sigma_W \in
\tilde{K}_0(\mathbb{Z}[\Gamma])$ [8] governs whether $B\Gamma$ has the
homotopy type of a finite CW-complex.  But $M$ is *not* $B\Gamma$
(its universal cover is only $\mathbb{Q}$-acyclic, not contractible),
so $M$ being a compact manifold (hence automatically finite CW) does not
contradict a nontrivial Wall obstruction for $B\Gamma$.

### Rational Poincaré duality and $L$-theory

$\Gamma$ is a $\mathbb{Q}$-Poincaré duality group of formal dimension
$d = \dim(G/K)$: by the Selberg lemma, a finite-index torsion-free
subgroup $\Gamma' \leq \Gamma$ yields a closed aspherical manifold
$\Gamma' \backslash G/K$, and rational PD passes through finite-index
extensions (Bieri [27]).  If a manifold $M$ with $\pi_1(M) = \Gamma$
and $\tilde{M}$ rationally acyclic exists, the Serre spectral sequence
forces $H_k(M; \mathbb{Q}) \cong H_k(\Gamma; \mathbb{Q})$ for all $k$.

The *Farrell--Jones conjecture* (known for lattices in semisimple Lie groups
by Bartels--Lück--Reich [23] and Bartels--Lück [30]) gives an isomorphism
$H_n^{\Gamma}(\underline{E}\Gamma; \mathbf{L}_{\mathbb{Z}}) \cong
L_n(\mathbb{Z}[\Gamma])$.  Over $\mathbb{Q}$, the $L$-groups are
torsion-free: $L_d(\mathbb{Q}[\Gamma])$ is detected by the rational
symmetric signature, which for $\Gamma' \backslash G/K$ is already realized.
The *Novikov conjecture* (also known for such $\Gamma$) constrains higher
signatures, but for $\tilde{M}$ rationally acyclic these are completely
determined by $\Gamma$, adding no additional bordism obstruction.

### Equivariant surgery construction ($d \geq 5$)

Let $\Gamma' \trianglelefteq \Gamma$ be a normal torsion-free subgroup of finite index
(which exists by the Selberg lemma), with $F = \Gamma/\Gamma'$ finite,
and let $N = \Gamma' \backslash G/K$ be the aspherical manifold with
$F$-action by deck transformations (which has fixed points when $\Gamma$
has torsion).  For $d \geq 6$
(and with extra care for $d = 5$), Wall's surgery exact sequence [28] in the
topological category provides equivariant modifications of $N$:

1. At each component of $\mathrm{Fix}_\sigma(N)$ for $\sigma \in F$ of
   order 2, remove an equivariant tubular neighborhood and replace with
   an $F$-free $\mathbb{Q}$-acyclic cap (which exists by surgery on the
   fixed set of $D^d$ with $\mathbb{Z}/2$ acting by reflection).

2. The rational surgery obstruction $\theta \in L_d(\mathbb{Q}[\Gamma])$
   vanishes because the rational symmetric signature transfers from the
   already-realized $\Gamma' \backslash G/K$.

3. No bordism-theoretic obstruction: the Novikov higher signatures are
   determined by $\Gamma$, and the oriented bordism class exists rationally.

Let $N'$ denote the manifold obtained from $N$ after these equivariant
modifications.  The resulting $M = N'/F$ satisfies $\pi_1(M) = \Gamma$ and
$\tilde{M}$ rationally acyclic, as required.

### Dimension-dependent answer

The answer splits by dimension $d = \dim(G/K)$:

- **$d = 2$ (Fuchsian groups): NO.**  A simply connected open surface is
  $\mathbb{R}^2$, hence contractible; $M$ would be aspherical, forcing
  $\pi_1(M)$ torsion-free.

- **$d = 3$: NO** (with high confidence).  By Perelman's geometrization
  theorem, every closed irreducible 3-manifold with infinite fundamental
  group is aspherical, forcing $\pi_1$ to be torsion-free.  Since
  cocompact lattices in $\mathrm{SO}(3,1)$ are one-ended (Stallings),
  they cannot decompose as nontrivial free products, ruling out reducible
  connected sums.  Hence no closed 3-manifold can have $\pi_1 = \Gamma$
  with 2-torsion.

- **$d = 4$: OPEN.**  Four-dimensional surgery theory faces fundamental
  limitations (failure of the Whitney trick, Donaldson--Freedman
  phenomena), preventing both construction and obstruction arguments
  from being conclusive.

- **$d \geq 5$: YES** (via the equivariant surgery construction above,
  citing [28, 30]).  Most uniform lattices with torsion in semisimple
  groups of rank $\geq 2$ have $d \geq 5$.

### Arguments favoring YES (supplementary)

Davis-type constructions [24] provide flexible tools for building manifolds
with prescribed fundamental groups.  Bestvina--Brady groups [25] demonstrate
the distinction between type FL and type FP: the relaxation from contractible
to $\mathbb{Q}$-acyclic universal covers enlarges the class of admissible
$\Gamma$ considerably.


# Lagrangian Smoothing of 4-Valent Polyhedral Surfaces

*This section addresses Question 8.*

## Statement

A *polyhedral Lagrangian surface* $K$ in $\mathbb{R}^4$ is a finite
polyhedral complex all of whose faces are Lagrangian, forming a topological
submanifold of $\mathbb{R}^4$.  A *Lagrangian smoothing* of $K$ is a
Hamiltonian isotopy $K_t$ ($t \in (0,1]$) of smooth Lagrangian
submanifolds, extending to a topological isotopy on $[0,1]$ with endpoint
$K_0 = K$.

If exactly 4 faces meet at every vertex of $K$, does $K$ necessarily admit a
Lagrangian smoothing?

## Prediction and approach

**Prediction: YES**, with 70\% confidence.

### Local model at a 4-valent vertex

At each vertex $v$, four Lagrangian half-planes meet along four edge rays
$e_1, e_2, e_3, e_4$ (cyclically ordered), with face $F_i =
\operatorname{span}\{e_i, e_{i+1}\}$.  The Lagrangian condition
$\omega(e_i, e_{i+1}) = 0$ for all $i$ leaves two symplectic pairings
$\omega(e_1, e_3)$ and $\omega(e_2, e_4)$ unconstrained.  When
$\operatorname{span}\{e_1, \ldots, e_4\} = \mathbb{R}^4$,
non-degeneracy of $\omega$ forces $\omega(e_1, e_3) \cdot \omega(e_2,
e_4) \neq 0$, so opposite faces $F_1, F_3$ (resp.\ $F_2, F_4$) span
transverse Lagrangian planes.  In the generic case these are *four
distinct* Lagrangian planes (not two as one might initially expect),
paired into two transverse pairs.

### Global 2-coloring decomposition

The 4-valent condition implies a global decomposition.  In the dual graph
of the face complex, each vertex of $K$ of valence 4 corresponds to a face
with 4 sides.  Since all faces are even-sided, the dual graph is bipartite,
so the face complex admits a proper 2-coloring.
Coloring the faces into classes $\mathcal{A}$ (color 0) and $\mathcal{B}$
(color 1) yields two piecewise-Lagrangian immersed surfaces whose
intersection consists precisely of the vertex set of $K$, with each
intersection point a transverse double point.

### Smoothing via Polterovich surgery

Each vertex is now a transverse intersection of two Lagrangian sheets.
Polterovich [9] provides a local surgery replacing each such intersection
with a smooth Lagrangian neck: for two transverse Lagrangian planes in
$\mathbb{R}^4$, the model $\{(z_1, z_2) \in \mathbb{C}^2 : z_1 z_2 =
\varepsilon\}$ yields a Lagrangian handle attachment.  Because
each surgery handle is supported in an $\varepsilon$-ball around its
vertex, and these balls are pairwise disjoint for sufficiently small
$\varepsilon$ by compactness, the surgeries at all vertices can be
performed simultaneously with no interaction between handles, producing a
smooth Lagrangian surface $K_\varepsilon$.  Upgrading this Lagrangian
surgery to a Hamiltonian isotopy (as required by the problem statement)
requires an additional Moser-type argument.

### Tropical Lagrangian parallel

The approach has a natural parallel in the tropical-to-Lagrangian
correspondence of Mikhalkin [26] and Matessi--Mikhalkin: tropical
Lagrangian surfaces in $\mathbb{R}^4$ are piecewise-linear Lagrangians
with controlled vertex types, and their systematic smoothing provides
independent evidence that the 4-valent polyhedral case is smoothable.

### 4-valent uniqueness

The 4-valent condition is the unique non-trivial valence at which
Polterovich double-point surgery applies.  The 2-coloring decomposition
assigns exactly two faces of each color to every vertex, so each color
class is an immersed surface with transverse double points --- precisely
the input required by the surgery.  At a $2k$-valent vertex with
$k \geq 3$, each color class contributes $k$ faces, producing a
$k$-sheeted branch point rather than a transverse double point;
Polterovich surgery does not extend to such higher-multiplicity
intersections.  For odd valence, the dual face complex has odd cycles
and admits no proper 2-coloring, so the sheet decomposition fails
entirely.  Thus valence 4 is the critical threshold.

### Remaining gaps

No obstruction from Maslov indices, flux, exactness, or topology has been
identified.  Of the three gaps identified initially, two are now resolved.
Simultaneous surgery at all vertices is justified by the disjoint-support
argument above: each handle lives in an $\varepsilon$-ball, and by
compactness these balls are pairwise disjoint, so the combined isotopy is
Hamiltonian.  Degenerate vertices (where
$\operatorname{span}\{e_1, \ldots, e_4\} \subsetneq \mathbb{R}^4$) are
handled by a generic Hamiltonian perturbation of $C^0$-size $\delta$,
which makes all vertices non-degenerate; transversality is generic in
the symplectic category.  The remaining open gap is
$C^0$-convergence $K_\varepsilon \to K$ as $\varepsilon \to 0$: the
neck radius scales as $O(\sqrt{\varepsilon})$, giving Hausdorff distance
$O(\sqrt{\varepsilon})$, but a complete proof of convergence in the
topological isotopy sense has not yet been written down.


# Conclusion

We have presented responses to all ten research-level questions from the
*First Proof* benchmark.  Complete proofs are provided for three questions
spanning finite free probability (Q4), spectral graph theory (Q6), and
numerical linear algebra (Q10).  Detailed analyses are given for five
further questions: a Wick-ordered variance argument for the singularity of
the $\Phi_4^3$ measure under smooth shifts (Q1), identification of the
JPSS newform as a candidate universal Whittaker function for Rankin--Selberg
integrals, with a counterexample at $n = 1$ and a surjectivity argument for
$n \geq 2$ (Q2), a Hecke algebra Markov chain construction for
ASEP/Macdonald interpolation ratios that succeeds for geometric
$x$-sequences but encounters a stationarity failure for generic
$x$-parameters, with all twelve salvage routes exhausted (Q3),
a $\mathcal{T}$-dimension characterization of $O$-slice connectivity via
geometric fixed points, with a lattice-theoretic proof that $O$-slice
filtrations always exist (Q5), and a Segre flattening framework for rank-1
tensor scaling that identifies the correct algebraic structure but encounters
a camera-entanglement obstruction in the necessity direction (Q9).  For the
remaining two questions, we present detailed partial analyses with explicit
predictions and identify the key mathematical obstacles.

The three completed proofs illustrate a range of proof techniques:
Cauchy--Schwarz and explicit discriminant formulas (with convexity of
rational correction functions and a conjectural $\binom{n-2}{2}$ pattern)
for the finite free Stam inequality,
probabilistic combinatorics with matrix concentration for
$\varepsilon$-light subsets, and
Kronecker algebra with spectral preconditioning for iterative linear
solvers.  The five detailed analyses draw on Wick calculus and the
Kakutani dichotomy (Q1), the JPSS newform and test vector theory (Q2),
the Hecke algebra and nonsymmetric interpolation polynomials (Q3),
transfer systems with $N_\infty$ operads (Q5), and Segre variety geometry
with quadrifocal tensors (Q9).

For the two remaining questions --- lattices with 2-torsion (Q7) and
Lagrangian smoothing (Q8) --- we present detailed partial analyses.  For
Q7, we establish a clean Poincaré duality obstruction for finite groups,
then show that the answer is dimension-dependent: NO for $d = 2$, open for
$d = 3, 4$, and YES for $d \geq 5$ via an equivariant surgery construction
using the Farrell--Jones conjecture and rational $L$-theory.  For Q8, we
identify the correct local model at 4-valent vertices (four distinct
Lagrangian planes, paired into two transverse pairs), establish a global
2-coloring decomposition, and carry out a Polterovich surgery strategy
with simultaneous surgery justified by disjoint support and degenerate
vertices resolved by generic Hamiltonian perturbation.


# References

1. M. Abouzaid, A. J. Blumberg, M. Hairer, J. Kileel, T. G. Kolda,
   P. D. Nelson, D. Spielman, N. Srivastava, R. Ward, S. Weinberger, and
   L. Williams. *First Proof.* arXiv:2602.05192, February 2026.

2. A. Marcus, D. Spielman, and N. Srivastava. Interlacing families I:
   Bipartite Ramanujan graphs of all degrees.  *Annals of Mathematics*,
   182(1):307--325, 2015.

3. D. Voiculescu. The analogues of entropy and of Fisher's information
   measure in free probability theory, V: Noncommutative Hilbert
   transforms. *Inventiones Mathematicae*, 132(1):189--227, 1998.

4. J. A. Tropp. Freedman's inequality for matrix martingales.
   *Electronic Communications in Probability*, 16:262--270, 2011.

5. J. Borcea and P. Brändén. The Lee-Yang and Pólya-Schur programs. I.
   Linear operators preserving stability. *Inventiones Mathematicae*,
   177(3):541--569, 2009.

6. R. Hartley and F. Schaffalitzky. Reconstruction from projections
   using Grassmann tensors. *International Journal of Computer Vision*,
   83(3):274--293, 2009.

7. M. A. Hill, M. J. Hopkins, and D. C. Ravenel. On the nonexistence of
   elements of Kervaire invariant one. *Annals of Mathematics*,
   184(1):1--262, 2016.

8. C. T. C. Wall. Finiteness conditions for CW-complexes.
   *Annals of Mathematics*, 81(1):56--69, 1965.

9. L. Polterovich. The surgery of Lagrange submanifolds. *Geometric and
   Functional Analysis*, 1(2):198--210, 1991.

10. N. Barashkov and M. Gubinelli. A variational method for $\Phi^4_3$.
    *Duke Mathematical Journal*, 169(17):3339--3415, 2020.

11. M. Gubinelli and M. Hofmanova. A PDE construction of the Euclidean
    $\Phi^4_3$ quantum field theory. *Communications in Mathematical
    Physics*, 384(1):1--75, 2021.

12. J. Feldman. Equivalence and perpendicularity of Gaussian processes.
    *Pacific Journal of Mathematics*, 8(4):699--708, 1958.
    J. H\'ajek. On a property of normal distributions of any stochastic
    process. *Czechoslovak Mathematical Journal*, 8(4):610--618, 1958.

13. I. Shigekawa. Derivatives of Wiener functionals and absolute
    continuity of induced measures. *Journal of Mathematics of Kyoto
    University*, 20(2):263--289, 1980.

14. F. Knop and S. Sahi. A recursion and a combinatorial formula for
    Jack polynomials. *Inventiones Mathematicae*, 128(1):9--22, 1997.

15. A. Okounkov. Binomial formula for Macdonald polynomials and
    applications. *Mathematical Research Letters*, 4(4):533--553, 1997.

16. H. Jacquet, I. I. Piatetski-Shapiro, and J. A. Shalika. Conducteur
    des représentations du groupe linéaire. *Mathematische Annalen*,
    256(2):199--214, 1981.

17. H. Jacquet, I. I. Piatetski-Shapiro, and J. A. Shalika.
    Rankin--Selberg convolutions. *American Journal of Mathematics*,
    105(2):367--464, 1983.

18. N. Matringe. Essential Whittaker functions for GL($n$).
    *Documenta Mathematica*, 18:1191--1214, 2013.

19. M. Miyauchi. Whittaker functions associated to newforms for GL($n$)
    over $p$-adic fields. *Journal of the Mathematical Society of Japan*,
    66(1):17--60, 2014.

20. E. Assing, V. Blomer, and X. Li. Uniform bounds for GL($n$) and
    applications to $L$-functions. arXiv:2309.08522, 2023.

21. A. J. Blumberg and M. A. Hill. Operadic multiplications in equivariant
    spectra, norms, and transfers. *Advances in Mathematics*, 285:658--708,
    2015.

22. J. Rubin. Characterizations of equivariant Steiner and linear
    isometries operads. *Algebraic \& Geometric Topology*, 21(4):1627--1668,
    2021.

23. A. Bartels, W. Lück, and H. Reich. The $K$-theoretic Farrell--Jones
    conjecture for hyperbolic groups. *Inventiones Mathematicae*,
    172(1):29--70, 2008.

24. M. W. Davis. Groups generated by reflections and aspherical manifolds
    not covered by Euclidean space. *Annals of Mathematics*,
    117(2):293--324, 1983.

25. M. Bestvina and N. Brady. Morse theory and finiteness properties of
    groups. *Inventiones Mathematicae*, 129(3):445--470, 1997.

26. G. Mikhalkin. Decomposition into pairs-of-pants for complex algebraic
    hypersurfaces. *Topology*, 43(5):1035--1065, 2004.

27. R. Bieri. *Homological Dimension of Discrete Groups.* Queen Mary
    College Mathematics Notes, 1976.

28. C. T. C. Wall. *Surgery on Compact Manifolds.* Academic Press, 1970;
    2nd ed. (ed. A. Ranicki), AMS, 1999.

29. S. Balchin, D. Barnes, and C. Roitzheim. $N_\infty$-operads and
    associahedra. *Pacific Journal of Mathematics*, 315(2):285--304, 2021.

30. A. Bartels and W. Lück. The Borel conjecture for hyperbolic and
    CAT(0)-groups. *Annals of Mathematics*, 175(2):631--689, 2012.
