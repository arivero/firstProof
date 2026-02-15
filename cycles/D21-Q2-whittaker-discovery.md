# D21: Discovery Cycle -- Q2 Universal Whittaker Function

**Cycle:** D21 (Discovery)
**Date:** 2026-02-15
**Target:** Q2 (Universal Whittaker function for Rankin--Selberg integrals)
**Input:** Matringe [18] (full PDF acquired), DX12/DX13 source assessments, blackboard 0 (S15), manuscript lines 1220--1344

---

## Current State

**Prediction:** NO for n=1 (85%); YES for n>=2 (80%).

**Manuscript argument (paper/main.md, lines 1220--1344):**
- JPSS newform $W^\circ_\Pi$ is the candidate universal Whittaker function
- Test vector theorem (Matringe [18], Assing--Blomer--Li [20]) gives $\Psi(s; R(u_Q)W^\circ_\Pi, V^\circ_\pi) = c \cdot L(s, \Pi \times \pi)$
- n=1: GL_1 Whittaker space is one-dimensional; cannot cancel poles of $L(s, \Pi \otimes \chi)$
- n>=2: surjectivity of fractional ideal $\{Psi(s; R(u_Q)W^\circ_\Pi, V)\}_V = L(s,\Pi\times\pi) \cdot \mathbb{C}[q^{-s},q^s]$ needed
- Conductor mismatch case $c(\pi) > c(\Pi)$: resolved (L=1 generically)
- Remaining gap: $c(\pi) \leq c(\Pi)$ with multi-pole L-functions

---

## Source Analysis

### 1. Matringe [18] -- Essential Whittaker functions for GL(n) (2013)

**Status:** Full 24-page PDF successfully acquired and read.

**Key results extracted:**

**(a) Theorem 3.1 (Main construction).** For $n \geq 2$, let $\pi$ be a ramified generic representation of $G_n$ (i.e., $r \leq n-1$). Matringe constructs a $G_{n-1}(\mathfrak{O})$-invariant function $W_\pi^{ess}$ in $W(\pi, \theta)$ whose restriction to $A_{n-1}$ is given by an explicit formula involving the normalized spherical Whittaker function $W^0_{\pi_u}$ of the unramified part $\pi_u$.

**(b) Corollary 3.3 (Essential Whittaker function as test vector).** For any generic representation $\pi$ of $G_n$ with Whittaker model $W(\pi, \theta)$:
- There exists a **unique** $G_{n-1}(\mathfrak{O})$-invariant function $W_\pi^{ess}$ equal to 1 on $G_{n-1}(\mathfrak{O})$
- For every $1 \leq m \leq n-1$ and every unramified representation $\pi'$ of Langlands type of $G_m$, with normalized spherical Whittaker function $W^0_{\pi'}$:

$$I(W_\pi^{ess}, W^0_{\pi'}, s) = L(\pi, \pi', s)$$

This is the **exact** test vector result that the manuscript cites. Matringe proves that $W_\pi^{ess}$ paired with the normalized spherical function of any unramified $\pi'$ recovers the full L-function.

**(c) Scope and limitations.** Matringe's result applies to $\pi'$ of **unramified** Langlands type only. For ramified $\pi'$, the essential Whittaker function $W_\pi^{ess}$ does not by itself produce $L(\pi, \pi', s)$. This is the exact gap our manuscript identifies: when both $\Pi$ and $\pi$ are ramified with $c(\pi) \leq c(\Pi)$, the conductor-matching mechanism $u_Q$ is needed, and the surjectivity of the image ideal is not immediate from Matringe's theorem.

**(d) Bernstein-Zelevinsky derivatives machinery.** Matringe's constructive proof uses the Bernstein-Zelevinsky derivative functors $\Phi^+, \Phi^-, \Psi^+, \Psi^-$ and the Cogdell-Piatetski-Shapiro theory of derivatives and L-functions [C-P]. This is relevant because:
- The derivative filtration $\tau_{(k)}$ provides a systematic way to access the "unramified core" $\pi_u$ of any generic representation
- The mirabolic restriction technique (Section 2) gives explicit control over Whittaker functions restricted to compact subgroups
- These tools potentially extend to the ramified case needed for our surjectivity argument

