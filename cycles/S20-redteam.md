# S20 Red Team: Q1 Deep Analysis Failure Modes

Date: 2026-02-15

## Failure modes

- **Over-counting evidence lines:**
  - Risk: Lines A (variance), B (renormalization), and C (Dirichlet forms) may not be truly independent; all trace back to the UV singularity $C(x,y)^3 \sim |x-y|^{-3}$.
  - Mitigation: Explicitly acknowledged in the analysis. The three lines are described as "not fully independent" but attacking from different angles. The confidence increase is kept modest (3%) to reflect this.

- **Misinterpreting ALZ06:**
  - Risk: The Dirichlet form failure may be about a specific technical approach failing, not about quasi-invariance failing in general. The measure could still be quasi-invariant but require non-standard analytical tools.
  - Mitigation: Flagged in the debate file. The confidence increase is conditional on full ALZ06 verification. The current 78% is conservative.

- **Ignoring the "miraculous cancellation" possibility:**
  - Risk: Lower Wick orders could partially cancel the leading divergence. The full expansion $V(\phi+\psi)-V(\phi)$ involves $:\!\phi^2\!:$, $:\!\phi\!:$, and constant terms that we do not control.
  - Mitigation: The non-perturbative argument (eta > 0) provides some reassurance -- the interacting measure's correlations decay SLOWER than the free field's, so cancellations between Wick orders would need to overcome a worse divergence. But this is heuristic.

- **Overconfidence in the route assessment:**
  - Risk: Declaring the regularity structures + Girsanov route "most promising" may be premature. Other routes (e.g., Barashkov-Gubinelli variational approach extended to d=3 singularity) could be more tractable.
  - Mitigation: Assessment kept as "most promising identified" rather than "only viable." The BG variational route is noted as an alternative in D20.
