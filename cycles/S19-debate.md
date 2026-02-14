# S19 Debate: Can non-reversibility bypass Kolmogorov?

Date: 2026-02-14

## Question
The Hecke kernel K_i fails the Kolmogorov cycle condition for generic x-parameters. All reversible salvage routes fail. Can a non-reversible chain (piK=pi without detailed balance) succeed?

## Working answer
**NO**, with high confidence. The obstruction is deeper than reversibility.

## Key logical argument

1. pi = F*/P* is a well-defined positive function on S_n(lambda).
2. Therefore the true ratios R_i^{true} = pi(mu)/pi(s_i mu) satisfy the Kolmogorov cycle condition (product around any cycle = 1).
3. The Hecke ratios R_i^{Hecke} = (t xi_i - 1)/(t - xi_i) FAIL Kolmogorov for generic x.
4. Therefore R_i^{Hecke} != R_i^{true} for generic x.
5. Therefore pi K_i != pi: the Hecke kernel does not even have the correct stationary distribution.
6. Any modification (circulation, lifting) based on the Hecke kernel inherits this failure.
7. Any non-Hecke chain with pi as stationary must satisfy F*K = F*, which generically forces F*-dependence in K, violating nontriviality.

## Resolved status
The non-reversible direction is **closed**. Combined with the six previously investigated reversible salvage routes, all approaches to Q3 for generic x have been exhausted.

## Remaining hope
- Entirely non-Hecke algebraic structures (particle systems, multiline queues, colored ASEP).
- The question may admit a "generous" reading of nontriviality.
- Geometric x-sequences remain the sole confirmed success case.

## Next check
No further computation needed for this direction. Promote to manuscript.
