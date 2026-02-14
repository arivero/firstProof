# S10 Debate: Is K^{-1} needed in the preconditioner?

Date: 2026-02-14

## Question
The preconditioner application requires $K^{-1}$ (Step P1). What if $K$ is singular?

## Working answer
The kernel matrix $K$ is PSD by definition. If rank-deficient, the system $\mathcal{A}$ is also rank-deficient and consistent (the RHS is in the range of $I_r \otimes K$). Use the pseudoinverse $K^\dagger$ in the preconditioner, or add a small ridge $K + \epsilon I$ to regularize. In practice, RKHS kernels (RBF, Matérn) produce full-rank $K$ for distinct data points.

## Next check
Verify that CG converges correctly when $K$ is rank-deficient by checking that the RHS lies in the range of $\mathcal{A}$. This is true because $\operatorname{vec}(KB)$ is in the range of $I_r \otimes K$, which is contained in the range of $\mathcal{A}$.
