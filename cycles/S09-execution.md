# S09 Execution: Cross-ratio + Segre characterization (Q9)

Date: 2026-02-14

## Work performed
- Constructed polynomial map F via mode-separated flattenings of the extended tensor T ∈ R^{[n]^4 × [3]^4}
- Showed 2×2 minors of flattenings have degree 2, independent of n
- Analyzed failed approaches (cross-ratio elimination, direct Q-cancellation) before arriving at correct construction

## Artifacts produced
- `blackboards/2.md`: Q9 polynomial characterization derivation (~195 lines)

## Commands run
None (pure mathematical derivation).

## Result
YES, F exists. The polynomial map F consists of 2×2 minors of flattenings of the extended tensor T_{(αβγδ)(ijkℓ)} = λ_{αβγδ} Q^{(αβγδ)}_{ijkℓ}. Each coordinate has degree 2. The Zariski genericity of cameras A^(1),...,A^(n) ensures the mode-separated analysis is valid.

## Promotion candidate (pointer)
- Location: blackboards/2.md, "Answer" section
- Theorem: F exists with deg(F) = 2 per coordinate, independent of n.

## Discovery flag
- Did this computation reveal something unexpected? **no**
- The construction via extended-tensor flattenings was the expected resolution.

## Spawned cycles
- `C09`: (when ready) promote into manuscript
