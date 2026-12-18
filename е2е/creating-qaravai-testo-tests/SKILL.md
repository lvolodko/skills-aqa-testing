---
name: creating-qaravai-testo-tests
description: Use when creating or extending E2E autotests (написание автотестов) in a Go repo that uses the testo framework and the qaravai plugin (gitlab.ozon.ru/qatools/tools/qaravai) — new handler or async suites, adding test cases, gRPC/HTTP/Postgres-driven checks, parametrized case matrices, Allure formatting (Title, Description, Story, Steps; Epic and Feature are not used), or migrating allure-go tests to testo. Trigger words: e2e, автотест, ручка, тест на gRPC/HTTP, Suite, TableTest, fixture in Postgres, allure, allure.Step, Story, Title, Description.
---

# Создание E2E-автотестов на testo + qaravai

## Overview

E2E-тесты сервисов Ozon пишутся на Go поверх **testo** (`github.com/ozontech/testo` + `testo-allure`) и **qaravai** (`gitlab.ozon.ru/qatools/tools/qaravai`). testo — каркас suite-иерархии и Allure-отчёта; qaravai — плагин с клиентами ко всей платформе: gRPC, HTTP, Postgres, Redis, S3, DataBus, S2S/SSO/S2I auth, mesh. Каждый вызов клиента автоматически пишется шагом в Allure.

Каркас тестового проекта обычно уже настроен (`internal/connection/plugin.go`, `suites/init.go`, `tests/all_test.go`) — **новый код добавляется внутрь**: новый sub-suite в `suites/`, DAO в `internal/db/`, шаги в `internal/steps/`. Ключевые правила:

- Один suite = один метод/модуль хендлера. Иерархия: `TestXxxSuite` → parent suite → `testo.RunSubSuite` → методы вложенного suite.
- gRPC-клиенты — поле Suite, создаются **один раз в `BeforeAll`**: каждый `t.GRPC()` — новый dial через Warden, отражённый в отчёте.
- Каждый тест открывается `t.Title` → `t.Description` → `t.Story` (S5 общих правил); `t.Epic`/`t.Feature` не используем.
- Матрицы кейсов оформляются **только** через TableTest-контракт testo (`CasesFoo` ↔ `TestFoo` ↔ параметр `Foo`).
- Соединения — только через qaravai `t.*` (в репо на qaravai-плагине); исключение — репо на balancer-схеме (`go-db/v3` + `database-pg/v2`), см. `api-test-architecture/references/project-differences.md`. allure-go provider не использовать.
- Фикстуры БД — через DAO (`internal/db/*`) + `CreateOnce`/`t.Cleanup` **на внешний `t` теста**.

## When to Use

- Добавить новый кейс или поправить существующий тест в repo с testo+qaravai.
- Создать новый suite под метод хендлера (новая папка `suites/handlers/<method>/`).
- Написать тест, которому нужны данные в Postgres, вызов gRPC или HTTP с claims-заголовками.
- Понять, как здесь устроен запуск/фильтрация/очистка, или найти готовый шаблон.

Не использовать, если проект не использует testo+qaravai (другой фреймворк).

## Core Pattern (канонический каркас)

Точка входа (уже есть, не дублировать):

```go
// tests/all_test.go
func TestHandlersSuite(t *testing.T) {
    t.Parallel()
    testo.RunSuite(t, new(handlers.Suite))
}
```

Parent suite регистрирует sub-suite по одному методу:

```go
// suites/handlers/handlers_suite.go
type Suite struct {
	testo.Suite[T]
	Dr *suites.DefaultRunners // пул из InitDR, доступен sub-suite'ам
}
func (s *Suite) String() string { return "Handlers" } // имя в Allure
func (s *Suite) BeforeAll(t T)  { s.Dr = suites.InitDR(t) }

func (s *Suite) TestListNDSRates(t T) { testo.RunSubSuite(t, &list_nds_rates.Suite{}) }
```

Sub-suite: `T = suites.T`, `String()` задаёт имя, `BeforeAll` поднимает shared PG-пул, создаёт gRPC-клиенты (один раз на suite) и готовит фикстуры/кейсы, `AfterAll` — разовая очистка:

```go
// suites/handlers/list_nds_rates/suite.go
package list_nds_rates

import (
    "github.com/ozontech/testo"
    promo_pricing "gitlab.ozon.ru/.../promo_pricing"
    "gitlab.ozon.ru/express/supply-chain/ams/eams-promo-service-e2e/suites"
)

type T = suites.T

type Suite struct {
    testo.Suite[T]
    Dr *suites.DefaultRunners

    // Клиенты — один раз в BeforeAll: каждый вызов t.GRPC — новый dial
    // через Warden, отражённый в отчёте. grpc.ClientConn потокобезопасен.
    promoClient promo_pricing.PromoPricingServiceClient
}

func (s *Suite) String() string { return "ListNDSRates" }

func (s *Suite) BeforeAll(t T) {
    s.Dr = suites.InitDR(t)
    s.promoClient = t.PromoClient()
}
```

