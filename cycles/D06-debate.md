# D06 Debate: Is vertex sampling the right approach?

Date: 2026-02-14

## Question
Is random vertex sampling at rate p = cε sufficient, or does the vertex-dependent correlation structure require a more sophisticated construction (e.g., interlacing families)?

## Current position
Vertex sampling at rate p = cε gives the right expected size cε|V| and expected quadratic form c²ε² · x^T L x ≪ ε · x^T L x. The slack is enormous (factor 1/(cε)), so concentration should suffice despite correlations. The star graph extremal case works cleanly.

## What would change my mind?
- A graph family where vertex-sampled L_S concentrates poorly despite low rate (e.g., expanders with adversarial spectral structure)
- A proof that the matrix Freedman inequality is too loose for the vertex-exposure filtration
- An explicit lower bound showing c must depend on graph parameters (degree, expansion)
