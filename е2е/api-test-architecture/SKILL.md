---
name: api-test-architecture
description: Общие правила API e2e-автотестов на Go (testo + qaravai) для любого e2e-репозитория команды — единая раскладка, шаблон suite и теста, метаданные Allure, имена шагов, TableTest, данные и изоляция, cleanup, вызовы и ожидания, размещение кода, проверка сборки, запреты, порядок автономной работы агента. Использовать перед написанием, правкой или ревью API-автотестов в любом *-e2e репозитории на Go. UI-тесты на Playwright сюда не входят. Trigger words: e2e, автотест, API-тест, написать автотест, новый тест, новый suite, правила e2e, стандарт e2e, единообразие, testo, qaravai.
---

# Общие правила API e2e-автотестов

Правила одинаковы для **всех** e2e-репозиториев команды с API-тестами на Go (testo + qaravai). UI-тесты на Playwright здесь не описываются — для них будет отдельный скилл. Новый и изменяемый код пишется по ним в любом репо.

- Тест, который правится по задаче, приводится к этим правилам целиком. Остальной существующий код, написанный иначе, попутно не переписывается — только отдельной задачей.
- Если инфраструктура репо не позволяет выполнить правило буквально (например, нет raw-пула для cleanup), берётся ближайший механизм репо, а отступление называется в отчёте. Правила безопасности (§3) не нарушаются никогда.

**Что главнее при расхождении** (одна иерархия для всех скиллов):

1. Git и безопасность из глобального `~/.claude/CLAUDE.md` — всегда.
2. Эти общие правила — для нового и изменяемого кода в любом e2e-репо.
3. `AGENTS.md` / `CLAUDE.md` / `README.md` репо — там, где общие правила молчат. Противоречие с общими правилами назвать в отчёте.
4. Остальные скиллы (`creating-qaravai-testo-tests`, `go-testing-code-review`) и образцы кода в репо. Если они расходятся с общими правилами — действуют общие правила.

Связанные скиллы: `creating-qaravai-testo-tests` (API testo/qaravai; поток «задача → требования → кейсы → код → ревью» — `before_create_tests.md`), `go-testing-code-review` (ревью).

## 1. Перед кодом: изучить репозиторий

Справочника по репо нет — агент изучает его сам (при наличии — `.claude/qa/service-map/`, скилл `go-service-map`) и находит:

| Что найти | Где искать |
|---|---|
| Точки входа и как регистрируется новый suite | `tests/*_test.go` (обычно один `all_test.go`); parent-suite `suites/<area>/*suite*.go` (`<area>_suite.go` или `suite.go`) |
| Тип `T`, плагин, клиенты | `suites/init.go`, `internal/connection/` (или аналог) |
| Пул Postgres и DAO | `suites/init.go` (`InitDR`), `internal/db/<table>/`, `internal/db/option/` |
| Механизм cleanup | `internal/db/pgexec.go` (`SetCleanupPool`/`MustExecCleanup`), `internal/cleanup/` |
| Общие ассерты, генераторы, даты, константы | `internal/steps/`, `internal/utils/`, `internal/dates/`, `internal/constants/` |
| Контракт ручки | `internal/pb/…` (generated) |
| Ближайший похожий suite-образец | `suites/…` — брать только то, что совпадает с этими правилами |
| Правила репо, окружение, CI | `AGENTS.md`, `CLAUDE.md`, `README.md`, `Makefile`, `.gitlab-ci.yml` |

Недостающий общий хелпер из §2 (например `utils.QAName`, `dates.MskDayStart`) добавляется в соответствующий `internal/`-пакет при первом использовании.

Различия между проектами команды (пакет подключения, пул Postgres и executor, сборка корней, параллелизм, стили cleanup, где доки) — `references/project-differences.md`. Инварианты фреймворка везде одни, имена и механизмы — нет: проверяй фактический вариант, не предполагай.

## 2. Правила (Go: testo + qaravai)

### S1. Стек
`github.com/ozontech/testo` + `testo-allure`, `gitlab.ozon.ru/qatools/tools/qaravai`, squirrel; ассерты — `t.Require()`. **allure-go не использовать.** Новые build-теги в код не добавлять (флаг `-tags=e2e` в команде прогона безвреден, см. S12).

