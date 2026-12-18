# Source: decision-table-test-design

| Field | Value |
|---|---|
| Upstream | https://github.com/testland/qa/tree/main/plugins/qa-manual-testing/skills/decision-table-test-design |
| Commit / date seen | 456fa0978c89 (2026-10-29); downloaded and checked 2026-12-04 (SHA-1 of the copied main file matches upstream `main` on that date) |
| Upstream version | 1.7.13 |
| Licence | MIT, Copyright (c) 2026 testland (full text in `LICENSE`) |
| Panel scores | SJ1 77 / SJ2 75.4 / SJ3 80.0, median **77** (slot J2, test design) |
| Hard gates | G1 PASS (MIT), G2 PASS (only istqb.org citation links), G3 PASS |
| Panel | FCOM-3051 skills panel, `eams-promo-predprosrok-e2e/.claude/qa/tasks/FCOM-3051/skills-panel/99-verdict.md` |

Files copied without modification. Nothing from the upstream repository was executed.

## Restrictions

- Use as the procedure for rule-combination matrices (e.g. per-item reject reasons with precedence); base test design stays `test-design-techniques` + `effective-test-checks`.
- It does not require a source for each expected result: keep the in-house "Expectation source" field and the `Q-N` stop rule.
- Sibling skills it delegates to (BVA, state transition from testland) are not installed.
- The user's global rules (`~/.claude/CLAUDE.md`) and the in-house skills override this skill: no commits/pushes, STG data isolation and cleanup, RTC read-only, nothing posted to Jira/GitLab/chats without the user's approval, document language rules (test cases and bug reports in Russian).

## Excluded

- `evals/` (agent eval fixtures: several `task.md` files tell the agent to run `npm test`, and CI-log fixtures contain `npx`/`npm` lines; not loaded by the skill at runtime) and `.tessl-plugin/plugin.json` (tessl packaging metadata; its version is recorded above).
