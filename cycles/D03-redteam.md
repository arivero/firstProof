# D03 Red Team: ASEP/Macdonald discovery risks

Date: 2026-02-14

## Failure modes
- Positivity of swap rates not guaranteed:
  - Mitigation: verify explicitly for n=3 case; if fails, adjust rate formula
- Yang-Baxter consistency not sufficient for irreducibility:
  - Mitigation: S_n(λ) connected under transpositions (distinct parts); irreducibility follows
- Result already in Corteel-Mandelshtam-Williams:
  - Mitigation: search their publications on multiline queues and ASEP polynomials
- q=1 specialization too restrictive:
  - Mitigation: Q3 explicitly asks about q=1 regime; this is the target