### S2. Раскладка
```
tests/all_test.go                          # единственный *_test.go: func Test<Area>Suite(t) { t.Parallel(); testo.RunSuite(t, new(<area>.Suite)) }
suites/init.go                             # type T = connection.T; InitDR(t) (sync.Once, один пул на прогон); New<Table>(t) — фабрики DAO
suites/<area>/<area>_suite.go              # parent-suite: String(); BeforeAll { s.Dr = suites.InitDR(t) }; по методу Test<Method> → testo.RunSubSuite
suites/<area>/<method_snake>/suite.go      # sub-suite: Suite, String(), BeforeAll/AfterAll, типы кейсов и сами кейсы (статичные — xCases(), остальные — ParamX в BeforeAll), const <group>Story
suites/<area>/<method_snake>/<method_snake>.go   # тесты; большой набор — по темам: validation.go, filters.go, pagination.go, positive.go, negative.go
suites/<area>/<method_snake>/helpers.go    # хелперы только этой ручки (подготовка данных, вызов)
internal/connection/plugin.go, grpc.go     # qaravai-плагин в init(); func (p *Plugin) <Service>Client()
internal/db/<table>/, internal/db/option/  # DAO «пакет на таблицу»: type Query interface; Create/CreateOnce/Get/List/Count/Update/Delete + опции
internal/db/pgexec.go                      # SetCleanupPool, MustExecCleanup — raw pgx без Allure-шагов
internal/steps/                            # общие шаги и ассерты (AssertIsResponseSuccessful)
internal/cleanup/                          # очистка по ID/логину через MustExecCleanup
internal/utils/, internal/dates/           # GenerateLoginWithName, QAName; MskDayStart
internal/mocks/                            # моки зависимостей SUT (mock-interceptor); создать при первом использовании, если в репо есть аналог (internal/mockinterceptor, internal/setup) — использовать его
internal/constants/                        # константы, нужные 2+ пакетам
internal/pb/                               # generated (mimir.yaml + make generate) — руками не править
```
- Области: `handlers` — ручки; потоки — `async_import`, `export`, `cron`, `<flow>_import`.
- Новая ручка — это папка `suites/handlers/<method_snake>/` плюс метод в parent-suite.
- **Незарегистрированный или закомментированный suite молча не запускается**, поэтому регистрация обязательна.

### S3. Sub-suite (`suite.go`)
```go
package list_imports

type T = suites.T

const filtersStory = "ListImports: фильтры" // Story, общая для 2+ тестов пакета

// ValidationCase — кейс матрицы валидации запроса.
type ValidationCase struct {
	Title    string
	Request  *pb.ListImportsRequest
	WantCode codes.Code
	WantMsg  string
}

type Suite struct {
	testo.Suite[T]
	Dr *suites.DefaultRunners

}

func (s *Suite) String() string { return "ListImports" }

func (s *Suite) BeforeAll(t T) {
	s.Dr = suites.InitDR(t)
}

// validationCases — статичная матрица валидации (S7): литерал, без BeforeAll.
func validationCases() []ValidationCase {
	return []ValidationCase{ /* все кейсы матрицы */ }
}
```

Поля Suite из шаблона не переименовывать и не делать приватными: `Dr` — публичное поле, именно его ожидают `suites.InitDR` и код-ревью (в проектах пишут `Dr`, а не `dr`). testo `T` в полях `Suite` или общих раннерах не хранить: его Context отменяется после suite.

