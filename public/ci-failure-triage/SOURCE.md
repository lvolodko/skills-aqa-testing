# Source: ci-failure-triage

| Field | Value |
|---|---|
| Upstream | https://github.com/testland/qa/tree/main/plugins/qa-bug-repro/skills/ci-failure-triage |
| Commit / date seen | 670efd308a0f (2026-11-10); downloaded and checked 2026-12-04 (SHA-1 of the copied main file matches upstream `main` on that date) |
| Upstream version | 1.6.8 |
| Licence | MIT, Copyright (c) 2026 testland (full text in `LICENSE`) |
| Panel scores | SJ1 71 / SJ2 83.1 / SJ3 72.3, median **72.3** (slot J7, triage) |
| Hard gates | G1 PASS (MIT), G2 PASS (`npx` appears only in eval fixtures, excluded), G3 PASS |
| Panel | FCOM-3051 skills panel, `eams-promo-predprosrok-e2e/.claude/qa/tasks/FCOM-3051/skills-panel/99-verdict.md` |

Files copied without modification. Nothing from the upstream repository was executed.

## Restrictions

- The primary triage skill stays `test-failure-triage` (Go/testo/qaravai signatures). Adopted from this one: the ordered first-match rules, the mandatory "Not classified as" block and the `undetermined` verdict.
- Its `defect` verdict does not separate a product defect from a test defect; use the in-house classes for that.
- It relies on run history that a new testo suite on STG may not have.
- The user's global rules (`~/.claude/CLAUDE.md`) and the in-house skills override this skill: no commits/pushes, STG data isolation and cleanup, RTC read-only, nothing posted to Jira/GitLab/chats without the user's approval, document language rules (test cases and bug reports in Russian).

## Excluded

- `evals/` (agent eval fixtures: several `task.md` files tell the agent to run `npm test`, and CI-log fixtures contain `npx`/`npm` lines; not loaded by the skill at runtime) and `.tessl-plugin/plugin.json` (tessl packaging metadata; its version is recorded above).
