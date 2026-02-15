# D24 Discovery Cycle: Q5 O-Slice Filtration

## Cycle metadata
- **Question:** Q5 (O-Slice Filtration for Incomplete Transfer Systems)
- **Current prediction:** YES, 80% confidence
- **Sources examined:** [7] Hill-Hopkins-Ravenel 2016, [21] Blumberg-Hill 2015, [22] Rubin 2021 (download failed), [29] Balchin-Barnes-Roitzheim 2021 (download failed)

## Source analysis

### [7] Hill-Hopkins-Ravenel (HHR) 2016

**Slice filtration framework (Section 4).** HHR define slice cells as
$\hat{S}(m,K) = G_+ \wedge_K S^{m\rho_K}$ with dimension $m|K|$. The slice tower
$\{P^n X\}$ is constructed via Bousfield localization with respect to these
cells. The key structural results:

- **Definition 4.1/4.4:** Slice cells and their dimension $\dim \hat{S}(m,K) = m|K|$.
- **Proposition 4.13:** Slice positivity/nullity preserved under restriction and induction.
- **Proposition 4.21:** The slice tower commutes with restriction and induction.
- **Theorem 4.42 (critical):** Strong convergence of the slice spectral sequence.
  The Mackey functor homotopy groups of $P^n X$ satisfy
  $\underline{\pi}_k P^n X = 0$ for $k > n$ (if $n \geq 0$) or $k \geq \lfloor(n+1)/g\rfloor$ (if $n < 0$),
  where $g = |G|$. This gives the connectivity/slice-positivity relationship.
- **Corollary 4.44:** An $(n-1)$-connected $G$-spectrum satisfies $X \geq n$.
- **Remark 4.22:** When $G$ is trivial, slice cells reduce to ordinary cells
  and the slice tower becomes the Postnikov tower.

**Slice Theorem and Reduction Theorem (Section 6).** For the spectrum
$MU^{((G))}$, HHR prove it is an isotropic pure spectrum. The proof uses
regular slice cells of the form $S^{\rho_f}$ where $\rho_f$ is a regular
representation. The dimension formula $\dim f = 2\sum_{j \in J} f(j)$ shows
the tight coupling between slice dimension and regular representations.

**Relevance to Q5:** The HHR slice filtration is the *complete* case
($\mathcal{T} = \mathcal{T}_{\mathrm{full}}$) of the manuscript's proposed
$O$-slice filtration. The manuscript's conjectured theorem (lines 1576-1583)
directly generalizes HHR Theorem 4.42 by replacing $|K|$ with
$d_\mathcal{T}(K)$.

### [21] Blumberg-Hill 2015

**N-infinity operads and transfer systems (Sections 3-4).** The paper
establishes the foundational classification:

- **Definition 1.1:** $N_\infty$ operads are $G$-operads with contractible
  $G$-fixed zeroth space, free $\Sigma_n$-action, and universal space
  conditions.
- **Theorem 1.2 / 3.24:** The functor $\underline{\mathcal{C}}$ from the
  homotopy category of $N_\infty$ operads to the poset $\mathcal{I}$ of
  indexing systems is a fully-faithful embedding.
- **Section 4 (Admissible sets):** The coefficient system
  $\underline{\mathcal{C}}(\mathcal{O})$ is a truncation sub-coefficient system
  of $\underline{Set}$, closed under coproducts, Cartesian products,
  self-induction, and finite limits (Lemmas 4.10-4.16, Theorem 4.17).
- **Theorem 4.18/4.19:** For the linear isometries operad on $U$, admissible
  $H$-sets are those $T$ with $\mathbb{Z}[T] \otimes U \hookrightarrow U$
  (equivariant embedding). For little disks, admissible $H$-sets are those
  with $T \hookrightarrow U$.
- **Theorem 4.22/4.24:** For $|G| > 3$, there exist universes where the
  linear isometries and little disks operads are inequivalent -- a key
  consequence of the incomplete structure.

**Norms and $O$-algebras (Sections 6-7).** This is directly relevant to the
$O$-slice construction:

- **Theorem 6.11:** An $O$-algebra $R$ is characterized by norm maps
  $G_+ \wedge_H N^T i_H^* R \to R$ for all admissible $H$-sets $T$.
- **Section 7:** For $G$-spaces, admissible sets control which transfers
  exist; for $G$-spectra, they control which norms exist. This gives
  "incomplete Mackey functors" (Corollary 7.5, Remark 7.7).
- **Proposition 7.10:** For group-like algebras, the operadic transfer
  recovers the classical transfer for admissible sets.

