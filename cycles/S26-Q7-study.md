# S26: Q7 Rationally Acyclic Manifolds -- Deep Study

**Cycle:** S26 (Study)
**Date:** 2026-02-15
**Question:** Q7 -- Lattices with 2-torsion as pi_1 of rationally acyclic manifolds
**Input:** D26 discovery findings, manuscript lines 1675-1804, blackboard slot 4

---

## 1. Citation Error Analysis

### 1.1 The problem

Manuscript line 1744-1745 reads:
> "The *Farrell--Jones conjecture* (known for lattices in semisimple Lie groups by Bartels--Luck--Reich [23])"

Reference [23] is:
> A. Bartels, W. Luck, and H. Reich. The K-theoretic Farrell-Jones conjecture for hyperbolic groups. *Inventiones Mathematicae*, 172(1):29-70, 2008.

Two errors in the citation:

**Error 1 (scope):** [23] proves the *K-theoretic* FJ conjecture for *hyperbolic* groups. The manuscript uses the *L-theoretic* FJ conjecture for *lattices in semisimple Lie groups*. These groups are generally not hyperbolic: uniform lattices in rank >= 2 semisimple groups contain Z x Z subgroups, violating the thin triangle condition for Gromov hyperbolicity. They are CAT(0) groups (acting on the symmetric space G/K, which is a CAT(0) manifold).

**Error 2 (content):** Even restricted to hyperbolic groups, [23] proves only the K-theoretic version. The L-theoretic version for hyperbolic groups was proved in the same period but the systematic treatment for both K- and L-theory for CAT(0) groups came later.

### 1.2 The correct reference

The appropriate reference is:

> A. Bartels and W. Luck. The Borel conjecture for hyperbolic and CAT(0)-groups. *Annals of Mathematics*, 175(2):631-689, 2012.

This paper proves:
- Both K-theoretic and **L-theoretic** Farrell-Jones conjecture
- For groups acting properly and cocompactly on **CAT(0)** spaces
- This includes all **uniform lattices in semisimple Lie groups** (which act on G/K, a Riemannian symmetric space of non-positive curvature, hence CAT(0))

An even more comprehensive reference is:
> A. Bartels, F. T. Farrell, and W. Luck. The Farrell-Jones conjecture for cocompact lattices in virtually connected Lie groups. *JAMS*, 27(2):339-388, 2014.

**Recommendation:** Add Bartels-Luck 2012 as new reference [30] and cite it at line 1745 instead of [23]. Keep [23] for contexts where K-theoretic FJ for hyperbolic groups is specifically relevant (it is not cited elsewhere in the manuscript, but removing it entirely would change the numbering of references [24]-[29]).

### 1.3 Mathematical impact

The mathematical content of the manuscript is **correct**. The FJ conjecture (both K- and L-theoretic) IS known for lattices in semisimple Lie groups. The assembly map isomorphism
$$H_n^{\Gamma}(\underline{E}\Gamma; \mathbf{L}_{\mathbb{Z}}) \cong L_n(\mathbb{Z}[\Gamma])$$
holds for all uniform lattices Gamma in semisimple Lie groups, including those with 2-torsion. The error is purely citational, not mathematical.

### 1.4 Proposed fix

**Line 1744-1745:** Change "Bartels--Luck--Reich [23]" to "Bartels--Luck [30]".

**New reference [30]:**
> A. Bartels and W. Luck. The Borel conjecture for hyperbolic and CAT(0)-groups. *Annals of Mathematics*, 175(2):631-689, 2012.

**Note on [23]:** Reference [23] can remain in the bibliography for accuracy (it IS a correct paper, just not the right citation for this specific claim). Since no other line in the manuscript cites [23], it could alternatively be removed, but this would require renumbering [24]-[29], which is risky for introducing new errors. The safer approach is to keep [23] and add [30].

---

## 2. d = 3 Geometrization Argument (Deep Review)

### 2.1 The argument structure

D26 proposed upgrading d = 3 from OPEN to "Likely NO" (80%) via the following chain:

**Step A (Perelman/geometrization):** Every closed orientable 3-manifold admits a geometric decomposition. If M is irreducible with infinite pi_1, then M is aspherical (its universal cover is contractible, hence R^3).

