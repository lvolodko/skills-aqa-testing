---
name: sql-query-performance-review
description: >-
  Deep code review of SQL query performance and how to performance-test them:
  static antipatterns (N+1, SELECT *, OFFSET, unindexed filters), EXPLAIN /
  EXPLAIN (ANALYZE, BUFFERS) plan reading, volume/shape testing, and
  squirrel/pgx/qaravai DAO patterns. Use when reviewing DAO/SQL changes,
  slow queries, cron/Helper SQL, Vertica sync, Postgres plans, or when the
  user asks for SQL performance review, EXPLAIN ANALYZE, or query benchmarking.
---

# SQL Query Performance Review

Ревью **производительности SQL** и методика **тестирования** запросов.
Не заменяет общий `code-review` / `golang-database` — это ось **perf SQL**.

**Persona:** senior DBA + backend reviewer. Мерить, не гадать. DDL/индексы —
только как **suggestion** с планом и объёмами; не выполнять.

## When to apply

- Дифф трогает `internal/db/**`, squirrel-билдеры, raw SQL, cleanup DELETE
- Хелперы/кроны: Vertica sync, `delete_old_db_entries`, bulk List/Count
- Жалоба «медленно на stg/prod», timeout, `query_wait_timeout` (53300)
- Пользователь просит EXPLAIN / бенч / perf-ревью SQL

## Hard gates (порядок)

Выполнять **по порядку**. Findings не публиковать, пока Pass не закрыт.