**Critical finding for Q5:** Blumberg-Hill establish that the admissible
$H$-sets determine which norms $N_H^K$ exist, and these norms are precisely
what control the slice cells in the HHR framework. The manuscript's
definition of $V_\mathcal{T}(H)$ (the maximal $\mathcal{T}$-admissible
representation) is a natural construction from this machinery: it collects
exactly those irreducible representations whose norms are permitted by the
transfer system.

### [22] Rubin 2021 and [29] BBR 2021

Both source downloads failed (sci-hub proxy errors). However, the
manuscript already cites their key results:

- **Rubin [22]:** Transfer systems correspond bijectively to homotopy types
  of $N_\infty$ operads. This is the classification theorem that makes
  $\mathrm{Trans}(G)$ a well-defined object.
- **BBR [29]:** $\mathrm{Trans}(G)$ forms a finite lattice under inclusion
  (meet = intersection, join = closure of union). The lattice structure is
  explicitly computed for small groups: 2 transfer systems for $C_2$,
  5 for $C_4$, 19 for $V_4 = C_2 \times C_2$.

## Lattice argument assessment

**Strength: STRONG (correct as stated).**

The lattice-theoretic proof (lines 1627-1655) that every transfer system
admits an $O$-slice filtration is elementary and correct:

1. $\mathrm{Trans}(G)$ is a finite lattice (Rubin [22], BBR [29]).
2. In any finite lattice, every element admits a maximal chain to the
   minimum.
3. The minimum is $\mathcal{T}_{\mathrm{triv}}$ (identity pairs only).
4. Each covering relation adds a single generator under the closure axioms.

This argument is purely order-theoretic and does not depend on the specific
group $G$ or the structure of the transfer systems. The explicit
verifications for $C_4$ (5 systems) and $V_4$ (19 systems) provide
computational confirmation.

**Potential weakness:** The lattice argument proves existence of the
filtration (a chain in $\mathrm{Trans}(G)$) but does *not* prove the
geometric fixed-point characterization (the HHR-type theorem). These are
logically independent claims.

## Geometric characterization assessment

**Strength: MODERATE (plausible but incomplete).**

The conjectured theorem (lines 1576-1583) states:
$$X \text{ is } O\text{-slice} \geq n \iff \Phi^H(X) \text{ is }
\lfloor n/d_\mathcal{T}(H) \rfloor\text{-connected for all } H \leq G.$$

### Forward direction ($\Rightarrow$): STRONG

The proof outline (lines 1595-1604) is sound:
- Wirthmuller isomorphism reduces $G$-equivariant vanishing to
  $H$-equivariant maps.
- $\Phi^H$ sends $S^V \mapsto S^{\dim V^H}$, and
  $\dim V_\mathcal{T}(H)^H \geq 1$ (trivial summand always present).
- The Euler class of $\rho_{G/H} - V_\mathcal{T}(H)$ must be tracked;
  the claim that it is "invertible in $\mathcal{T}$-algebras" is the key
  technical point.

**Issue:** The invertibility of the Euler class of the complementary
representation is not automatic. In the HHR case ($V = \rho_H$), the
complementary representation is zero, so this issue doesn't arise. For
incomplete transfer systems, $\rho_{G/H} - V_\mathcal{T}(H)$ can be
nontrivial, and its Euler class invertibility depends on the specific
$\mathcal{T}$-algebra structure.

### Reverse direction ($\Leftarrow$): MODERATE with identified gap

The proof outline (lines 1606-1616) uses:
- Isotropy separation sequence:
  $E\mathcal{F}_+ \wedge X \to X \to \widetilde{E}\mathcal{F} \wedge X$.
- $\Phi^H(X) \simeq (\widetilde{E}\mathcal{F} \wedge X)^H$ controls
  pure $H$-level information.
- For $O$-slice cells with $V$ a multiple of $V_\mathcal{T}(H)$, the
  connectivity hypothesis kills the mapping.
- Cells with $V$ not in the $O$-slice generating set are excluded by
  definition.

**Identified gap (acknowledged in manuscript, line 1614-1616):** The
inductive step requires controlling interactions between different subgroup
levels. For cyclic $G$, the subgroup lattice is a chain and there are no
width-$>1$ interactions. For non-cyclic $G$ (e.g., $V_4$), multiple
subgroups at the same level can interact, and the induction breaks down.

This is the most serious obstacle to a full proof.

### Extreme cases: VERIFIED

- **Complete case** ($\mathcal{T}_{\mathrm{full}}$):
  $d_\mathcal{T}(H) = |H|$, recovering HHR Theorem 4.42.
  Verified against the source.
