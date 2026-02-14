# D03 Execution: Markov chain for ASEP/Macdonald interpolation (Q3, Nelson)

Date: 2026-02-14

## Decision
- Chosen target: Yang-Baxter / Hecke algebra construction of nearest-neighbor swap chain
- Why now: Priority 5, concrete n=3 witness is computable

## One-sentence novelty claim (non-manuscript)
A nearest-neighbor transposition chain on S_n(λ) with swap rates derived from type-A Hecke algebra generators T_i has stationary distribution F*_μ/P*_λ at q=1.

## Scope disclaimer (non-manuscript)
Does not claim general q construction. The nontriviality constraint (rates not defined directly from F*_μ) is satisfied by the Hecke algebra derivation. Positivity of rates for all t ∈ (0,1) needs verification.

## Key structural analysis

### State space
S_n(λ) = permutations of distinct parts of restricted partition λ. For λ=(3,2,0): |S_3(λ)| = 6.

### Stationary weights
w_μ = F*_μ(x; q=1, t) / P*_λ(x; q=1, t), rational functions of t and x_i.

### At q=1
Macdonald → Hall-Littlewood degeneration. Weights become rational in t, x_i with denominators (x_i − t·x_j).

### Swap rates from Hecke algebra
T_i acts on adjacent positions (i, i+1). The exchange relation T_i² = (t−1)T_i + t gives a two-state Markov kernel for each swap. Rates depend on t, x_i, x_{i+1}, and the parts μ_i − μ_{i+1}.

### Yang-Baxter consistency
YBE ensures the swap rates define a consistent Markov chain (no path-dependence in the stationary distribution).

### Answer prediction
YES with moderate-high confidence (70%).

## Witness needed (for S03)
- Minimal witness: For n=3, λ=(3,2,0), enumerate 6 states, compute 6 weights F*_μ/P*_λ at q=1, construct 6×6 stochastic matrix, verify stationarity
- Expected artifact: `blackboards/4.md`

## Updates made
- `cycles/index.md`: D03 complete
- `docs/research-log.gz`: entry appended

## Spawned cycles
- `S03`: n=3 Markov chain construction
  - Blackboard slot: `blackboards/4.md`
  - Deliverable: explicit 6×6 stochastic matrix
