---
name: go-testing-code-review
description: Reviews Go test code for proper table-driven tests, assertions, and coverage patterns, plus e2e testo/qaravai specifics for the team's e2e repos (service contract vs requirements, STG data isolation, cleanup, Allure). Use when reviewing *_test.go files or e2e suites.
metadata:
  mcpmarket-version: 1.0.0
  provenance: "Основа — сторонний скилл с mcpmarket (v1.0.0), переработан командой; upstream-автор и лицензия не установлены, LICENSE не сохранён. Перед распространением вне команды выяснить лицензию."
---
# Go Testing Code Review

> **Приоритет для e2e на testo + qaravai.** Общие разделы ниже (циклы `t.Run` по таблице, testify `assert.*`, `httptest`, моки через интерфейсы в тестовом файле, `user_test.go` рядом с кодом) — для unit-тестов. В e2e-репо действуют общие правила `api-test-architecture`, и они главнее: TableTest-контракт testo без ручных циклов, `t.Require()`, моки зависимостей через mock-interceptor, единственный `tests/*_test.go`. Агент сам запускает `go build` и `go vet`; `go test` по умолчанию запускает пользователь (агент — только по его просьбе, по правилу запусков на STG из S12 `api-test-architecture`).

## Review Workflow

Follow this sequence **in order**. Do not emit findings until every **Pass** below is satisfied.

1. **Baseline `go.mod`** — Open `go.mod` for the module under review and read the `go` directive.  
   **Pass:** You can state the exact `go X.YY` value (in the review preamble or working notes). Apply version-gated advice only when it matches this baseline (e.g. fuzz tests Go 1.18+, loop-variable capture pre-Go 1.22, `ArtifactDir()` optional on Go 1.26+).

2. **Read surrounding tests** — For each `*_test.go` (or benchmark/fuzz file) in scope, read full test functions and any table `struct{...}` / helpers they use, not only the diff hunk.  
   **Pass:** At least one full `func Test...` / `func Benchmark...` / `func Fuzz...` (or helper it calls) containing the change was read per in-scope file.

