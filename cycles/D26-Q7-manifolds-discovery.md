# D26: Q7 Rationally Acyclic Manifolds with 2-Torsion -- Discovery

**Cycle:** D26 (Discovery)
**Date:** 2026-02-15
**Question:** Q7 -- Can a uniform lattice with 2-torsion in a semisimple Lie group be pi_1(M) with universal cover rationally acyclic?
**Input:** Manuscript lines 1680-1804, blackboard slot 4, Bartels-Luck-Reich [23] PDF, Wall [28] (unavailable -- sci-hub failed)

---

## 1. Surgery Obstruction Analysis

### 1.1 Wall surgery exact sequence applicability

The manuscript's equivariant surgery construction (lines 1754-1778, blackboard Sec. VI) relies on the Wall surgery exact sequence in the topological category for d >= 6 (with care for d = 5). The key steps are:

1. Start with N = Gamma'\G/K (closed aspherical manifold, F = Gamma/Gamma' acting with fixed points)
2. Remove equivariant tubular neighborhoods of Fix_sigma(N) for sigma of order 2
3. Replace with F-free Q-acyclic caps
4. Check that the rational surgery obstruction vanishes

**Assessment of Step 3 (Q-acyclic cap lemma):** The blackboard claims (Sec. VI) that for d >= 6 and F = Z/2, there exists a compact F-free d-manifold W with boundary S^{d-1} (F-free) and H_*(W; Q) = 0. The proof sketch starts with D^d with Z/2 acting by reflection and performs equivariant surgery on the fixed set.

**Concern (MEDIUM severity):** The proof sketch is incomplete. The equivariant surgery on D^{d-1} (the fixed set) introduces new homology that must be killed over Q. In dimensions >= 6, surgery below the middle dimension suffices to kill rational homology while maintaining freeness of the action away from the excised fixed locus. This is plausible but not rigorously proved in the blackboard. The key technical point: the normal bundle of Fix_sigma(N) in N has rank equal to the codimension of the fixed set. For an order-2 isometry of a Riemannian manifold, the fixed set has codimension equal to dim(G/K) minus dim(G^sigma/K^sigma), where G^sigma is the fixed-point subgroup. For "generic" 2-torsion elements, this codimension is >= 2, which is needed for the equivariant tubular neighborhood theorem.

**Assessment of Step 4 (rational surgery obstruction):** The argument that theta in L_d(Q[Gamma]) vanishes is correct in principle. The rational symmetric signature transfers from the already-realized Gamma'\G/K, and rational L-theory is torsion-free (L_n(Q) = Z for n equiv 0 mod 4, 0 otherwise). The blackboard's computation of L_*(Q[Z/2]) = L_*(Q) oplus L_*(Q) (via Q[Z/2] = Q x Q) is correct.

### 1.2 Integral vs. rational obstructions

The manuscript correctly identifies that only RATIONAL surgery obstructions are relevant (since the target is Q-acyclicity, not contractibility). This eliminates the 2-torsion in L_*(Z[Z/2]) (specifically the Z/2 in L_1 and L_2) which would be the main worry.

**Key insight confirmed:** The 2-torsion in the integral L-groups L_*(Z[Gamma]) does NOT obstruct the rational construction. The Z/2-elements in L_1^s(Z[Z/2]) and L_2^s(Z[Z/2]) (blackboard Sec. IV) are killed upon rationalization. This is the critical reason the construction works for Q-acyclicity but would fail for Z-acyclicity.

---

## 2. Dimension-Specific Analysis: d = 3, 4

### 2.1 d = 3 (Kleinian groups)

**Setting:** Gamma = cocompact lattice in SO(3,1) = Isom(H^3) with 2-torsion. Seek closed 3-manifold M with pi_1(M) = Gamma and universal cover Q-acyclic.

**Geometrization constraints (post-Perelman):** Every closed orientable 3-manifold admits a geometric decomposition. If pi_1(M) = Gamma (a lattice in SO(3,1)), then M is hyperbolic or has a JSJ decomposition with hyperbolic pieces.

