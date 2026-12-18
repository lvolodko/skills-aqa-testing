# SQL antipatterns — чеклист ревьюера

Каждый пункт: *что это* → *почему больно* → *что предложить*. Привязка к коду обязательна.

## 1. N+1 round-trips

```go
// BAD
for _, id := range ids {
    item := dao.Get(t, option.ByID(id))
}
// GOOD
items := dao.List(t, option.ByIDs(ids))
```

Severity: **Critical/Major** на hot path; Minor если ids всегда ≤ 2.

## 2. SELECT *

Тянет TOAST/широкие jsonb, ломает scan при эволюции схемы, мешает Index Only Scan.

```go
// BAD
qb.Select("*").From(table)
// GOOD
qb.Select("id", "promo_id", "status").From(table)
```

## 3. Глубокий OFFSET

```sql
-- BAD: стоимость растёт с page * limit
SELECT ... ORDER BY id LIMIT 50 OFFSET 100000;
-- GOOD
SELECT ... WHERE id > $1 ORDER BY id LIMIT 50;
```

В e2e смотреть `list_*_by_last_id` / курсорные ручки.

## 4. Не-sargable предикаты

```sql
WHERE lower(sku) = lower($1)     -- функция на колонке
WHERE created_at::date = $1      -- каст на колонке
WHERE name LIKE '%' || $1 || '%' -- ведущий wildcard
WHERE coalesce(status, 0) = 1    -- часто убивает индекс
```

Предложить: expression index (если оправдано), нормализовать данные, `LIKE 'prefix%'`, хранить date-колонку.

## 5. OR / NOT IN / <> убивают индекс

Большой `OR` по разным колонкам → Seq Scan. `NOT IN (subquery с NULL)` — логические ловушки + медленно. Предложить `UNION ALL` веток, `NOT EXISTS`, anti-join.

## 6. COUNT(*) для existence

```sql
-- BAD
SELECT count(*) ... HAVING count(*) > 0
-- GOOD
SELECT EXISTS (SELECT 1 FROM ... WHERE ... LIMIT 1)
```

## 7. Row-by-row DML

Цикл `INSERT`/`UPDATE` по одной строке. Batch `INSERT … VALUES (...), (...)` / pgx `CopyFrom` / чанки 100–1000.

## 8. Гигантский IN / гигантский batch

`IN` на десятки тысяч id → тяжёлый plan, огромный parse. Chunk по 500–1000 или temporary table / `unnest($1::bigint[])`.

## 9. JOIN без условия / декартов

Отсутствие `ON`/`USING` или ошибка в squirrel → взрыв строк. На ревью сверять число Join с бизнес-связью.

## 10. Сортировка без лимита смысла

`ORDER BY random()` / сортировка миллиона строк чтобы взять TOP 10 без индекса. Index + Limit early stop.

## 11. Повторный тяжёлый подзапрос

Коррелированный subquery на каждую строку. Развернуть в JOIN / Window / CTE **только если** план лучше (CTE в PG бывают optimization fence — проверить ANALYZE).

## 12. DELETE/UPDATE «всего хвоста» одним махом

Кроны чистки: один DELETE миллионов строк → long tx, bloat, lock. Батчи `DELETE … WHERE ctid IN (SELECT … LIMIT n)` или по диапазону id + пауза; индекс по предикату cleanup.

## 13. Двойной Round-trip из лени

`List` ids → потом `Get` деталей в цикле; или Count + полный Select без нужды. Один запрос или чёткие projection.

## 14. Pool amplification (e2e/qaravai)

Тяжёлый SQL × параллельные сюиты × `MaxConns=2` → `SQLSTATE 53300`. На ревью: сократить запрос / не держать conn в долгом step / не плодить лишние Postgres-клиенты.

## 15. Cleanup через qaravai Rows

Не perf, но **Critical**: `pg.Rows`/`DAO.List` в `t.Cleanup` → паника. Только `MustExecCleanup`.

## 16. SELECT FOR UPDATE без нужды / длинный lock

Блокировки на широком диапазоне. Узкий ключ, короткая транзакция.

## Что не флагить без нужды

- `SELECT *` в одноразовом debug/Count-хелпере на крошечной таблице справочника
- Лишний индекс suggestion без Seq Scan / без объёма
- Микро-разница Index Scan vs Bitmap на десятках строк
