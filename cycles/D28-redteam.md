# D28 Red Team: Q9 Discovery Risks

Date: 2026-02-15

## Failure modes

### 1. Confusing upper and lower bounds
- **Risk:** The effective Nullstellensatz gives upper bounds on the degrees produced by elimination. We use this to argue that degrees grow, but strictly speaking, upper bounds growing does not prove that the ACTUAL generators must have growing degrees. The variety could have unexpectedly low-degree generators.
- **Mitigation:** We present this as suggestive evidence, not proof. The argument is strengthened by the fact that no bounded-degree candidate has been found despite systematic search.
- **Severity:** Medium. The argument is honest about this gap.

### 2. Missing a clever algebraic identity
- **Risk:** There might exist a polynomial identity exploiting the specific structure of quadrifocal tensors (multilinearity, Grassmannian constraints, antisymmetry in row indices) that circumvents the generic degree bounds.
- **Mitigation:** The cross-ratio analysis (S17 Approach 3) shows that the most natural algebraic identities (Lambda-free ratios) carry no rank information. The camera-free reformulation attempts (D28 Approach B) systematically checked higher-order product constructions and found the same obstruction. However, a genuinely novel identity (not of these forms) remains conceivable.
- **Severity:** High. This is the main uncertainty in the 65% NO assessment.

### 3. GIT analogy is misleading
- **Risk:** The analogy with matrix invariants under conjugation (where degree grows with n) may not apply. The rank-1 condition is a Segre condition, not a spectral condition, and the algebraic structure is fundamentally different.
- **Mitigation:** The analogy is presented as illustrative, not as a formal proof. The core argument rests on the camera parameter space dimension growing with n, not on the specific matrix analogy.
- **Severity:** Low. The analogy supports the conclusion but is not load-bearing.

### 4. Misunderstanding the question
- **Risk:** The question allows F to map to R^N where N may grow with n. Perhaps a cleverly constructed high-dimensional polynomial map can have bounded-degree coordinates while encoding growing complexity in the number of coordinates.
- **Mitigation:** The degree bound applies to each coordinate function individually. The number of conditions N is allowed to grow. The obstruction is about the degree of each individual polynomial, not the number of polynomials. Our analysis correctly addresses this: each individual polynomial p(T) = 0 of degree d, when restricted to a generic camera fiber, must lie in I(Segre) of the Lambda-space, and this forces Q-dependent coefficients.
- **Severity:** Low. The analysis correctly handles this distinction.

### 5. The question might have trivial YES via degenerate construction
- **Risk:** Perhaps the answer is trivially YES because one can construct F that ignores the camera structure entirely and directly tests rank-1 using only the Lambda-entries (which can be extracted from T by dividing by Q). But F must not depend on A, so division by Q is not allowed.
- **Mitigation:** This is precisely what makes the question nontrivial. The analysis correctly identifies this as the core obstacle.
- **Severity:** None. This is the correct reading of the question.
