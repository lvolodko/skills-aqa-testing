# qaravai и Postgres: справочник (по eams-promo-service-e2e)

Навигация по коду: `internal/connection/` (плагин, сервисы, клиенты), `suites/init.go` (общий PG-пул), `internal/db/` (DAO), `internal/steps/` (шаги и ассерты), `internal/constants/`.

## Плагин и сервисы (`internal/connection/plugin.go`, `config.go`)

Конфигурация делается один раз в `init()` через `testo.Options(...)`:

```go
testo.Options(
    allure.WithTags("testo", "qaravai"),
    qaravai.WithVirtualService(ServiceEamsPromoServiceE2e), // виртуальный сервис-клиент: s2s|eams-promo-service-e2e
    qaravai.WithConfigs(configs()...),                       // K8S yaml + Vault (+ secret_for_tests вне downstream)
    qaravai.WithRequestTimeout(30*time.Second),              // медленные ручки на stg
    qaravai.WithMesh(buildMesh()),                           // x-o3-meshversion на фича-ветку
    qaravai.WithServiceConfig(Service, qaravai.ServiceConfig{
        S2SAuth:      qaravai.S2SAuthConfig{GRPC: qaravai.AuthStrategySign, HTTP: qaravai.AuthStrategySign},
        PostgresAuth: qaravai.ResourceAuth{User: ...}, // postgres без полного S2S-контура
    }),
)
```

Ключевые опции:

| Опция | Назначение |
|---|---|
| `WithVirtualService(s)` | тесты ходят от имени виртуального сервиса (клиент `s2s\|<имя>`), не своего |
| `WithServiceConfig(s, cfg)` | auth/Postgres для конкретного сервиса |
| `WithConfigs(cfg...)` | источники секретов: `qaravaiconfig.K8S{}.Load()` (values_*.yaml), `qaravaiconfig.Vault{}.Load()` |
| `WithMesh(mesh)` | заголовок `x-o3-meshversion`; `qaravai.TargetedRoute.Cov()` — версия фича-ветки с покрытием; в downstream `qaravai.Downstream()` |
| `WithSecretKeys(keys)` | переопределить ключи секретов (по умолчанию `s2s-client-secret`, ...) |
| `WithRequestTimeout(d)` | таймаут gRPC-запросов |

Ловушка `WithMesh`: пустой `qaravai.Mesh{}` затирает `OVERRIDE_MESHVERSION` из пайплайна, и тесты молча уходят на дефолтный релиз. Передавай mesh только с непустыми маршрутами.

`T` (`internal/connection/plugin.go`): `connection.T` — `T{*testo.T; *Plugin}`, а `Plugin{*testo.T; *qaravai.PluginQaravai}`; методы qaravai (`t.GRPC`, `t.Postgres`, …) и обёртки плагина (`PromoClient()` …) доступны через встроенный `*Plugin`.

## Клиенты `t.*` — интерфейс `qaravai.CommonT`

| Вызов | Возвращает | Пример |
|---|---|---|
| `t.GRPC(Service)` | `*grpc.ClientConn` | оборачивается в сгенерированный клиент, см. `PromoClient()` |
| `t.HTTP(Service.WithHeader(h))` | `*qaravai.HTTPClient` | `.Get().Path("/p").Do(t)`, `.Post().JSON(b).Path("/p").Do(t)`, `.File("~/assets/x")` |
| `t.Postgres(Service.Database("db"))` | `*qaravai.PostgresClient` | `pg.Row/Rows/Exec(t, sql, args...)` |
| `t.Redis(Service)` | `*qaravai.RedisClient` | `Get/MGet/Delete/Keys/Probe/Do` (метода `Put` нет; запись — только через `Do`) |
| `t.S3(bucket)` | `*qaravai.S3Client` | `Upload/Download/Probe` |
| `t.DataBusPublisher(schema)` / `t.DataBusSubscriber(schema, group)` | ... | `pub.Publish`, `sub.WaitFor/Collect` |
| `t.Secret("key")` | `Secret` | `t.Secret("pg_dbname").String()` |