Один тест (метаданные по S5, шаги по S6 общих правил; ассерты — `t.Require()`):

```go
func (s *Suite) TestListNDSRates(t T) {
    t.Title("Справочник ставок НДС не пустой")
    t.Description("Ожидаемый результат: ответ успешный, список ставок не пустой.\n\n" +
        "Шаги:\n" +
        "1. Вызвать ListNDSRates без параметров.\n" +
        "2. Проверить ответ.")
    t.Story("ListNDSRates: справочник")
    t.Parallel()

    var (
        resp    *promo_pricing.ListNDSRatesResponse
        callErr error
    )

    allure.Step(t, "Вызов ListNDSRates", func(t T) {
        resp, callErr = s.promoClient.ListNDSRates(t.Context(), &promo_pricing.ListNDSRatesRequest{})
    })

    allure.Step(t, "Проверка ответа", func(t T) {
        steps.AssertIsResponseSuccessful(t, resp, callErr)
        t.Require().NotEmpty(resp.GetItems(), "список ставок")
    })
}
```

Реальные тесты репо написаны до общих правил и местами от них отличаются — при расхождении действуют общие правила (`api-test-architecture`).

## Анатомия автотеста (структура одного теста)

Каждый тест — это последовательность фаз. Оформляй их как шаги `allure.Step` (каждый шаг попадает в отчёт Allure):

1. **Подготовка данных** — `allure.Step(t, "Подготовка данных", func(t T){...})`. Фикстуры через DAO (`s.Dr.NewXXX(t).CreateOnce(items, outerT)`) с `t.Cleanup` на **внешний `t`** теста (не на `t` из шага). Если общие данные уже созданы в `BeforeAll` — этот шаг не нужен (пример: `PromoEntryForNameTests` в `list_promos`). Вызывать `CreateOnce(items, outerT)` внутри этого шага или до него — решает пользователь (S6 общих правил): агент пишет как в ближайшем образце и выносит вопрос замечанием `RV-N` на остановку 2.
2. **Вызов ручки** — gRPC `s.promoClient.Method(t.Context(), req)` (клиент — поле Suite из `BeforeAll`) либо HTTP `connection.WithClaims(t, roles...).Post().JSON(...).Path(...).Do(t)`. Обязательно `t.Context()` — иначе вызов не попадёт в отчёт.
3. **Проверка ответа** — `steps.AssertIsResponseSuccessful(t, resp, err)` + `t.Require().Equal/Len/NotEmpty/...` по полям ответа; gRPC-ошибки — `status.FromError(err)` + `codes.*` (S10 общих правил).
4. **Проверка в БД** (если тест про данные) — `s.Dr.NewXXX(t).Get/List(...)`, сверка значений и количества записей с ответом/ожиданием. Пример сверки (не образец suite): `TestListNDSRates` в `eams-promo-service-e2e` — сравнение `dbNdsMap` и `respMap` (что в БД, то и в ответе).
5. **Очистка данных** — не вручную в конце: регистрируется заранее на шаге 1 (`CreateOnce`/`t.Cleanup`) или в `AfterAll`/`CleanupPromos`; `defer` — только если в репо нет raw-пула для cleanup и тест без `t.Parallel()` (S9). Выполняется автоматически после теста и всех его сабтестов.

Если данных готовить не нужно (они в `BeforeAll`), шага «Подготовка данных» нет. Вызов и проверка — всегда разные шаги (S6).

После получения ответа идёт **этап проверки** — тот, который проверяет кейс: ответ ручки (контракт/статус/поля) и/или состояние в БД. Каждый шаг тест-кейса оборачивать в `allure.Step` и не смешивать с вызовом: без шага ассерты не видны в отчёте, а упавший ассерт без шага не показывает, на какой фазе упал тест.

## Оформление Allure (Title / Description / Story)

Порядок в начале теста: `t.Title`/`t.Titlef` → `t.Description` → `t.Story`
→ `t.Parallel()`. **Description и Story обязательны в каждом тесте**; Story всегда
начинается с ручки/метода. `t.Epic`/`t.Feature` не используем.

- **Story** — группа кейсов, формат `<Метод>: <группа>`
  (`ListImports: пагинация`, `UpdatePromoItemByCommerceV2: обязательные цены`);
  для импортов — `AsyncImport: regular_promo: цены` (до 3 сегментов через `:`,
  разделитель `/` не использовать).
- Story ставится после `Title`/`Description` и до `t.Parallel()` на внешнем `t`
  (в т.ч. в `runTableTest*`), не внутри `switch`/`allure.Step`.
