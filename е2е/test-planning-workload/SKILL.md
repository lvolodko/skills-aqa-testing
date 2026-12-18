---
name: test-planning-workload
description: >-
  Helps with test planning, test plans, workload estimation for testing, and
  the final go/no-go against the plan. Use when the user asks for a test plan
  outline, estimation of testing effort, entry/exit criteria, or release
  readiness (go/no-go) summary against the plan. A report on a test session or
  run is `test-session-report`. Trigger words: тест-план, оценка трудозатрат,
  test plan, workload estimation, go/no-go, критерии выхода.
---

# Test planning, reporting, and workload estimation

## Overview

Topic aligned with book §2.6: planning and reporting of testing work, structure of a test plan / result report, and rough workload estimation. Keep outputs practical and short.

## When to Use

- Draft or review a test plan
- Estimate testing effort for a feature/release
- Write the final go/no-go summary against the plan (exit criteria, residual risk)
- Clarify entry/exit criteria and residual risk

Not for a report on a test session or run («отчёт о тестировании», «test report», «итог прогона») → `test-session-report`.  
Not for case design details → `effective-test-checks`.  
Not for STLC theory alone → `software-testing-fundamentals`.  
Not for automation ROI limits → `test-automation`.

## Workflow

1. Clarify scope, SDLC model and deadlines.
2. Build plan skeleton from [references/test-plan-and-report.md](references/test-plan-and-report.md).
3. Estimate using [references/workload-estimation.md](references/workload-estimation.md); state assumptions.
4. After execution, produce the final go/no-go summary against the plan: coverage, defects, residual risk, recommendation. The session/run report itself is `test-session-report`.

## Agent rules

- Never give a single-number estimate without assumptions and ranges.
- Separate **effort** (person-hours) from **calendar duration** (with wait/env risks).
- Prefer risk-based scope cuts over silent underestimation.
- Original concise English instructions only — do not paste external book tables.

## Additional resources

- Test plan and result report: [references/test-plan-and-report.md](references/test-plan-and-report.md)
- Workload estimation: [references/workload-estimation.md](references/workload-estimation.md)
