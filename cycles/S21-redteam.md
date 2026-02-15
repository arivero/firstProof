# S21 Red Team: Q2 Universal Whittaker

**Persona:** Hostile referee specializing in automorphic forms

---

## Attack 1: The $u_Q$ formulation is non-standard

The manuscript uses $u_Q = I_{n+1} + \varpi^{-c(\pi)} E_{n,n+1}$, but this notation and the specific formulation with $Q = \varpi^{-c(\pi)}$ in the integrand is from Assing-Blomer-Li [20], which the authors apparently did not successfully acquire (the download resolved to a wrong paper). How can the authors cite [20] for a specific formula without having read the paper?

**Assessment:** Valid concern. The ABL citation is based on the manuscript's pre-existing reference, not independent verification. **Severity: MEDIUM.** Mitigation: the formula is consistent with Matringe's Corollary 3.3 (which we did verify in full); the $u_Q$-translation is a standard unipotent shift that appears in multiple sources.

## Attack 2: The n=1 counterexample may be vacuous

The question says "Let $\Pi$ be a generic irreducible admissible representation of $\mathrm{GL}_{n+1}(F)$." The use of "Let" followed by "must there exist $W$" makes the quantifier structure: $\forall \Pi$ (generic), $\exists W$, $\forall \pi$ (generic), $\exists V$: $\Psi$ is finite and nonzero. If we read "Let $\Pi$" as universal quantification, then the n=1 counterexample (which applies to non-supercuspidal $\Pi$) definitively gives NO. But if the question-poser intended the weaker "does there exist $\Pi$" reading, the supercuspidal case gives YES.

**Assessment:** The universal reading is more natural. "Let $\Pi$ be" in mathematical usage means "for an arbitrary/given $\Pi$." The counterexample is genuine. **Severity: LOW.**

## Attack 3: The "surjectivity gap" may be harder than claimed

The authors describe the remaining gap for n>=2 as "a linear independence argument for oldform-shifted test vectors." But this characterization may be optimistic. The one-variable surjectivity $I(W_0) = L \cdot \mathbb{C}[q^{-s}, q^s]$ for a single fixed $W_0$ is **not** implied by the full-variable surjectivity of JPSS. The claim that fixing $W_0$ and varying $V$ still spans the full ideal is a non-trivial assertion. In fact, for certain degenerate $W_0$ (e.g., $W_0 = 0$ trivially), the image is zero. Even for $W_0 = W_\pi^{ess} \neq 0$, the image might be a proper sub-ideal.

**Assessment:** Valid technical concern. The gap is real, and the 80% confidence reflects it. The assertion that $I(W_0)$ is a $\mathbb{C}[q^{-s}, q^s]$-module (which would close the gap via irreducibility) is not obvious and has not been verified. However, the multiplicity-one property and the fact that $W_\pi^{ess}$ generates the full Whittaker space under GL-translation provide strong circumstantial evidence. **Severity: MEDIUM.** No action needed beyond maintaining 80%.

## Attack 4: The unramified "verified case" has a subtle issue

The manuscript states (lines 1314--1318) that the unramified Rankin-Selberg integral $\Psi(s; W^\circ, V^\circ) = L(s, \Pi \times \pi)$ is "nonzero everywhere but not entire; the question's finiteness requirement is satisfied away from these finitely many poles." But the question asks for $\Psi$ that is "finite and nonzero for all $s \in \mathbb{C}$." If $\Psi = L$ has poles, then $\Psi$ is NOT finite at those $s$, violating the requirement. So the unramified case with both representations unramified does NOT satisfy the question as stated, and the claim must be that varying $V$ away from $V^\circ$ can produce a $\Psi$ that avoids these poles.

**Assessment:** The manuscript does acknowledge this ("$L(s, \Pi \times \pi)$ may have poles, $V^\circ_\pi$ is not always the right choice," lines 1285--1286). The verified case is presented as showing the integral is well-defined and nonzero, not that the finiteness requirement is satisfied with $V = V^\circ$. The text at lines 1315--1318 is slightly misleading in calling this a "verified case" without emphasizing that it requires varying $V$ to achieve entireness. **Severity: LOW.** Minor wording improvement recommended.

## Attack 5: Missing Jacquet correction reference

The manuscript's argument implicitly uses Jacquet's 2012 correction (that $I(\pi) = \mathbb{C}[q^{\pm s_1}, \ldots, q^{\pm s_{n-1}}]^{S_{n-1}}$ is the full ring), which is cited in Matringe as [J] but not in our bibliography. The full-variable surjectivity is a key background fact for Q2. Without this reference, a reader familiar with the original JPSS proof (which had a gap for $n \geq 3$) might question whether the full-variable surjectivity is actually established.

**Assessment:** Valid. The Jacquet correction is not load-bearing for the manuscript's argument (which focuses on the one-variable version), but it provides important context. **Severity: LOW.** Consider adding as a footnote or parenthetical.

---

## Overall Assessment

The Q2 section is well-constructed with correct attributions (verified against Matringe [18]). The n=1 counterexample is genuine and well-supported. The n>=2 gap is honestly reported. Main improvements: (1) add Casselman-Shalika [30], (2) update n=1 confidence to 90%, (3) minor wording clarifications. No fundamental errors found.