- Если Story нужна 2+ тестам пакета — вынести в `const <область>Story = "..."`
  и переиспользовать. Форма — как `coefficientStory`, `approvalStory`, `syncStory` в репо, но
  сами строки этих констант правилам не соответствуют (`/` вместо `:`, у `syncStory` нет метода) —
  строку брать по формату ниже; константа — в `suite.go` (S5).
- Story не дублирует Title дословно; без номеров кейсов (`Case24`), без точки
  в конце; латиница — только доменные идентификаторы (`EDLP`, `promo_kpi`,
  `regular_promo`, имя метода); остальное — русский.
- **Title** — одна фраза «что проверяем + условие» на бизнес-терминах сервиса;
  в матрицах — `t.Titlef` с полем кейса; уникален в пределах пакета.
- **Description** — по шаблону общих правил (S5, `api-test-architecture`):
  `Нарушенное правило: …` (негатив) → `Ожидаемый результат: …` →
  `Шаги:` + нумерованный список; не пересказ Title. ID кейса (`TC-…`) в Allure
  не пишется — связь кейса с тестом хранится в колонке «Автотест» файла кейсов.

Полные правила, примеры и анти-паттерны:
[`references/allure-formatting.md`](references/allure-formatting.md).
Правила формулировок Title и Story —
[`references/title-story-rules.md`](references/title-story-rules.md).

## Качество текстов (понятность)

Перед написанием и после правок комментариев, Title/Description/Story,
`allure.Step`, сообщений `Require`/`Skipf`/`Fatalf` и логов применяй скилл
**`qa-text-quality`** (рядом: `../qa-text-quality/SKILL.md`).

- Пиши для человека: доменные термины, без жаргона (`фикстура`, `калибровка`,
  `oracle`, `скипнется`) и без ложных «гарантий».
- Шаги Allure — 1-е лицо мн. ч.: «Подготавливаем…», «Запрашиваем…», «Проверяем…».
- Не меняй ожидаемые тексты ошибок сервиса «для красоты».
- Задача не done, пока не пройден чек-лист самопроверки в `qa-text-quality`.

## До автотестов

Сначала чеклист [`before_create_tests.md`](before_create_tests.md): сбор информации, **Data constraints**, анализ требований, тест-кейсы с явным ожидаемым результатом. Для **любого** поля типа int кандидаты границ — min, max, `0`, знак: нет в требованиях → вопрос BA, не BVA «от себя». Требования, тест-кейсы, код автотестов и код-ревью — **один поток с двумя остановками**: требования агент находит сам; на крупной задаче требования тестирует **коллегия тестировщиков** — независимые субагенты в разных ролях плюс критик ([`references/testers-panel.md`](references/testers-panel.md)), а тест-кейсы всегда создаёт основной агент; ничего не придумывается — нет источника → вопрос `Q-N` (формат — стандарт «Открытые вопросы: стандарт формулировки» в `before_create_tests.md`: гипотеза + варианты + следствия, статус закрытия); кейс, ожидание которого зависит от открытого вопроса, не автоматизируется; **остановка 1** — после того, как список кейсов сохранён в `.claude/qa/tasks/<KEY>/04-test-cases.md`; после одобрения код автотестов пишется сразу, затем агент сам делает код-ревью; **остановка 2** — пользователь выбирает, какие замечания из `.claude/qa/tasks/<KEY>/08-code-review.md` исправлять (подробно — разделы «Единый поток» и «Код-ревью автотестов» в `before_create_tests.md`).

## Исходные данные и подготовка перед кодом

`before_create_tests.md` закрывает требования и кейсы. Перед написанием Go-кода должно быть готово ещё и техническое окружение (эталон: `fresh-asscom-6k-e2e`).

**Исходные данные** (что должно существовать):

| # | Данные | Откуда |
|---|---|---|
| 1 | Контракты: proto ручек сервиса **и всех мокаемых зависимостей** | `mimir.yaml` (`external_services`) → `make generate` → `internal/pb/`; свой сервис — ветка фичи, остальные — master |
| 2 | Схема БД и статусные модели (какие таблицы/поля меняются, переходы статусов) | код сервиса + `internal/db/<table>/` |
| 3 | Наборы кейсов с ID и ожидаемыми результатами | `before_create_tests.md` (файл `.claude/qa/tasks/<KEY>/04-test-cases.md`) |
| 4 | Список мокаемых методов зависимостей (`<service>/<Method>` строками); **для каждой зависимости обязательно уточнить: мокаем или ходим реальными запросами** — мок даёт детерминированные варианты ответа, реальный запрос — только то, что реально на STG | `internal/constants/` + proto зависимостей; нет в требованиях — вопрос `Q-N` в файле кейсов, решение пользователь даёт на остановке 1 |
| 5 | Реальные справочные сущности STG (SKU, contract/bucket ID) или их генерация | `internal/constants/`; существование на STG проверить, а не доверять константе |
| 6 | Секреты и доступы для прогона: `VAULT_TOKEN` (обновляется раз в сутки), `s2s-client-secret`, `pg_dbname`, Warden — **нужны пользователю, агент их не получает и не выводит** | Vault `secret_for_tests` / `.o3/k8s/values_local.yaml` (в `.gitignore`) |