### S4. Тест
Пример показывает форму. Имена ручки, pb-типов и хелперов (`cleanup.Imports`, `createImport`) условные — в репо брать реальные.
```go
// TestListImportsByStatus фильтр по статусу возвращает только импорты с этим статусом.
func (s *Suite) TestListImportsByStatus(t T) {
	t.Title("Фильтр по статусу SUCCESS возвращает только успешные импорты")
	t.Description("Ожидаемый результат: в ответе только импорты пользователя со статусом SUCCESS.\n\n" +
		"Шаги:\n" +
		"1. Создать два импорта пользователя: SUCCESS и VALIDATION_ERROR.\n" +
		"2. Вызвать ListImports с фильтром status=SUCCESS.\n" +
		"3. Проверить состав ответа.")
	t.Story(filtersStory)
	t.Parallel()

	login := utils.GenerateLoginWithName("TestListImportsByStatus")
	// cleanup.* в репо обычно удаляют сразу при вызове — поэтому оборачиваем в t.Cleanup на ВНЕШНЕМ t, до создания данных
	t.Cleanup(func() { cleanup.Imports(t, login) })

	var (
		resp    *pb.ListImportsResponse
		callErr error
	)

	allure.Step(t, "Подготовка данных", func(t T) {
		createImport(t, s.Dr, login, pb.ImportStatus_SUCCESS) // helpers.go этой ручки
		createImport(t, s.Dr, login, pb.ImportStatus_VALIDATION_ERROR)
	})

	allure.Step(t, "Вызов ListImports", func(t T) {
		// Готовый клиент с доступом (t.AsyncImportClientAs(login, roles...)) — искать сначала в репо (S10).
		// Ручные claims через metadata.AppendToOutgoingContext — только если готового хелпера нет.
		ctx := metadata.AppendToOutgoingContext(t.Context(), "x-claims-username", login)
		resp, callErr = t.AsyncImportClient().ListImports(ctx, &pb.ListImportsRequest{Status: pb.ImportStatus_SUCCESS})
	})

	allure.Step(t, "Проверка ответа", func(t T) {
		steps.AssertIsResponseSuccessful(t, resp, callErr)
		t.Require().Len(resp.GetItems(), 1, "только SUCCESS-импорт пользователя")
		t.Require().Equal(pb.ImportStatus_SUCCESS, resp.GetItems()[0].GetStatus(), "статус")
	})
}
```

### S5. Метаданные Allure
- **Порядок в каждом тесте:** `t.Title` → `t.Description` → `t.Story` → `t.Parallel()` (если тест параллелен). Всё ставится на внешнем `t` до первого шага. `t.Epic`, `t.Feature` и `t.ID` не используем.
- **Title** — одна фраза «что проверяем + условие» на бизнес-терминах:
  - по-русски, без точки в конце;
  - метод не дублируется, он уже есть в Story;
  - в матрице — `t.Titlef("…: %s", test.Title)`;
  - уникален в пределах пакета.
- **Description** — по шаблону, в таком порядке:
  1. `Нарушенное правило: …` — только для негативных кейсов;
  2. `Ожидаемый результат: …`;
  3. пустая строка;
  4. `Шаги:` и нумерованный список.

  ID кейса (`TC-…`) в Description и Title **не пишется**. Связь «кейс ↔ автотест» хранится в файле кейсов: колонка «Автотест» (`<файл>: Test<X>`, для матрицы — ещё Title кейса).
- **Story обязательна в каждом тесте**, даже если у метода одна группа. Формат — `<Метод>: <группа>`, для потока — `AsyncImport: <тип>: <группа>`:
  - разделитель только `:`;
  - группа по-русски;
  - если Story повторяется в 2+ тестах пакета — `const <group>Story` в `suite.go`.
- Формулировки — `creating-qaravai-testo-tests/references/title-story-rules.md`.

### S6. Шаги и ассерты
- **Имена шагов фиксированы:**
  - `Подготовка данных`;
  - `Вызов <Method>`, а если вызовов несколько — `Вызов <Method>: <что>`;
  - `Проверка ответа`, `Проверка в БД` или `Проверка <что>`.
- Вызов и проверка — разные шаги.
- **Ассерт «ожидание vs факт» одного теста пишется в самом тесте**, в шаге «Проверка …», через `t.Require()` с сообщением. В хелпер выносится только ассерт, общий для всего suite (`helpers.go` ручки) или для нескольких suite (`internal/steps`).
- **Хелпер, выполняющий вызов ручки, принимает готовый клиент**, а не логин/роль для его построения: `deleteX(t, t.<Service>ClientAs(username, roles...), ids)`. Кастомные логин/роль указываются в вызывающем тесте — и только там, где они реально отличаются; если 6 из 7 вызовов используют одну конфигурацию доступа, хелпер не должен тащить её параметры через каждый вызов.
- Внутри `allure.Step` нельзя вызывать `t.Skipf`, а также `t.Cleanup` и `CreateOnce` **на `t` шага**: skip не выходит из шага, а cleanup сработает в конце шага.
- `CreateOnce(items, outerT)` с **внешним** `t` внутри шага «Подготовка данных» агент сам не выбирает: это решается по ситуации, поэтому спросить пользователя. В потоке `before_create_tests.md` — написать так, как сделано в ближайшем образце репо, и вынести вопрос замечанием `RV-N` на остановку 2.