Контекст для всех вызовов — `t.Context()`. С `context.Background()` gRPC-шаг всё равно попадёт в отчёт, но под узлом того `t`, который создал клиент, а не текущего теста/шага, и без дедлайна и отмены теста (qaravai `grpc.go:190-195`).

### gRPC-клиенты (обёртки в `internal/connection/grpc.go`)

```go
func (p *Plugin) PromoClient() promo_pricing.EamsPromoPricingServiceClient {
    p.Helper()
    return promo_pricing.NewEamsPromoPricingServiceClient(p.GRPC(ServiceEamsPromoService))
}
```

Использование — интерфейс уже задан плагином; новые методы только переиспользуют клиент. HTTP-клиент с claims — `internal/connection/http.go`:

```go
func WithClaims(t T, roles ...string) *qaravai.HTTPClient {
    header := qaravai.Header{}
    header.Set("x-claims-username", constants.AutotestClaimsUsername)
    if len(roles) > 0 { header.Set("x-claims-client-roles", strings.Join(roles, ",")) }
    return t.HTTP(ServiceEamsPromoService.WithHeader(header))
}
```

## Postgres и DAO

### Подключение (один раз, `suites/init.go`)

`InitDR(t)` лениво (через `sync.Once`) поднимает общий пул через Warden и регистрирует cleanup-пул:

```go
func InitDR(t connection.T) *DefaultRunners {
    drOnce.Do(func() {
        dbName := t.Secret("pg_dbname").String()
        if dbName == "" { dbName = connection.PostgresDatabase }
        pg := t.Postgres(
            connection.ServiceEamsPromoService.Database(dbName),
            qaravai.WithPostgresOnConfig(connection.LimitPostgresPool), // MaxConns пула (internal/connection/postgres_pool.go)
        )
        db.SetCleanupPool(pg.Pool()) // raw pgx-пул для MustExecCleanup (без Allure-шагов)
        dr = &DefaultRunners{pg: pg}
        // в репо здесь ещё db.RemoveStaleAutotestEntries(...) — массовая очистка, не копировать (см. ниже)
    })
    if drErr != nil {
        // пул не поднялся в первом suite — остальные suite пропускаются, а не падают повторно
        t.Skipf("postgres runner is not initialized: %v", drErr)
    }
    return dr
}
```

- `db.RemoveStaleAutotestEntries` в `InitDR` eams (`internal/db/stale_cleanup.go`) удаляет чужие хвосты по `created_by LIKE …` старше порога — это массовая очистка (§3 `api-test-architecture`): так не делать и не копировать; существующее — назвать в отчёте.
- Warden-ресурс / dbname: `eams-promo-service-v17` (`connection.PostgresDatabase`). Старый `eams-promo-service.pg` пустой — не использовать.
- `DefaultRunners` — фабрики DAO: `NewPromo`, `NewPromoItem`, `NewNDS`, `NewBigPromoItem`, `NewForecast`, `NewPromoMechanic`, `NewSKUCategory`, `NewPriceListValidationNote`, `NewPromoItemImport`, `NewImport`, `NewSKUVolumeByCluster`, `NewPromoKPI`, `NewPromoKPIExclusion`, плюс `Postgres()` для произвольных запросов; каждая принимает `t qaravai.CommonT` и внутренний `pg`. Список меняется — сверяй с `suites/init.go`.

### Как устроен DAO-запрос (`internal/db/promo/promo.go`)

1. squirrel-билдер через `daolib.PgQb()` + функциональные опции `option.Select`/`option.Delete` (`internal/db/option/`).
2. `db.MustToSQL(t, qb)` → SQL + args.
3. `q.pg.Rows(t, sql, args...)` → `for row := range rows.Each() { scanPromo(row) }`; `pg.Row` для одной строки; `pg.Exec` для insert/update/delete.
4. Scan колонок хелперами `internal/db/pgexec.go`: `row.Value("col").Int64()/String()/Bool()`, nullable — `db.NullInt64(v)`, `db.NullString(v)`, `db.TimeValue(v)`, `db.StringSlice(v)`.