**Подготовительные шаги** (по порядку; это проверка готовности перед п. 1 раздела «Процесс создания автотеста», а не отдельный процесс; агент сам делает пп. 1, 2, 5, 7, а пп. 3, 4, 6 касаются прогона и выполняются пользователем):

1. **Каркас репозитория** существует. Минимальный состав (в `eams-promo-service-e2e` `testcommon/` называется `internal/connection/`):

   ```
   tests/all_test.go              # TestXxxSuite(t) { testo.RunSuite(t, new(suites.Xxx)) }
   testcommon/plugin.go           # виртуальный сервис <name>-e2e, mesh, PostgresAuth, T/Plugin
   suites/init.go                 # InitDR(t) → DefaultRunners (пулы БД)
   suites/<feature>/suite.go      # Suite: String(), BeforeAll, Test*-методы
   internal/db/<table>/           # DAO: один пакет на таблицу (squirrel + option)
   internal/cleanup/              # очистка тестовых данных по login/id
   internal/constants/            # мок-методы "<service>/<Method>", справочные SKU/ID
   internal/mocks/                # (опц.) моки внешних gRPC через mock-interceptor (S2; в старых репо — internal/setup/)
   Makefile + mimir.yaml          # make generate/lint/test; proto зависимости
   .gitlab-ci.yml                 # include pub/ci/.qa-e2e.gitlab-ci.yml
   .o3/k8s/values_local*example*.yaml # пример секретов локального запуска; имя файла зависит от репо (`values_local_example.yaml`, `values_local.example.yaml`); рабочий `values_local.yaml` — в .gitignore
   ```

   Новый код добавляется внутрь этой структуры (sub-suite в `suites/`, DAO в `internal/db/`, шаги в `internal/steps/`), точка входа/плагин/пулы БД/CI не дублируются. Каркаса нет — отдельная задача (репо + job в CI), не «попутно с тестами».
2. **`make generate`** по `mimir.yaml` — запускает агент (если нужной ручки нет в `internal/pb`, он сам дописывает её в `mimir.yaml`); сверить поля ручки в сгенерированном pb (generated не редактировать).
3. **Локальное окружение для прогона** (готовит пользователь, агент секреты не запрашивает): `VAULT_TOKEN`; `values_local.yaml` (s2s-client-secret, pg_dbname); при `Invalid Talos token` — явный `PGPASSWORD`; `OVERRIDE_MESHVERSION=<slug>-cov` на ветку сервиса (или имитация downstream: `CI_PIPELINE_SOURCE=parent_pipeline` + `UPSTREAM_CI_COMMIT_REF_SLUG`); внутренний GOPROXY.
4. **Smoke связности** запускает **пользователь** (S12: в этом потоке прогоны на стенде по умолчанию делает пользователь; агент — только по его просьбе). Агент его не ждёт и отдельной остановки не делает: в итоговый отчёт он включает команду smoke-теста из `README.md`/`Makefile` репо (если такой команды нет — так и пишет, не придумывает) и просьбу проверить, что ручка с фича-ветки доступна на STG через mesh. Падает связность — чинить окружение, а не тест.
5. **Эталонный suite**: найти ближайший по смыслу готовый suite (TableTest, DAO, cleanup, XLSX-утилиты) и писать по нему, а не с нуля. Структура одного теста, покрывающего кейс набора, — разделы «Анатомия автотеста» и «TableTest» ниже; связь кейса с тестом — в колонке «Автотест» файла кейсов (ID кейса в Allure не пишется).
6. **Изоляция** — не подготовительный шаг: выполняется при запуске тестов (локально — самим человеком): уникальный `login` на тест (`GenerateLoginWithName`), pre-cleanup только по уникальному логину этого теста (свои данные — S9, чужие не трогаем), cleanup по login/id. В коде это требование уже закрыто эталонным suite (шаг 5) — отдельно ничего готовить не нужно.
7. **CI и гигиена**: `.gitlab-ci.yml` подключает `pub/ci` `.qa-e2e.gitlab-ci.yml` (переменные — как в соседних e2e-репо команды), задан `WARDEN_HOST`; `make lint` проходит; лишних прямых зависимостей в go.mod нет.

## Процесс создания автотеста

