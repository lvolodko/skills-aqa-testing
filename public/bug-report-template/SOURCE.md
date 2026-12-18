# Source: bug-report-template

| Field | Value |
|---|---|
| Upstream | https://github.com/testland/qa/tree/main/plugins/qa-bug-repro/skills/bug-report-template |
| Commit / date seen | 3dbfc82d539c (2026-11-11); downloaded and checked 2026-12-04 (SHA-1 of the copied main file matches upstream `main` on that date) |
| Upstream version | 1.6.11 |
| Licence | MIT, Copyright (c) 2026 testland (full text in `LICENSE`) |
| Panel scores | SJ1 71 / SJ2 75.4 / SJ3 64.6, median **71** (slot J8, bug reports) |
| Hard gates | G1 PASS (MIT), G2 PASS, G3 **WARN** (SJ3: `SKILL.md:328-333` searches the tracker, comments on duplicates and hands the report to `bug-tracker-workflow` to file it, with no approval step; template is English) |
| Panel | FCOM-3051 skills panel, `eams-promo-predprosrok-e2e/.claude/qa/tasks/FCOM-3051/skills-panel/99-verdict.md` |

Files copied without modification. Nothing from the upstream repository was executed.

## Restrictions

- **Never file a bug, comment on a tracker issue or search-and-comment on duplicates without the user's explicit approval.** Per `defect-reports`, publishing to Jira (JIT) is done by the user. The `bug-tracker-workflow` skill it hands off to is not installed.
- Bug reports are written in Russian in the team two-layer format (`defect-reports`); this skill is used only for its `[GAP]` markers, `X/Y` reproducibility and the "from a CI failure record" flow (F1-F3).
- Its trigger ("any question or task about bug reports") overlaps `defect-reports`; `defect-reports` is primary.
- The user's global rules (`~/.claude/CLAUDE.md`) and the in-house skills override this skill: no commits/pushes, STG data isolation and cleanup, RTC read-only, nothing posted to Jira/GitLab/chats without the user's approval, document language rules (test cases and bug reports in Russian).

## Excluded

- `evals/` (agent eval fixtures: several `task.md` files tell the agent to run `npm test`, and CI-log fixtures contain `npx`/`npm` lines; not loaded by the skill at runtime) and `.tessl-plugin/plugin.json` (tessl packaging metadata; its version is recorded above).
