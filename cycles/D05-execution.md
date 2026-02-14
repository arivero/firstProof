# D05 Execution: O-slice filtration for incomplete transfer systems (Q5, Blumberg)

Date: 2026-02-14

## Decision
- Chosen target: O-adapted slice cells + geometric fixed point characterization
- Why now: Priority 8, completes D-cycle coverage

## One-sentence novelty claim (non-manuscript)
For a finite group G and N∞ operad O with transfer system T, the O-slice filtration is defined using O-slice cells G₊ ∧_H S^{n·V_O(H)}, and a connective G-spectrum X is O-slice n-connected iff Φ^H(X) is f_O(H,n)-connected for all subgroups H, where f_O is determined by the dimension function d_O of the transfer system.

## Scope disclaimer (non-manuscript)
Does not construct the full O-slice tower. The characterization via geometric fixed points requires adaptation of the HHR gap theorem to incomplete transfer systems. The interaction between O-structure and Mackey functor connectivity is not fully worked out.

## Key structural analysis

### Classical HHR slice filtration
Slice cells: G₊ ∧_H Σ^{nρ_H} HZ. Criterion: X is slice n-connected iff Φ^H(X) is (n/|H|)-connected ∀H ≤ G.

### O-adaptation
Replace ρ_H with V_O(H) = maximal T-admissible representation of H. Dimension function: d_O(H) = dim V_O(H).

### Two extreme cases (G = C_p)
- Complete transfer system: V_O(C_p) = ρ_{C_p}, d_O(C_p) = p. Criterion: Φ^{C_p}(X) is (n/p)-connected (HHR).
- Trivial transfer system: V_O(C_p) = trivial, d_O(C_p) = 1. Criterion: Φ^{C_p}(X) is n-connected (Postnikov).

### Answer prediction
YES with 70% confidence. The characterization exists and follows the expected pattern.

## Witness needed (for S05)
- Minimal witness: G = C_2, compare filtrations for S^σ (sign representation sphere) under complete vs trivial transfer systems
- Expected artifact: `blackboards/6.md`

## Updates made
- `cycles/index.md`: D05 complete
- `docs/research-log.gz`: entry appended

## Spawned cycles
- `S05`: C_p slice filtration comparison
  - Blackboard slot: `blackboards/6.md`
  - Deliverable: explicit comparison of two filtrations for G = C_2