1. **Проанализируй репозиторий** и найди эталонные шаблоны: `suites/handlers/<method>/suite.go` (тип кейса, `ParamX`, `String()`, `BeforeAll`), файлы тестов рядом, DAO в `internal/db/`, шаги/ассерты в `internal/steps/`, клиенты в `internal/connection/`. За образец бери самый похожий готовый suite **этого** репо — в части, совпадающей с общими правилами (`api-test-architecture`); отступления образца **не копировать** (найденное отступление — отметить в отчёте пользователю).
2. **Сверь контракт ручки** в сгенерированном `internal/pb/.../` (или proto-источнике): какие поля request/response реально есть, как они называются. Не выдумывай поля фильтров. Генерированные `internal/pb/*` руками не редактируй — контракт меняется через proto + `make generate`.
3. **Проверь дубликаты**: возможно, кейс и фикстура уже есть. Сначала готовые тест-кейсы (`.claude/qa/tasks/*/04-test-cases.md`, старые `.claude/docs/*_test_cases*.md`), затем существующие `Test*`/`Cases*` в `suites/`: покрытое не автоматизировать повторно. Готовую фикстуру `BeforeAll` + чистку `AfterAll` переиспользуй (пример `PromoEntryForNameTests` в `list_promos`), а не создавай новые данные с нуля. Новую матрицу называй так, чтобы не конфликтовать с уже существующими `Test*` (например, `ByNameFilter`).
4. **Выбери форму**: одиночный кейс → обычный `Test*` рядом; матрица 2+ однотипных кейсов → TableTest-контракт (см. ниже); новая ручка → новый sub-suite `suites/handlers/<method>/` + `testo.RunSubSuite` в `suites/handlers/handlers_suite.go`.
5. **Определи стратегию данных**: общее для кейсов — в `BeforeAll`/`AfterAll`; данные одного теста — `CreateOnce(..., outerT)`/`t.Cleanup` в самом тесте (только на внешний `t` теста, не на `t` из `allure.Step`). Негативный кейс, чьё ожидание зависит от состояния таблицы (`NotFound` при непустой таблице, `InvalidArgument` при существующей записи), создаёт собственную контрольную строку и удаляет её после проверки — не полагайся на наполненность общего STG.
6. **Напиши тест** по общим правилам: метаданные S5 (Title → Description → Story → Parallel), шаги и ассерты S6, вызовы, ошибки и ожидания S10 (`t.Context()`, `status.FromError` + `codes.*`, `qaravai.Eventually`).
7. **Пройди `qa-text-quality`**: комментарии, Allure, assert/Skip/log — понятный русский; чек-лист самопроверки скилла.
8. **Проверь** по S12: `gofumpt`/`goimports`, `go build ./...`, `go vet ./...`, `make lint`. `go test` агент без просьбы пользователя не запускает (S12) — передай пользователю команду прогона из раздела «Запуск и фильтрация» (полный прогон требует окружения Vault/Warden/S2S).
9. **Код-ревью**: сразу после зелёной сборки — проходы R1–R4 из раздела «Код-ревью автотестов» в `before_create_tests.md`, замечания `RV-N` в `.claude/qa/tasks/<KEY>/08-code-review.md`. До одобрения ничего по ним не менять.
10. **Остановка 2**: показать замечания, исправить только одобренные пользователем, снова `go build ./...` + `go vet ./...`, проставить статусы и дать итоговый отчёт.

## TableTest — обязателен для матриц кейсов

Не писать цикл `for _, tc := range cases` вручную. Для матрицы (2+ однотипных кейсов) использовать контракт testo (критично: совпадение имён):

1. Тип кейса `TypeCase` — в `suite.go`.
2. Кейсы тоже хранятся в `suite.go` (общие правила S7, `api-test-architecture`):
   - **только статичные данные** (без БД/gRPC/HTTP, без ID созданных сущностей, без дат, без сгенерированных логинов) — литерал в функции `xCases() []TypeCase` в `suite.go`, без `BeforeAll` и без поля `ParamX`;
   - **иначе** — поле `ParamX []TypeCase` на suite, заполняется в `BeforeAll` (`s.ParamX = buildXCases(...)`). Если данные запуска нужны хотя бы одному кейсу, так собирается вся матрица.
3. Провайдер — непосредственно над `TestX` в файле теста: `func (s *Suite) CasesX() []TypeCase { return xCases() }` для статичных кейсов, `{ return s.ParamX }` для остальных.
4. Тест: `func (s *Suite) TestX(t T, p struct{ X TypeCase })`.
5. Внутри `test := p.X` (не `tc`, не `fixture`), тонкое тело → `runTableTestX(t, test)`.

