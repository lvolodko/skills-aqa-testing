# Workload estimation (testing)

## What to estimate

Break work into chunks, then sum:

| Chunk | Examples |
|-------|----------|
| Analysis | Requirements review, risk list, clarification |
| Design | Checklists/cases, data, environment notes |
| Implementation | Scripts, fixtures, CI hooks (if any) |
| Execution | Runs, retests, regression |
| Reporting | Defects, summary report, demos |
| Buffer | Env downtime, blocked cases, late requirement changes |

## Practical methods (pick one and state it)

1. **Bottom-up** — estimate each chunk in person-hours; add buffer (often 20–30% for uncertainty).
2. **Analogy** — compare to a similar past feature; adjust for complexity/novelty.
3. **Three-point** — optimistic / likely / pessimistic; report a range, not a fake precise number.
4. **Risk-weighted** — more hours on high-risk areas; cut low-risk depth explicitly.

## Factors that inflate estimates

- Unclear or changing requirements
- New domain / first-time integration
- Unstable environment or shared test data
- Heavy UI E2E without lower-level coverage
- Many roles/permissions and locales
- Parallel releases competing for the same env

## Output format

```text
Scope: …
Method: bottom-up | analogy | three-point | risk-weighted
Assumptions: …
Effort: <likely> person-hours (range: <min>–<max>)
Calendar: <days> (incl. waits/env) — separate from effort
Buffer: …% because …
Cuts if timeboxed: …
Risks to the estimate: …
```

## Agent rules

- Refuse “just say 2 days” without scope and assumptions.
- If information is missing, estimate a range and list questions that would narrow it.
- Prefer cutting scope transparently over hidden overtime assumptions.
