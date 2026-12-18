# Two-layer report format (for team tickets)

A report has two different readers. The analyst and manager need to understand in ten seconds
what is broken, why it matters, and why it should be different — without classes, traces and
line numbers. The developer needs to reproduce the defect and find the code. Mixing both layers
drowns the first reader in code and leaves the second without steps. So the report is written
top-down: the business layer first, the developer layer under it.

Templates below are adapted for our stack: tickets go to **Jira (JIT)** and are filed by the user from the agent's paste-ready file (`defect-reports`, «Publishing to Jira»), task references are JIT
keys, evidence is an Allure run link (testo/qaravai e2e), SQL result, request/response body or
screenshot. Commits attach to the task automatically — do not duplicate commit links in the
report. No Jaeger/Kibana links — they do not exist in our workflow.

This layering extends the report anatomy in the SKILL.md; the severity/priority and
terminology rules there still apply.

## Which format for which situation

| Situation | Format |
|---|---|
| Implementation defect | **Layer 1 + Layer 2** (below) |
| Question to the analyst, docs vs code mismatch | Short: what I see → what docs say → what I propose. No steps, business language |
| Chat answer «what did you find» | Layer 1 only |
| Finding with no root cause or no control positive | Observation: what I see / why it matters / what I propose, marked `HYPOTHESIS`. Do not file a bug yet |

If the spec declares behavior the system cannot do, that is not a code defect but an
uncoordinated contract — the addressee is the analyst, not the developer.

## Layer 1 — for the analyst and manager

4–6 lines. Business language, no code, error codes or line numbers. Terms come from the task,
the spec and the team's speech, not from class names. Write it in the language the team
reports in (for us — Russian).

```
**<WHAT breaks — under which condition>**

Что вижу: <observed behavior in user/business words>
Чем плохо: <consequence: who suffers, what is lost>
Как должно быть: <expected> — по <спека, раздел>
Масштаб и что делать: <how many cases now; fix / backlog / question to analyst>
```

Check: can a person who did not see your session understand the essence from the title and
first three lines? If not — rewrite.

## Layer 2 — for the developer

Fits on one screen. Technical details beyond that go under a `<details>` spoiler.

```
**BUG. <WHAT exactly breaks> — <WHERE: service/method> — <under which condition>**

**Предусловия**
- <stend, task branches>
- <mocks/flags/state, without which it does not reproduce>

**Шаги воспроизведения**
1. <action with concrete URL and key body field>
2. <intermediate state check — DB/queue>
3. <action triggering the defect>
4. <where to look at the result>

**ОР** — <expected, verbatim values>
Основание: <spec link + section>, <reference method/contract>.

**ФР** — <actual, verbatim values>

**Причина:** <one line, human language>
**Fix:** <one line, where in the code the fix lives>

<Allure прогон / доказательство> · не тест-данные: <how proven the value was system-generated>
```

## Hard rules

1. **Exp always cites its source.** «Дата должна быть с часовым поясом» is not enough — cite the
   spec section or the reference method. Two or three sources are better: the task's spec, a
   reference/analogue method, a formal contract (OpenAPI/proto/schema).
2. **Every file, class, method, line mentioned is a clickable git link**, not a text path.
   Include the branch, otherwise the reader opens the default branch and sees different code.
3. **Exp and Rep are verbatim values**, not paraphrases — copy real strings from the request
   body, response or log.
4. **First screen without code.** Classes and mappings go to «Причина»/«Fix» in one line.
5. **The «не тест-данные» line is mandatory**: one phrase proving the value was produced by the
   system, not substituted by the tester.
6. **Attached evidence must be verified**: open the Allure link / SQL result before sending and
   make sure the claimed value is actually visible there.
7. **Scope before sending.** A defect found while testing a task is not automatically a defect
   of that task. Three checks: was this code changed in the task's MRs; is the behavior specific
   to our flow/partner; did the spec require changing it. Write the conclusion with reasoning,
   not a label. Inherited platform behavior goes to the analyst or backlog — filing it as a task
   defect blocks acceptance for old behavior.
