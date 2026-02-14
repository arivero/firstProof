# D09 Execution: Polynomial characterization of rank-1 tensor scaling (Q9, Kileel)

Date: 2026-02-14

## Decision
- Chosen target: Cross-ratio elimination approach to characterize rank-1 scaling
- Why now: Priority 3, algebraic structure of Segre variety provides bounded-degree equations

## One-sentence novelty claim (non-manuscript)
The polynomial map F exists: cross-ratio polynomials eliminate Q-dependence in degree ≤ 2, and 2×2 minors of the recovered λ-ratios cut out the Segre condition in degree ≤ 4 total, independent of n.

## Scope disclaimer (non-manuscript)
Does not claim optimal degree or number of equations. The set-theoretic correctness over R (not just C) needs verification. Restriction to non-identical indices removes diagonal but should not create spurious solutions.

## Key structural analysis

### Segre variety connection
The condition λ_{αβγδ} = u_α v_β w_γ x_δ is precisely the statement that Λ ∈ R^{n×n×n×n} lies on the Segre variety Seg(P^{n-1} × P^{n-1} × P^{n-1} × P^{n-1}), restricted to non-identical indices.

### Cross-ratio elimination strategy
Given T_{αβγδ}(i,j,k,ℓ) = λ_{αβγδ} Q^{(αβγδ)}(i,j,k,ℓ), form ratios sharing three of four Greek indices:

T_{αβγδ}(i,j,k,ℓ) · T_{α'βγδ}(i',j,k,ℓ) / [T_{α'βγδ}(i,j,k,ℓ) · T_{αβγδ}(i',j,k,ℓ)]

The Q-factors cancel (same (β,γ,δ)), leaving λ_{αβγδ}/λ_{α'βγδ} = u_α/u_{α'}.

### Segre characterization
The 2×2 minors of flattenings of the ratio-tensor characterize rank-1 structure. Each minor is degree 2 in the ratios (degree ≤ 4 in inputs). Bounded degree, independent of n.

### Quadrifocal tensor structure
Q^{(αβγδ)} is quadrilinear in rows of A^(α),...,A^(δ). Generically has full multilinear rank (3,3,3,3). The generic condition ensures denominators are nonzero.

### Answer prediction
YES with moderate-high confidence (70-75%).

## Witness needed (for S09)
- Minimal witness: (1) Explicit cross-ratio polynomial construction for n=5, (2) Verify Segre equations are sufficient set-theoretically
- Expected artifact: `blackboards/3.md`

## Updates made
- `cycles/index.md`: D09 marked complete → archive
- `docs/research-log.gz`: entry appended

## Spawned cycles
- `S09`: cross-ratio + Segre construction
  - Blackboard slot: `blackboards/3.md`
  - Deliverable: explicit F construction + degree analysis
