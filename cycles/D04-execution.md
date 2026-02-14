# D04 Execution: Q4 — Superadditivity of 1/Φₙ under finite free convolution

Date: 2026-02-14

## Decision
- Chosen target: Prove the inequality $1/\Phi_n(p \boxplus_n q) \geq 1/\Phi_n(p) + 1/\Phi_n(q)$
- Why now: Second-highest tractability; concrete inequality with rich structure

## One-sentence novelty claim (non-manuscript)
The inequality is the finite-dimensional analogue of the free Stam inequality from free probability, and for $n = 2$ it holds with equality by direct computation showing the root gap squares add.

## Scope disclaimer
Not claiming a proof for general $n$ yet — that requires the S-cycle. The $n = 2$ result is a warm-up, not the full answer.

## Key Analysis

### Parsing the question
- Finite free convolution $\boxplus_n$: coefficient formula $c_k = \sum_{i+j=k} \frac{(n-i)!(n-j)!}{n!(n-k)!} a_i b_j$
- $\Phi_n(p) = \sum_{i=1}^n \left(\sum_{j \neq i} \frac{1}{\lambda_i - \lambda_j}\right)^2$ where $\lambda_i$ are roots of $p$
- Equivalently: $\Phi_n(p) = \sum_i \left(\frac{p''(\lambda_i)}{2p'(\lambda_i)}\right)^2$

### Properties of Φₙ
- $\sum_i f_i = 0$ where $f_i = \sum_{j\neq i} \frac{1}{\lambda_i - \lambda_j}$
- $\Phi_n(p) = \infty$ iff $p$ has a multiple root
- Scale covariance: $\Phi_n(p(x/a)) = a^2 \Phi_n(p)$ (roots scale by $a$)
- Translation invariance: $\Phi_n(p(x-t)) = \Phi_n(p)$ (roots shift)

### Connection to free probability
- Empirical measure: $\mu_p = \frac{1}{n}\sum_i \delta_{\lambda_i}$
- Discrete free Fisher information: $\Phi^*(\mu_p) = \frac{1}{n}\sum_i (H\mu_p(\lambda_i))^2$ where $H\mu_p(\lambda_i) = \frac{1}{n}\sum_{j\neq i}\frac{1}{\lambda_i - \lambda_j}$
- Relationship: $\Phi_n(p) = n^3 \Phi^*(\mu_p)$
- Free Stam inequality: $1/\Phi^*(\mu \boxplus \nu) \geq 1/\Phi^*(\mu) + 1/\Phi^*(\nu)$
- The question asks: does this hold at finite $n$ with $\boxplus_n$?

### Case n = 2 (proved)
- $p(x) = (x - \alpha)(x - \beta)$, $q(x) = (x - \gamma)(x - \delta)$
- $\Phi_2(p) = 2/(\alpha - \beta)^2$, so $1/\Phi_2(p) = (\alpha - \beta)^2/2$
- Root gap of $p \boxplus_2 q$: discriminant $= (\alpha - \beta)^2 + (\gamma - \delta)^2$
- Therefore $1/\Phi_2(p \boxplus_2 q) = [(\alpha - \beta)^2 + (\gamma - \delta)^2]/2 = 1/\Phi_2(p) + 1/\Phi_2(q)$
- **Equality holds for all $n = 2$ polynomial pairs.**

## Witness needed (for S)
- Minimal witness: (a) algebraic proof of $n = 2$ case written out, (b) computational verification for $n = 3, 4, 5$ with random examples, (c) proof attempt for general $n$
- Expected artifact: `blackboards/1.md`

## Updates made
- `cycles/index.md`: D04 done, S04 queued
- `docs/research-log.gz`: entry appended

## Spawned cycles
- S04: Computational verification and proof for the finite free Stam inequality
  - Blackboard slot: `blackboards/1.md`
  - Deliverable: n=2 proof + n=3,4,5 verification + general n attempt