```go
// list_promos/suite.go — тип и статичные кейсы
type ByNameErrorCase struct {
    Title    string
    Name     string
    WantCode codes.Code
}

func byNameErrorCases() []ByNameErrorCase {
    return []ByNameErrorCase{
        {Title: "имя короче минимума", Name: "a", WantCode: codes.InvalidArgument},
        {Title: "имя из пробелов", Name: "   ", WantCode: codes.InvalidArgument},
    }
}

// list_promos/list_promos_by_name.go — провайдер прямо над тестом
func (s *Suite) CasesByNameError() []ByNameErrorCase { return byNameErrorCases() }

func (s *Suite) TestByNameError(t T, p struct{ ByNameError ByNameErrorCase }) {
    test := p.ByNameError
    t.Titlef("Поиск по имени отклоняется: %s", test.Title)
    t.Description("Нарушенное правило: …\nОжидаемый результат: InvalidArgument.\n\nШаги:\n1. …")
    t.Story(byNameStory)
    t.Parallel()

    var callErr error
    allure.Step(t, "Вызов ListPromos", func(t T) {
        _, callErr = t.PromoClient().ListPromos(t.Context(), &promo.ListPromosRequest{Name: test.Name})
    })
    allure.Step(t, "Проверка ответа", func(t T) {
        st, ok := status.FromError(callErr)
        t.Require().True(ok, "ошибка gRPC")
        t.Require().Equal(test.WantCode, st.Code(), "код ошибки")
    })
}
```

Имена pb-типов и полей в примере условные — брать из `internal/pb/…`.

Одиночные негативы вне матрицы — обычные `Test*` рядом. gRPC-ошибки проверяй через `status.FromError(err)` + `codes.InvalidArgument` (см. `TestListPromosByNameErrorMinRunes` в `suites/handlers/list_promos/`) вместо `Contains(err.Error(), ...)` — его S10 общих правил запрещает.

## Контракт ручки (proto) — сначала проверь

Перед тестом на метод прочитай его описание в сгенерированном `internal/pb/.../` (или в proto-источнике): какие поля у request/response реально есть. Не выдумывай поля фильтров, которых нет (`ListNDSRatesRequest` пустой — у него нет фильтров). **Никогда не редактируй сгенерированные файлы `internal/pb/*` вручную** — они перегенерируются из `mimir.yaml` командой `make generate`. Если тесту нужен новый контракт — это задача на изменение proto сервиса, а не правка generated кода в тестах.

## Данные и вызовы через qaravai

- **gRPC**: клиент (`t.PromoClient()`/`WhClient`/...) — создать **один раз на suite в `BeforeAll`** и хранить полем Suite (`s.promoClient`); каждый вызов `t.GRPC()` внутри теста — новый dial через Warden, отражённый в отчёте. Контекст — `t.Context()` текущего `t` (внутри шага — шага).
- **HTTP**: `connection.WithClaims(t, roles...).Post().JSON(body).Path("/...").Do(t)` → `*http.Response`; парси через `json.NewDecoder`, статус — `t.Require().Equal(http.StatusOK, ...)`.
- **Postgres**: `s.Dr = suites.InitDR(t)` → `s.Dr.NewPromo(t).Get(option.SelectInclude.ByID(id))` / `List(...)`. Фильтр только функциональной опцией `internal/db/option` (`SelectInclude`, `DeleteOpt`): `List(option.SelectInclude.ByID(id))`, `DeleteOpt.ByCreatedBy(login)`. Не `Get(id)` и не `ListByIDs`. Конструктор DAO и фабрика `DefaultRunners` — `New<Entity>`. Имена таблиц — константы `*TableName` в `internal/db/tables.go`. Запрос: `daolib.PgQb()` (squirrel; не `db.QB`) + опции → `db.MustToSQL(t, qb)` → `pg.Rows/Row/Exec` → scan хелперами `internal/db/pgexec.go` (`NullInt64`, `TimeValue`, ...). Пустой variadic-фильтр не снимает `WHERE`. Если тест проверяет отсутствие строки, `Get` возвращает `(T, bool)` и не делает `Fatalf`. См. `references/qaravai-and-db.md`.
- **Даты в тестовых данных** — относительно дня запуска по МСК: `T+1`, `T+2`, … через `dates.MskDayStart(n)` (S8; нет в репо — добавить при первом использовании; готовые хелперы репо проверить — `internal/utils/relative_date.go` в eams-promo считает от полуночи UTC, а не МСК), если кейс не оговаривает иное; хардкод дат и `T`/прошлое без причины не использовать — прошлое и «сегодня» только в кейсах на эти границы.

## Cleanup — критичные правила

