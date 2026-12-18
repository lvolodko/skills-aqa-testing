# Test plan and test result report

## Test plan — minimal outline

Use as a checklist; omit sections that truly do not apply, do not invent fake content.

1. **Purpose and scope** — in / out of scope features, platforms, builds
2. **References** — requirements, designs, APIs, previous reports
3. **Test items** — what builds/components are tested
4. **Features to test / not to test** — with rationale
5. **Approach** — levels, types, techniques, automation vs manual mix
6. **Entry criteria** — when testing may start
7. **Exit / suspension criteria** — when to stop or pause
8. **Deliverables** — cases, logs, reports, defect tickets
9. **Environment** — stages, data, tools, access
10. **Roles and responsibilities**
11. **Schedule and milestones**
12. **Risks and mitigations** — product risks and testing-process risks
13. **Approvals**

## Entry / exit (always make explicit)

| | Examples |
|--|----------|
| Entry | Build installed; critical env up; test data ready; blocking known issues listed |
| Exit | Planned cases done or waived; no open Blocker/Critical without decision; residual risk accepted; report published |

## Test result / summary report — minimal outline

1. **Summary** — pass/fail recommendation for release (go / no-go / go with risk)
2. **Scope actually tested** vs plan
3. **Metrics** — planned/executed/passed/failed/blocked; coverage notes
4. **Defects** — open by severity; trends if available
5. **Residual risks** — what was not tested and why it matters
6. **Environment / build identifiers**
7. **Recommendations and follow-ups**

## Agent output rule

Lead with recommendation and residual risk; put tables after. Do not claim “fully tested” if exit criteria were waived.
