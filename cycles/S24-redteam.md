# S24 Red Team Review

## Persona: Hostile referee in equivariant homotopy theory

### Critique 1: The "cyclic theorem" is not actually proved

**Severity: HIGH**

The manuscript provides a proof *outline* for the cyclic case. The Euler class
invertibility claim (line 1602--1604) is asserted without proof. For a survey,
"Theorem (proof outline)" is acceptable, but calling this a "theorem" without
a complete proof in a referenced paper is an overstatement.

**Recommended mitigation:** Label it as "Theorem (cyclic case, proof sketched)"
or "Proposition" with a detailed sketch. Reserve "Theorem" for the lattice
existence result, which is fully proved.

**S24 response:** Accepted. The cyclic result should be labeled carefully.
"Theorem" with "proof outline" is standard in surveys (cf. HHR itself, which
has many results stated with proof sketches in Section 4). But the label should
be honest about the level of detail.

### Critique 2: The dimension function is under-examined

**Severity: MEDIUM**

The definition of $V_\mathcal{T}(H)$ (line 1546) collects irreducible
representations $W$ such that the norm $N_H^K W$ exists for *some* $K > H$.
For non-cyclic $G$, different $K$'s may require different $W$'s. The claim
that the characterization depends only on $d_\mathcal{T}(H)$ (not on the
specific representation $V_\mathcal{T}(H)$) is acknowledged as an assumption
(line 1553) but not tested beyond $C_2$, $C_4$, $V_4$.

**Recommended mitigation:** Either (a) verify the dimension-only hypothesis
for a non-cyclic group with inequivalent representations of the same dimension,
or (b) weaken the conjecture to depend on $V_\mathcal{T}(H)$ directly.

**S24 response:** For cyclic groups, the representation ring is well-behaved
and the issue does not arise (unique irreducible decomposition). For the
general conjecture, we should flag this more prominently as an assumption
rather than a parenthetical remark.

### Critique 3: HHR generalization may be less novel than claimed

**Severity: LOW**

The idea of replacing $\rho_H$ with a smaller representation in the slice
filtration is natural and has likely been considered by experts in the field.
The novelty claim should be qualified.

**Recommended mitigation:** Add a sentence acknowledging that the idea of
$O$-slice filtrations may have been considered informally in the Blumberg-Hill
community, and that the contribution here is making it precise and proving
the lattice existence.

**S24 response:** Fair point. The manuscript already frames this as a
"prediction" rather than a claimed breakthrough. The lattice existence proof
and the explicit cyclic characterization are concrete contributions beyond
the informal idea.

### Critique 4: The 82% confidence is suspiciously precise

**Severity: LOW**

Confidence numbers to the nearest percent suggest false precision. The
difference between 80% and 82% is not meaningful.

**S24 response:** Acknowledged. The 2% shift from 80% to 82% is within noise.
However, the *decomposition* into 97/87/68 is informative and should be
presented in the manuscript as the primary confidence information, with the
composite as a summary.

### Overall assessment

The Q5 section is well-structured and the mathematics is sound at the level
of a survey. The restructuring into three tiers is a clear improvement. The
main risk is overstating the cyclic case as a "theorem" when only a proof
outline is given. With appropriate labeling, this is a strong section.

**Recommendation:** Proceed with restructuring. Use "Theorem" for lattice
existence (fully proved) and "Theorem (proof outlined)" for the cyclic case.
