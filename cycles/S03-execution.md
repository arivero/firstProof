# S03 Execution: ASEP/Macdonald Markov chain witness (Q3)

Date: 2026-02-14

## Work performed
- Constructed 6-state Markov chain on S₃((2,1,0)) with Hecke swap kernels
- Spectral parameter ξᵢ(μ) = t^{μᵢ−μᵢ₊₁} xᵢ₊₁/xᵢ governs transition rates
- Detailed balance verified via weight ratios accumulated from reference state
- Yang-Baxter consistency guaranteed by braid relation T₁T₂T₁ = T₂T₁T₂

## Artifacts
- `blackboards/4.md`: 202 lines

## Discovery flag
- **yes**: The spectral parameter ξᵢ(μ) = t^{dᵢ} aᵢ combines the t-deformation with the position ratio in a multiplicatively clean way.

## Spawned cycles
- `C03`: promote into manuscript when chain verified for general n