8. **State the scale of the finding** — on how many real records it triggers now and may trigger
   later; no data — say so. Findings with zero current impact are written straight:
   «дефект есть, ущерба нет и не предвидится — в бэклог, задачу не блокирует».
9. **Assertions about consequences are checked like the defect itself.** «Будет конфликт»,
   «эталон требует Y», «метод не реализован» — each verified by one command (merge simulation,
   opening the spec, checking the counter) or marked as unverified. «Скорее всего» is
   unacceptable: either a fact with evidence, or an explicit `HYPOTHESIS`.

## Example (adapted domain)

```
**Даты публикации товара уходят партнёру без часового пояса**

Что вижу: при публикации товара партнёр X получает даты без часового пояса и в двух разных форматах.
Чем плохо: партнёр трактует время как своё локальное — расхождение до нескольких часов в витрине.
Как должно быть: дата с поясом +03:00, единый формат — по спеке партнёра X, пример П_09_02.
Масштаб и что делать: каждая публикация через новый адаптер; фикс в рамках задачи.

---

**BUG. Колбэк о публикации: даты уходят партнёру без часового пояса и в разных форматах**

**Предусловия**
- Стенд {STAND}, ветки `PROJ-123`: `catalog-service`, `partner-x-adapter`
- Адаптер задеплоен с виртуальным сервисом-моком (колбэк идёт на мок, партнёр метод ещё не реализовал)
- На моке стаб `POST /catalog/response` → 200

**Шаги воспроизведения**
1. Загрузить каталог: `POST {GATEWAY_URL}/partner-x-adapter/openapi/catalog/upload`,
   в теле `"creation": "2026-08-18T14:30:00"` → в ответе `batchId`
2. Проверить БД: `catalog.preactivation_product` → строка с `source=PARTNER_X`, `status=CREATED`
3. Активировать товар: `POST {CATALOG_SERVICE_URL}/openapi/pre-activation/product/activate`
   с `externalProductCode`, `batchId`, `publicationStatus=PUBLISHED`
4. Посмотреть тело запроса, ушедшего партнёру, — лог HTTP-клиента в прогоне

**ОР** — дата с часовым поясом, единый формат обоих полей, без долей секунды:
    "creation": "2026-08-18T14:53:34+03:00"
    "received": "2026-08-18T14:53:05+03:00"
Основание: эталонная интеграция с партнёром A (спека, раздел М_09_01, «мск +03:00»), пример
П_09_02 в спеке партнёра X (с `Z`), схема `DateTime` (доли секунды запрещены).

**ФР** — зоны нет ни у одного поля, форматы разные:
    "creation": "2026-08-18T14:53:34.866238"
    "received": "2026-08-18T14:53:05"

**Причина:** у партнёра A дата пересобирается по пути к партнёру, у партнёра X копируется как есть.
**Fix:** конвертировать `creation` и `received` так же, как в `autoupdate-service` [ссылка на метод].

Прогон [allure|<ссылка>] · не тест-данные: слал `14:30:00`, ушло `14:53:34.866238`.
```

Why the example works: layer 1 reads without code; the layer 2 title too; steps are reproducible
verbatim; Exp is backed by three sources; Rep is real strings; the cause is explained by
contrast with a working analogue; one line removes the test-data suspicion.

## Checklist

- [ ] Layer 1 present, no code; essence clear from title and three lines
- [ ] Layer 2 title: WHAT — WHERE — condition, no cause or fix inside
- [ ] Steps reproducible by someone who did not see the session (real URLs, key fields)
- [ ] Exp cites ≥2 sources
- [ ] Every file/class/line — clickable git link with branch
- [ ] Rep — verbatim values
- [ ] Cause separated from symptom; fix on its own line
- [ ] Evidence attached and opened (Allure, SQL, body, screenshot)
- [ ] «Не тест-данные» line present
- [ ] Scope determined with reasoning (task defect vs inherited behavior)
- [ ] Scale stated; zero scale written explicitly
- [ ] Assertions about consequences verified or marked unverified
- [ ] Layer 2 fits one screen
