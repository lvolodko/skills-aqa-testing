# fresh-tools-skills

Набор [Claude Code](https://claude.com/claude-code)-скиллов по тестированию и QA: от теории
и техник тест-дизайна до написания e2e-автотестов на Go (testo + qaravai) и ревью
производительности SQL

Каждый скилл — отдельная папка с `SKILL.md` (frontmatter `name`/`description` + инструкции
для агента) и, где нужно, папкой `references/` с углублёнными материалами.

## Как пользоваться

Claude Code находит скиллы в `.claude/skills/<name>/SKILL.md`. Скиллы из этого репозитория
лежат в `skills/`, поэтому подключите их одним из способов:

**Симлинком (рекомендуется — репозиторий остаётся источником правды):**

```bash
SRC=/path/to/fresh-tools-skills          # клон этого репозитория
DST=${DST:-$HOME/.claude/skills}         # или <проект>/.claude/skills
mkdir -p "$DST"
find "$SRC/skills" -name SKILL.md | while read -r f; do
  name=$(sed -n 's/^name: *//p' "$f" | head -1)   # имя ссылки = name из frontmatter
  if [ -e "$DST/$name" ] && [ ! -L "$DST/$name" ]; then
    echo "skip $name: в $DST уже есть папка с таким именем"; continue
  fi
  ln -sfn "$(dirname "$f")" "$DST/$name"
done
```

Скрипт находит и вложенные скиллы (например `go-testing-code-review` внутри `creating-qaravai-testo-tests`).

**Или копированием** нужных папок в `.claude/skills/`.

После подключения агент подхватывает скилл автоматически по `description` при
подходящем запросе (у каждого скилла заданы триггерные слова) либо явным вызовом
`/skill-name`.

## Скиллы

### Теория и база

| Скилл | О чём |
| --- | --- |
| [`software-testing-fundamentals`](skills/е2е/software-testing-fundamentals/SKILL.md) | Жизненный цикл тестирования (STLC), принципы, виды и направления тестирования, справочник определений. |

### Анализ требований и тест-дизайн

| Скилл | О чём |
| --- | --- |
| [`requirements-testing`](skills/е2е/requirements-testing/SKILL.md) | Ревью документации и требований на тестируемость: уровни/типы требований, ограничения, 10 свойств хорошего требования, типичные ошибки. |
| [`test-design-techniques`](skills/е2е/test-design-techniques/SKILL.md) | Техники тест-дизайна: позитивные/негативные кейсы, EP, BVA, таблицы решений, переходы состояний, domain testing, pairwise (с примерами и данными), exploratory, root cause analysis. |
| [`effective-test-checks`](skills/е2е/effective-test-checks/SKILL.md) | Чек-листы, тест-кейсы и наборы кейсов, логика эффективных проверок, типичные ошибки, вердикты выполнения. Примеры техник и данные для pairwise — в `test-design-techniques`. |
| [`rnd-test-scenarios`](skills/е2е/rnd-test-scenarios/SKILL.md) | Тестовые сценарии из большой RnD-страницы/ТЗ (в том числе параметризированные для e2e): реконструкция вложенных таблиц БТ, SET-наборы со стабильными ID, открытые вопросы Q-N и стоп-кран, параметризация «один файл — много вариантов» (негатив-контроль, поиск по ключу), уровни проверки, QA-ручки, трассируемость в sub-suite и TableTest. |

### Дефекты, планирование, автоматизация

| Скилл | О чём |
| --- | --- |
| [`defect-reports`](skills/е2е/defect-reports/SKILL.md) | Написание и ревью баг-репортов: термины, анатомия отчёта, формулировка summary, шаги воспроизведения, severity vs priority, жизненный цикл, типичные ошибки; двухслойный формат (слой для аналитика + слой для разработчика) для баг-репорта в Jira. |
| [`test-session-report`](skills/е2е/test-session-report/SKILL.md) | Итоговый отчёт о сессии тестирования для JIT/чата: стенд с коммитами, таблица проверок с колонкой «Как проверялось» и явным итогом, сводка находок с доказательствами, «не проверено», «что проверить на проде». |
| [`test-planning-workload`](skills/е2е/test-planning-workload/SKILL.md) | Тест-план, оценка трудозатрат, entry/exit criteria, итоговый go/no-go по плану. Отчёт о сессии тестирования — `test-session-report`. |
| [`test-automation`](skills/е2е/test-automation/SKILL.md) | Стратегия автоматизации: когда оправдана, ROI/окупаемость, риски, автоматизируемые кейсы, flaky, технологии (DDT, KDT, BDD, record & playback). |
| [`endpoint-prod-usage-check`](skills/е2е/endpoint-prod-usage-check/SKILL.md) | Проверка, реально ли используется ручка/зависимость (таблица, kafka-топик, внешний метод) в prod и STG: метрики хендлеров, трейсы/логи, «данные как доказательство», фоновые write-пути и kafka-консьюмеры (по offset и consumer-группам), потребители по ITC (relations + resources) и GitLab с контрольной проверкой поиска. Запускать перед созданием тест-кейсов, если ручка не новая; вывод («Prod usage: …») прикладывается к набору кейсов. |

### Инженерные скиллы (Go / SQL / e2e)

| Скилл | О чём |
| --- | --- |
| [`creating-qaravai-testo-tests`](skills/е2е/creating-qaravai-testo-tests/SKILL.md) | Написание и расширение e2e-автотестов на Go поверх **testo** + **qaravai**: suite-иерархия, TableTest-матрицы, gRPC/HTTP/Postgres-фикстуры, async-импорт, Allure-форматирование. |
| [`qa-text-quality`](skills/е2е/qa-text-quality/SKILL.md) | Понятные тексты автотестов: комментарии, Title/Description/Story, шаги Allure, сообщения assert/Skip/log; без жаргона; подключается из creating-qaravai-testo-tests и go-testing-code-review. |
| [`go-testing-code-review`](skills/е2е/creating-qaravai-testo-tests/go-testing-code-review-1.0.0/SKILL.md) | Ревью Go-тестов: table-driven, assertions, покрытие, а также e2e-специфика testo/qaravai (контракт сервиса, изоляция данных на STG, cleanup, Allure). Вложен в `creating-qaravai-testo-tests`. |
| [`api-test-architecture`](skills/е2е/api-test-architecture/SKILL.md) | **Общие правила** API e2e-автотестов на Go (testo + qaravai) для любого e2e-репозитория команды, без UI-тестов: раскладка, шаблон suite и теста, метаданные Allure, имена шагов, TableTest, данные и cleanup, проверка сборки, запреты и порядок, по которому агент пишет автотесты сам. |
| [`test-data-preparation`](skills/е2е/test-data-preparation/SKILL.md) | Подготовка тестовых данных по блокам кейсов: инвентарь предусловий, выбор источника (живой вызов / async-импорт / DB-фикстура / read-only данные окружения), переиспользование хелперов и DAO, роли через claims, дедлайны через даты фикстуры, cleanup на общем STG, честное «нет информации»; коллегия по подготовке данных на крупных задачах. |
| [`sql-query-performance-review`](skills/е2е/sql-query-performance-review/SKILL.md) | Ревью производительности SQL и методика perf-тестирования: антипаттерны (N+1, `SELECT *`, OFFSET, неиндексированные фильтры), чтение `EXPLAIN (ANALYZE, BUFFERS)`, тестирование объёмов, squirrel/pgx/qaravai DAO. |

### Dev-скиллы

| Скилл | О чём |
| --- | --- |
| [`ticket-how-to-test`](skills/dev/ticket-how-to-test/SKILL.md) | Готовит How To Test для Jira-задачи текущей git-ветки: ключ из ветки, сверка постановки с фактической реализацией, черновик (сводка, как тестировал разработчик, техническое, связанный функционал, отклонения) и запись только поля How To Test в JIT после согласования. |

### Публичные (прошли проверку)

Скиллы из открытых репозиториев, прошедшие проверку панелью скиллов FCOM-3051 (лицензия, отсутствие
скриптов и сетевых действий, соответствие глобальным правилам). Файлы скопированы без изменений; рядом —
`LICENSE` (MIT) и `SOURCE.md` (источник, коммит, оценки панели, ограничения, что исключено). Глобальные
правила пользователя и скиллы команды главнее этих скиллов. Скрипт подключения выше линкует и их
(конфликтов имён с `~/.claude/skills` на 2026-12-04 нет).

| Скилл | Источник | Медиана панели | Зачем взят / ограничения |
| --- | --- | --- | --- |
| [`decision-table-test-design`](skills/public/decision-table-test-design/SKILL.md) | testland/qa, MIT | 77 | Процедура таблиц решений (2^n, схлопывание, невозможные комбинации) для матриц правил; база тест-дизайна — `test-design-techniques` + `effective-test-checks`. |
| [`idempotency-test-author`](skills/public/idempotency-test-author/SKILL.md) | testland/qa, MIT | 65 | Рецепты «дубль параллельно» и replay для консьюмеров/повторных импортов; утверждение «при Kafka EOS тесты идемпотентности не обязательны» неверно для побочных эффектов в Postgres. Основной — `async-messaging-testing`. |
| [`ci-failure-triage`](skills/public/ci-failure-triage/SKILL.md) | testland/qa, MIT | 72.3 | Порядок правил first-match, блок «Not classified as», вердикт `undetermined`. Основной — `test-failure-triage`. |
| [`bug-report-template`](skills/public/bug-report-template/SKILL.md) | testland/qa, MIT | 71 | Маркеры `[GAP]`, воспроизводимость `X/Y`, поток «из CI-падения». **Ничего не заводить и не комментировать в трекере без одобрения пользователя**; баг-репорты — на русском по `defect-reports` (он основной). |
| [`condition-based-waiting`](skills/public/condition-based-waiting/SKILL.md) | obra/superpowers, MIT (только файл `condition-based-waiting.md`) | 62 | Ожидание по условию вместо пауз; `SKILL.md` написан командой: на общем STG — дефолты `qaravai.Eventually` (10 попыток × 2 с, 30 с), а не «опрос каждые 10 мс». Скрипты `systematic-debugging` не взяты. |

Прошли гейты, но не взяты (не скопированы): `test-case-ideation-from-story` (медиана 69.2),
`test-isolation-patterns` (67.7), `kafka-consumer-tests` (60), `negative-test-generator` (56.9 — ниже порога,
плюс атакующие нагрузки без оговорки про общий STG). Из исключённых файлов скопированных скиллов —
`evals/` (фикстуры с `npm test`/`npx`) и `.tessl-plugin/plugin.json`.

## Помечены на удаление

Критерий: hard-gate FAIL или медиана взвешенной оценки панели FCOM-3051 ниже 60. Ничего не удалено —
**решение за пользователем**.

| Скилл | Где лежит | Оценка панели | Причина | Что вместо |
| --- | --- | --- | --- | --- |
| `eams-promo-e2e-architecture` | этот репо, `skills/е2е/`; симлинк в `~/.claude/skills` | медиана 56.9 (SJ1 40) | Установлен глобально, срабатывал на «eams-promo» в чужом репо: в `eams-promo-predprosrok-e2e` минимум 6 утверждений карты ложны. В своём репо `eams-promo-service-e2e` карта точна. Описание сужено до этого репо. | `api-test-architecture` + `creating-qaravai-testo-tests` + `.claude/qa/service-map/`; либо перенести в `eams-promo-service-e2e/.claude/skills/` |
| samber `golang-testing` | `~/.agents/skills/golang-testing`, симлинк из `~/.claude/skills` (файлы не правились) | медиана 52.3 | «table tests MUST use `t.Run`» и build tags противоречат TableTest-контракту testo; `paths: **/*.go` срабатывает на e2e-коде; WARN G3: `allowed-tools Bash(git:*)`, `gotests@latest` | `api-test-architecture` (e2e), `go-service-unit-tests` (unit) |
| samber `golang-stretchr-testify` | не установлен (только скачанная копия) | медиана 63.1 (SJ1 60) — выше порога, в список внесён как рекомендация | Не устанавливать: жизненный цикл testify-suite не совпадает с testo; WARN G3 как у `golang-testing` | словарь ассертов testify уже доступен через `t.Require()` testo-allure |
| `negative-test-generator` (testland) | не установлен, не скопирован | медиана 56.9 | Ниже порога; rate-limit и атакующие нагрузки (SQLi/SSRF) без оговорки про общий STG | `test-design-techniques`, `effective-test-checks` |
| naodeng `test-code-review` | не установлен (скачанная копия) | — (FAIL G1) | Лицензия PolyForm Noncommercial | `go-testing-code-review` |
| PramodDutta `grpc-testing` | не установлен (скачанная копия) | ~31 (калибровка) | Шаблонная заглушка (`// Example grpc pattern`) | `grpc-api-testing` |
| obra `systematic-debugging` (кроме `condition-based-waiting.md`) | не установлен (скачанная копия) | — (FAIL G2) | `root-cause-tracing.md` велит запускать `find-polluter.sh` (`npm test` по файлам) | `test-failure-triage`; принцип ожидания — `skills/public/condition-based-waiting` |

## Структура репозитория

```
skills/
  е2е/                      # QA-скиллы
    <skill-name>/
      SKILL.md              # описание и инструкции для агента
      references/           # углублённые материалы по темам скилла
    creating-qaravai-testo-tests/
      SKILL.md
      before_create_tests.md
      references/
      go-testing-code-review-1.0.0/   # вложенный скилл + свои references
    api-test-architecture/
      SKILL.md              # общие правила e2e для всех репо
  dev/                      # инженерные/dev-скиллы
    ticket-how-to-test/
      SKILL.md
  public/                   # публичные скиллы, прошедшие проверку (файлы без изменений)
    <skill-name>/
      SKILL.md              # оригинал (у condition-based-waiting — адаптация команды)
      references/           # оригинальные материалы, если есть
      LICENSE               # лицензия upstream (MIT)
      SOURCE.md             # источник, коммит, оценки панели, ограничения, что исключено
    condition-based-waiting/
      SKILL.md
      condition-based-waiting.md   # оригинальный файл obra/superpowers
      LICENSE
      SOURCE.md
```
