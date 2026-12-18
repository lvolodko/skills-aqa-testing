# Различия между проектами команды

Инварианты фреймворка (testo + qaravai) во всех e2e-репозиториях одни — их задаёт `api-test-architecture`. Имена и механизмы — нет: в каждом репо проверяй фактический вариант по §1 скилла и не переноси привычки из соседнего репо наугад.

## Варианты по проектам

| Понятие | Варианты |
|---|---|
| Имя пакета подключения | `internal/connection` (promo/product/fmcg) или `testcommon` (fresh) |
| Postgres executor | `qaravai.PostgresClient` (`t.Postgres`, большинство) **или** `go-db/v3` + `database-pg/v2` balancer с `o3://` DSN (fresh) — смотреть `suites/init.go` |
| SQL builder | `daolib.PgQb()` + squirrel-опции **или** `squirrel` с `PlaceholderFormat(Dollar)` (fmcg) |
| Внешние сервисы | живые вызовы через S2S **или** замоканы `mock-interceptor` (fresh) — тогда S2S может отсутствовать |
| Передача DAO в под-suite | через конструктор `NewSuite(dr)` **или** `InitDR(t)` в каждом `BeforeAll` (idempotent) |
| Структура корней | плоский список корней (fresh) или группировка через `RunSubSuite` (promo/product/fmcg) |
| Параллелизм | `t.Parallel()` на корне/кейсах; fmcg осознанно без `Parallel` (общие справочные таблицы) |
| Очистка | `CreateOnce`/`t.Cleanup` (promo) или `internal/cleanup` + `AfterAll` по `login` (fmcg/fresh) |
| Документация репо | `AGENTS.md` + `README.md` (product/fresh), `README.md` (fmcg), `CLAUDE.md` (promo) |

## Как пользоваться

1. При разведке репо (§1 скилла) пройди эту таблицу сверху вниз и выпиши, какой вариант в целевом репо.
2. Образцы кода бери только из репозитория, с которым работаешь: соседний репо может решать ту же задачу другим механизмом из таблицы.
3. Типовые ошибки окружения — единая таблица в `creating-qaravai-testo-tests/references/qaravai-and-db.md` (не дублируется здесь).
