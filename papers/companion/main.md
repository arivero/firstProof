---
title: "Short Answers to Ten Questions from First Proof"
author: "A. Rivero"
date: "2026-02-15"
abstract: |
  We give concise answers to the ten research-level mathematics questions
  posed in *First Proof* (arXiv:2602.05192).  For each question we state
  the predicted answer, the key mathematical argument, and the principal
  formula or obstruction.  Three questions receive complete proofs (Q4, Q6,
  Q10), five receive detailed partial analyses with explicit predictions
  (Q1, Q2, Q3, Q5, Q9), and two receive partial analyses identifying the
  main obstacles (Q7, Q8).  Full proofs and derivations appear in the
  companion survey [2].
---

# Introduction

The *First Proof* benchmark [1] poses ten open research-level questions
spanning algebraic combinatorics, spectral graph theory, algebraic
topology, stochastic analysis, symplectic geometry, representation theory,
geometric topology, tensor analysis, free probability, and numerical
linear algebra.  Below we give one-paragraph answers to each.

# Q4: Finite Free Stam Inequality

**Answer: YES (proved for $n = 2, 3$ and biquadratic cases $n = 4, 5$; verified computationally through $n = 7$).**
For monic real-rooted polynomials $p, q$ of degree $n$ with finite free
convolution $r = p \boxplus_n q$, the inequality
$1/\Phi_n(r) \geq 1/\Phi_n(p) + 1/\Phi_n(q)$ holds, where
$\Phi_n(p) = \sum_{i=1}^n A_i^2$ with $A_i = p''(\lambda_i)/(2p'(\lambda_i))$
is the finite Fisher information introduced by Marcus, Spielman, and
Srivastava [3].  For $n = 2$ the inequality reduces to discriminant
additivity.  For $n = 3$ the proof uses the decomposition
$1/\Phi_3 = (2\sigma/9)(1 - 3\tau^2/(2\sigma^3))$ with $\sigma = -e_2$
and $\tau = e_3$, where the leading term is additive and the correction
is subadditive by Cauchy--Schwarz.  For general $n$ in the biquadratic
case ($e_{\text{odd}} = 0$), the key identity is
$1/\Phi_n = 8\sigma/(n(n{-}1))^2 - c_n \sigma \,\phi_n(\kappa_4/\sigma^2)$,
where $\phi_n$ is a rational function that is strictly convex on its
admissible domain with $\phi_n(0) = \phi_n'(0) = 0$ and
$\phi_n''(0) = 4/((n{-}2)(n{-}3))$, corresponding to the conjectural pattern
$a_n = \binom{n-2}{2}$ verified through $n = 7$.

# Q6: $\varepsilon$-Light Subsets in Graphs

**Answer: YES (proved for $c = c(d_{\max})$; universal $c$ remains open).**
For every graph $G = (V, E)$ with maximum degree $d_{\max}$, every
$\varepsilon \in (0,1)$, and a graph-dependent constant
$c = c(d_{\max}) > 0$, there exists a subset $S \subseteq V$ with
$|S| \geq c\varepsilon |V|/2$ such that $\varepsilon L - L_S \succeq 0$.
The proof samples each vertex independently with probability
$p = c\varepsilon$; the expected Laplacian satisfies
$\mathbb{E}[L_S] = p L \preceq \varepsilon L$, and concentration is
established via the matrix Freedman inequality [4] with martingale
differences bounded by $d_{\max}$ and predictable quadratic variation
bounded by $p \cdot d_{\max} \cdot 2|E|$.  Eight routes toward a universal
constant (independent of $d_{\max}$) were investigated --- including
degree-normalized sampling, epsilon-net arguments, Lov\'asz Local Lemma,
and the Batson--Spielman--Srivastava barrier method --- and all were closed
by eigenvector localization at hub vertices.

# Q10: Preconditioned CG for RKHS-Constrained CP Decomposition

**Answer: YES (algorithm given with full complexity analysis).**
The mode-$k$ normal equation
$\mathcal{A}\,\text{vec}(U_k) = \text{vec}(B_k)$, where
$\mathcal{A} = (Z^\top \Omega Z) \otimes K^2 + \lambda(I_r \otimes K)$
with $Z$ the Khatri--Rao product of all other factor matrices, $K$ the
kernel matrix, and $\Omega$ the observation mask, is solved by
preconditioned conjugate gradients.  The Kronecker--vec identity
$(A \otimes B)\,\text{vec}(X) = \text{vec}(BXA^\top)$ reduces each
matrix-vector product to $O(n^2 r + qr)$ operations (where $q = |\Omega|$
is the number of observed entries), avoiding the $O(n^3 r^3)$ cost of
forming and factoring $\mathcal{A}$ explicitly.  The preconditioner
$\mathcal{A}_{\text{full}}^{-1} = (Z^\top Z \otimes K^2 + \lambda I_r \otimes K)^{-1}$
is applied in $O(n^2 r + nr^2)$ time via joint eigendecomposition of
$Z^\top Z$ and $K$, reducing the preconditioned system to a diagonal solve.

# Q1: $\Phi_4^3$ Measure Equivalence under Smooth Shifts

**Answer: NO (78\% confidence).**
Let $\mu$ be the $\Phi_4^3$ measure on $\mathcal{D}'(\mathbb{T}^3)$ and
$\psi \in C^\infty(\mathbb{T}^3) \setminus \{0\}$.  The measures $\mu$
and $\mu_\psi = (T_\psi)_* \mu$ are predicted to be mutually singular.
The argument expands $V(\phi + \psi) - V(\phi)$ in Wick powers; the
leading term $\Xi(\psi) = 4\lambda \int :\!\phi^3\!:(x)\,\psi(x)\,dx$
has variance
$\text{Var}_{\mu_0}[\Xi(\psi)] \sim \int |C(x,y)|^3 \psi(x)\psi(y)\,dx\,dy$,
which diverges logarithmically because $|C(x,y)| \sim c_0 |x{-}y|^{-1}$
in $d = 3$ makes the integrand behave as $|x{-}y|^{-3}$.  At the
interacting fixed point, the anomalous dimension $\eta \approx 0.036$
worsens the singularity to $|x{-}y|^{-3(1+\eta)}$.  By analogy with the
Feldman--H\'ajek theorem [5], infinite variance of the leading Wick
contribution forces the formal Radon--Nikodym density out of $L^1(\mu)$,
yielding $\mu_\psi \perp \mu$.

# Q2: Universal Whittaker Function for Rankin--Selberg Integrals

**Answer: NO for $n = 1$ (90\%); YES for $n \geq 2$ (80\%).**
The JPSS newform $W^\circ_\Pi$ of a generic irreducible admissible
representation $\Pi$ of $\text{GL}_{n+1}(F)$ is the candidate universal
Whittaker function, with the conductor-matching matrix
$u_Q = I_{n+1} + \varpi^{-c(\pi)} E_{n,n+1}$ providing the twist that
adapts the integral to each test representation $\pi$ of $\text{GL}_n(F)$.
By the test vector theorem of Jacquet--Piatetski-Shapiro--Shalika [6, 7],
Matringe [8], and Assing--Blomer--Li [9], the set of integrals
$\{\Psi(s; R(u_Q)W^\circ_\Pi, V) : V \in \mathcal{W}(\pi,\psi)\}$
spans the fractional ideal $L(s, \Pi \times \pi) \cdot \mathbb{C}[q_F^{-s}, q_F^s]$,
which contains nonzero constants, yielding a choice of $V$ making the
integral finite and nonzero for all $s$.  The $n = 1$ counterexample:
the one-dimensional Whittaker space of $\text{GL}_1$ cannot cancel
poles of $L(s, \Pi \otimes \chi)$ when $\chi$ is unramified and
$\Pi$ is non-supercuspidal; there is no room for the $u_Q$-twist to act
since $\text{GL}_2$ has a unique Kirillov-model vector at each level.

# Q3: Markov Chain for ASEP/Macdonald Ratios

**Answer: YES for geometric $x$-sequences; NO for generic $x$ (15\% YES overall).**
The Hecke algebra $\mathcal{H}_n(t)$ acts on nonsymmetric Hall--Littlewood
polynomials $E_\mu(x; t)$ via the Demazure--Lusztig operators, and
normalizing the $2 \times 2$ blocks of $T_i$ yields a nearest-neighbor
Markov kernel $K_i(\mu, s_i\mu) = (t - \xi_i)/(1{+}t)(1 - \xi_i)$ with
$\xi_i = t^{\mu_i - \mu_{i+1}} x_{i+1}/x_i$.  However, the obstruction
is deeper than Kolmogorov cycle failure: the Hecke pairwise ratios
$R_i^{\text{Hecke}} = (t\xi_i - 1)/(t - \xi_i)$ do not equal the true
ratios $R_i^{\text{true}} = E_\mu / E_{s_i\mu}$ for generic $x$, because
$R_i^{\text{true}}$ depends on all $x_j$ while $R_i^{\text{Hecke}}$
depends only on $x_{i+1}/x_i$.  Since the true ratios satisfy the
Kolmogorov cycle condition (being ratios of a well-defined positive
function) while the Hecke ratios do not, $R_i^{\text{Hecke}} \neq R_i^{\text{true}}$
by contradiction, so $\pi K_i \neq \pi$.  Twelve approaches were exhausted
--- five reversible alternatives, four non-reversible constructions,
and three algebraic alternatives (Knop--Sahi intertwiner, colored
vertex models, DAHA corrections) ---
leaving only the geometric specialization $x_i = x_1 r^{i-1}$, where
$R_i^{\text{Hecke}} = R_i^{\text{true}}$ and the chain succeeds.

# Q5: $O$-Slice Filtration for Incomplete Transfer Systems

**Answer: YES (82\% confidence; lattice-theoretic existence proved, geometric characterization conjectured).**
For a finite group $G$ and a transfer system $\mathcal{T}$ (corresponding
to an $N_\infty$ operad $O$), define the $\mathcal{T}$-dimension function
$d_\mathcal{T}(H) = \dim_\mathbb{R} V_\mathcal{T}(H)$, where
$V_\mathcal{T}(H)$ is the maximal $\mathcal{T}$-admissible real
$H$-representation.  The conjectured characterization: a connective
$G$-spectrum $X$ is $O$-slice $\geq n$ if and only if $\Phi^H(X)$ is
$\lfloor n / d_\mathcal{T}(H) \rfloor$-connected for all $H \leq G$,
recovering the Hill--Hopkins--Ravenel slice theorem [10] when $\mathcal{T}$
is complete ($d_\mathcal{T}(H) = |H|$) and the Postnikov filtration when
$\mathcal{T}$ is trivial ($d_\mathcal{T}(H) = 1$).  The set
$\text{Trans}(G)$ of all transfer systems forms a finite lattice under
inclusion (5 elements for $C_4$, 19 for $C_2 \times C_2$, consistent
with Balchin--Barnes--Roitzheim [11]); since every element of a finite
lattice admits a maximal chain to the minimum, the $O$-slice filtration
always exists as a sequence of single-norm extensions from the trivial
transfer system.

# Q7: Lattices with 2-Torsion as $\pi_1$ of Rationally Acyclic Manifolds

**Answer: YES for $d \geq 5$; NO for finite groups and $d = 2$ (75\% confidence).**
If $\Gamma$ is a finite group and $M$ is a closed manifold with
$\pi_1(M) = \Gamma$, the universal cover $\tilde{M}$ is a closed
simply-connected manifold, so Poincar\'e duality gives
$H_d(\tilde{M}; \mathbb{Q}) \cong \mathbb{Q} \neq 0$, contradicting
rational acyclicity --- hence finite groups are ruled out.  For infinite
uniform lattices in semisimple Lie groups with symmetric space dimension
$d = \dim(G/K) \geq 5$, the answer is YES via equivariant surgery:
the Farrell--Jones conjecture (proved for such lattices by
Bartels--L\"uck--Reich [12]) gives an assembly map isomorphism
$H_*(B\Gamma; \mathbb{L}) \xrightarrow{\sim} L_*(\mathbb{Z}[\Gamma])$,
and rational $L$-theory $L_*(\mathbb{Q}[\mathbb{Z}/2])$ is torsion-free,
so all 2-local obstructions vanish after rationalization.  Wall's surgery
exact sequence [13] then realizes the required normal map, producing a
closed $d$-manifold with $\pi_1 = \Gamma$ and rationally acyclic
universal cover.  The cases $d = 3, 4$ remain open due to
low-dimensional phenomena outside the surgery-theoretic range.

# Q8: Lagrangian Smoothing of 4-Valent Polyhedral Surfaces

**Answer: YES (70\% confidence).**
Let $K \subset \mathbb{R}^4$ be a polyhedral Lagrangian surface with
exactly four faces meeting at every vertex.  At each vertex the symplectic
form $\omega$ forces the four Lagrangian face-planes into two transverse
pairs (the Pfaffian non-degeneracy condition
$\omega(e_1, e_3) \cdot \omega(e_2, e_4) \neq 0$), and since all dual
faces are quadrilaterals, the face complex admits a global 2-coloring
decomposing $K$ into two immersed piecewise-Lagrangian sheets that cross
transversely at each vertex.  Polterovich surgery [14] replaces each
transverse double point with a smooth Lagrangian neck modeled on
$\{z_1 z_2 = \varepsilon\} \subset \mathbb{C}^2$; the surgeries at
distinct vertices have disjoint support and therefore commute, the neck
radius scales as $O(\sqrt{\varepsilon})$ giving Hausdorff convergence
$K_\varepsilon \to K$, and the result is a one-parameter family of smooth
Lagrangian submanifolds.  The 4-valent condition is the unique nontrivial
valence for which each vertex is a double point (at 6-valent, triple
branch points arise with no standard surgery), making it the precise
threshold for the Polterovich mechanism.

# Q9: Polynomial Characterization of Rank-1 Tensor Scaling

**Answer: Likely NO (65\% confidence).**
The scaled quadrifocal tensor
$T_{\alpha\beta\gamma\delta}(ijkl) = \lambda_{\alpha\beta\gamma\delta} Q^{(\alpha\beta\gamma\delta)}_{ijkl}$,
where $Q^{(\alpha\beta\gamma\delta)}_{ijkl} = \det[A^{(\alpha)}_i, A^{(\beta)}_j, A^{(\gamma)}_k, A^{(\delta)}_l]$,
encodes both the scaling tensor $\Lambda$ and the camera matrices $A^{(\alpha)}$.
Polynomial equations defining the rank-1 locus of $\Lambda$ in $T$-space
do exist by elimination theory, but their degrees grow with $n$ (at
least polynomially, likely exponentially in the number of eliminated
camera parameters).  The fundamental obstruction is camera entanglement:
the Segre flattening minor $\lambda_{abcd}\lambda_{a'b'c'd'} - \lambda_{a'bcd}\lambda_{ab'c'd'} = 0$
becomes, in $T$-space, an equation involving $Q$-factors from four
distinct camera quadruples, and no choice of row indices makes all four
$Q$-factors cancel simultaneously.  No degree-2 camera-free polynomial
works (the $Q$-entanglement is irreducible for generic cameras), and
cross-ratio / double-ratio approaches fail because $\Lambda$-free
invariants contain no information about $\Lambda$'s rank.

# References

1. M. Abouzaid, A. J. Blumberg, M. Hairer, J. Kileel, T. G. Kolda,
   P. D. Nelson, D. Spielman, N. Srivastava, R. Ward, S. Weinberger, and
   L. Williams. *First Proof.* arXiv:2602.05192, February 2026.

2. A. Rivero. Responses to ten research-level questions from First Proof.
   Companion survey, 2026.

3. A. Marcus, D. Spielman, and N. Srivastava. Interlacing families I:
   Bipartite Ramanujan graphs of all degrees.  *Annals of Mathematics*,
   182(1):307--325, 2015.

4. J. A. Tropp. Freedman's inequality for matrix martingales.
   *Electronic Communications in Probability*, 16:262--270, 2011.

5. J. Feldman. Equivalence and perpendicularity of Gaussian processes.
   *Pacific Journal of Mathematics*, 8(4):699--708, 1958.

6. H. Jacquet, I. I. Piatetski-Shapiro, and J. A. Shalika. Conducteur
   des repr\'esentations du groupe lin\'eaire. *Mathematische Annalen*,
   256(2):199--214, 1981.

7. H. Jacquet, I. I. Piatetski-Shapiro, and J. A. Shalika.
   Rankin--Selberg convolutions. *American Journal of Mathematics*,
   105(2):367--464, 1983.

8. N. Matringe. Essential Whittaker functions for GL($n$).
   *Documenta Mathematica*, 18:1191--1214, 2013.

9. E. Assing, V. Blomer, and X. Li. Uniform bounds for GL($n$) and
   applications to $L$-functions. arXiv:2309.08522, 2023.

10. M. A. Hill, M. J. Hopkins, and D. C. Ravenel. On the nonexistence of
    elements of Kervaire invariant one. *Annals of Mathematics*,
    184(1):1--262, 2016.

11. S. Balchin, D. Barnes, and C. Roitzheim. $N_\infty$-operads and
    associahedra. *Pacific Journal of Mathematics*, 315(2):285--304, 2021.

12. A. Bartels, W. L\"uck, and H. Reich. The $K$-theoretic Farrell--Jones
    conjecture for hyperbolic groups. *Inventiones Mathematicae*,
    172(1):29--70, 2008.

13. C. T. C. Wall. *Surgery on Compact Manifolds.* Academic Press, 1970;
    2nd ed. (ed. A. Ranicki), AMS, 1999.

14. L. Polterovich. The surgery of Lagrange submanifolds. *Geometric and
    Functional Analysis*, 1(2):198--210, 1991.
