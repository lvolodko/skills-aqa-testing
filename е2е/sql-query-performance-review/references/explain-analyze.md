# EXPLAIN / EXPLAIN ANALYZE — как читать на ревью

## Команды

```sql
-- только план (безопасно, без исполнения)
EXPLAIN (FORMAT TEXT) <sql>;

-- план + реальное время/строки (исполняет запрос!)
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) <sql>;

-- JSON для инструментов
EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON) <sql>;
```

Для `UPDATE`/`DELETE` на shared stg: сначала `EXPLAIN` без `ANALYZE`, либо транзакция + `ROLLBACK` после `ANALYZE`. Не гонять разрушающий ANALYZE на проде без согласования.

PostgreSQL: плейсхолдеры `$1`, `$2`. Подставлять **типичные** значения (селективность как в бою).

## Что смотреть в первую очередь

| Сигнал | Значение | Типичный вывод |
| --- | --- | --- |
| `Seq Scan` на большой таблице + фильтр | Нет подходящего индекса или предикат не sargable | Suggestion индекса / переписать WHERE |
| `rows=` estimate ≪≫ actual | Устаревшая статистика или плохая оценка | `ANALYZE table`; пересмотр JOIN order |
| `Nested Loop` × huge inner rows | Взрыв комбинаций | Hash/Merge Join, индекс на inner, уменьшить кардинальность |
| `Hash Join` + `Batches` / disk | Не хватило `work_mem`, spill на диск | Уменьшить ширину строки / batch; не крутить work_mem вслепую |
| `Sort` + `Disk` | Сортировка не влезла в память | Индекс под ORDER BY; меньше колонок |
| `Buffers: shared read` высокое | Много чтения с диска | Индекс, меньше SELECT-список, кеш/partition |
| `Buffers: shared hit` ≫ read | Данные в кеше — хорошо для повторов; cold start может быть хуже | Указать cold vs warm в отчёте |
| `Parallel Seq Scan` | Параллель маскирует отсутствие индекса | На нагрузке с лимитом воркеров может деградировать |
| `Limit` + ранний стоп | Хорошо, если index-only / ordered scan | ОК |
| `Offset` большой | Скан+отброс строк | Cursor pagination |

## Каркас чтения плана (снизу вверх / от листьев)

1. **Access method** листа: Index Scan / Index Only / Bitmap / Seq.
2. **Filter vs Index Cond**: `Filter:` после чтения = отсев без индекса; `Index Cond:` использует индекс.
3. **Join**: какой тип, какая сторона «большая».
4. **Aggregates / Sort / Window**.
5. Сравнить `actual time` родителя vs детей — где основной cost.

## Формулировка finding

```text
Evidence: Seq Scan on promo_item (cost=... rows=1.2M) ; Filter: (promo_id = $1);
  Buffers: shared read=84000
Fix: индекс (promo_id) или (promo_id, id) под List-by-promo; перепроверить EXPLAIN
Measure: EXPLAIN (ANALYZE, BUFFERS) с promo_id типичной акции (~N items)
```

## Индексы — только suggestion

Перед suggestion проверить источники (по приоритету):

1. `pg_indexes` / `\d table` на целевой БД
2. Миграции репозитория **сервиса** (не выдумывать из e2e)
3. Уже существующие DAO-запросы с тем же предикатом

```sql
SELECT indexname, indexdef FROM pg_indexes WHERE tablename = 'promo_item';

SELECT * FROM pg_stat_user_indexes WHERE relname = 'promo_item';
```

Partial / composite: порядок колонок = equality → range → ORDER BY. Не предлагать индекс «на все колонки WHERE».

## EXPLAIN vs «медленно в тесте»

E2E часто упирается в **сеть/S2S/pool (MaxConns=2)**, не в CPU плана. В finding разделять:

- **DB time** (из ANALYZE `Execution Time`)
- **Client wait** (pool, warden, gRPC)

Иначе ложный Major на «оптимизацию SQL», когда узкое место — пул.
