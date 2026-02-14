# S19 Red Team: Non-reversible chain failure modes

Date: 2026-02-14

## Failure modes checked

### 1. Logical gap in the contradiction argument
- **Risk:** The step "if R_i^{Hecke} = R_i^{true} then Kolmogorov holds" relies on pi being well-defined and positive.
- **Status:** SOUND. F*_mu(x; q=1, t) is a polynomial in x with known positivity properties in appropriate parameter regions. The ratio F*_mu/P*_lambda defines a legitimate probability distribution on S_n(lambda).

### 2. The E_mu formula may be wrong
- **Risk:** The claim that E_{(2,1,0)} = x_1^2 x_2 (purely the leading monomial) may be incorrect — nonsymmetric Hall-Littlewood polynomials can have lower-order terms even for dominant compositions.
- **Status:** SAFE. For the dominant composition mu = lambda = (2,1,0), the nonsymmetric Hall-Littlewood polynomial equals the monomial x^lambda. This is standard (the dominant E_mu has no correction terms). The non-dominant ones (obtained by T_i action) DO have correction terms.

### 3. The x_3-dependence argument
- **Risk:** Claim that R_1^{true} depends on x_3 while R_1^{Hecke} doesn't.
- **Status:** SOUND. E_{(1,2,0)}(x;t) is obtained from E_{(2,1,0)} by the T_1 intertwining formula, which involves (t-1)/(1-xi_1) and (t-xi_1)/(1-xi_1). After applying T_1, the resulting polynomial E_{(1,2,0)} has terms involving x_3 (from the s_1 action on x_1^2 x_2 and the subsequent normalization). The ratio E_{(2,1,0)}/E_{(1,2,0)} = x_1^2 x_2 / E_{(1,2,0)} depends on x_3 through the denominator.

### 4. Parameter count may be degenerate
- **Risk:** The claim "6 - 6 = 0 free entries" for nearest-neighbor chains may fail if the 6 stationarity equations are not linearly independent.
- **Status:** PLAUSIBLE RISK. On the hexagonal Cayley graph, each vertex has degree 2. The 6 stationarity equations may have rank < 6 due to the constraint sum pi = 1 and sum (pi K)_mu = sum pi_mu = 1. The rank is at most 5 (the sum condition is automatic). So the actual count is 6 - 5 = 1 free parameter. This weakens but does not destroy the argument: even with 1 free parameter, the stationarity condition F*K = F* still constrains K in terms of F*.

### 5. Non-Hecke algebraic structures
- **Risk:** The analysis focuses on Hecke-based kernels. A completely different algebraic structure (e.g., from the colored ASEP or multiline queue literature) might produce a valid chain.
- **Status:** GENUINE GAP. The analysis does not rule out all possible constructions — only Hecke-based ones and the generic "parameter count" argument. A clever algebraic structure might satisfy F*K = F* without explicitly using F* in its rates.

### 6. Interpretation of "nontriviality"
- **Risk:** If nontriviality means "rates don't literally contain F*_mu as a formula" but allows rates that are algebraically equivalent to F*-dependent expressions (e.g., via an identity), the obstruction may not apply.
- **Status:** GENUINE AMBIGUITY. The question's nontriviality condition is not precisely defined. If it means "computable without evaluating F*", then any chain satisfying F*K = F* might still qualify if K has a closed-form expression not involving F*.

## Overall assessment
The core argument (Hecke ratios != true ratios, by Kolmogorov contradiction) is sound. The extension to non-Hecke chains relies on parameter-count/eigenvector arguments that are strong but not airtight. The 25% residual probability for YES is appropriate, reflecting the genuine gap in ruling out non-Hecke algebraic structures.
