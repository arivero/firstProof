# D07 Execution: Lattices with 2-torsion as π₁ of rationally acyclic manifolds (Q7, Weinberger)

Date: 2026-02-14

## Decision
- Chosen target: Obstruction proof via Smith theory + surgery theory
- Why now: Priority 9, completes D-cycle coverage

## One-sentence novelty claim (non-manuscript)
A uniform lattice Γ in a real semisimple group containing 2-torsion cannot be π₁ of a compact closed manifold whose universal cover is rationally acyclic, due to a Smith-theoretic obstruction on the fixed-point sets of involutions.

## Scope disclaimer (non-manuscript)
This is a prediction (NO) at 70% confidence. The proof strategy combines Smith theory (fixed-point constraints for Z/2 actions on rationally acyclic spaces) with Wall finiteness obstructions. Rigorous verification requires computing K₀(Z[Γ]) for specific arithmetic lattices.

## Key structural analysis

### Setup
Γ uniform lattice in G (real semisimple), Γ contains elements of order 2.
X = G/K symmetric space (contractible), Γ\X = compact orbifold (not manifold if torsion).

### Rational Poincaré duality
If Γ = π₁(M) with M̃ rationally acyclic, then H*(M; Q) = H*(BΓ; Q), making Γ a rational PD group.

### Smith theory constraint
If Z/2 < Γ acts on M̃ (rationally acyclic), fixed-point set F must satisfy constraints from Smith theory over Q. Combined with the lattice structure, this creates an obstruction.

### Euler characteristic
Brown formula for χ(Γ) with torsion + PD over Z + rational acyclicity → contradiction.

### Answer prediction
NO with 70% confidence.

## Witness needed (for S07)
- Minimal witness: compute Wall finiteness obstruction in K₀(Z[Γ]) for Γ = maximal arithmetic subgroup of SO(n,1)(Z) with 2-torsion
- Expected artifact: `blackboards/` (slot TBD, may reuse after promotion)

## Updates made
- `cycles/index.md`: D07 complete
- `docs/research-log.gz`: entry appended

## Spawned cycles
- `S07`: Smith theory obstruction computation
