# S25 Debate: Does the line 616 error propagate?

Date: 2026-02-15

## Question
The claim "$\|D_i\|$ is nonzero only when $\xi_i = 1$" at line 616 is false.
The intermediate bound $\mathbb{E}[\|D_i\| | \mathcal{F}_{i-1}] \leq p d_i$
(line 618) is also wrong by a factor of 2 (correct: $\leq 2p d_i$).
Does this error propagate to the final bound $\sigma^2 \leq p d_{\max} \cdot 2m$?

## Working answer
No. The final bound is correct via a direct route:
$\mathbb{E}[\|D_i\|^2 | \mathcal{F}_{i-1}] = p(1-p)\|B_i\|^2 \leq p d_i^2$.
Summing gives $\sum_i p d_i^2 \leq p d_{\max} \cdot 2m$.

The manuscript's intermediate chain ($\|D_i^2\| \leq d_i \|D_i\|$, then
$\mathbb{E}[\|D_i\|] \leq p d_i$) has a factor-of-2 error in the second
step, but this is absorbed because the direct path bypasses that step.

The fix replaces the verbal reasoning while preserving the numerical bound.

## Next check
Verify during C-cycle promotion that the corrected text at lines 613-620
produces the same $\sigma^2$ bound without relying on the false claim.