**The open 3-manifold problem:** The universal cover of M would be an open simply-connected 3-manifold. By the Whitehead conjecture (now a theorem for open 3-manifolds by Perelman's work), every contractible open 3-manifold is homeomorphic to R^3. But we don't need contractibility -- only Q-acyclicity. The question reduces to: does there exist a simply-connected open 3-manifold with H_*(~; Q) = 0 but pi_*(~) != 0?

**Finding:** Simply-connected open 3-manifolds that are Q-acyclic but not contractible DO exist in principle (consider the universal cover of a manifold built from a non-trivial rational homology sphere). However, for a closed 3-manifold with infinite fundamental group, the universal cover is always a simply-connected open 3-manifold, and by the geometrization theorem and the resolution of the Poincare conjecture, such covers are diffeomorphic to R^3 if the manifold is irreducible. If M is irreducible with infinite pi_1, then its universal cover is R^3 (contractible), and M is aspherical -- forcing pi_1 torsion-free.

**Conclusion for d = 3:** If M is irreducible, the answer is NO (same as d = 2). The remaining question is whether a REDUCIBLE 3-manifold could work. Connected sums M_1 # M_2 with pi_1(M) = Gamma are problematic because the Grushko decomposition Gamma = A * B contradicts Gamma being a lattice (lattices in rank-1 semisimple groups do not split as nontrivial free products by Margulis' normal subgroup theorem for higher rank, or by more elementary arguments for SO(3,1)).

**Updated assessment for d = 3: Likely NO** (previously OPEN). The geometrization theorem severely constrains the possibilities. A lattice in SO(3,1) with torsion cannot be pi_1 of an irreducible 3-manifold with Q-acyclic universal cover (because irreducible + infinite pi_1 => aspherical => torsion-free pi_1), and cannot split as a free product (so reducible manifolds are ruled out).

### 2.2 d = 4

**Setting:** Gamma = cocompact lattice in SO(4,1) or SU(2,1) with 2-torsion.

**Surgery failure in dimension 4:** The Wall surgery exact sequence does not hold in dimension 4. Specifically:
- Freedman's topological surgery theorem applies to "good" fundamental groups (groups not containing a non-abelian free group), but lattices in semisimple groups DO contain non-abelian free groups (by the Tits alternative).
- Smooth surgery is obstructed by gauge-theoretic invariants (Donaldson invariants, Seiberg-Witten invariants) that have no analogue in higher dimensions.
- The s-cobordism theorem fails in dimension 4.

**Positive considerations:** Despite surgery failure:
- Freedman's classification of simply-connected topological 4-manifolds shows that the intersection form determines the homeomorphism type. This doesn't directly help since our universal covers are non-compact.
- The Davis construction [24] can potentially produce aspherical 4-manifolds with prescribed fundamental groups, but these have contractible (not merely Q-acyclic) universal covers.

**Updated assessment for d = 4: Remains OPEN**, with a slight lean toward NO based on the difficulty of constructing non-aspherical 4-manifolds with controlled fundamental group and Q-acyclic universal cover, combined with the failure of surgery.

---

## 3. Farrell-Jones Applicability with 2-Torsion

### 3.1 Citation issue (IMPORTANT)

The manuscript (line 1744-1745) states: "The Farrell-Jones conjecture (known for lattices in semisimple Lie groups by Bartels-Luck-Reich [23])".

**Problem:** Reference [23] is "The K-theoretic Farrell-Jones conjecture for hyperbolic groups" (Bartels-Luck-Reich 2008). This paper proves:
- Only the **K-theoretic** version (not L-theoretic)
- Only for **hyperbolic** groups (not lattices in higher-rank semisimple groups)

Uniform lattices in semisimple groups of rank >= 2 are NOT Gromov-hyperbolic (they contain Z x Z subgroups, violating the thin triangle condition). They are CAT(0) groups.

**Correct references:**
- For L-theoretic FJ for CAT(0) groups (which includes lattices in semisimple Lie groups acting on G/K): **Bartels-Luck, "The Borel conjecture for hyperbolic and CAT(0)-groups," Annals of Mathematics 175:631-689, 2012.**
- For the most general version covering all lattices in virtually connected Lie groups: **Bartels-Farrell-Luck, "The Farrell-Jones conjecture for cocompact lattices in virtually connected Lie groups," JAMS 27:339-388, 2014.**

**Impact on the argument:** The mathematical content is CORRECT -- the FJ conjecture IS known (both K- and L-theoretic versions) for the groups in question. Only the citation is wrong. The assembly map isomorphism claimed at line 1746 is valid.

### 3.2 2-torsion and FJ

The Farrell-Jones conjecture does NOT require the group to be torsion-free. In fact, the family of virtually cyclic subgroups VCyc that appears in the formulation is precisely designed to handle torsion. The assembly map

H_n^Gamma(E_{VCyc} Gamma; L_Z) -> L_n(Z[Gamma])

is an isomorphism for all Gamma satisfying FJ, regardless of torsion.

**Key point for Q7:** The 2-torsion elements of Gamma contribute to the left-hand side through the structure of the classifying space E_{VCyc} Gamma. The isotropy groups of E_{VCyc} Gamma are virtually cyclic subgroups, which include the finite cyclic subgroups generated by 2-torsion elements. Over Q, the contributions from these finite isotropy groups are tractable because L_*(Q[Z/2]) is computable (as done in the blackboard).

**Conclusion:** The FJ conjecture applies to lattices with 2-torsion without any additional issues. The 2-torsion is already accounted for in the framework.

---

## 4. Strength Assessment of Arguments

### 4.1 Finite group argument (Poincare duality obstruction)

**Strength: VERY STRONG (essentially complete proof)**

The argument that no finite group can be pi_1(M) with universal cover Q-acyclic (for dim > 0) is rigorous:
- Finite pi_1 => universal cover is a closed manifold (finite-sheeted cover of a closed manifold)
- Simply connected + closed + orientable => Poincare duality => H_d != 0 for d = dim M
- Contradicts Q-acyclicity

This is a clean, self-contained proof. No gaps.

### 4.2 Equivariant surgery construction (d >= 5)

**Strength: STRONG SKETCH (needs formalization)**

The construction outline is mathematically sound:
1. The Selberg lemma provides the normal torsion-free subgroup (RIGOROUS)
2. The quotient F = Gamma/Gamma' acts on N = Gamma'\G/K with fixed points (RIGOROUS)
3. The rational PD structure and L-theory computations are correct (RIGOROUS)
4. The equivariant Q-acyclic cap existence is plausible for d >= 6 but not fully proved (GAP)
5. The rational surgery obstruction vanishing is correct (RIGOROUS)

**Main gap:** Step 4. The cap lemma needs a careful surgery-theoretic argument showing that an equivariant surgery sequence can kill the rational homology of the fixed-set neighborhood while maintaining freeness. This is a standard-but-technical application of equivariant surgery theory (Dovermann-Schultz, Petrie).

### 4.3 d = 2 argument

**Strength: COMPLETE PROOF**

Simply-connected open surfaces are homeomorphic to R^2 (by classification of surfaces). Hence contractible, hence M aspherical, hence pi_1 torsion-free. No lattice with torsion qualifies.

### 4.4 d = 3 argument (NEW in this cycle)

**Strength: STRONG BUT NOT COMPLETE**

The argument via geometrization is new evidence:
- Irreducible + infinite pi_1 => aspherical => torsion-free pi_1 (by Perelman/geometrization)
- Lattices in SO(3,1) don't split as free products => can't be pi_1 of reducible manifolds

This is a compelling argument but relies on the claim that lattices in SO(3,1) don't split as nontrivial free products. This follows from the fact that lattices in rank-1 groups are either virtually free (impossible for cocompact lattices in SO(3,1) which have cohomological dimension 3) or one-ended (by a result of Borel-Serre or more elementarily from the fact that cocompact lattices act properly cocompactly on a contractible manifold H^3).

---

## 5. Confidence Adjustment

### Previous: YES d >= 5, 70% confidence

### Revised assessment:

| Dimension | Answer | Confidence | Change |
|-----------|--------|------------|--------|
| d = 2 | NO | 99% | unchanged |
| d = 3 | Likely NO | 80% | upgraded from OPEN |
| d = 4 | OPEN (lean NO) | 55% NO | slightly more pessimistic |
| d >= 5 | YES | 75% | +5% (FJ correctly applicable, construction sound) |
| Finite groups | NO | 99% | unchanged |

**Overall Q7 prediction: YES for d >= 5 (75%), likely NO for d <= 3, OPEN for d = 4**

**Net confidence: 72%** (up from 70%)

The main improvements in this cycle:
1. Verified that FJ conjecture IS known for these groups (just cited incorrectly -- [23] is the wrong paper)
2. Strengthened the d = 3 argument from OPEN to Likely NO via geometrization
3. Confirmed that 2-torsion creates no special issues for FJ applicability
4. Identified that the main remaining gap is the equivariant Q-acyclic cap lemma (Step 4 of the construction)

---

## 6. Actionable Findings

### 6.1 Citation fix needed (HIGH priority)

Line 1744-1745 of manuscript: Replace "Bartels-Luck-Reich [23]" with the correct reference for L-theoretic FJ for lattices in semisimple Lie groups. The correct paper is Bartels-Luck 2012 (Annals) or Bartels-Farrell-Luck 2014 (JAMS). This requires adding a new bibliography entry.

**Proposed new reference:**
A. Bartels and W. Luck, "The Borel conjecture for hyperbolic and CAT(0)-groups," *Annals of Mathematics* 175(2):631-689, 2012.

This paper proves both K- and L-theoretic FJ for groups acting properly and cocompactly on CAT(0) spaces, which includes all uniform lattices in semisimple Lie groups (acting on the symmetric space G/K).

### 6.2 d = 3 prose update (MEDIUM priority)

Lines 1788-1790 currently state: "d = 3, 4: OPEN. Low-dimensional topology obstructions..."

The d = 3 case can now be upgraded to "Likely NO" with the geometrization argument. Proposed revision: separate d = 3 (likely NO by geometrization + free product impossibility) from d = 4 (genuinely OPEN).

### 6.3 Missing reference: Bartels-Farrell-Luck 2014

If the most precise citation is wanted, add:
A. Bartels, F. T. Farrell, and W. Luck, "The Farrell-Jones conjecture for cocompact lattices in virtually connected Lie groups," *Journal of the AMS* 27(2):339-388, 2014.

This covers ALL lattices (not just uniform ones) in virtually connected Lie groups.

### 6.4 Equivariant surgery reference gap

The equivariant Q-acyclic cap construction could benefit from citing:
- K. H. Dovermann and R. Schultz, *Equivariant Surgery Theories and Their Periodicity Properties*, Lecture Notes in Mathematics 1443, Springer, 1990.
- T. Petrie, "Pseudoequivalences of G-manifolds," *Proceedings of Symposia in Pure Mathematics* 32 (1978), 169-210.

These provide the equivariant surgery machinery needed to rigorously establish Step 4 of the construction.

---

## 7. New Source Candidates

| # | Authors | Title | Year | Relevance | Priority |
|---|---------|-------|------|-----------|----------|
| 1 | Bartels-Luck | The Borel conjecture for hyperbolic and CAT(0)-groups | 2012 | Correct FJ reference for Q7 | HIGH |
| 2 | Bartels-Farrell-Luck | FJ for cocompact lattices in virtually connected Lie groups | 2014 | Most precise FJ reference | MEDIUM |
| 3 | Dovermann-Schultz | Equivariant Surgery Theories | 1990 | Rigorous equivariant surgery | LOW |
| 4 | Luck | Survey on classifying spaces for families of subgroups | 2005 | Already in blackboard references | LOW |

---

## 8. Summary

The Q7 argument is fundamentally sound. The main findings of this discovery cycle are:

1. **Citation error:** [23] (Bartels-Luck-Reich 2008, K-theoretic FJ for hyperbolic groups) is the wrong reference for the L-theoretic FJ for lattices in semisimple Lie groups. The correct reference is Bartels-Luck 2012 or Bartels-Farrell-Luck 2014. The mathematical claim is still correct.

2. **d = 3 upgrade:** The geometrization theorem (Perelman) combined with the irreducibility of lattice groups allows upgrading d = 3 from OPEN to "Likely NO". This strengthens the dimensional analysis.

3. **2-torsion is benign for FJ:** The Farrell-Jones conjecture framework handles torsion through the family of virtually cyclic subgroups. No additional issues arise from 2-torsion.

4. **Remaining gap:** The equivariant Q-acyclic cap lemma (blackboard Sec. VI) is plausible but not rigorously proved. This is the single most important gap in the construction.

5. **Confidence: 72%** (up from 70%). The increase is modest because no new construction technique was found, but the verification of FJ applicability and the d = 3 clarification both strengthen the overall picture.