**Relevance to Q2:** Matringe's paper confirms and makes precise the key role of the JPSS newform (which Matringe calls the "essential Whittaker function" or "essential vector") as the natural candidate for Q2's universal function. The proof is constructive and uses Bernstein-Zelevinsky machinery rather than abstract existence arguments.

### 2. Miyauchi [19] -- Whittaker functions associated to newforms for GL(n) (2014)

**Status:** FAILED (403 Forbidden). Only citation metadata recovered.

**What we know from Matringe's paper (p. 3):** "For $GL(n, F)$, Miyauchi ([Mi]) recently obtained Formula (1), assuming the existence of the essential vector, by using Hecke algebras, i.e. generalising Shintani's method for spherical representations."

**Relevance:** Miyauchi provides an alternative proof of the explicit formula for $W_\pi^{ess}$ using Hecke algebra methods (extending Shintani's approach). This gives a second, algebraically different, path to the same test vector formula. Miyauchi's Hecke algebra approach is particularly relevant because:
- It connects to the Satake isomorphism and spherical function theory
- It may be more amenable to the "oldform shift" constructions needed for the surjectivity argument (Section IV of blackboard 0)
- The Hecke algebra viewpoint naturally produces families of test vectors by right-translation, which is exactly the mechanism needed to span the full fractional ideal

### 3. Casselman-Shalika (1980) -- Shintani-Casselman-Shalika formula

**Status:** DX12 identified but download FAILED (sci-hub 403, resolved to wrong DOI).

**What we know from Matringe and standard literature:** The Shintani-Casselman-Shalika formula gives an explicit evaluation of the normalized spherical Whittaker function $W^0_\pi(a)$ for unramified $\pi$ in terms of Schur polynomials evaluated at the Satake parameters. Matringe references this as [S] (Shintani 1976) and [J-S] (Jacquet-Shalika 1981).

**Relevance:** This formula is used in the unramified verified case of Q2 (manuscript line 1313). The formula confirms that $I(W^0_\Pi, W^0_\pi, s) = L(\Pi, \pi, s)$ for both $\Pi$ and $\pi$ unramified, which is the starting point for the general argument.

### 4. Assing-Blomer-Li [20] -- Uniform bounds for GL(n)

**Status:** arXiv download resolved to WRONG PAPER (Lichtman 2023 on primes in arithmetic progressions, arXiv:2309.08522). The actual ABL paper should be arXiv:2207.09447.

**What we know from the manuscript:** ABL provides uniform bounds and explicit test vector formulas for GL(n+1) x GL(n) Rankin-Selberg integrals, extending the Matringe/Miyauchi results to the ramified-on-both-sides setting with the conductor-matching mechanism $u_Q$.

**Critical gap:** This is the paper most directly relevant to the surjectivity question for $c(\pi) \leq c(\Pi)$, and it was not successfully acquired. The ABL bounds would likely indicate whether the shifted test vectors $\{R(\text{diag}(\varpi^k,1))V^\circ_\pi\}$ produce enough independent elements in the fractional ideal.

### 5. JPSS papers [16, 17]

**Status:** PDFs acquired but corrupted (not readable).

**What we know from Matringe's references:**
- [J-P-S] = JPSS 1981 (conductors): proves existence and uniqueness of the essential vector for generic representations appearing as subquotients of parabolically induced representations from ramified characters of GL(1) and cuspidal representations of GL(r) for $r \geq 2$, i.e., generic representations with L-function equal to 1.
- [J-P-S 2] = JPSS 1983 (Rankin-Selberg): establishes the factorization $L(\pi, \pi', s) = \prod_{i,j} L(\Delta_i, \Delta'_j, s)$ and proves that the integrals span the fractional ideal $L(\pi,\pi',s) \cdot \mathbb{C}[q^{-s},q^s]$ as $(W,W')$ vary.
- [J] = Jacquet 2012 (correction): found a simple fix for the JPSS proof, showing that $I(\pi) = \mathbb{C}[q^{\pm s_1}, \ldots, q^{\pm s_{n-1}}]^{S_{n-1}}$ (the full symmetric Laurent ring).

---

## New Evidence and Analysis

### A. Strength of the n=1 NO argument

**Verdict: VERY STRONG (90% confidence, revised up from 85%)**

The n=1 counterexample is now fully corroborated by three independent lines:

1. **Direct computation (blackboard 0, Section II):** When $\Pi$ is a non-supercuspidal GL_2 representation and $\chi$ is unramified, the integral $\Psi(s; W^\circ_\Pi, \chi) = L(s, \Pi \otimes \chi)$ has poles. The Whittaker space $\mathcal{W}(\chi, \psi)$ is one-dimensional (isomorphic to $\mathbb{C} \cdot \chi$ as a GL_1 representation), so there is no room to vary $V$.

2. **Matringe's framework confirms the obstruction:** Matringe's Corollary 3.3 only produces the essential vector for $G_n$ with $n \geq 2$ (Theorem 3.1 requires $r \leq n-1$, i.e., the representation must live on at least GL_2). For GL_1, the Whittaker model is just the character itself, and there is no "mirabolic restriction" or "Bernstein-Zelevinsky derivative" structure to exploit.

3. **The question's setup with $u_Q$:** For n=1, the matrix $u_Q = \begin{pmatrix} 1 & Q \\ 0 & 1 \end{pmatrix}$ acts on $W$ by the additive character $\psi^{-1}(aQ)$, which either collapses the integral to a Gauss sum (when $c(\chi) > 0$, giving a nonzero constant -- good) or leaves it as $L(s, \Pi \otimes \chi)$ (when $\chi$ is unramified and $u_Q = I_2$). In the latter case, the integral has poles and the one-dimensional Whittaker space of GL_1 provides no room to cancel them.

**Key qualification:** The counterexample requires that $\Pi$ is not supercuspidal. For supercuspidal $\Pi$, $L(s, \Pi \times \chi) = 1$ for all $\chi$, so the integral is automatically entire. The question as stated does not restrict $\Pi$ to non-supercuspidal representations.

**Refined statement:** The answer to Q2 is NO for n=1 **unless** $\Pi$ is supercuspidal. For supercuspidal $\Pi$ on GL_2, the answer is trivially YES (even for n=1) because all L-functions are 1.

### B. Strength of the n>=2 YES argument

**Verdict: MODERATE-STRONG (80% confidence, unchanged)**

The argument rests on three pillars, each with varying degrees of completeness:

**Pillar 1: Test vector theorem (PROVED).**
Matringe [18] Corollary 3.3 proves $I(W_\pi^{ess}, W^0_{\pi'}, s) = L(\pi, \pi', s)$ for unramified $\pi'$. The manuscript uses this (via the equivalent formulation with $u_Q$ from ABL [20]) to establish that $c \cdot L(s, \Pi \times \pi) \in I(W_0)$, where $I(W_0) = \{\Psi(s; W_0, V) : V \in \mathcal{W}(\pi,\psi)\}$. This is the "one element" in the image ideal.

**Pillar 2: Conductor mismatch resolved (PROVED).**
When $c(\pi) > c(\Pi)$, generically $L(s, \Pi \times \pi) = 1$ (all Langlands parameters of $\pi$ are ramified relative to those of $\Pi$), so the test vector integral is a nonzero Gauss sum -- already entire and nonzero. This case poses no obstruction.

**Pillar 3: Surjectivity of the fractional ideal for $c(\pi) \leq c(\Pi)$ (GAP).**
This is the remaining gap. Need to show that $I(W_0) = L(s, \Pi \times \pi) \cdot \mathbb{C}[q^{-s}, q^s]$. The blackboard analysis (Section III-IV) identifies two approaches:

- *Functional equation approach:* produces a second independent element in $I(W_0)$, sufficient for single-pole L-functions but not multi-pole ones.
- *Oldform shift construction:* right-translating $V^\circ_\pi$ by $\text{diag}(\varpi^k, 1)$ introduces polynomial factors $q^{-ks} \cdot L(s)$ into the image. Whether these shifts generate the full polynomial ring $\mathbb{C}[q^{-s}, q^s]$ requires a linear independence argument.

**New observation from Matringe:** Matringe's Proposition 2.3 shows that $\Phi^-$ maps $\tau^{P_n(\mathfrak{O})}$ surjectively onto $\tau_{(1)}^{P_{n-1}(\mathfrak{O})}$, and $\Psi^-$ maps $\tau^{G_{n-1}(\mathfrak{O})}$ surjectively onto $\tau^{(1)G_{n-1}(\mathfrak{O})}$. This surjectivity of the Bernstein-Zelevinsky functors on fixed-vector spaces suggests that the "mirabolic filtration" produces enough test vectors to span the needed ideals. However, translating this into a surjectivity statement for the Rankin-Selberg image ideal requires additional work.

**New observation from Jacquet's correction [J]:** Matringe (p. 4) notes that Jacquet found that $I(\pi) = \mathbb{C}[q^{\pm s_1}, \ldots, q^{\pm s_{n-1}}]^{S_{n-1}}$ is the full symmetric Laurent ring. This is the **multi-variable** version of the surjectivity we need. The one-variable version ($I(W_0)$ for fixed $W_0$) is what Q2 requires, but Jacquet's result confirms that the "global" surjectivity (varying both $W$ and $V$) holds. The question is whether fixing $W = W_0$ still gives surjectivity -- which is a strictly weaker statement.

### C. Possible n=1 workarounds

Three potential workarounds were considered:

1. **Restrict to n >= 2:** The question does not specify a lower bound on n. If "must there exist W" is read as "for which values of n does this hold," then the answer is a clean "YES for n >= 2, NO for n = 1." This is the most natural reading.

2. **Allow $\Pi$ to be supercuspidal:** If the question is interpreted as "for some specific $\Pi$," then taking $\Pi$ supercuspidal trivially yields YES (all L-functions are 1). But the question asks "Let $\Pi$ be a generic irreducible admissible representation," suggesting it must hold for all $\Pi$.

3. **Redefine the integral:** One could ask whether there exists $W$ such that for each $\pi$, there exists $V$ making $\Psi(s; W, V)$ nonzero (dropping the "finite" = "entire" requirement). But this contradicts the explicit "is finite and nonzero for all $s \in \mathbb{C}$" in the question.

**Conclusion:** No viable workaround exists for n=1. The counterexample is genuine and unavoidable (for non-supercuspidal $\Pi$).

### D. Conductor-matching construction verification

The conductor-matching mechanism $u_Q = I_{n+1} + \varpi^{-c(\pi)} E_{n,n+1}$ serves two roles:

1. **Alignment:** When $c(\pi) > 0$, $u_Q$ shifts the support of $W^\circ_\Pi(\text{diag}(g,1) \cdot u_Q)$ to align with the $K_1(\mathfrak{f}(\pi))$-fixed vector $V^\circ_\pi$.

2. **Gauss sum reduction:** For $c(\pi) > c(\Pi)$, the additive twist from $u_Q$ collapses the integral to a Gauss sum (confirmed by blackboard computation in Section II).

Matringe's explicit formula for $W_\pi^{ess}$ (Theorem 3.1, equation (6)) shows that the essential vector has compact support properties controlled by the indicator functions $\mathbf{1}_\mathfrak{O}(z_r)$ and $\mathbf{1}_{\mathfrak{O}^*}(z_j)$. When composed with $u_Q$-translation, these support conditions interact with the conductor of $\pi$ precisely as the manuscript describes.

**Verification status:** The conductor-matching construction is consistent with Matringe's framework. The explicit formulas in Matringe Corollary 3.2 confirm the factored structure used in the manuscript.

---

## Missing Pieces

### Critical (would change the argument)

1. **Assing-Blomer-Li [20] (correct version, arXiv:2207.09447):** This is the paper that extends Matringe's test vector result to the ramified-on-both-sides setting with $u_Q$. The manuscript cites it for the key formula $\Psi(s; R(u_Q)W^\circ_\Pi, V^\circ_\pi) = c \cdot L(s, \Pi \times \pi)$. Without reading the actual paper, we rely on the manuscript's citation of this result.

2. **One-variable surjectivity for fixed $W = R(u_Q)W^\circ_\Pi$:** The central open question. Neither Matringe, nor JPSS, nor any available source proves that $I(W_0) = L \cdot \mathbb{C}[q^{-s},q^s]$ for a single fixed $W_0$. The full-variable version (varying both $W$ and $V$) is a theorem of JPSS, but the fixed-$W$ version is what Q2 requires.

### Desirable (would strengthen the argument)

3. **Casselman-Shalika formula (explicit):** Would allow verification of the unramified case computation at manuscript line 1313--1317. Currently cited by name without a reference number.

4. **Miyauchi's Hecke algebra construction:** Would provide an alternative, algebraically different path to the essential vector that might be more amenable to the oldform shift approach.

5. **Reeder's oldform theory for GL(n):** Referenced in blackboard 0 (Section IV) as [Ree91]. The level-raising operators $V \mapsto V_k$ and their interaction with Rankin-Selberg integrals are key to the surjectivity argument.

---

## Confidence Adjustments

| Component | Before D21 | After D21 | Reason |
|-----------|-----------|-----------|--------|
| n=1 NO | 85% | **90%** | Matringe framework confirms GL_1 has no derivative structure; three independent lines of evidence now |
| n>=2 YES | 80% | **80%** | No change; Matringe confirms the test vector but does not close the surjectivity gap |
| Overall Q2 | 85%/80% | **90%/80%** | n=1 strengthened; n>=2 unchanged |

### Reasoning for no change on n>=2

The Matringe paper confirms what we already knew: the essential vector exists, is unique, and produces $L(\pi,\pi',s)$ when paired with unramified $\pi'$. The gap for n>=2 was never about the test vector -- it was about the surjectivity of the image ideal for fixed $W_0$ when $\pi$ is ramified with $c(\pi) \leq c(\Pi)$. Matringe's paper does not address this question. The Bernstein-Zelevinsky derivative machinery Matringe develops is suggestive (surjectivity of $\Phi^-$ on fixed-vector spaces), but does not directly imply the needed one-variable Rankin-Selberg surjectivity.

### Reasoning for n=1 increase to 90%

Three fully independent arguments now support the n=1 counterexample:
1. Direct Gauss sum computation (blackboard)
2. Structural impossibility via Matringe's framework (GL_1 has no mirabolic/derivative structure)
3. Dimensional argument (1-dimensional Whittaker space of GL_1)

The only remaining doubt is the supercuspidal exception: for supercuspidal $\Pi$, the answer is trivially YES even for n=1 (all L-functions are 1). Whether the question-poser considers this a genuine "YES" or a degenerate case is a matter of interpretation. The 10% residual uncertainty reflects this interpretive ambiguity.

---

## Recommendations

1. **Bibliography:** Add the Casselman-Shalika reference (DX12 source #2, HIGH priority). The Shintani-Casselman-Shalika formula is invoked by name at line 1313 without citation.

2. **Re-acquisition:** Attempt to re-download ABL [20] using the correct arXiv ID (2207.09447, not 2309.08522). This is the most important missing source for Q2.

3. **Manuscript refinement:** The supercuspidal exception should be noted more explicitly. Currently the manuscript says "the answer to Question 2 is NO for $n=1$ unless $\Pi$ is supercuspidal" (line 1307-1308), which is good, but the confidence discussion should reflect that this exception is trivial (L=1 for all pairings).

4. **No satellite paper warranted:** The Q2 analysis is a detailed case study but does not constitute a novel result. The test vector machinery is established (JPSS, Matringe, Miyauchi, ABL), and our contribution is the observation that the n=1 case is a genuine counterexample. This is better suited as a section of the main survey than as an independent paper.
