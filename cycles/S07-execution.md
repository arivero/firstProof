# S07 Execution: Smith theory + surgery obstruction for Q7 (lattices with 2-torsion)

Date: 2026-02-14

## Work performed
- Deep analysis of Q7 mathematical landscape
- Evaluated Smith theory argument: INCONCLUSIVE (free action => empty fixed-point set, no contradiction)
- Evaluated Wall finiteness argument: FLAWED (applies to B(Gamma), not to M; M is not B(Gamma) when cover is only rationally acyclic)
- Analyzed Davis constructions, Charney-Davis hyperbolization, Bestvina-Brady groups
- Assessed rational cohomological dimension: cd_Q(Gamma) = vcd(Gamma) < infinity, no obstruction
- Identified surgery-theoretic (L-theory, assembly map) as most promising obstruction route
- Revised prediction from NO (70%) to NO (55%)

## Artifacts produced
- `blackboards/4.md`: Q7 full analysis (284 lines)

## Commands run (if any)
None (pure mathematical analysis).

## Result
- Both original D07 arguments are weaker than claimed
- Smith theory is vacuous for free actions (empty fixed set)
- Wall finiteness obstruction misapplied (M != B(Gamma))
- cd_Q(Gamma) = vcd(Gamma) means no rational homological obstruction
- Surgery-theoretic/L-theoretic approach (assembly map, Novikov conjecture) is the most promising NO route
- Davis-type constructions (rationally acyclic but not contractible complexes) are the most promising YES route

## Promotion candidate (pointer)
- Location: `blackboards/4.md`, sections "Revised Analysis" and "Prediction Revision"
- Key insight: the relaxation from contractible to Q-acyclic removes the main obstruction (cd(Gamma)=infinity), making YES more plausible than D07 suggested

## Discovery flag (fill at end of cycle)
- Did this computation reveal something unexpected? **yes**
- The two arguments supporting the NO prediction (Smith theory + Wall finiteness) are both fundamentally flawed for this problem. Smith theory is vacuous for free actions, and Wall finiteness applies to B(Gamma) not to arbitrary manifolds with fundamental group Gamma.
- SERENDIPITY: D07 prediction arguments invalid; Q7 may be closer to 50/50 than originally assessed

## Spawned cycles
- `C05`: (when ready) update Q7 section in manuscript with revised analysis and confidence
