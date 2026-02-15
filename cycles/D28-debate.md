# D28 Debate: Does the camera entanglement obstruction constitute a rigorous impossibility?

Date: 2026-02-15

## Question
Is the camera entanglement obstruction a genuine structural impossibility for bounded-degree characterization, or merely a failure of the specific approaches tried so far?

## Current position
The obstruction is structural but not rigorously proven to be an impossibility.

Three independent arguments (effective Nullstellensatz, camera-free formulations, GIT degree bounds) all point to degree growth being intrinsic. The Q-entanglement is not an artifact of a particular algebraic manipulation; it reflects the fundamental fact that the quadrifocal tensors Q^{abcd} depend on four distinct camera matrices, and swapping the first index (alpha -> alpha') changes the camera-dependent factor in a way that cannot be absorbed into Lambda-independent expressions.

However, all three arguments have gaps:
1. Effective Nullstellensatz gives UPPER bounds, not lower bounds on the actual ideal generators.
2. Camera-free reformulations explored a finite set of constructions, not all possible polynomial combinations.
3. GIT analogy with matrix invariants is suggestive but not directly applicable (different algebraic setup).

## What would change my mind?
- **For YES (bounded-degree exists):** An explicit construction of a degree-d polynomial in T (d independent of n) that vanishes precisely on rank-1 scalings for all generic cameras. Even a candidate that works for n=5,6,7 would be strong evidence.
- **For rigorous NO:** A lower bound theorem showing that any polynomial in I(V_n) must have degree growing with n. This would require showing that the Castelnuovo-Mumford regularity or the degrees of minimal generators of I(V_n) grow with n. Such a result would likely need to exploit the specific Grassmannian structure of the Q-tensors.
- **For a different framing:** Showing that the question has a trivial YES via some clever encoding (e.g., using the polynomial map F to implicitly encode camera recovery, which has bounded-degree algebraic components).
