# D02 Execution: Universal Whittaker function for Rankin-Selberg (Q2, Srivastava)

Date: 2026-02-14

## Decision
- Chosen target: Newform W° as universal Whittaker function, with u_Q conductor compensation
- Why now: Priority 6, explicit GL_3 × GL_2 witness is accessible

## One-sentence novelty claim (non-manuscript)
The essential Whittaker newform W° of Π on GL_{n+1}(F) serves as a universal Whittaker function: for every generic π of GL_n(F), the Rankin-Selberg integral Ψ(s, W°(· u_Q), V°) is a nonzero rational function of q^{-s} for suitable newform V° of π.

## Scope disclaimer (non-manuscript)
Does not claim this for archimedean places. The "for all s ∈ C" condition (including poles) needs the u_Q twist to cancel L-function poles, which is a delicate cancellation. The dependence of u_Q on conductor(π) means W° is evaluated at increasingly deep unipotent translates as conductor grows.

## Key structural analysis

### Rankin-Selberg integral
Ψ(s, W, V) = ∫_{N_n\GL_n} W(diag(g,1)) V(g) |det g|^{s-1/2} dg computes L(s, Π × π) up to normalization.

### u_Q twist
u_Q = I_{n+1} + Q · E_{n,n+1} where Q is a uniformizer of the inverse conductor of π. This adjusts W to compensate for conductor variation.

### Casselman-Shalika formula
For unramified Π, W° on the torus is given by the Schur polynomial / Weyl character formula. This gives explicit evaluability.

### Critical difficulty
As conductor(π) → ∞, u_Q → I (deeper unipotent), and W°(· u_Q) must remain nonvanishing. The Kirillov model support of W° must be "wide enough" to cover all conductors.

### Answer prediction
YES with moderate confidence (60%).

## Witness needed (for S02)
- Minimal witness: For Π unramified principal series of GL_3(Q_p), π varying over conductors c=0,1,2,3, compute Ψ(s, W°(· u_Q), V°) explicitly
- Expected artifact: `blackboards/5.md`

## Updates made
- `cycles/index.md`: D02 complete
- `docs/research-log.gz`: entry appended

## Spawned cycles
- `S02`: GL_3 × GL_2 Rankin-Selberg computation
  - Blackboard slot: `blackboards/5.md`
  - Deliverable: explicit integral evaluations for 4 conductor levels