3. **Scope the checklist** — Decide which [Review Checklist](#review-checklist) rows apply (table-driven structure, parallelism, HTTP, golden files, mocks). Open [references/structure.md](references/structure.md) and/or [references/mocking.md](references/mocking.md) for those topics; skip rows N/A to the diff with a one-line reason (e.g. “no `t.Parallel` in change”).  
   **Pass:** The review (or working notes) lists which checklist themes you applied, or marks themes N/A with a diff-tied reason.

4. **Pre-report verification** — for each finding: the actual test code was read on disk (not only the diff), surrounding context and helpers were checked, “missing” claims were checked against callers and framework wiring, “unused” claims against a reference search, and “wrong” is distinguished from “different style”.  
   **Pass:** every reported finding meets these checks; findings that fail them are dropped or downgraded.

## Hard gates (same sequence, shorter)

| Step | Objective pass condition |
| --- | --- |
| 1 | `go X.YY` from `go.mod` is recorded before version-specific test advice. |
| 2 | Full enclosing test (or helper it uses) read per in-scope test file, not diff-only. |
| 3 | In-scope checklist themes listed or N/A with diff-tied reason; references opened as needed. |
| 4 | Pre-report verification (step 4) done for every reported issue. |

## Output Format

Report findings as:

```text
[FILE:LINE] ISSUE_TITLE
Severity: Critical | Major | Minor | Informational
Description of the issue and why it matters.
```

> **В e2e-потоке (`before_create_tests.md`, раздел «Код-ревью автотестов»)** итог оформляется не так: файл `.claude/qa/tasks/<KEY>/08-code-review.md` на русском, таблица замечаний `RV-N` с важностью блокер / важно / мелочь и проходами R1–R4 (этот скилл — проход R3). Сопоставление шкал: Critical → блокер, Major → важно, Minor / Informational → мелочь.

## Quick Reference

| Issue Type | Reference |
|------------|-----------|
| Test structure, naming | [references/structure.md](references/structure.md) |
| Mocking, interfaces | [references/mocking.md](references/mocking.md) |

## Review Checklist

- [ ] Tests are table-driven with clear case names
- [ ] Subtests use t.Run for parallel execution
- [ ] Test names describe behavior, not implementation
- [ ] Errors include got/want with descriptive message
- [ ] Cleanup registered with t.Cleanup
- [ ] Parallel tests don't share mutable state
- [ ] Mocks use interfaces defined in test file
- [ ] Coverage includes edge cases and error paths
- [ ] Performance-critical functions have `Benchmark*` tests
- [ ] Input parsers/validators have `Fuzz*` tests (Go 1.18+)
- [ ] HTTP handlers tested with `httptest.NewRequest`/`httptest.NewRecorder`
- [ ] Golden file tests use `testdata/*.golden` pattern with `-update` flag
- [ ] Merged multi-table histories (e.g. ListImports async + legacy) assert/dedup by composite key `id + url`, not bare `id` — independent sequences collide
- [ ] Code on `t.Cleanup` path uses `db.MustExecCleanup` / cleanup-pool only — no qaravai `Rows`/`Exec`/`DAO.List` (Allure step → panic)
- [ ] Expected validation text taken from generated validation code (`*.pb.validate.go` / protovalidate), not from task wording (in the e2e flow `before_create_tests.md` — only if the code matches the requirement; otherwise it is `LC-N`, not a test issue)
- [ ] Computed flags (e.g. `is_active`) reviewed against implementation; dependent ordering, `hide_expired` and comments updated together
- [ ] Fixture pools (clusters/KPIs) exclude busy data and keep reserve ≥ number of cases using the pool
- [ ] Exact ID assertions only for data isolated from concurrent pipelines; otherwise `Contains` + own ids
- [ ] "Non-existent" ids use `math.MaxInt64` (or just-deleted rows), not round numbers that may exist on STG
- [ ] New field/feature has a positive-path test through the real handler; fixtures written directly to DB are arrangement only and cannot catch the handler no longer persisting the field
- [ ] File-rejection tests assert the specific error reason for the specific expected-invalid row, not "any checked_with_error with a non-empty error file"
- [ ] Each row of a case matrix has its own unique `CaseID` (one shared ID maps N scenarios onto one Allure/Bugston case — row failures are not attributable)
- [ ] SQL filters on nullable columns handle NULL explicitly (`(col IS NULL OR col NOT LIKE ...)`), not bare `col NOT LIKE ...` / `col != ...`
- [ ] DAO query/delete options guard empty args (fallback to `col IS NULL`, never drop the filter); new DAOs take functional options (`opts ...option.Select`), not hardcoded per-call filters
- [ ] New external service clients are registered in `plugin.go` with `qaravai.WithServiceConfig` (S2S `x-o3-s2s`) like the existing ones
- [ ] Expectations that hold only for a specific shared-env RTC/config value assert that precondition explicitly in setup (fail fast with an environment message)
- [ ] Pagination over undocumented cursor/page-size semantics is robust to any server behavior (dedupe by set, cap over unique items, exit when a page adds nothing new); a counter that duplicates the slice-length condition is removed
- [ ] **No Jira/task keys in code** — comments, identifiers, Title/Description/Story/Step, assert/Skip/Fatalf/log messages must not contain keys like `FCOM-3156`, `ABC-123` (traceability lives in the MR/branch/task folder, not in source)

## Critical Patterns

### Cross-table ID comparison (merged histories)

```go
// BAD — ids from async_import.imports and promo_item_import are independent sequences
ids := itemIDs(resp.GetItems())
t.Require().NotContains(ids, foreign.ID)
seen[item.GetId()] = struct{}{}

// GOOD — same key as pagination dedup: id + file_source_url
key := fmt.Sprintf("%d:%s", item.GetId(), item.GetFileSourceUrl())
seen[key] = struct{}{}
// or find legacy by unique file_path / url in fixtures
```

**Severity: Major** — bare-id asserts cause false failures when a valid legacy row shares an id with an async row.

### Table-Driven Tests

```go
// BAD - repetitive
func TestAdd(t *testing.T) {
    if Add(1, 2) != 3 {
        t.Error("wrong")
    }
    if Add(0, 0) != 0 {
        t.Error("wrong")
    }
}

// GOOD
func TestAdd(t *testing.T) {
    tests := []struct {
        name     string
        a, b     int
        want     int
    }{
        {"positive numbers", 1, 2, 3},
        {"zeros", 0, 0, 0},
        {"negative", -1, 1, 0},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := Add(tt.a, tt.b)
            if got != tt.want {
                t.Errorf("Add(%d, %d) = %d, want %d", tt.a, tt.b, got, tt.want)
            }
        })
    }
}
```

### Error Messages

```go
// BAD
if got != want {
    t.Error("wrong result")
}

// GOOD
if got != want {
    t.Errorf("GetUser(%d) = %v, want %v", id, got, want)
}

// For complex types
if diff := cmp.Diff(want, got); diff != "" {
    t.Errorf("GetUser() mismatch (-want +got):\n%s", diff)
}
```

### Parallel Tests

```go
func TestFoo(t *testing.T) {
    tests := []struct{...}

    for _, tt := range tests {
        tt := tt  // capture (not needed Go 1.22+)
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel()
            // test code
        })
    }
}
```

### Cleanup

```go
// BAD - manual cleanup, skipped on failure
func TestWithTempFile(t *testing.T) {
    f, _ := os.CreateTemp("", "test")
    defer os.Remove(f.Name())  // skipped if test panics
}

// GOOD
func TestWithTempFile(t *testing.T) {
    f, _ := os.CreateTemp("", "test")
    t.Cleanup(func() {
        os.Remove(f.Name())
    })
}
```

## Additional Patterns

### Benchmarks
```go
func BenchmarkProcess(b *testing.B) {
    data := generateTestData(1000)
    b.ResetTimer()

    for i := 0; i < b.N; i++ {
        Process(data)
    }
}

// Run: go test -bench=BenchmarkProcess -benchmem
```

### Fuzz Tests (Go 1.18+)
```go
func FuzzParseInput(f *testing.F) {
    // Seed corpus
    f.Add(`{"name": "test"}`)
    f.Add(``)
    f.Add(`{invalid}`)

    f.Fuzz(func(t *testing.T, input string) {
        result, err := ParseInput(input)
        if err != nil {
            return // invalid input is expected
        }
        // If parsing succeeded, re-encoding should work
        if _, err := json.Marshal(result); err != nil {
            t.Errorf("Marshal after Parse: %v", err)
        }
    })
}

// Run: go test -fuzz=FuzzParseInput -fuzztime=30s
```

### HTTP Handler Tests
```go
func TestHandler(t *testing.T) {
    srv := NewServer(mockDeps)

    req := httptest.NewRequest("GET", "/api/users/123", nil)
    w := httptest.NewRecorder()

    srv.ServeHTTP(w, req)

    if w.Code != http.StatusOK {
        t.Errorf("status = %d, want %d", w.Code, http.StatusOK)
    }
}
```

### Golden Files
```go
var update = flag.Bool("update", false, "update golden files")

func TestRender(t *testing.T) {
    got := Render(input)
    golden := filepath.Join("testdata", t.Name()+".golden")

    if *update {
        if err := os.WriteFile(golden, got, 0644); err != nil {
            t.Fatalf("writing golden file: %v", err)
        }
    }

    want, err := os.ReadFile(golden)
    if err != nil {
        t.Fatalf("reading golden file: %v (run with -update to create)", err)
    }
    if !bytes.Equal(got, want) {
        t.Errorf("output mismatch:\ngot:\n%s\nwant:\n%s", got, want)
    }
}
```

## Anti-Patterns

### 1. Testing Internal Implementation

```go
// BAD - tests private state
func TestUser(t *testing.T) {
    u := NewUser("alice")
    if u.id != 1 {  // testing internal field
        t.Error("wrong id")
    }
}

// GOOD - tests behavior
func TestUser(t *testing.T) {
    u := NewUser("alice")
    if u.ID() != 1 {
        t.Error("wrong ID")
    }
}
```

### 2. Shared Mutable State

```go
// BAD - tests interfere with each other
var testDB = setupDB()

func TestA(t *testing.T) {
    t.Parallel()
    testDB.Insert(...)  // race!
}

// GOOD - isolated per test
func TestA(t *testing.T) {
    db := setupTestDB(t)
    t.Cleanup(func() { db.Close() })
    db.Insert(...)
}
```

### 3. Assertions Without Context

```go
// BAD
assert.Equal(t, want, got)  // "expected X got Y" - which test?

// GOOD
assert.Equal(t, want, got, "user name after update")
```

## When to Load References

- Reviewing test file structure → structure.md
- Reviewing mock implementations → mocking.md

## Review Questions

1. Are tests table-driven with named cases?
2. Do error messages include input, got, and want?
3. Are parallel tests isolated (no shared state)?
4. Is cleanup done via t.Cleanup?
5. Do tests verify behavior, not implementation?
6. Do negative tests (NotFound / InvalidArgument under existing data) create their own fixtures instead of relying on shared STG data?
7. Does every requirement point map to a test through the exact entry point the requirement names (not an equivalent path, helper-injected role, or combined-only scenario)?

## Специфика ревью e2e-тестов этого репозитория (testo + qaravai)

### Требования, реализация и тесты — три источника истины

- Сверять ожидания с кодом сервиса под тестом (например `eams-promo-service`), а не только с Jira и интуицией. Если тест закрепляет поведение, расходящееся с реализацией или задачей, — это замечание со ссылкой на файл реализации.
- **В e2e-потоке (`before_create_tests.md`)** ожидание берётся из требований (и одобренного файла кейсов); код сервиса — источник ожидания, только если совпадает с требованием. Расхождение кода сервиса с требованием — логический конфликт `LC-N` / кандидат в дефекты в файле кейсов, а не замечание к тесту. Замечание к тесту — когда тест расходится с одобренным кейсом.
- Тексты валидаций брать из `pkg/.../*.pb.validate.go` или protovalidate. Пример: `val <= 0 || val > 1000` даёт `value must be inside range (0, 1000]`, а не `greater than 0`. Значения `0` и `-1` попадают в один класс — дублировать кейсы не нужно; расхождение с задачей — кандидат в дефекты (в e2e-потоке — `LC-N`). В Jira агент ничего не фиксирует никогда: готовит файл бага для вставки (`defect-reports`), публикует пользователь.
- Вычисляемые поля (`is_active`) проверять по формуле реализации: `DeletedAt == nil && date_from <= at && at <= date_to`. Вместе с трактовкой обновлять зависимые ожидания: порядок сортировки, `hide_expired`, комментарии и заголовки тестов.
- Сортировку и пагинацию выводить из SQL: `ActiveFirst`, затем `date_from DESC`, `date_to DESC`, `id DESC`. При смене семантики искать все тесты, завязанные на порядок (`grep` по ID фикстур), а не только упавший.
- Каждому пункту задачи — тест через **ту точку входа, что названа в задаче**. «Эквивалентный» путь (цена через повторный импорт вместо требуемого `UpdatePromoItemByCommerceV2`) проходит даже при регрессии в named RPC (пример — треды `!53`). Если сервис ещё не реализовал контракт — отложить кейс отдельной карточкой, не подменять сценарий.
- Если требование меняет поведение, искать **старые тесты, утверждающие прежнее поведение** (`TestStartedPromoNotEditable` против нового «успех после старта») и сверять их в том же MR: противоречащий тест — либо обновляется, либо фиксируется расхождение в задаче.
- Проверять права только через пользовательскую точку входа с каждой ролью. Хелпер с уже подставленным флагом/claim (`RunAsyncImport` с `HasPromoMarketerRole=true`) обходит определение ролей — тест зелёный даже при регрессии авторизации.
- Сценарий из отдельного пункта задачи не покрывать только комбинацией с другим сценарием. И ассертить все следствия (например, `need_approve` у удалённой строки), а не только первичный эффект (`DeletedAt`) — иначе регресс во вторичном поведении невидим.
- Открытая семантика в задаче (ожидание для ещё не описанного состояния) не закрывается догадкой: ожидаемый результат фиксируется в задаче, кейс добавляется после уточнения.

### Изоляция данных на общем STG

- «Занятые» данные (чужие неудалённые записи) исключать из пулов фикстур, а не только из основного набора: иначе `promo_kpi_no_overlaps` или лишние id в ассертах.
- `Exact`-ассерты (`ElementsMatch` по ID) — только для данных, защищённых от параллельных пайплайнов. Иначе `Contains` + сверка своих id.
- Синтетические `category×cluster` использовать для проверок «пусто/не матчится», но только если сервис фильтрует по полю, а не джойнит справочник. Проверять по SQL реализации.
- **Данные для «не матчится» сверять с полным правилом подбора в SQL сервиса**, включая wildcard-правила (категория «Все категории» = 10 матчит промо любой категории) и отсутствие фильтра по создателю: тест, рассчитанный «моё промо не сматчится», падает от чужого промо с wildcard-категорией на том же дне. Проверять попадание в правилo по всем его веткам, не только по основной.
- Параллельные сьюты со случайными/широкими датами могут пересечься друг с другом на общем STG (оценка вероятности на прогон, а не «маловероятно»): общие дни и кластеры делать уникальными для сьюта или синхронизировать через BeforeAll.
- «Заведомо несуществующие» id — `math.MaxInt64 - i` или только что удалённые строки, а не круглые числа.
- Негативный кейс не должен зависеть от наполненности общей базы. Если задача требует `NotFound` при **непустой** таблице или `InvalidArgument` для SKU, у которого **есть** история, — тест обязан сам создать контрольную строку (DAO + `CreateOnce`/`t.Cleanup`) и удалить её по `id` после проверки. Тест без фикстуры (`duplicate_skus = 42` ниоткуда) на чистом STG может целиком пропуститься или закрепить не то состояние данных (пример — ревью `!23` в `eams-promo-predprosrok-e2e`).
- Проверить, что каждый кейс закрепляет именно то состояние данных, которое сформулировано в задаче: если ожидание зависит от наличия/отсутствия записей — фикстура переводит таблицу в это состояние явно, а не надеется на текущее наполнение STG.
- Пул фикстур: константа запаса ≥ числа кейсов + резерв, в комментарии — разбивка по кейсам, иначе BeforeAll падает без запаса.
- Ожидание, верное только при определённом значении RTC/конфига на стенде (кейсы «бюджеты строк не заполнены → бюджет акции = 150к» требуют `default_budget >= 150000`), проверять предусловие явно в сетапе: прочитать значение и `t.Require().GreaterOrEqual(threshold, constants.DefaultBudget, ...)` с сообщением про окружение, а не только `> 0`. Иначе при другом значении RTC тесты падают «ошибкой окружения, а не SUT», и её разбирают по логам.
- Выборка данных из БД должна зеркалить предикат сервиса, от которого зависят ассерты: `FindSKUCategories` без условия по дедлайну может вернуть SKU с `need_approve=false`, и ассерты на согласование упадут на данных стенда, а не из-за регресса. Дешёвая альтернатива — предусловие в шаге подготовки: прочитать дедлайн и проверить его ассертом с сообщением про данные стенда.
- Относительные даты (`T-N`) считать от одного якоря, зафиксированного раз на тест (`now := time.Now()` в начале), а не вызывать `time.Now()` в каждой функции-хелпере: тест, пересёкший полночь между созданием данных и вызовом ручки, падает ложно (флейк на границе суток, пример — `promoDay` в `!53`).
- Ожидание дат из ответа сравнивать как дату (день/месяц/год или `DayStartUTC` с обеих сторон), не точным `time.Time.Equal` — нормализация секунд/локали на стороне сервиса даёт 60 пустых попыток опроса.

### Фикстуры и cleanup

- `CreateOnce` / `CleanupPromos` / `t.Cleanup` — только на внешний `t` теста; данные, созданные в `allure.Step`, чистятся на `t` шага и удаляются раньше ручки.
- В `t.Cleanup` — только `db.MustExecCleanup`/cleanup-pool; `allure.Step`, `pg.Exec`, `DAO.List` там паникуют.
- Специализированный `ListBy*` / `Get(id)` вместо `option.SelectInclude` — замечание. `DAO.Delete` через `pg.Exec` в `t.Cleanup` — замечание: `WHERE` собирает `option.Delete`, выполняет `MustExecCleanup`.
- `t.Parallel()` + `defer` удаления фикстур несовместимы: только `CreateOnce`/`t.Cleanup`.
- **Cleanup с не-fatal ошибками (`t.Errorf` вместо `t.Fatalf`) молча копит данные на STG** — падение DELETE не валит тест. Поэтому SQL cleanup проверять отдельно от прогона: единый `PlaceholderFormat` во всех билдерах (вложенные `Sqlizer` не перенумеровывают плейсхолдеры — `?` рядом с `$n` в CTE = синтаксическая ошибка Postgres, тест при этом зелёный); при сомнении — последовательные DELETE по `RETURNING id` вместо CTE.
- Компилируемость cleanup-кода проверять наравне с тестами, по версии `go` в `go.mod` репо: `new(time.Now().UTC())` (выражение в `new`) собирается только с Go 1.26 (`go 1.26` в go.mod); при `go` ниже 1.26 — ошибка `requires go1.26 or later`, там корректно `now := time.Now().UTC(); ...(&now)`.

### SQL-запросы в тестах и хелперах

- Фильтр по nullable-колонке вида `login NOT LIKE ...` / `col != ...` при `col IS NULL` даёт NULL — строки молча выпадают из выборки, и тест сообщает «на STG нет данных» без реальной причины. Писать `(col IS NULL OR col NOT LIKE ...)` либо подтвердить по схеме/данным, что колонка всегда NOT NULL.

### DAO-опции (internal/db/option)

- Паттерн: функциональные опции над squirrel (`type Select func(squirrel.SelectBuilder) squirrel.SelectBuilder`), доступ через `option.SelectInclude` / `option.DeleteOpt` / `option.UpdateOpt`; DAO применяет циклом `for _, o := range options { qb = o(qb) }`. Новый DAO не заводить с жёстко зашитыми фильтрами (`CountBySkus(skus)`) — параметризовать опциями (`Count(opts ...option.Select)` + опция `BySkus(...)`); агрегат без фильтра (`MaxDuplicateSKU`) опциям не нужен, `count(*)` держать SQL-агрегатом, не тянуть строки в память ради len().
- Guard от пустых аргументов обязателен в delete-опциях: пустой список/строка → fallback `Eq{col: nil}` (`col IS NULL` — такой DELETE ничего не удалит) с комментарием-причиной. Голый `qb.Where(squirrel.Eq{col: ids})` с пустым слайсом или пустой строкой — массовое удаление на общем STG (пример: `cleanup.FilesByName("")` удалил бы все файлы). Вариант «пустые аргументы → вернуть builder без фильтра» запрещён: фильтр молча исчезает (в репо-источнике паттерна так ошибочно сделаны `BySKU`/`ByContractID` для delete).
- Двойная защита: guard в опции + проверка на уровне DAO (`Delete` без опций → `t.Fatalf`).
- Слои опций не плодить впрок: update-опции (`UpdateOpt.SetMap`) заводить, когда появился первый реальный UPDATE, а не заранее — неиспользуемый слой = мёртвый код (замечание по этому же скиллу).
- Типизированные опции вместо сырых строк: `OrderByIDDesc()`, а не `OrderBy("created_at DESC")` — строковый SQL в сигнатуре опции не проверяется компилятором.

### Контракт и ожидаемые коды ошибок

- Ожидаемый HTTP/gRPC статус подтверждать маппингом в реализации или живым прогоном, а не словами задачи: gRPC `InvalidArgument` за HTTP-фасадом может приехать как 400, а тест ждёт 500. Живой прогон (`go test`, grpcurl/curl на STG) по умолчанию делает пользователь: агент готовит команду (сам запускает только по просьбе, S12). Код и текст ошибки — из кода сервиса, как и тексты валидаций; в e2e-потоке — только если код совпадает с требованием, иначе `LC-N` (см. выше).
- Негативный тест на отклонение файла не должен принимать «любой» `checked_with_error` с непустым файлом ошибок и нулём строк: файл могут отклонить из-за другого поля, и тест пройдёт, не проверив сценарий. Ассерт — конкретная причина для конкретно ожидаемо-невалидной строки в XLSX с ошибками (как TC-IMP-007 проверяет причину для 3P). Контрольные данные, подобранные «по истории» (когда-то были невалидны), проверять на актуальность в подготовке (например через Item Source), а не считать валидность по умолчанию.
- Позитивный путь нового функционала (новое сохраняемое поле, новый статус) проверять через реальную ручку: запись товаров/состояний напрямую в БД — только подготовка (arrangement), она не ловит регрессию «ручка перестала сохранять поле». Нужен тест успешного импорта/создания с проверкой сохранённого значения каждой строки, иначе негативные сценарии зелёные при сломанной записи (кейс marketplace_id в MR 20: все новые проверки пропускали сценарий с NULL).

### Гигиена go.mod и CI

- Прямая зависимость, которую не импортирует ни один файл (`grep -r` по модулю), — замечание: `go mod tidy` (уйдёт в indirect или исчезнет). Проверять по фактическому импорту, не по названию.
- Временные пины окружения в CI (`OVERRIDE_MESHVERSION=<feature-branch>`) — проверять, что: (1) пин описан как временный и будет снят после релиза (без этого все пайплайны ветки ходят на застывшую версию сервиса и маскируют регрессии в других сьютах); (2) зависимости, появившиеся в тестах (новый сервис-партнёр, alias отчёта), реально доступны на STG.

### Стиль и дублирование

- **Ключи задач Jira в коде запрещены** (`FCOM-3156`, `ABC-123` и т.п.): не в комментариях, именах (`TestFCOM3156…`, `fcom3156Login`), константах, Title/Description/Story/`allure.Step`, сообщениях `Require`/`Skipf`/`Fatalf`/`Logf`. Связь с задачей — ветка `release/<KEY>`, MR и папка `.claude/qa/tasks/<KEY>/`, не исходники. Находка — замечание (важно); в новом коде — блокер до правки.

```go
// BAD
// FCOM-3156: проверяем, что бюджет строки не заполнен
t.Title("FCOM-3156: бюджет строки пустой → бюджет акции по умолчанию")
t.Require().Equal(want, got, "FCOM-3156: бюджет акции")

// GOOD
// При пустых бюджетах строк ожидаем бюджет акции из RTC default_budget.
t.Title("Пустые бюджеты строк → бюджет акции по умолчанию")
t.Require().Equal(want, got, "бюджет акции")
```

- Функция, используемая только внутри пакета, не экспортируется (`DownloadReportFile` → `downloadReportFile`).
- Одинаковое во всех кейсах поле таблицы (`Sign` во всех вариантах) — константа или вынос из структуры кейса, а не копипаста.
- Повторяющаяся пара/цепочка шагов в 3+ тестах («заказать экспорт → скачать файл») — хелпер в `internal/steps/`, а не копипаста.
- Справочные данные, не меняющиеся в течение сьюта (список категорий, кластеров), читать один раз в `BeforeAll`: чтение на каждый кейс = лишние Allure-шаги и лишние запросы к Postgres при узком пуле (например `MaxConns=2` в eams-promo-service-e2e).
- Мёртвый код и хрупкая пагинация — замечание: счётчик, дублирующий прирост `len(среза)`, и эвристика «короткая страница = данных больше нет» (`received < batchSize`) ломаются, если сервер режет выдачу не ровно по запрошенному `batch_size` (семантика `last_sku`/`batch_size` в прото часто не задокументирована — поля без комментариев), а при не двигающемся курсоре пул заполняется дублями и тратит кап на повторы. Устойчивый шаблон: дедупликация через set, кап по уникальным элементам, выход, когда страница не добавила ни одного нового; недостижимые при таких константах страницы/константы — убрать. Пример: `availabilitySKUs` (`item_source.go`).

### Подключение новых внешних сервисов

- Новый клиент внешнего сервиса регистрировать в `plugin.go` с `qaravai.WithServiceConfig` (S2S-заголовок `x-o3-s2s`) так же, как существующие: сверять список создаваемых клиентов (`grpc.go`) с регистрациями. Незарегистрированный клиент ходит без S2S (дефолтный `ServiceConfig` пуст → стратегия `""` → `Disabled()`) — падение `Unauthenticated` на подготовке данных, если сервис S2S требует (если не требует — зафиксировать это решение комментарием).
- Требует ли целевой сервис S2S, проверять по коду его потребителей, а не гадать: scratch `DialServiceContext` подписывает любой исходящий gRPC автоматически (`s2sauth` PerRPCCredentials; `insecure` — только транспорт, подпись не отключает), поэтому если продовый потребитель подписывается, цель почти наверняка работает с S2S. В downstream токену нужна ITC-связка «виртуальный сервис e2e → целевой сервис» — её никто не создавал «заодно»; `AuthStrategySign` строгий (нет секрета или связки → тест падает на выдаче токена), локально спасает `S2S_TOKEN` (он приоритетнее выдачи через API). Первый прогон можно страховать `AuthStrategyTrySign`.

### Тест-дизайн и устойчивость

- Два кейса, проверяющих почти одно правило (KPI без подходящего промо vs KPI двух категорий), — слить в более сильный сценарий (например, «несколько подходящих промо к одному KPI»), а не дублировать.
- Быстрые тесты после записи в БД — проверить ожидание eventual consistency: сервис-партнёр/база могут отвечать дольше, чем выполняется тест. Опрос через `qaravai.Eventually` (S10 общих правил), а не мгновенный ассерт; `utils.Wait` в новом коде не использовать. Готовые `steps.*Until` (`ListPromosUntil`, `ListPromosUntilMatch`) — обёртки над устаревшим `utils.Wait`: не рекомендовать, в новом коде — `qaravai.Eventually`.

### Структура и переиспользование

- Общие хелперы и фабрики (`assertChangedPrice`, `importApprover`), нужные более чем одному файлу сьюта, живут в `helpers.go` пакета, а не в файле одного из тестов; повторяющийся в каждом тесте сетап (`FindSKUCategories + UniqueGeo + ClusterIDsByName` ×7) выносится в один хелпер, возвращающий готовые значения.
- Перед написанием хелпера/DAO-функции — `grep` по `internal/db`: метод может уже существовать (`UpdateDates` в `promo.go`), дубликат — замечание.
- SQL-фрагменты с алиасами и подзапросами — на уровне `internal/db/option`, не в сьютах; захардкоженный алиас (`pi`) обязателен к комментарию, если опция работает только в связке с конкретным базовым запросом.
- Константы: роли и RTC-флаги сервиса — раздельные блоки в `internal/constants` с комментариями; литерал строки, встретившийся третий раз, — в константу, старые места использования — заменить там же.
- Дублирующийся хелпер пропуска по RTC-флагу (`requireEnabledRTC` в двух сьютах) — вынести в общий пакет.

### Единообразие с репо (конвенция без записи в доке — тоже конвенция)

Принцип: в новом сьюте пишем **как соседи по репо**, а не как удобно здесь и
сейчас. Прежде чем писать «по-новому» — `grep` по соседним сьютам: как здесь
называют, ассертят, строят фикстуры. Отступление от сложившегося паттерна —
замечание того же веса, что и нарушение записанного правила. Риск: свежий
suite изобретает локальный стиль, и репо превращается в лоскутное одеяло, где
каждое правило существует в трёх вариантах (пример — новый
`discount_split_count_handler` в MR 26 `eams-promo-predprosrok-e2e`).

Измерения, которые держим едиными (чек-лист ревью нового сьюта):

| Измерение | Что сверять с соседями |
|---|---|
| Allure-метаданные | Title/Description/Story: язык, форма «условие → ожидание», Story = `<Метод>: <группа>` |
| Шаги Allure | одинаковые формулировки («Подготовка данных» / «Вызов ручки» / «Проверка ответа»), а не «сетапим/дергаем» в каждом сьюте по-своему |
| Имена | `Test<X>` + `Cases<X>()` + `Param<X>` строго совпадают (S7); префиксы хелперов по роли (`create*`, `add*`, `assert*`, `build*`); один глагол для одной сущности во всём репо |
| Структура кейса | `Title` первым, ожидания `Want*`; одинаковый порядок полей во всех кейс-структурах |
| Порядок шагов | подготовка → вызов → верификация; один тест — один сценарий |
| Константы | «несуществующий ID», статусы, magic numbers — в `internal/constants`; одинаковые сентинелы для одинаковых целей |
| Фикстуры | один способ создать сущность для одной цели (DAO `CreateOnce` vs raw INSERT vs ручка); один builder на таблицу; даты — только репозиторный хелпер (`dates.MskDayStart`), один якорь `now` на тест |
| Cleanup | один паттерн (`t.Cleanup` + `cleanup.X` / `MustExecCleanup`), одинаковые имена cleanup-хелперов |
| Ассерты | `t.Require` vs `t.Assert` по одному правилу (предусловия — fatal, проверки — нет); сравнение дат через `DayStart` везде; один паттерн разбора ошибок (`status.FromError` + `codes`) |
| Раскладка | имена sub-suite = области проверки из файла кейсов (SET-префиксы); регистрация сьютов одинаковым способом |
| Док-файлы (AGENTS.md/CLAUDE.md) | одинаковый формат правил: правило + пример + ссылка |

Таблица — что сверять; конкретные правила по каждой теме — в своих секциях
этого скилла (даты, cleanup, Allure, изоляция и т.д.).


### Allure

- Кратко: Title — сценарий по-русски, до ~90 символов, без жаргона («корни»), без метода; формулировка — по смыслу следствия, а не действия («После повторного импорта цены согласование сохранено», а не «повторный импорт не сбрасывает…»); Description — по шаблону S5 общих правил (без ID кейса); `Epic`/`Feature` не используются; пустые doc-комментарии (`// T ...` без текста) — убрать.
- Подробные правила Title/Story — в скилле `creating-qaravai-testo-tests` (`references/title-story-rules.md`, `references/allure-formatting.md`); Story — `<Метод>: <группа>` (название метода ручки в Story обязательно — по нему ищут прогон конкретной ручки).
- В TableTest Description должен быть верен для **каждой** строки матрицы: если строки начинают с разных предусловий (импорт до/после старта), шаги либо параметризуются вместе с Title, либо описывают общий контур.
- В матрице кейсов (`...Cases`) у каждой строки свой уникальный `CaseID`, а `Title` начинается с него: один ID на несколько строк матрицы маппится в Allure/Bugston на один кейс, и падение конкретной строки нельзя однозначно атрибутировать (кейс `marketplaceOverdraftCases` в MR 20 против `approveByMarketplaceCases` с уникальными ID). Если кейс зарегистрирован в файле кейсов с пронумерованными строками («ст. 1–5»), суффиксовать ID номером строки (`TC-MP-023-1…5`) — связь с зарегистрированным кейсом сохраняется, атрибуция становится однозначной.

### Качество и понятность текстов

Применяй скилл **`qa-text-quality`** (`../../qa-text-quality/SKILL.md`) к изменённым
комментариям, Title/Description/Story/Step, сообщениям assert/Skip/Fatalf и логам.

Для каждого замечания укажи:
- файл и строку;
- текущую формулировку;
- почему она непонятна, неточна или с жаргоном;
- предложенную замену.

Отделяй **фактическую ошибку** описания поведения от **стилистики**.
Не предлагай менять ожидаемые тексты ошибок сервиса «для читаемости».

### Ревью-бот и документация

- Замечания CodeAssistant проверять по дереву: `git diff --name-only` (generated pb в диффе), `git check-ignore` (цепочка `.gitignore`). Без контекста — помечать невалидными, не «соглашаться на всякий случай».
- Находку агента проверять перед тем, как чинить: предпосылка может быть верна, а вывод — нет (пример: «`received` всегда равен приросту `len(skus)`» — верно, но вывод «цикл гарантированно завершается после первой страницы» — нет: полная страница в `batchSize` ведёт на следующую страницу по курсору). Библиотечную семантику (qaravai, testo, scratch) сверять по исходникам в GOMODCACHE модуля: `go doc <sym>`, `docs/` внутри модуля, сгенерированный код (`AuthStrategy.Disabled()` для пустой стратегии и т.п.). Подтверждённую часть находки фиксировать отдельно от опровергнутой — не переписывать вывод целиком.
- AI-review видит качество кода, но не сверяет «пункт задачи ↔ тест ↔ точку входа»: в `!53` при оценке «низкий риск» были пропущены тест-«эквивалент» вместо требуемого RPC, права через хелпер с подставленной ролью и сценарий, покрытый только комбинацией. Проверку покрытия задачи делай вручную, по пунктам задачи.
- Комментарии в тестах не должны расходиться с поведением; при смене трактовки обновлять их в том же MR.

### Формат итога ревью

- `[FILE:LINE] ISSUE`, Severity, валидно/невалидно, ссылка на реализацию или Jira.
- В e2e-потоке (`before_create_tests.md`) — не эта схема, а таблица `RV-N` в `.claude/qa/tasks/<KEY>/08-code-review.md` (см. «Output Format»).
- Для тредов MR — черновик ответа с фактом из кода, а не «согласен/не согласен». Находку агента, выносимую отдельным комментарием в тред MR, начинать с префикса `Находка агента:` — так видно, что комментарий подготовлен агентом, а не написан ревьюером вручную. Сам агент в тредах MR не отвечает без одобрения пользователя (действие вовне). В Jira агент не пишет никогда: баг — файл для вставки по `defect-reports`, публикует пользователь.

### Перед сдачей правок

- Проверка по S12 общих правил: `gofumpt`/`goimports`, `go build ./...`, `go vet ./...`, `make lint` (в e2e-репо он запускает golangci-lint против origin/master). Прогон на стенде по умолчанию запускает пользователь, агент отдаёт команду (S12).