```go
func (q *promoQuery) Get(options ...option.Select) Promo {
    qb := daolib.PgQb().Select("*").From(db.PromoTableName).Limit(1)
    for _, o := range options { qb = o(qb) }
    sqlStr, args := db.MustToSQL(q.t, qb)
    rows := q.pg.Rows(q.t, sqlStr, args...)
    if rows.Len() == 0 { q.t.Fatalf("promo.Get: no rows matched") }
    for row := range rows.Each() { return scanPromo(row) }
    q.t.Fatalf("promo.Get: no rows matched")
    return Promo{}
}
```

Опции (`internal/db/option/list.go`): `SelectInclude.ExcludeDeleted()`, `.OnlyDeleted()`, `.ByID(ids...)`, `.ByPromoIDs(ids...)`, `.Limit(n)`, `.Offset(n)`, `.OnlyWithParent()`, `.OnlyWithSubject()`, `.ByNameLike(name)`, `.ByLogin(login)`, `.OrderByIDDesc()`, `.OrderByUpdatedAtDesc()`. Удаление — `DeleteOpt.ByIDs`, `.ByCreatedBy`, `.ByPromoIDs`.

### Оформление DAO

- Имена таблиц — константы `*TableName` в `internal/db/tables.go`. Отдельный `dbconst.go` не заводить.
- Конструктор пакета и фабрика `DefaultRunners` называются `New<Entity>` (`NewOffer`, не `New`).
- Чтение — `Get(options ...option.Select)` и `List(options ...option.Select)`. Фильтр передаётся опцией: `option.SelectInclude.ByID(id)`, `ByCreatedBy(login)`, `ByPromoIDs(ids...)`. Отдельные методы `Get(id)` и `ListByIDs` не добавлять. Другая проекция (только id категорий) может остаться своим методом и внутри применять ту же опцию.
- Пример сборки:

```go
qb := daolib.PgQb().Select("*").From(db.PromoTableName)
for _, o := range []option.Select{
    option.SelectInclude.ByID(id),
    option.SelectInclude.Limit(1),
} {
    qb = o(qb)
}

del := option.DeleteOpt.ByCreatedBy(login)(daolib.PgQb().Delete(db.OfferTableName))
db.MustExecCleanup(t, del)
```

- Имена колонок, которые встречаются в пакете больше одного раза, — неэкспортируемые `col*` рядом с опцией (`internal/db/option`). В `squirrel.Eq` не писать строковый литерал колонки. `db.QB`, `CollectRows` и теги `` `db:` `` из fmcg не канон: билдер — `daolib.PgQb()`.
- Пустой набор id (`ByID()` без аргументов) не снимает фильтр. Ранний выход до запроса или `WHERE col IS NULL`. Возврат билдера как есть читает всю таблицу.
- `Get`, который обязан найти строку, при пустом результате делает `Fatalf` (пример выше). Если тест проверяет отсутствие записи, `Get` возвращает `(T, bool)` и не падает.
- Вторая таблица-связка (например `offer_promo` у заявки) дочитывается внутри `List`. Отдельной опцией её не заворачивать.
- Запись в таблицу живёт в пакете этой таблицы (`internal/db/<entity>`), не функцией в корне `internal/db`.

**Не выдумывай колонки.** Если тесту нужен фильтр/поле, которого нет в datastruct DAO — сначала сверь реальную схему таблицы по миграциям сервиса и DAO в репо (или существующим read-кейсам), а не правь структуру по догадке. Если этого мало — агент готовит запрос к `information_schema.columns`, а выполняет его на STG пользователь. Большинство таблиц уже покрыто готовым DAO (`internal/db/*/`), и новый метод обычно добавляется в **тестах**, не в DAO или proto.

### Генерация и вставка

DAO имеет `GenerateX(opts ...Option)` (рандомные данные через faker/gofakeit, уникальные имена через `time.Now().UnixNano()`) и функциональные опции генерации, например `promo.WithTestName(name)`, `promo.WithoutParent()`, `promo.WithDates(from, to)`, `promo.WithSign(sign)`, `promo.WithStatusID(id)`. Вставка — `Create([]Promo{...})` (INSERT ... RETURNING *) или `CreateOnce(items, t)` (та же вставка + авто-`t.Cleanup`).

## Cleanup