### S7. Параметризация
1. Тип кейса `<Name>Case` лежит в `suite.go`. Кейсы тоже хранятся в `suite.go`, в одном из двух видов — по тому, какие в них данные:

   | Данные кейсов | Где и как задаются | Провайдер над тестом |
   |---|---|---|
   | **Только статичные**: всё известно при компиляции — без обращений к БД/gRPC/HTTP, без ID созданных сущностей, без дат и `time.Now()`, без сгенерированных логинов и случайных значений | литерал в функции `<x>Cases() []<Name>Case` в `suite.go`, без `BeforeAll` и без поля `Param<X>` | `return <x>Cases()` |
   | **Иначе** (хотя бы одному кейсу нужны данные, подготовленные при запуске) | поле `Param<X> []<Name>Case` в `Suite`, заполняется в `BeforeAll`; длинную сборку выносить в `build<X>Cases(...)` в `suite.go` | `return s.Param<X>` |

   Если хотя бы одному кейсу матрицы нужны данные запуска, вся матрица собирается в `BeforeAll`; смешивать оба вида в одной матрице нельзя. Если `CLAUDE.md`/`AGENTS.md` репо требует другую форму параметризации (например, все кейсы через `ParamX` в `BeforeAll`) — для нового кода действует этот скилл; противоречие назвать в отчёте и предложить поправить CLAUDE.md репо.
2. Статичный вид:
   ```go
   // suite.go
   func validateCases() []ValidateCase {
       return []ValidateCase{
           {Title: "пустой page_size", PageSize: 0, Code: codes.InvalidArgument},
           {Title: "page_size больше 1000", PageSize: 1001, Code: codes.InvalidArgument},
       }
   }
   ```
   Данные запуска:
   ```go
   // suite.go
   func (s *Suite) BeforeAll(t T) {
       s.Dr = suites.InitDR(t)
       promo := s.createSharedPromo(t)
       s.ParamFilter = buildFilterCases(promo)
   }
   ```
3. Провайдер `func (s *Suite) Cases<X>() []<Name>Case` стоит **непосредственно над** `Test<X>` в файле теста — в обоих видах.
4. Сигнатура теста — `func (s *Suite) Test<X>(t T, p struct{ <X> <Name>Case })`, первая строка — `test := p.<X>`. Имена `Cases<X>`, `Test<X>` и поле `<X>` совпадают строго.
5. Ручных циклов по кейсам нет. Одиночные кейсы — обычные `Test*`.