- **Trivial case** ($\mathcal{T}_{\mathrm{triv}}$):
  $d_\mathcal{T}(H) = 1$, giving ordinary Postnikov filtration.
  Verified against HHR Remark 4.22.
- **$C_2$ witness** (lines 1618-1625): Correct -- exactly two transfer
  systems, one giving HHR slice, the other giving Postnikov.

## Dimension function concerns

The manuscript notes (lines 1550-1554, 1670-1672) that for non-cyclic $G$,
distinct maximal $\mathcal{T}$-admissible representations of the same
dimension may exist. The conjecture assumes the characterization depends
only on $d_\mathcal{T}(H) = \dim V_\mathcal{T}(H)$.

**Assessment:** This is a genuine concern. From Blumberg-Hill Section 4.3,
for non-cyclic $G$ the admissible sets can have complicated structure.
Different irreducible representations may be admissible for different
reasons, and the specific representation $V_\mathcal{T}(H)$ (not just its
dimension) may matter for the geometric fixed point functor behavior.
However, the dimension dependence is natural if one views the connectivity
criterion as counting "how many directions" $\Phi^H$ can see, which is
dimension-theoretic by nature.

## Evidence for strengthening

### Positive evidence (supporting YES)

1. **Both extreme cases work.** The complete and trivial cases are fully
   established, providing strong boundary evidence.
2. **$C_2$ witness is clean.** The simplest non-trivial case works
   perfectly with no ambiguities.
3. **Lattice existence is unconditional.** The $O$-slice filtration
   *exists* for every transfer system and every finite group.
4. **Blumberg-Hill machinery is compatible.** The norm/transfer framework
   from [21] provides the categorical infrastructure for defining $O$-slice
   cells, and their Theorem 6.11 shows $O$-algebras have exactly the right
   structure maps.
5. **Proposition 4.7 in HHR.** Norms of regular slice cells are regular
   slice cells. This extends naturally: norms of $O$-slice cells should be
   $O$-slice cells when the norm is $\mathcal{T}$-admissible.

### Negative evidence (against full YES)

1. **Non-cyclic induction gap is real.** The reverse direction requires
   width-$>1$ subgroup interactions that are not controlled by the
   current argument.
2. **Euler class invertibility is non-trivial.** The forward direction
   needs the Euler class of $\rho_{G/H} - V_\mathcal{T}(H)$ to be
   invertible, which is not guaranteed for all $\mathcal{T}$.
3. **Dimension function non-uniqueness.** For non-cyclic $G$, the
   characterization may need to depend on the specific representation,
   not just its dimension.

## Confidence adjustment

| Component | Before | After | Rationale |
|-----------|--------|-------|-----------|
| Lattice existence | 80% | 95% | Elementary and unconditional |
| Geometric char. (cyclic $G$) | 80% | 85% | Forward direction solid, reverse uses chain structure |
| Geometric char. (general $G$) | 80% | 70% | Non-cyclic gap is genuine |
| Overall prediction | 80% | **82%** | Lattice result stronger than expected; geometric char. splits by group type |

**Adjusted prediction: YES, 82% confidence.**

The lattice-theoretic component is essentially certain. The geometric
fixed-point characterization is likely correct for cyclic groups but has a
genuine gap for non-cyclic groups. The slight upward adjustment reflects
the unconditional strength of the lattice result and the clean extreme-case
verification, partially offset by the identified gaps in the general
geometric characterization.

## Possible manuscript improvements

1. **Separate the lattice claim from the geometric claim.** The lattice
   result (existence of $O$-slice filtration for any transfer system) is
   essentially proved. The geometric characterization (HHR-type theorem)
   should be more clearly flagged as conjectural for non-cyclic $G$.
2. **State the cyclic case as a theorem.** For $G = C_{p^n}$, the
   subgroup lattice is a chain, the induction works, and the Euler class
   issue is simpler. This could be stated as a theorem rather than a
   conjecture.
3. **Acknowledge the Euler class issue.** The current text (line 1602-1604)
   mentions the Euler class but calls it "invertible in $\mathcal{T}$-algebras"
   without proof. This should be flagged as requiring verification.

## New questions spawned

- Does the Euler class of $\rho_{G/H} - V_\mathcal{T}(H)$ have a
  tractable characterization in terms of the transfer system?
- For $G = V_4$ with an intermediate transfer system, can the geometric
  characterization be verified computationally?
- Is there a "mixed" version where different subgroups use different
  connectivity bounds depending on which norms are available?
