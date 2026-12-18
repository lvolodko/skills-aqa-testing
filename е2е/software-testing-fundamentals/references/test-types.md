# 4. Types and directions of testing

Classify checks along clear axes. One test may sit on several axes at once.

## By level (how much of the system)

| Level | Focus |
|-------|--------|
| Unit | Isolated component with dependencies mocked/stubbed |
| Integration | Interaction between modules, services, DB, APIs |
| System | Whole system in a representative environment |
| Acceptance | Fitness for business/user criteria (e.g. UAT) |

Prefer finding defects at the lowest level that can catch them.

## By objective / quality characteristic

- **Functional**: behavior vs specified functions
- **Non-functional**: performance, security, usability, reliability, compatibility, maintainability, etc.

## By change / release role

| Direction | Meaning |
|-----------|---------|
| Smoke | Narrow critical path: “build/env is alive” |
| Sanity | Shallow check that the changed area works as a whole, before deeper testing |
| Regression | Unchanged behavior still works after changes |
| Confirmation (retest) | Re-execution of the failed case after the fix |
| Progressive / new-feature | New or changed behavior |

## By expected outcome

- **Positive**: valid inputs / happy path
- **Negative**: invalid inputs, missing rights, dependency failures, contract violations

## By knowledge of internals

- **Black-box**: based on requirements/interfaces only
- **White-box**: based on code/structure
- **Grey-box**: partial knowledge (API contracts, logs, schema)

## By execution mode

- **Static**: without running code (reviews, static analysis)
- **Dynamic**: by running the system

## Agent rules

- State level + direction (e.g. “system-level regression, negative path”) in recommendations.
- Do not treat smoke as full regression.
- Do not push every check to end-to-end system level.
