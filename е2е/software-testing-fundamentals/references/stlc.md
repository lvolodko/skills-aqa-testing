# 1. Testing life cycle (STLC)

STLC is the sequence of testing activities from planning to closure. It runs alongside SDLC; testing starts as early as requirements allow.

## Phases

| Phase | Goal | Typical outputs |
|-------|------|-----------------|
| Test planning | Scope, approach, resources, risks, schedule | Test plan, entry/exit criteria |
| Test analysis | What to test from requirements/risks | Test conditions, coverage items |
| Test design | How to test | Test cases, checklists, data, environment needs |
| Test implementation | Prepare runnable assets | Scripts, suites, test data, tooling setup |
| Test execution | Run checks, log results, report defects | Execution logs, defect reports, progress |
| Test closure | Evaluate exit criteria, summarize | Test summary report, lessons learned |

## Entry and exit (use explicitly)

- **Entry criteria**: prerequisites before a phase or level starts (build available, env ready, data ready).
- **Exit criteria**: when to stop (planned coverage done, critical defects closed, residual risk accepted).

## Relation to SDLC

- Defects found earlier cost less; involve testing in requirements and design reviews.
- Each build/release may repeat analysis → design → execution for the change scope (regression included).

## Agent rules

- Name the STLC phase when advising “what to do next”.
- Do not skip planning/analysis when the user only asks for “write all test cases”.
- Separate **testware creation** (design/implementation) from **execution** and **reporting**.
