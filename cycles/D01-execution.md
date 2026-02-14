# D01 Execution: Φ₄³ measure equivalence under smooth shifts (Q1, Hairer)

Date: 2026-02-14

## Decision
- Chosen target: Mutual singularity proof via divergence of the Wick-ordered cubic variance
- Why now: Priority 7, completes the D-cycle coverage of all 10 questions

## One-sentence novelty claim (non-manuscript)
The Φ₄³ measure φ and its smooth shift φ_f are mutually singular for any nonzero smooth f, because the log-density requires making sense of ∫ :φ³: f dx whose L²(φ) norm diverges.

## Scope disclaimer (non-manuscript)
This is a prediction (NO, singularity) based on power-counting heuristics. A rigorous proof requires non-perturbative control of the six-point function of Φ₄³. The 2d case (Φ₄², equivalence holds) is established by Barashkov-Gubinelli 2021.

## Key structural analysis

### Cameron-Martin baseline
For the 3d GFF: shift by smooth f ∈ H¹(T³) gives equivalent measures. The question is whether the Φ₄³ nonlinearity destroys this.

### Shifted interaction
Under φ → φ + ψ: ∫(φ+ψ)⁴ generates cross-terms including ∫ φ³ψ. In 3d, φ has regularity C^{-1/2-ε}, so :φ³: has regularity C^{-3/2-ε}.

### Variance divergence (key computation)
E_φ[(∫ :φ³:(x) ψ(x) dx)²] involves the connected six-point function integrated on the diagonal. Power counting: marginal in d=3, diverges logarithmically.

### Kakutani criterion
If Var = ∞, the Radon-Nikodym derivative cannot exist → mutual singularity.

### 2d vs 3d comparison
- d=2: φ ∈ C^{0-}, :φ³: well-defined in L², variance converges → equivalence
- d=3: φ ∈ C^{-1/2-}, :φ³: marginal, variance diverges → singularity

### Answer prediction
NO (mutual singularity) with 75% confidence.

## Witness needed (for S01)
- Minimal witness: perturbative computation of E_φ[(∫ :φ³: ψ dx)²], showing UV divergence
- Expected artifact: `blackboards/4.md`

## Updates made
- `cycles/index.md`: D01 complete
- `docs/research-log.gz`: entry appended

## Spawned cycles
- `S01`: Wick cubic variance computation
  - Blackboard slot: `blackboards/4.md`
  - Deliverable: six-point function power counting