### S8. Данные и изоляция
- **Логин или маркер прогона** — `utils.GenerateLoginWithName(name)`. Формат в репо проверить (в `eams-promo-service-e2e`: `autotest_<branch>_<unix>_<name>` в CI, `autotest_<name>_<unix>` локально — случайной части нет). Поэтому `name` уникален в пределах suite: параллельные тесты стартуют в одну секунду.
- **Имя создаваемой сущности** — `utils.QAName(caseID, essence)` (формат `QA <TC-ID> <суть>`) **только когда имя участвует в сценарии**: попадает в запрос, ответ, фильтр или ассерт. Если имя нигде не используется — хелпер и выверенное имя не нужны.
- **Даты** считаются от дня запуска по МСК: `dates.MskDayStart(n)` для `T+1`, `T+2` и так далее, если не оговорено иное. Прошлое и «сегодня» — только в кейсах на эти границы. Хардкод дат запрещён.
- **Поле «цена» без ограничений** считается `> 0`.
- **ID создаваемых сущностей** генерировать, фиксированные значения не использовать.
- **Справочные данные STG** читать и проверять, что они существуют, в шаге «Подготовка данных». Если данных нет — `t.Skipf` на внешнем `t` с причиной.
- **Уникальный ключ или период.** Если данные ограничены уникальным ключом (окно дат, слот), свободный слот выбирается смещением от якоря с проверкой занятости в БД, а не случайным значением. Suite, разделяющий такое состояние, — без `t.Parallel()`; `AfterAll` проверяет инвариант окна (suite уложился в слот).
- **Создание данных** — через DAO (`CreateOnce`) или через API/QA-ручки сервиса. Источник данных для набора выбирается осознанно: малый фиксированный набор — прямо в данных теста; большой/вариативный — генератор по классам эквивалентности; справочные значения — чтением из БД/сервиса, не константами.
- **DAO-опции** (`internal/db/option/`): фильтры запросов — функциональными опциями (`option.SelectInclude.BySkus(...)`), не зашитыми в методы DAO (`CountBySkus(skus)`); aggregate без фильтра (`MaxDuplicateSKU`) — отдельным методом. В delete-опциях пустой аргумент — fallback на `col IS NULL` (никогда не «убрать фильтр»); у DAO `Delete` — проверка, что опции переданы. Подробные правила ревью — в `go-testing-code-review` (раздел «DAO-опции»).
- **RTC и фича-флаги на STG** только читаются (`Service.Debug(t).RTC`). Ожидания вычисляются из текущего значения.

### S9. Cleanup — одна схема
- Очистка регистрируется **сразу**, до создания данных, на **внешнем `t`** теста, через `t.Cleanup`: `cleanup.X(t, login|ids...)` или `CreateOnce(items, t)`.
- Внутри `t.Cleanup` — только raw-пул: `db.MustExecCleanup` или DAO `Delete` поверх него.
- Внутри `t.Cleanup` нельзя: qaravai `pg.Exec`/`pg.Rows`/`pg.Row`, `DAO.List`/`DAO.Get`, `allure.Step`, `testo.Run`. Будет паника `t.Run called during t.Cleanup`.
- Удаляются **только свои** сущности — по ID или по уникальному логину теста.
- Данные, общие для suite, создаются в `BeforeAll`. Их ID хранятся в полях `Suite`, а удаляются они в `AfterAll` по этим ID.
- `defer`-очистка допустима только там, где в репо нет raw-пула, и только в тестах без `t.Parallel()`. Отступление назвать в отчёте.

### S10. Вызовы, ошибки, ожидания
- **Клиент** — `t.<Service>Client()`; создаётся один раз (в `BeforeAll` или в начале теста), не внутри шага на каждый запрос: каждый вызов резолвит сервис через Warden и открывает соединение.
- **Контекст** — `t.Context()`. Прежде чем собирать claims вручную через `metadata.AppendToOutgoingContext(t.Context(), …)`, **поискать в репо готовый клиент или хелпер под нужный доступ** (`<Service>ClientAs(username, roles...)`, `WithClaims`, константы `constants.AutotestClaimsUsername` / `Autotest<Role>Role`) и использовать его — низкоуровневый рецепт ниже только если готового пути в репо нет. `context.Background()` допустим только внутри `t.Cleanup`.
- **Успешный ответ** — `steps.AssertIsResponseSuccessful(t, resp, err)`.
- **Ошибка gRPC** — как в `eams-promo-service-e2e`: в шаге «Проверка ответа» через `status.FromError` и `codes`:
  ```go
  st, ok := status.FromError(callErr)
  t.Require().True(ok, "ошибка gRPC")
  t.Require().Equal(codes.InvalidArgument, st.Code(), "код ошибки")
  t.Require().Contains(st.Message(), "<подстрока из источника>", "текст ошибки")
  ```
  Если в репо уже есть общий хелпер проверки gRPC-ошибки на `status.FromError` — использовать его. Новый хелпер ради этого не заводить; если одинаковая проверка нужна 2+ пакетам — вынести в `internal/steps` по S11. `Contains(err.Error())` и `EqualError` не использовать. Текст ошибки неизвестен — по S13.