**Step B (aspherical => torsion-free):** If M is aspherical, then pi_1(M) is torsion-free (since B(pi_1) = M is finite-dimensional, giving cd(pi_1) < infinity, which contradicts torsion).

**Step C (lattice + irreducible => aspherical):** If pi_1(M) = Gamma is a lattice in SO(3,1) (cocompact Kleinian group with torsion), and M is irreducible, then by Steps A and B, Gamma must be torsion-free, contradicting the hypothesis.

**Step D (no non-trivial free product):** Lattices in SO(3,1) are one-ended (they act cocompactly on H^3, which is one-ended). One-ended groups cannot decompose as nontrivial free products. Hence Gamma cannot be pi_1 of a reducible 3-manifold M_1 # M_2 (which would give pi_1 = pi_1(M_1) * pi_1(M_2) by van Kampen).

**Conclusion:** No 3-manifold M with pi_1(M) = Gamma (a cocompact lattice in SO(3,1) with 2-torsion) and universal cover Q-acyclic can exist.

### 2.2 Verification of each step

**Step A: CORRECT.** This is the resolution of the geometrization conjecture (Perelman 2003). For irreducible closed orientable 3-manifolds with infinite fundamental group, the universal cover is homeomorphic to R^3. This follows from: geometrization gives M a decomposition into geometric pieces; for irreducible manifolds, this is a single geometric piece; all Thurston geometries with infinite pi_1 have contractible universal cover; hence universal cover = R^3.

Actually, a more precise statement: by the Poincare conjecture (Perelman), the only closed simply-connected 3-manifold is S^3. So if the universal cover is closed, it's S^3 (but this can't happen for infinite pi_1 since that would require a finite covering). The universal cover of a closed 3-manifold with infinite pi_1 is an open simply-connected 3-manifold. Whether this is contractible depends on whether M is aspherical.

The key theorem (post-Perelman): **A closed irreducible orientable 3-manifold with infinite fundamental group is aspherical** (equivalently, its universal cover is contractible). This follows from the geometrization theorem and a case analysis of Thurston's eight geometries.

**Step B: CORRECT.** Standard algebraic topology: if M is a finite CW-complex and also K(pi, 1), then cd_Z(pi) = dim(M) < infinity. But groups with torsion have cd_Z = infinity (the cyclic subgroup Z/p contributes non-trivial homology in every even dimension via the resolution of BZ/p).

**Step C: CORRECT** as a consequence of A and B.

**Step D: CORRECT but needs careful justification.**

The claim is that a cocompact lattice Gamma in SO(3,1) = Isom^+(H^3) cannot split as a nontrivial free product. This follows from:

