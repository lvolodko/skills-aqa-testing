# Source: condition-based-waiting

| Field | Value |
|---|---|
| Upstream | https://github.com/obra/superpowers/blob/main/skills/systematic-debugging/condition-based-waiting.md |
| Commit / date seen | 5845b52747a0 (2025-12-18, last commit touching the file); downloaded and checked 2026-12-04 (SHA-1 of the copied main file matches upstream `main` on that date) |
| Upstream version | n/a (single file of skill `systematic-debugging`) |
| Licence | MIT, Copyright (c) 2025 Jesse Vincent (full text in `LICENSE`) |
| Panel scores | SJ1 62 (this file) / SJ2 61.5 (skill + this file) / SJ3 72.3 (this file alone), median **62** (slot J4, waiting) |
| Hard gates | Whole skill `systematic-debugging`: G2 **FAIL** (`root-cause-tracing.md:101-104` tells the agent to run the bundled `find-polluter.sh`, which runs `npm test` per file). This file alone: G1 PASS (MIT), G2 PASS, G3 PASS |
| Panel | FCOM-3051 skills panel, `eams-promo-predprosrok-e2e/.claude/qa/tasks/FCOM-3051/skills-panel/99-verdict.md` |

Files copied without modification. Nothing from the upstream repository was executed.

## Restrictions

- Only `condition-based-waiting.md` is taken, unmodified; the Russian `SKILL.md` next to it is written by the team and is what the agent loads.
- Known harmful advice for our stack (panel SJ1 F11): "poll every 10ms". On shared STG use qaravai defaults - 10 attempts, 2 s interval, 30 s timeout (qaravai `docs/how-to.md:1770`).
- The user's global rules (`~/.claude/CLAUDE.md`) and the in-house skills override this skill: no commits/pushes, STG data isolation and cleanup, RTC read-only, nothing posted to Jira/GitLab/chats without the user's approval, document language rules (test cases and bug reports in Russian).

## Excluded

- everything else from `skills/systematic-debugging`: `SKILL.md`, `root-cause-tracing.md`, `defense-in-depth.md`, `condition-based-waiting-example.ts` (referenced by the original file, line 82) and the script `find-polluter.sh` (G2 FAIL).