- **Асинхронное ожидание** — `qaravai.Eventually` с явными попытками и интервалом, как в новом коде `eams-promo-service-e2e` (`internal/steps/kpi_visibility.go`):
  - внутри колбэка вернуть `false`, а не вызывать `t.Require`;
  - `time.Sleep`-поллинг запрещён; `utils.Wait` и построенные на нём `steps.*Until` (`ListPromosUntil`, `ListPromosUntilMatch` в eams-promo) — устаревшие, в новом коде не использовать.
- **Моки зависимостей SUT** — mock-interceptor через ctx; построение моков — в `internal/mocks/` (или в существующем аналоге репо, S2).
- **Ошибки клиентов и БД не проглатывать.** Каждая проверяется: `t.Require().NoError` или осознанная проверка.
- **Ассерт проверяет ровно то, что заявлено в ожидаемом результате кейса** (код, поля ответа, состояние БД), не «что-то вернулось без ошибки». Проверка, которая проходит и на сломанной системе (false positive), — критический дефект теста: на R3 это блокер. Действие и проверка не смешиваются.
- **Типы и формы значений:** proto-числа приходят `int32` — сравнивай через `EqualValues` или приводи тип; ячейка Postgres — `qaravai.Value`, сначала `.String()`/`.Int64()`/`.Bool()`; float — `InDelta`, денежные — с допуском в копейку. `pg.Row` падает, если строк нет: когда 0 строк — валидный исход, бери `pg.Rows(...).Len()`.
- **Файл ошибок импорта** сверяется не только на ожидаемые строки: лишняя («не ожидалась, но попала») — тоже расхождение. Собирать все расхождения за прогон, а не падать на первом.
- **Проверка «ручка не трогает X»** — snapshot: прочитать строки до вызова, после вызова сравнить целой структурой `t.Require().Equal(before, after, ...)`. Поля, которые обновляет фоновая отправка (например Kafka-продюсер), исключаются явно строкой с комментарием, а не сравнением по отдельным полям.

### S11. Размещение кода
- **Хелпер или константа** одного теста — в файле теста; одной ручки — в `helpers.go`/`suite.go` её пакета; нужные 2+ пакетам — в `internal/steps|utils|cleanup|constants`.
- **Прежде чем писать хелпер, поискать готовый** в `internal/` и в соседних helpers.go: одинаковая логика в третьем месте (например, «границы московских суток в UTC») не копируется, а переносится в `internal/dates|utils|steps` — а копии в helpers.go заменяются вызовом.
- **Пакеты `suites/*` друг друга не импортируют**, кроме связи parent → sub-suite. Общее переносится в `internal/`.
- **Литералы:**
  - строки с `"` пишутся raw-литералом;
  - статусы и enum берутся из pb или `internal/constants`, не строковыми литералами;
  - **роли и usernames** для вызовов — константы в `internal/constants` при первом использовании (паттерн `Autotest<PromoPricingSpecialist>Role`, `AutotestClaimsUsername`), не строковыми литералами.
- **Без мусора:** мёртвого кода, закомментированных регистраций и `t.Fatal` (вместо него `t.Require()`) нет.

### S12. Проверка, запуск, CI
- **Агент проверяет код так:**
  1. `gofumpt -extra -w` и `goimports -w` на изменённые файлы;
  2. `go build ./...`;
  3. `go vet ./...` — обязательно, потому что `go build` не компилирует `tests/*_test.go`;
  4. `make lint` (golangci-lint v2).
  
  Модули берутся с `GOPROXY=goproxy.s.o3.ru`. Ошибку sumdb агент не обходит через `GOSUMDB=off` (отключает проверку контрольных сумм модулей): называет ошибку пользователю; решение — за ним.