- `CreateOnce` / `CleanupPromos` / `t.Cleanup` регистрировать **только на внешний `t` теста**, не на `t` из `allure.Step` — иначе cleanup сработает в конце степа и удалит данные до вызова ручки.
- **Нельзя** `pg.Exec` / `DAO.List` / `DAO.Get` / `allure.Step` / `testo.Run` внутри `t.Cleanup` — паника `t.Run called during t.Cleanup`. Для чистки в cleanup используй `db.MustExecCleanup` (raw pgx-пул из `db.SetCleanupPool`).
- `WHERE` для DELETE в cleanup собирается опцией `option.Delete` (`DeleteOpt.ByIDs`, `ByCreatedBy`, `ByPromoIDs`) и выполняется только `db.MustExecCleanup`. `DAO.Delete` через `pg.Exec` из `t.Cleanup` запрещён.
- С `t.Parallel()` и данными в сабтестах — только `CreateOnce`/`t.Cleanup`. `defer`-удаление — только если в репо нет raw-пула для cleanup и тест без `t.Parallel()` (S9); в `eams-promo-service-e2e` raw-пул есть, поэтому `defer` в `notification_settings` — отступление, не образец.
- Не хранить testo `T` в `suites.DefaultRunners` — его Context отменяется после suite.

## Wait / асинхронные сценарии

Не poll с `time.Sleep` вручную: `qaravai.Eventually` с явными попытками и интервалом, как в новом коде репо (`internal/steps/kpi_visibility.go`, `suites/handlers/list_kpis/helpers.go`); в колбэке вернуть `false`, а не `t.Require`. `utils.Wait` — устаревший, в новом коде не использовать. Названия-комментарии без слов poll/поллинг/fixture.

## Запуск и фильтрация

Агент **не запускает `go test` без просьбы пользователя** — локальный прогон по умолчанию делает пользователь (правило запусков на STG — S12 `api-test-architecture`). Агент проверяет сборку: `go build ./...` + `go vet ./...` (`go vet` компилирует и `*_test.go`) и отдаёт пользователю команду прогона:

```bash
# весь suite
go test -tags=e2e -v -count=1 ./tests -run '^TestHandlersSuite$'
# выбранные тесты: parent-метод + ВСЕ нужные листовые методы
go test -tags=e2e -v -count=1 ./tests -run '^TestHandlersSuite$' \
  -testo.m '^(TestListKpis|TestListKpisAppliedExcludesActiveExclusion|TestListKpisAppliedEmptyWithoutMatchingPromos)$'
```

Форма флагов — как в `.vscode/launch.json` (`-test.run`, `-testo.m`, `buildFlags: -tags=e2e`, `envFile` — свой в каждом репо: `.vscode/launch.env` в eams-promo-service-e2e, `.vscode/test.env` в eams-promo-predprosrok-e2e; в git — `example_config/launch.example.json`). **Имена методов — из кода, не из `launch.json`** (он устаревает): parent — `func (s *Suite) Test<Method>(` с `RunSubSuite` в `suites/<area>/*suite*.go`, листья — `grep -rn 'func (s \*Suite) Test' suites/<area>/<method_snake>/`; перед выдачей команды проверить grep'ом, что каждое имя из regex существует (S12). `-testo.m` фильтрует имя метода **на каждом уровне**: в regex нужны parent-метод и все листовые методы. Один parent-метод (`-testo.m '^TestListKpis$'`) не запустит ни одного листа, а прогон будет зелёным. Короткий хрупкий `-run '.../testo!/...'` не использовать. Требуется окружение (Vault, Warden, S2S) — см. `CLAUDE.md`/`README.md` проекта.

## Common Mistakes