| Step | Pass |
| --- | --- |
| 1 | Зафиксирован scope: файлы/запросы в диффе + вызывающий путь (DAO → step → suite) |
| 2 | Для каждого изменённого SQL прочитан **полный** builder/строка + опции `Where`/`Join`/`Order`/`Limit`, не только hunk |
| 3 | Пройден [static checklist](#static-checklist); N/A — с причиной, привязанной к диффу |
| 4 | Для Major+ без плана: либо есть `EXPLAIN`/`EXPLAIN ANALYZE` (или артефакт), либо finding помечен **Hypothesis** с тем, что измерить |
| 5 | Каждый finding: файл:строки, severity, метрика/симптом, конкретное улучшение |

Глубокие справочники (читать по необходимости):

- Планы: [references/explain-analyze.md](references/explain-analyze.md)
- Антипаттерны: [references/antipatterns.md](references/antipatterns.md)
- Перф-тесты: [references/perf-testing.md](references/perf-testing.md)

## Process

### 1. Inventory queries in scope

Собрать список:

1. Новые/изменённые `Select`/`Insert`/`Update`/`Delete` (squirrel или raw).
2. Циклы с `pg.Row`/`Rows`/`Exec` / DAO внутри `for` → кандидаты N+1.
3. Cleanup-пути: только `MustExecCleanup` / cleanup-pool (иначе Critical паника, не perf).
4. Оценка кардинальности: таблица × фильтр × ожидаемый объём (stg/prod). Нет данных объёма → написать «нужно уточнить N строк / индексы», не выдумывать.

Команда-помощник (пример):

```bash
rg -n 'Select\(|Delete\(|Update\(|Insert\(|MustToSQL|pg\.(Row|Rows|Exec)|EXPLAIN' internal/db suites --glob '*.go'
```

### 2. Static review

Пройти [Static checklist](#static-checklist). Лейбл finding: **SQL perf**.

Severity:

| Severity | Когда |
| --- | --- |
| Critical | Prod-path: full scan большой таблицы без фильтра; N+1 на горячем пути; lock/timeout риск; cleanup через qaravai Rows |
| Major | OFFSET на глубокой пагинации; `SELECT *` на широкой таблице hot path; missing index **с** подтверждённым Seq Scan; batch без чанков |
| Minor | Избыточные колонки; `COUNT(*)` вместо `EXISTS` для existence; неоптимальный порядок JOIN на малых данных |
| Informational | Стиль, микрооптимизации на fixed-size; suggestion индекса без EXPLAIN |

### 3. Deep plan analysis (когда доступна БД или артефакт)

1. Скомпилировать SQL: `MustToSQL` / `qb.ToSql()` → текст + `$n` args.
2. `EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)` на **реалистичных** параметрах (не пустой результат и не 1 строка, если prod — тысячи).
3. Разобрать по [explain-analyze.md](references/explain-analyze.md): Seq Scan vs Index, rows estimated vs actual, buffers, sort/hash spill, nested loop explosion.
4. Сверить фильтры с индексами (`pg_indexes` / миграции сервиса). **Не выдумывать** имена индексов — нет источника → «индекс не подтверждён».

Нет доступа к БД → static + **Hypothesis** + точный рецепт измерения из [perf-testing.md](references/perf-testing.md).

### 4. Performance testing review

Проверить, что изменение **можно** поймать регрессию:

- Есть ли кейс/ручной сценарий с объёмом > toy (границы Limit, deep page, bulk IN)?
- Для кронов/Vertica — поднят ли `qaravai.WithRequestTimeout` на `RunSubSuite`?
- Нет ли скрытого полла без backoff, умножающего нагрузку на PG?
- Предложить минимальный perf-check (см. [perf-testing.md](references/perf-testing.md)): EXPLAIN baseline, `pg_stat_statements`, timed run с N рядов — **не** полноценный load-тест без запроса.

### 5. Report format

```text
## SQL Performance

[FILE:LINE[-LINE]] TITLE
Severity: Critical | Major | Minor | Informational | Hypothesis
Symptom: <latency / rows / buffers / pool wait / timeout>
Evidence: <plan node / code path / missing index source>
Fix: <конкретный вариант, без оверинжиниринга>
Measure: <как подтвердить: EXPLAIN / N rows / метрика>
```

В конце:

- counts по severity;
- worst issue;
- список запросов **без** плана (Hypothesis).

Не мержить с Standards/Spec осями `code-review` — отдельный блок `## SQL Performance`.

## Static checklist

- [ ] Нет N+1: запрос в цикле → `IN (...)` / JOIN / один batch
- [ ] Нет `SELECT *` на hot path широких таблиц — явный список колонок
- [ ] Фильтры `WHERE`/`JOIN ON` sargable (без `f(column)`, лишнего `OR`, `LIKE '%…'`)
- [ ] Пагинация: cursor/`WHERE id > $1` вместо глубокого `OFFSET`
- [ ] `ORDER BY` согласован с индексом / ключом пагинации
- [ ] `LIMIT` там, где выборка ограничена по смыслу; Count отдельно от полной выборки
- [ ] Existence: `EXISTS` / `LIMIT 1`, не `COUNT(*)` ради bool
- [ ] Bulk write: чанки 100–1000 (или COPY), не row-by-row и не один multi-million INSERT
- [ ] DELETE/UPDATE больших объёмов: батчи + индекс по предикату; не держать длинную транзакцию без нужды
- [ ] Параметры через placeholders (squirrel/`$n`) — не конкатенация
- [ ] Context/timeout на длинных Helper; общий PG pool не раздут (в e2e: MaxConns низкий — тяжёлый SQL умножает 53300)
- [ ] Nullable/scan: корректные типы; лишний round-trip из-за «дочитать потом» — flag
- [ ] Индексы: suggestion только с планом или со ссылкой на миграцию/сервис; FK часто без индекса в PG — отметить если JOIN/WHERE по FK

## Project anchors (eams-promo / qaravai e2e)

- Сборка SQL: squirrel + `daolib.PgQb()` → `db.MustToSQL` → `pg.Rows`/`Row`/`Exec`
- Cleanup: **только** `db.MustExecCleanup` / cleanup-pool — perf-ревью не отменяет Critical на allure в Cleanup
- Пул: `MinConns=0`, `MaxConns=2`, idle 30s — дорогой SQL в параллельных сюитах → queue / 53300
- Warden db: `eams-promo-service-v17`; не `eams-promo-service.pg`
- Медленные Helper: `qaravai.WithRequestTimeout(10*time.Minute)` на `RunSubSuite` — в репо так сделано для крона (`TestDeleteOldDbEntriesCron` в `handlers_suite.go`); у Vertica-suite (`TestSyncBigPromoItemsWithVertica`) таймаута нет — добавлять, только если запрос реально не укладывается в стандартный
- Слово «fixture» / «оракул» в текстах не использовать; expected result — «ожидаемый результат»

## Anti-hallucination

- Нет схемы/индекса в репо или EXPLAIN → не утверждать «нет индекса» как факт; писать «не подтверждено».
- Не предлагать партиции/matview/расширения «на вырост» (YAGNI).
- Не запускать DDL, `REINDEX`, `VACUUM FULL`, тяжёлый ANALYZE на shared stg без явной просьбы.
- Объём данных неизвестен → зафиксировать допущение явно или спросить.

## Cross-links

- Общее ревью: `code-review` (встроить блок SQL Performance после Senior AQA при SQL в диффе)
- Безопасный Go DB: `golang-database` (+ `references/performance.md`)
- E2E DAO: `creating-qaravai-testo-tests`