- **Что агент запускает сам:** эти проверки и `make generate` (после правки `mimir.yaml`, когда в `internal/pb` нет нужного метода).
- **Запуски на STG — единое правило для всех QA-скиллов.** Агент может сам запускать `go test` e2e (smoke, прогоны) и read-only запросы к STG (SQL `SELECT`, в том числе к `information_schema`; grpcurl/curl на чтение) — только на своих изолированных данных (S8) с их cleanup (S9). RTC и фича-флаги — только чтение; запись в чужие данные, массовые `UPDATE`/`DELETE` и DDL — никогда; прод — никогда; секреты не выводить. **В потоке написания автотестов (`before_create_tests.md`) прогон по умолчанию делает пользователь:** агент передаёт ему команду или запрос, а сам запускает, только если пользователь попросил.
- **Команда прогона для пользователя** — форма флагов как в `.vscode/launch.json` (в git — `example_config/launch.example.json`):
  ```
  go test -tags=e2e -v -count=1 ./tests -run '^Test<Area>Suite$' -testo.m '^(Test<Parent>|Test<Leaf1>|Test<Leaf2>)$'
  ```
  - **Имена методов берутся из кода, а не из `launch.json`** (локальный `launch.json` устаревает и содержит несуществующие методы): parent — метод в `suites/<area>/*suite*.go`, листья — `grep -rn 'func (s \*Suite) Test' suites/<area>/<method_snake>/`. Перед выдачей команды проверить grep'ом, что **каждое** имя из regex существует.
  - `-testo.m` фильтрует методы **на каждом уровне**, поэтому в regex перечисляются parent-метод и **все** нужные листовые методы. Один parent-метод (`'^TestImportNegative$'`) не запустит ни одного теста, а прогон будет зелёным.
  - Весь suite — без `-testo.m`: `go test -tags=e2e -v -count=1 ./tests -run '^Test<Area>Suite$'`.
  - Окружение — из файла, на который указывает `envFile` в `.vscode/launch.json` (шаблон — `example_config/launch.example.json`): например `.vscode/test.env` в eams-promo-predprosrok-e2e, `.vscode/launch.env` в eams-promo-service-e2e. Значения не выводить.
  - Пример: `-run '^TestAsyncImportSuite$' -testo.m '^(TestImportNegative|TestImportEDLP|TestImportDuplicates)$'`.
- **Makefile** (проверить в репо; в eams-promo): `make test` (gotestsum, `-p 1`), `make lint` (закреплённый golangci-lint v2, gofumpt-extra, goimports), `make generate`. В других репо `make test` может звать `go test` напрямую.
- **CI** (проверить в репо; в eams-promo): `pub/ci` `.qa-e2e.gitlab-ci.yml`, `.o3/build/package/Dockerfile.e2e` с `go test -c ./tests`, `.githooks/pre-push` → `make lint` и `make gofumpt`.
- **Рабочие файлы QA** (кейсы, коллегия, ревью) — в `.claude/qa/tasks/<KEY>/`; папка `.claude/qa/` исключается из git локально через `.git/info/exclude`, `.gitignore` репо не меняется. `.o3/k8s/values_local.yaml` с секретами в git не попадает.

### S13. Язык и процесс
- По-русски пишутся тест-кейсы, Title, Story, Description и названия шагов. Комментарии в коде — как в репо.
- **Ключи задач Jira в исходниках не писать** (`FCOM-3156`, `ABC-123` …) — ни в комментариях, именах, константах, ни в Allure и сообщениях assert/Skip/log. Трассировка — ветка `release/<KEY>`, MR и `.claude/qa/tasks/<KEY>/`.
- Требования, кейсы, код и код-ревью идут по `before_create_tests.md`, с двумя остановками: одобрение кейсов и одобрение правок по ревью. На крупной задаче требования тестирует коллегия тестировщиков (`creating-qaravai-testo-tests/references/testers-panel.md`); кейсы создаёт основной агент.
- **Ничего не придумывать.** Ожидаемое значение в ассерте берётся из одобренного кейса и его источника.
  - Кейс, ожидаемый результат которого (целиком или частично — код, текст ошибки, значение поля) зависит от неотвеченного вопроса `Q-N`, **не автоматизируется** (стоп-кран) и называется в отчёте.
  - `// TODO(Q-N): <что неизвестно и у кого уточнить>` — только для неизвестного, от которого ожидаемый результат не зависит (например, откуда брать справочные данные, нужен ли отдельный хелпер). Все `TODO` перечисляются в отчёте.

## 3. Запрещено