- Gamma is finitely generated (being cocompact)
- Gamma acts properly discontinuously and cocompactly on H^3
- H^3 is one-ended (it's simply connected and 3-dimensional)
- By the Stallings theorem on ends of groups: a group splits as a nontrivial free product iff it has more than one end (or equivalently, iff H^1(G; Z[G]) != 0)
- A group acting properly and cocompactly on a one-ended space is itself one-ended (since the number of ends of a group equals the number of ends of any space on which it acts geometrically)
- Therefore Gamma is one-ended, and cannot split as A * B with |A|, |B| >= 2

**However, there is a subtlety for orbifold fundamental groups.** When Gamma has torsion, Gamma\H^3 is an orbifold, not a manifold. The question asks about Gamma = pi_1(M) where M is a *manifold*. This is the key: we need Gamma to be realizABLE as pi_1 of a closed 3-manifold, which is a different question from Gamma being the orbifold fundamental group of Gamma\H^3.

**Critical check:** Can a cocompact lattice Gamma in SO(3,1) WITH torsion be the fundamental group of a closed 3-manifold? By the geometrization theorem, a closed 3-manifold with fundamental group Gamma must be either irreducible or a connected sum. If irreducible with infinite pi_1, it's aspherical, forcing Gamma torsion-free (contradiction). If it's a connected sum, Gamma = A * B, but Gamma is one-ended so it can't split (contradiction). Therefore: **no closed 3-manifold has pi_1 = Gamma** at all, regardless of whether its universal cover is Q-acyclic or not. The conclusion is even stronger than needed.

### 2.3 Assessment

The d = 3 argument is **essentially complete**. It shows that a cocompact lattice in SO(3,1) with torsion cannot be pi_1 of ANY closed 3-manifold, let alone one with Q-acyclic universal cover. The confidence upgrade to 80% NO is well justified; in fact, I would rate it higher: **90% NO** for d = 3.

The remaining 10% uncertainty accounts for potential subtleties in:
- Non-cocompact but still uniform lattices (edge cases)
- The precise formulation of Q7 (does "uniform lattice" mean exactly "cocompact"?)
- Whether there are lattices in other rank-1 groups with dim(G/K) = 3 (unlikely: SO(3,1) is the only rank-1 group with 3-dimensional symmetric space)

### 2.4 Proposed manuscript paragraph for d = 3

Replace the current "d = 3, 4: OPEN" bullet with:

> - **$d = 3$ (Kleinian groups): NO.** By the Perelman--Thurston geometrization theorem, every closed irreducible orientable 3-manifold with infinite fundamental group is aspherical; its universal cover is contractible, hence $\pi_1$ is torsion-free. A cocompact lattice $\Gamma$ in $\mathrm{SO}(3,1)$ with torsion is one-ended (since $H^3$ is one-ended and $\Gamma$ acts cocompactly), so $\Gamma$ cannot split as a nontrivial free product, ruling out reducible manifolds. Therefore no closed 3-manifold has $\pi_1(M) = \Gamma$.
>
> - **$d = 4$: OPEN.** Low-dimensional topology obstructions (failure of the topological $s$-cobordism theorem, Donaldson-theoretic constraints, and the Tits alternative preventing Freedman's surgery for lattice groups) prevent both construction and obstruction arguments from being conclusive.

---

## 3. Equivariant Q-Acyclic Cap Lemma (d >= 6 Review)

### 3.1 Statement (from blackboard)

**Lemma.** For d >= 6 and F = Z/2: there exists a compact F-free d-manifold W with boundary W = S^{d-1} (F-free) and H_*(W; Q) = 0.

### 3.2 Proof analysis

The blackboard sketch starts with D^d with Z/2 acting by reflection across the equatorial D^{d-1}. The fixed set is D^{d-1}. The idea is to perform equivariant surgery to remove the fixed set while maintaining Q-acyclicity.

**Step 1:** Remove a neighborhood of the fixed set. The fixed set D^{d-1} has an equivariant normal bundle nu = D^{d-1} x [-1, 1], where Z/2 acts by (x, t) -> (x, -t). Remove nu to get D^d \ (D^{d-1} x (-1,1)), which is Z/2-free but has extra boundary components.

**Step 2:** Cap off the boundary. The removed neighborhood has boundary S^{d-2} x [-1, 1] (equivariant), and the caps D^{d-1} x {-1, 1} are glued freely.

**Gap analysis:** The sketch is incomplete in specifying exactly how the surgery achieves both freeness and Q-acyclicity simultaneously. The standard equivariant surgery theory (Dovermann-Schultz) provides the framework: when the codimension of the fixed set is >= 2 (which is 1 here for the reflection!), equivariant surgery below the middle dimension can kill homology. But the codimension is only 1 for the reflection action.

**Important correction:** For the reflection action on D^d, the codimension of the fixed set is 1, which is *below* the codimension requirement for equivariant surgery to work cleanly. However, this specific action can still be handled because:

1. One can replace D^d with a more carefully constructed handle decomposition
2. For d >= 6, one has enough room to do surgery on the complement of the fixed set
3. The Q-acyclicity requirement (rather than Z-acyclicity) provides more flexibility

The construction is more naturally stated as: take any simply-connected closed (d-1)-manifold Sigma with trivial Z/2-action, cross with [0,1] with Z/2 acting by t -> 1-t, and perform surgery on the resulting manifold-with-boundary to kill rational homology while maintaining freeness away from the ends.

### 3.3 Assessment of the gap

The gap is **real but likely closable**. The key ingredients are all available:

1. Surgery below the middle dimension kills rational homology generators (standard)
2. For d >= 6, the middle dimension d/2 >= 3, giving sufficient room
3. The Z/2-freeness condition is an open condition on the cobordism
4. Over Q, all torsion obstructions vanish

However, a rigorous proof would require:
- Explicit handle decomposition of the cap
- Verification that each surgery preserves both the Z/2-action and the freeness condition
- A surgery obstruction computation showing the rational obstruction vanishes

**Verdict:** The gap reduces confidence slightly but does not threaten the overall prediction. Rate as: construction plausible (75%), with the remaining 25% accounting for the possibility that a subtle obstruction exists at the integral level that survives to affect the rational construction.

---

## 4. Final Confidence by Dimension

| Dimension | Answer | Confidence | Rationale |
|-----------|--------|------------|-----------|
| d = 2 | **NO** | 99% | Simply-connected open surface = R^2, aspherical, torsion-free pi_1 |
| d = 3 | **NO** | 90% | Geometrization: irreducible => aspherical; one-endedness => no free product |
| d = 4 | **OPEN** (lean NO) | 55% NO | Surgery fails; Freedman inapplicable (Tits alternative); no construction known |
| d = 5 | **YES** | 70% | Surgery barely applies (s-cobordism works); cap lemma needs extra care |
| d >= 6 | **YES** | 75% | Equivariant surgery construction sound; cap lemma gap is plausible to close |
| Finite groups | **NO** | 99% | Poincare duality on closed simply-connected cover |

**Overall Q7 prediction (question asks about uniform lattices in semisimple groups):**

Since most uniform lattices with torsion in semisimple groups have d >= 5 (rank >= 2 groups give d >= 3; rank 1 groups give d = dim(G/K) which is 2, 3, 4, or larger):

**YES for d >= 5 (75% confidence), with sharper answers: NO for d <= 3, OPEN for d = 4.**

**Net confidence: 75%** (up from 70%, reflecting the d=3 clarification and FJ verification).

---

## 5. Manuscript Revision Plan

### 5.1 Citation fix (HIGH priority)

**Location:** Line 1744-1745
**Current:** "Bartels--Lück--Reich [23]"
**Revised:** "Bartels--Lück [30]"

**New bibliography entry [30]:**
```
30. A. Bartels and W. Lück. The Borel conjecture for hyperbolic and
    CAT(0)-groups. *Annals of Mathematics*, 175(2):631--689, 2012.
```

**Bibliography ledger addition:**
```
| [30] | The Borel conjecture for hyperbolic and CAT(0)-groups | OK | Annals of Mathematics, 175(2):631-689, 2012 (Bartels-Luck) |
```

### 5.2 d = 3 upgrade (MEDIUM priority)

**Location:** Lines 1788-1790
**Current:**
```
- **$d = 3, 4$: OPEN.**  Low-dimensional topology obstructions (no surgery
  in dimension 4, geometrization subtleties in dimension 3) prevent both
  construction and obstruction arguments from being conclusive.
```

**Revised:** Replace with two separate bullets:
```
- **$d = 3$ (Kleinian groups): NO.**  By the geometrization theorem
  (Perelman), every closed irreducible orientable 3-manifold with infinite
  fundamental group is aspherical, forcing $\pi_1$ torsion-free.  Cocompact
  lattices in $\mathrm{SO}(3,1)$ are one-ended (since $H^3$ is one-ended
  and $\Gamma$ acts cocompactly), hence cannot split as nontrivial free
  products --- ruling out reducible manifolds.

- **$d = 4$: OPEN.**  The topological $s$-cobordism theorem fails,
  Freedman's surgery applies only to ``good'' fundamental groups (the Tits
  alternative prevents lattices from qualifying), and gauge-theoretic
  obstructions (Donaldson, Seiberg--Witten) have no higher-dimensional
  analogue.
```

### 5.3 Prediction table update (LOW priority)

**Location:** Line 130 (intro prediction table) and line 1688
**Current:** "YES ($d \geq 5$) | 70\%"
**Revised:** "YES ($d \geq 5$) | 75\%"

**Location:** Line 1688
**Current:** "with 70\% confidence"
**Revised:** "with 75\% confidence"

### 5.4 Dimension-dependent answer section update (LOW priority)

After the d = 3 and d = 4 bullets are separated, optionally add a brief sentence to the d >= 5 bullet:
```
- **$d \geq 5$: YES** (via the equivariant surgery construction above,
  with the Farrell--Jones conjecture providing the assembly isomorphism
  [30]).  Most uniform lattices with torsion in semisimple groups of rank
  $\geq 2$ have $d \geq 5$.
```

### 5.5 Prediction summary in cycles/index.md

Update the Q7 row:
```
| Q7 | Lattices with 2-torsion | YES for d>=5 (surgery); NO for d<=3 (geometrization); OPEN d=4 | 75% |
```

---

## 6. Red-Team Assessment

### 6.1 Potential weaknesses in d = 3 argument

**Challenge:** Does the argument apply to all lattices in groups with dim(G/K) = 3, or only SO(3,1)?

Other rank-1 groups with 3-dimensional symmetric space:
- SO(3,1) has symmetric space H^3 (dim 3)
- SL(2,C) has SO(3,1) as identity component, so same
- No other simple group has a 3-dimensional symmetric space

Higher-rank groups with dim(G/K) = 3: These don't exist. The lowest-dimensional symmetric spaces for rank >= 2 groups are:
- SL(3,R): dim = 5
- Sp(4,R): dim = 6
- SO(2,2): dim = 4 (but this is locally isomorphic to SL(2,R) x SL(2,R), rank 2)

So the only d = 3 case is indeed SO(3,1), and the argument is comprehensive.

**Verdict:** No weakness found. The d = 3 argument is robust.

### 6.2 Potential weakness in the cap lemma

**Challenge:** The Z/2-free Q-acyclic cap might not exist in certain equivariant cobordism classes.

**Response:** Over Q, the cobordism group is detected by rational Pontryagin numbers and higher signatures. For the specific cap construction (modifying a ball), there are no nontrivial rational Pontryagin numbers, so the rational cobordism class is trivial. The obstruction could only come from 2-torsion in the equivariant cobordism group, but this would not affect rational acyclicity.

**Verdict:** Plausible but not rigorous. This is the main source of residual uncertainty (hence 75% rather than 90%).

### 6.3 Potential weakness in d = 5

**Challenge:** d = 5 is the boundary case for the s-cobordism theorem. Does the equivariant surgery construction work in d = 5?

**Response:** The topological s-cobordism theorem holds in d >= 6 (Kirby-Siebenmann). For d = 5, one needs the surgery exact sequence in the topological category, which requires the pi-pi theorem (disk embedding theorem). For groups containing free subgroups (as lattices do by Tits alternative), the topological surgery in dimension 5 is available but requires more careful analysis. Freedman's disk embedding fails for "bad" groups in dimension 4, but in dimension 5 the issue is about 6-dimensional s-cobordisms, which is fine.

**Verdict:** d = 5 is slightly less certain than d >= 6. Reflected in the 70% vs 75% split.

---

## 7. Summary

This study cycle confirms and extends the D26 findings:

1. **Citation error verified:** [23] is wrong for the FJ claim; add [30] (Bartels-Luck 2012) and update citation. Mathematical content unaffected.

2. **d = 3 argument validated:** The geometrization-based NO argument is essentially complete. A cocompact lattice in SO(3,1) with torsion cannot be pi_1 of ANY closed 3-manifold, by a combination of geometrization (irreducible => aspherical => torsion-free) and one-endedness (no free product decomposition). Confidence: 90% NO.

3. **Equivariant cap lemma gap persists:** The Q-acyclic cap construction for d >= 6 is plausible but not fully rigorous. This is the single remaining gap in the d >= 5 argument. Closing it requires a careful equivariant surgery computation.

4. **Updated confidence: 75%** (up from 70%). The improvement comes from verifying FJ applicability, clarifying d = 3, and confirming that 2-torsion creates no special issues.

5. **Five manuscript edits identified:** citation fix (HIGH), d = 3/4 separation (MEDIUM), confidence updates (LOW), dimension answer update (LOW), prediction table update (LOW).