| Способ | Когда | Как работает |
|---|---|---|
| `CreateOnce(items, t)` | данные нужны только в одном тесте, включая Parallel | вставка + `t.Cleanup` → `db.MustExecCleanup` (raw pgx, без allure.Step) |
| `t.Cleanup(func(){ db.MustExecCleanup(t, qb) })` | ручная чистка по нескольким таблицам | удаление после теста и всех его сабтестов |
| `db.CleanupPromos(t, ids...)` | промо/тематики, созданные через HTTP | сначала `promo_category`, потом `promo` |
| `defer cleanup.X(t, q)` | только если в репо нет raw-пула для cleanup и тест без `t.Parallel()` (S9 общих правил); в `eams-promo-service-e2e` raw-пул есть — `defer` не использовать | при выходе из текущей функции |

Запреты:
- никакого `pg.Exec` (через qaravai) / `DAO.List` / `DAO.Get` / `DAO.Delete` / `allure.Step` / `testo.Run` внутри `t.Cleanup` — паника `t.Run called during t.Cleanup`. `WHERE` собирает `option.Delete`, выполняет `db.MustExecCleanup`.
- cleanup-регистрация только на внешний `t` теста, не на `t` из `allure.Step`-обёртки (иначе данные удалят до вызова ручки).
- `t.Cleanup` в `BeforeAll`/parent-suite при `Parallel`-детях — гонка.

`internal/cleanup/` — пакет с готовыми короткими функциями удаления. `cleanup.NotificationSettings(t, q)` удаляет по общему `constants.AutotestClaimsUsername` — это массовая очистка (§3 общих правил), новый код так не пишет: удалять только свои сущности по ID или уникальному логину.

## Шаги, ассерты, ожидание (`internal/steps/`)

- `allure.Step(t, "название", func(t T){...})` — шаг отчёта; `t.Title("...")`/`t.Titlef` — заголовок теста; `t.Parallel()` — запуск параллельно.
- Ассерты: `t.Require().Equal/Len/NoError/Error/NotEmpty/Zero/Contains/True/False`, нефатальные — `t.Assert().*`.
- Готовые ассерты: `steps.AssertIsResponseSuccessful(t, resp, err)`, `steps.AssertIsResponseEqualExpected(t, exp, act)`, `steps.AssertAPIDateEqual`, `steps.SortedStrings`, `steps.ParseAPIDate` (даты в HTTP приходят строками RFC3339/`...Z`).
- Ожидание данных/распространения: `qaravai.Eventually` с явными попытками и интервалом (пример — `internal/steps/kpi_visibility.go`), в колбэке вернуть `false`, а не `t.Require`. `utils.Wait` — устаревший, в новом коде не использовать; готовые `steps.*Until` (`steps.ListPromosUntil`, `steps.ListPromosUntilMatch`) — устаревшие обёртки над `utils.Wait`, в новом коде — `qaravai.Eventually`. В комментариях и коде — без poll/поллинг/fixture.

## Типовые ошибки окружения

| Симптом | Причина |
|---|---|
| `empty s2s client secret` / `Invalid client secret` | секрет не задан в `values_local.yaml`/Vault или не от клиента `s2s\|eams-promo-service-e2e` |
| `Authentication failed` | пустой/неверный `db_password` (placeholder не работает) |
| `warden resolution timeout` | нет VPN / ACL «k8s pods» |
| `DeadlineExceeded` | ручка медленная; `WithRequestTimeout(30*time.Second)` |
| `SQLSTATE 53300` | перегрузка общего PgBouncer: пул без лимитов (дефолт 10/10). Лимиты задаёт `internal/connection/postgres_pool.go` (`MinConns=0`, `MaxConns=2`, `MaxConnIdleTime=30s`); транзиентные `53300`/`DeadlineExceeded` — ретраить |
| `prepared statement ... does not exist` (26000) | нужен `pgx.QueryExecModeSimpleProtocol`, см. faq qaravai |

Подробный FAQ qaravai — в файлах `.vscode/example_pipeline/.testo_docs/QAravai_docs/` (faq.md, how-to.md, options.md) и в `$(go env GOMODCACHE)/gitlab.ozon.ru/qatools/tools/qaravai@*/docs/`.
