# D06 Execution: ε-light subsets in graphs (Q6, Spielman)

Date: 2026-02-14

## Decision
- Chosen target: Probabilistic existence proof for ε-light subsets via vertex sampling
- Why now: Priority 4, clean spectral problem, key structural facts identified

## One-sentence novelty claim (non-manuscript)
For every graph G and ε ∈ (0,1), a random vertex subset sampled at rate p = cε is ε-light with positive probability, yielding |S| ≥ cε|V| for a universal constant c > 0.

## Scope disclaimer (non-manuscript)
Does not claim an optimal constant c. Does not construct deterministic algorithms. The matrix concentration step for vertex-dependent sampling requires careful treatment of edge correlations.

## Key structural analysis

### ε-light condition
S is ε-light iff εL − L_S ≥ 0 (PSD), i.e., for all x: x^T L_S x ≤ ε · x^T L x.

### Edge-by-edge decomposition
x^T L x = Σ_{(i,j)∈E} (x_i − x_j)². The ε-light condition requires the subsum over E(S,S) to be at most ε times the full sum, simultaneously for all x.

### Random sampling expectation
At rate p = cε: E[x^T L_S x] = c²ε² · x^T L x (each edge survives with prob p²). Slack ratio 1/(cε) → ∞ as ε → 0.

### Concentration challenge
Edge survival events are positively correlated (share vertices). Standard matrix Chernoff (Tropp) does not directly apply. Need vertex-exposure martingale + matrix Freedman inequality.

### Extremal case: star K_{1,n}
If center ∈ S with k leaves in S: top eigenvalue of L_S = k+1, of εL is ε(n+1). Need k+1 ≤ ε(n+1), i.e., k ≤ εn. At rate p = cε, expected leaves in S = cε(n−1). By Chernoff, P(k > εn) is exponentially small for c small enough.

### Answer prediction
YES with moderate-high confidence (75%). The cε|V| scaling is consistent with both probabilistic arguments and known sparsification results.

## Witness needed (for S06)
- Minimal witness: (1) Explicit star graph eigenvalue verification, (2) Matrix concentration bound via vertex-exposure martingale
- Expected artifact: `blackboards/2.md`

## Updates made
- `cycles/index.md`: D06 marked complete → archive
- `docs/research-log.gz`: entry appended

## Spawned cycles
- `S06`: ε-light vertex sampling proof
  - Blackboard slot: `blackboards/2.md`
  - Deliverable: star graph analysis + matrix concentration bound sketch
