# Source: idempotency-test-author

| Field | Value |
|---|---|
| Upstream | https://github.com/testland/qa/tree/main/plugins/qa-async-jobs/skills/idempotency-test-author |
| Commit / date seen | 456fa0978c89 (2026-10-29); downloaded and checked 2026-12-04 (SHA-1 of the copied main file matches upstream `main` on that date) |
| Upstream version | 1.3.8 |
| Licence | MIT, Copyright (c) 2026 testland (full text in `LICENSE`) |
| Panel scores | SJ1 65 / SJ2 61.5 / SJ3 72.3, median **65** (slot J4, async) |
| Hard gates | G1 PASS (MIT), G2 PASS, G3 PASS |
| Panel | FCOM-3051 skills panel, `eams-promo-predprosrok-e2e/.claude/qa/tasks/FCOM-3051/skills-panel/99-verdict.md` |

Files copied without modification. Nothing from the upstream repository was executed.

## Restrictions

- Adopted for the concurrent-duplicate and replay recipes (same message twice, same file re-imported). Main async skill stays `async-messaging-testing`.
- Known false claim (panel SJ1 F10): Step 1 says "Kafka with EOS" makes idempotency tests nice-to-have. EOS covers Kafka-to-Kafka only; a consumer's Postgres side effects stay at-least-once, so idempotency tests are required.
- Examples are Python/Stripe idempotency keys; map them onto upsert conflict targets (the conflict target must equal the business dedup key).
- On shared STG never produce to shared topics without the user's agreement.
- The user's global rules (`~/.claude/CLAUDE.md`) and the in-house skills override this skill: no commits/pushes, STG data isolation and cleanup, RTC read-only, nothing posted to Jira/GitLab/chats without the user's approval, document language rules (test cases and bug reports in Russian).

## Excluded

- `evals/` (agent eval fixtures: several `task.md` files tell the agent to run `npm test`, and CI-log fixtures contain `npx`/`npm` lines; not loaded by the skill at runtime) and `.tessl-plugin/plugin.json` (tessl packaging metadata; its version is recorded above).