| Что | Почему |
|---|---|
| Массовая очистка (`LIKE 'autotest%'`, по общему логину), `Delete()` без фильтра — в том числе «чистка устаревших» в инфраструктуре (например `db.RemoveStaleAutotestEntries` в `InitDR` eams-promo: так не делать и не копировать; существующее — назвать в отчёте) | стирает данные чужих прогонов на общем STG |
| Изменение общих справочников и чужих данных STG | ломает параллельные прогоны и другие команды |
| `defer`-очистка + `t.Parallel()` при общих данных; `t.Cleanup`/`CreateOnce` на `t` шага | гонки, данные удаляются до вызова ручки |
| `t.Require` в колбэке ожидания; ожидание, не падающее по таймауту | ложный зелёный или падение без повторов |
| Проглатывание ошибок клиентов и БД | тест проверяет пустые данные |
| Фиксированные ID/SKU, хардкод дат | конфликт параллельных веток, тест «стареет» |
| `t.Skipf` внутри `allure.Step` | тест не пропускается, а падает дальше |
| Незарегистрированный/закомментированный suite | тесты молча не запускаются |
| Ожидаемое значение без источника — «по аналогии», с `TODO(Q-N)` или без (S13: такой кейс не автоматизируется) | тест закрепляет догадку как правильное поведение |
| Изменение RTC/фича-флагов на STG | общая конфигурация, только чтение |
| Правка `internal/pb/*` | generated; контракт — через `mimir.yaml` + `make generate` |
| Вывод секретов (`values_local.yaml`, `.env`, `.mcp.json`, токены) | секреты |
| Ключи задач Jira в коде (`FCOM-3156`, `ABC-123` …) — в комментариях, именах, константах, Title/Description/Story/Step, сообщениях assert/Skip/Fatalf/log | трассировка — ветка/`MR`/`.claude/qa/tasks/<KEY>/`, не исходники; ключ в коде устаревает и шумит в диффе |

## 4. Как агент пишет автотесты сам

1. **Требования и кейсы** — по `creating-qaravai-testo-tests/before_create_tests.md`. Цепочка: задача на тесты в Jira → требования → MR разработки → REQ → тестирование требований и конфликты (на крупной задаче — коллегией тестировщиков) → кейсы на русском → `.claude/qa/tasks/<KEY>/04-test-cases.md` → **остановка 1** — одобрение кейсов. Дальше без остановок до код-ревью (п. 7).
2. **Репозиторий:**
   - посмотреть `git status` и ветку; не коммитить, ветку без просьбы не менять;
   - изучить репо по §1.
3. **Контракт** — по `internal/pb/…`. Если метода там нет — агент сам дописывает зависимость в `mimir.yaml` и запускает `make generate` (generated-файлы руками не правит); правку `mimir.yaml` назвать в отчёте.
4. **Код** — по §2.
5. **Проверка** — по S12. Ошибки чинить, пока всё не станет зелёным.
6. **Самопроверка:**
   - S5 — порядок и шаблоны метаданных;
   - S6 — имена шагов, ассерты в тесте;
   - S7 — форма TableTest;
   - S8 — даты, логины, QA-имена;
   - S9 — cleanup на внешнем `t`, только свои данные;
   - S10 — `t.Context()`, готовые клиент-хелперы вместо ручных claims, `status.FromError` + `codes`, `qaravai.Eventually`;
   - S11 — готовые хелперы найдены до написания новых, общий код не продублирован, роли — константы;
   - S2 — suite зарегистрирован;
   - §3 — ни одного запрета не нарушено.
7. **Код-ревью** — проходы R1–R4 из раздела «Код-ревью автотестов» в `before_create_tests.md`; замечания `RV-N` в `.claude/qa/tasks/<KEY>/08-code-review.md`. До одобрения по ним ничего не менять.
8. **Остановка 2** — пользователь выбирает, какие замечания исправлять. Исправить только одобренные, повторить S12, проставить статусы. Замечаний нет — остановки нет.
9. **Отчёт пользователю:**
   - изменённые файлы;
   - путь к файлу ревью, отклонённые и отложенные замечания;
   - команда прогона и нужное окружение;
   - неавтоматизированные кейсы и причина;
   - кандидаты в дефекты;
   - отступления от правил с причиной;
   - все `TODO(Q-N)` в коде;
   - команды и запросы для пользователя (прогон, проверки на STG).
