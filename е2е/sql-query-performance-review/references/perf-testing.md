# Тестирование производительности SQL

Цель на ревью: убедиться, что **регрессию запроса можно поймать**, и дать минимальный рецепт измерения. Не строить полноценный load-фреймворк без запроса.

## Уровни проверки

| Уровень | Что | Когда на ревью |
| --- | --- | --- |
| L0 Static | Чеклист антипаттернов | Всегда |
| L1 Plan | `EXPLAIN` / `EXPLAIN (ANALYZE, BUFFERS)` | Major+ или новый hot-path SQL |
| L2 Timed volume | Запрос на N реалистичных строк, wall/DB time | Bulk, cron, list с пагинацией |
| L3 Statements | `pg_stat_statements` до/после | Есть доступ к stg и согласие |
| L4 Load | Параллельные клиенты / k6 | Только по явному запросу |

## L1 — план (обязательный рецепт в Hypothesis)

1. Получить SQL+args из squirrel (`ToSql` / лог теста).
2. Подготовить данные: кардинальность как в сценарии (не 0 и не 1, если бой — 10k+).
3. Warm: один прогревочный прогон; затем измерительный.
4. Сохранить текст плана в артефакт ревью/тикета.

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT id, promo_id FROM promo_item
WHERE promo_id = $1 AND deleted_at IS NULL
ORDER BY id
LIMIT 100;
```

Критерии «плохо» (эвристики, не догма):

- `Execution Time` ≫ SLA ручки (например > 100–300ms на простой list при наличии индекса)
- `shared read` огромный при узком фильтре
- estimate/actual расхождение на порядки
- Nested Loop с millions of rows

## L2 — объём и форма доступа

Матрица минимальных объёмов для ревью/ручной проверки:

| Сценарий | Минимальный N | Ось |
| --- | --- | --- |
| List by parent id | 1k–10k child rows | фильтр + order + limit |
| Cursor pagination | page на глубине ≫ limit | стабильность времени 1-й vs N-й страницы |
| `IN (ids)` | 1, 100, 1000, 5000 ids | деградация plan |
| Bulk insert/cleanup | 1k / 10k / 100k | время × батч, lock duration |
| Cron delete old | объём «хвоста» как stg | батч vs один DELETE |

Зафиксировать: **cold/warm**, **N**, **p50/p95** (хотя бы 5 прогонов), текст плана.

В Go e2e не обязателен `Benchmark*` для SQL — чаще отдельный скрипт/`psql`/одноразовый тест с таймером. Если добавляют benchmark:

```go
func BenchmarkListByPromo(b *testing.B) {
    // setup once; b.ResetTimer(); report ns/op + rows
}
```

## L3 — pg_stat_statements

```sql
SELECT queryid, calls, mean_exec_time, total_exec_time, rows,
       shared_blks_read, shared_blks_hit
FROM pg_stat_statements
WHERE query ILIKE '%promo_item%'
ORDER BY mean_exec_time DESC
LIMIT 20;
```

На ревью: есть ли до/после по `queryid` или нормализованному тексту? Если автор «оптимизировал» без метрики — Major/Informational: нет доказательства.

Сброс статистики (`pg_stat_statements_reset`) — только с разрешения, shared stg.

## L4 — нагрузка (редко)

Параллельность упирается в пул приложения и PgBouncer. Для e2e-репо:

- не разгонять MaxConns локально «чтобы быстрее» без понимания лимитов shared;
- ловить `53300` / `query_wait_timeout` как сигнал перегруза, не как «нужен retry forever».

## Что требовать от автора MR (SQL hot path)

Чеклист в комментарии ревью:

- [ ] Текст SQL (скомпилированный) приложен или воспроизводим из DAO
- [ ] `EXPLAIN (ANALYZE, BUFFERS)` на реалистичном N (или явное «БД недоступна» + L0)
- [ ] Ожидаемый результат по latency/rows (не «стало лучше» без цифр)
- [ ] Для cron/Vertica — timeout suite и оценка объёма батча
- [ ] Rollback/strategy для DML ANALYZE на shared

## Связь с e2e-тестами

E2E **не заменяют** perf: они проверяют корректность. На ревью отличать:

| Проверка e2e | Не покрывает |
| --- | --- |
| Assert содержимого list | Время на 100k rows |
| Один promo с десятками sku | Prod-акция с миллионом |
| Успешный cron на toy cleanup | Длительность и bloat на полном хвосте |

Если меняется SQL list/cron — finding **Informational/Major**: «нет объёмного сценария; добавить L1/L2 или ручной чеклист в MR».

## Безопасность измерений

- Не `VACUUM FULL` / тяжёлый maintenance на shared
- Не оставлять временные огромные таблицы
- Cleanup тестовых данных через принятые DAO/`MustExecCleanup`
- Секреты/DSN не светить в отчёте ревью
