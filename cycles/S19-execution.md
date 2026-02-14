# S19 Execution: Q3 Non-reversible Markov chain

Date: 2026-02-14

## Work performed
- Analyzed the fundamental structural question: does pi K_i = pi for the Hecke kernel with pi = F*/P*?
- Proved by contradiction that R_i^{Hecke} != R_i^{true} for generic x: if they were equal, the Kolmogorov cycle condition would hold (since pi is well-defined), contradicting the known failure.
- Verified via x_3-dependence argument: R_i^{true} depends on all x_j, while R_i^{Hecke} depends only on x_{i+1}/x_i and t.
- Analyzed additive circulation: since pi P != pi, the correction J must encode F*-dependent information, violating nontriviality.
- Parameter count for n=3: nearest-neighbor + stationarity generically leaves 0 free parameters.
- Analyzed direct non-reversible construction: F* K = F* eigenvector condition forces K to depend on F*.
- Analyzed lifting/augmentation: projects to same obstruction.
- Updated prediction: 25% YES (down from 35%).

## Artifacts produced
- `blackboards/6.md`: Full analysis of non-reversible chain approaches for Q3

## Commands run (if any)
(none — pure mathematical analysis)

## Result
- **Key finding:** The Hecke kernel K_i does NOT have the correct stationary distribution pi = F*/P* for generic x-parameters. The pairwise ratios R_i^{Hecke} disagree with the true ratios R_i^{true} = F*_mu/F*_{s_i mu}. This is proved by a clean logical argument: if they agreed, Kolmogorov would hold (since pi is globally consistent), contradicting the known cycle failure.
- **Consequence:** Not just reversibility fails — stationarity itself fails. This dooms ALL approaches based on modifying the Hecke kernel (circulation, lifting, etc.).
- **For non-Hecke chains:** The eigenvector condition F* K = F* generically forces K to encode F*-dependent information, violating the nontriviality condition.
- **Sole success:** Geometric x-sequences (a=b), where Hecke ratios and true ratios coincide.

## Promotion candidate (pointer)
- Update Q3 section of paper/main.md: add the stationarity failure result and close the non-reversible direction.

## Discovery flag (fill at end of cycle)
- **YES:** The insight that R_i^{Hecke} != R_i^{true} (not just Kolmogorov failure, but stationarity failure) is a qualitative strengthening of the obstruction. Previous analysis focused on reversibility; the new result shows the problem is deeper — the Hecke kernel has the WRONG stationary distribution for generic x.

## Spawned cycles
- Potential C-cycle to promote the stationarity failure result into the Q3 manuscript section.