| Ошибка | Исправление |
|---|---|
| `t.PromoClient()` на каждый вызов внутри шага/теста | клиент — поле Suite, создаётся один раз в `BeforeAll`; каждый `t.GRPC()` — новый dial через Warden |
| `for _, tc := range cases` вручную | TableTest-контракт testo: `CasesFoo` ↔ поле `Foo` параметра теста (`ParamFoo` — соглашение команды, не testo) |
| Имя параметра≠имени теста | testo требует `CasesFoo` ↔ `struct{ Foo TypeCase }` (иначе `tb.Fatalf`, testo `collector.go:329-331`); `TestFoo` с тем же суффиксом — соглашение команды, держать строго |
| `CreateOnce(..., t)` с `t` из `allure.Step` | передавать внешний `t` теста; данные удалятся до ручки |
| `pg.Exec`/`allure.Step` в `t.Cleanup` | паника; использовать `db.MustExecCleanup` |
| `Get(id)` / `ListByIDs` вместо опции | `Get`/`List(option.SelectInclude.ByID(...))`, удаление — `DeleteOpt.ByCreatedBy` |
| конструктор DAO `New` | `New<Entity>` и фабрика `DefaultRunners.New<Entity>` |
| константы таблиц в `dbconst.go` | `internal/db/tables.go`, имена `*TableName` |
| пустой `ByID()` без `WHERE` | пустой набор не снимает фильтр: ранний выход или `IS NULL` |
| `Get` делает `Fatalf`, когда тест проверяет отсутствие строки | вернуть `(T, bool)` |
| `DAO.Delete` (`pg.Exec`) внутри `t.Cleanup` | `option.Delete` собирает запрос, выполняет `MustExecCleanup` |
| `t.Parallel()` + `defer` удаления фикстур | гонка; использовать `CreateOnce`/`t.Cleanup` |
| негативный кейс (`NotFound`, `InvalidArgument` при существующей истории) без своей фикстуры — надежда на наполненность общего STG | тест сам создаёт контрольную строку (DAO + `CreateOnce`/`t.Cleanup`), проверяет ожидание и удаляет её по `id` (`option.DeleteOpt` + `db.MustExecCleanup`); иначе на чистом STG кейс пропустится или закрепит не то состояние |
| `context.Background()` вместо `t.Context()` | шаг вызова уйдёт под узел владельца клиента, а не текущего теста, без дедлайна и отмены (qaravai `grpc.go:190-195`); брать `t.Context()` |
| allure-go provider / `database-pg`+DSN / `balancer.go` | в qaravai-репо — только qaravai `t.*`; исключение — репо на balancer-схеме (`go-db/v3` + `database-pg/v2`, см. `project-differences.md`) |
| правка `internal/pb/*` вручную | это generated; контракт менять через proto + `make generate`, не в тестах |
| несуществующие поля filter в request | прочитать сгенерированный proto; `ListNDSRatesRequest` пустой |
| длинный `-run '.../testo!/...'` или `-testo.m` только с parent-методом | `-testo.m '^(Parent|Leaf1|Leaf2)$'` |
| дублируешь кейс/создаёшь данные, хотя фикстура уже есть в suite | проверь `BeforeAll`/`AfterAll` и существующие `Test*`; переиспользуй готовое |
| не сверил поля с proto и выдумал фильтр | прочитай `internal/pb/.../` перед тестом; generated-файлы не редактировать |
| Story после `t.Parallel()` или внутри `switch`/`allure.Step` | после Title/Description, до `t.Parallel()`, на внешнем `t` |
| Story с `/` (`AsyncImport / регулярное промо / коэффициент`) | только `:`: `AsyncImport: regular_promo: цены` |
| одна Story скопирована строкой в 2+ теста пакета | `const <область>Story = "..."` |
| пишешь `t.Epic`/`t.Feature` | только Title → Description → Story; Epic/Feature не пишем |
| ключ задачи в коде (`// FCOM-3156`, `TestFCOM3156…`, в Title/assert/log) | запрещено (S3 `api-test-architecture`); связь с задачей — ветка/`MR`/`.claude/qa/tasks/<KEY>/` |
| тест без Description/Story | обязательны в каждом тесте; Story — `<Метод>: <группа>` |
| ассерт одного теста спрятан в хелпер | сравнение ожидание/факт — прямо в тесте; в хелпер — только ассерт, общий для suite |
| агент запускает `go test` без просьбы | только `go build ./...` + `go vet ./...`; прогон — пользователь (агент — по его просьбе, по S12) |

## Quick Reference

| Что сделать | Как |
|---|---|
| Запустить suite | `testo.RunSuite(t, new(pkg.Suite))` |
| Вложенный suite | `testo.RunSubSuite(t, &pkg.Suite{})` |
| gRPC-клиент | поле Suite, `t.PromoClient()` один раз в `BeforeAll`; вызов `s.promoClient.Method(t.Context(), req)` |
| HTTP-клиент | `connection.WithClaims(t).Post().JSON(b).Path("/p").Do(t)` |
| Postgres | `s.Dr.NewPromo(t).Get(option.SelectInclude.ByID(id))` / `List(...)` |
| Метаданные Allure | `t.Title` → `t.Description` → `t.Story` (все обязательны, до `t.Parallel()`); Epic/Feature не пишем |
| Понятность текстов | скилл `qa-text-quality` (комментарии, Step, assert msg, без жаргона) |
| Шаг/параллельность | `allure.Step` / `t.Parallel()` |
| Ассерты | `t.Require().Equal(...)`, `.Len(...)`, `.NoError(...)`; ошибки gRPC — `status.FromError` + `codes.*` |
| Матрица кейсов | TableTest-контракт (см. выше) |

Глубокие детали qaravai (клиенты, опции плагина, Postgres) и паттерны DAO/cleanup — в [`references/qaravai-and-db.md`](references/qaravai-and-db.md).

Общие правила для всех e2e-репо (раскладка, шаблон теста, метаданные, cleanup, запреты) — скилл `api-test-architecture`; **при расхождении с этим файлом действуют общие правила** (иерархия — в начале того скилла). Примеры этого файла взяты из `eams-promo-service-e2e`, в другом репо сначала изучить его устройство (§1 того скилла).

Правила и примеры оформления Allure — в [`references/allure-formatting.md`](references/allure-formatting.md); названия Title/Story — в [`references/title-story-rules.md`](references/title-story-rules.md). Понятность текстов — скилл [`qa-text-quality`](../qa-text-quality/SKILL.md).
