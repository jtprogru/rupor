# 02 — Модель контента

- **Статус:** зафиксировано
- **Milestone:** M0 (ADR-001 из ТЗ)
- **Покрывает:** раздел 6.2 ТЗ; FR-2, FR-4, FR-14 (модельный уровень); фундамент для FR-5/FR-6
- **Смежные файлы:** [01-architecture.md](01-architecture.md) (D-05), [04-adapters.md](04-adapters.md), [05-adapter-telegram.md](05-adapter-telegram.md), [06-adapter-vk.md](06-adapter-vk.md), [17-mirroring.md](17-mirroring.md)

## 1. Идея

Пост хранится **не** в разметке какой-либо площадки, а во внутреннем lossless-формате: плоский текст + массив entity-аннотаций, по образу Telegram entities. Из этой модели детерминированно рендерится HTML для Telegram Bot API, plain text для VK, markdown для git-блога (v1.x) и preview для UI. Конвертация «markdown → HTML → plain» через строковые замены — неиссякаемый источник багов с вложенным форматированием и экранированием; entity-модель решает это один раз на уровне типа данных, а каждый адаптер реализует только свой сериализатор.

## 2. Типы entity (закрытый список v1)

Набор сознательно ограничен пересечением возможностей Telegram и типового блога (FR-2). Расширение списка — правка этого файла + решение в журнале [01-architecture.md](01-architecture.md).

| Тип | Значение | Доп. поля |
|---|---|---|
| `bold` | жирный | — |
| `italic` | курсив | — |
| `strikethrough` | зачёркнутый | — |
| `code` | моноширинный (inline) | — |
| `pre` | блок кода | `language` (опционально; идентификатор языка по паттерну `[A-Za-z0-9_+#.-]{1,64}` — значение попадает в разметку площадок ([05-adapter-telegram.md](05-adapter-telegram.md) §3), поэтому валидируется) |
| `blockquote` | цитата | — |
| `link` | гиперссылка | `url` (обязательно; абсолютный http/https URL) |
| `spoiler` | спойлер | — |

## 3. JSON-представление

Entity сериализуется в JSON-объект `{type, offset, length, url?, language?}`. В хранилище ([03-storage.md](03-storage.md)) колонка `posts.entities` содержит JSON-массив таких объектов; текст — отдельная колонка `posts.text`.

Пример. Пост «Вышел rupor 1.0 — подробности в блоге» с жирным «rupor 1.0» и ссылкой на «блоге»:

```json
{
  "text": "Вышел rupor 1.0 — подробности в блоге",
  "entities": [
    {"type": "bold", "offset": 6, "length": 9},
    {"type": "link", "offset": 33, "length": 5, "url": "https://jtprogru.dev/posts/rupor-1-0/"}
  ]
}
```

Пример блока кода с языком:

```json
{"type": "pre", "offset": 0, "length": 27, "language": "go"}
```

## 4. Go-типы (`internal/core`)

```go
type EntityType string

const (
    EntityBold          EntityType = "bold"
    EntityItalic        EntityType = "italic"
    EntityStrikethrough EntityType = "strikethrough"
    EntityCode          EntityType = "code"
    EntityPre           EntityType = "pre"
    EntityBlockquote    EntityType = "blockquote"
    EntityLink          EntityType = "link"
    EntitySpoiler       EntityType = "spoiler"
)

// Entity — аннотация форматирования поверх плоского текста.
// Offset и Length измеряются в рунах (юникод-кодпоинтах), см. раздел 5.
type Entity struct {
    Type     EntityType `json:"type"`
    Offset   int        `json:"offset"`
    Length   int        `json:"length"`
    URL      string     `json:"url,omitempty"`      // только для link
    Language string     `json:"language,omitempty"` // только для pre
}

// Content — внутренняя lossless-модель текста поста.
type Content struct {
    Text     string   `json:"text"`
    Entities []Entity `json:"entities"`
}
```

## 5. Оффсеты и юникод

`Offset`/`Length` считаются в **рунах** (юникод-кодпоинтах), не в байтах и не в UTF-16 code units. Обоснование (D-05): руны платформонезависимы и естественны для Go (`[]rune(text)`); Telegram Bot API считает entities в UTF-16 — эта конверсия выполняется **внутри Telegram-адаптера** и нигде больше ([05-adapter-telegram.md](05-adapter-telegram.md)). Эмодзи вне BMP (например 🚀) — одна руна, но два UTF-16 code unit; тесты конверсии обязаны покрывать этот случай.

## 6. Инварианты и валидация

`Content` валиден, когда выполняются все условия (проверяет `core.ValidateContent`, вызывается при сохранении поста и при приёме через API):

1. Для каждой entity: `Offset >= 0`, `Length > 0`, `Offset+Length <= len([]rune(Text))`.
2. `Type` — один из восьми типов раздела 2; `url` присутствует тогда и только тогда, когда `type == "link"`, и является абсолютным `http`/`https`-URL — проверяет сам `ValidateContent`, а не только конвертер из редактора: `Content` приходит и напрямую через API/CLI, минуя Tiptap, и `javascript:`-URL не должен пройти этим путём; `language` допустим только при `type == "pre"` и соответствует паттерну раздела 2.
3. Entities отсортированы по `Offset` (при равенстве — по `Length` по убыванию); сериализация всегда пишет в этом порядке.
4. Две entity одного типа не пересекаются (соседние диапазоны одного типа должны быть слиты на этапе конвертации из редактора).
5. Entity типов `code` и `pre` не пересекаются ни с какими другими entity: внутри моноширинного текста другого форматирования не бывает.
6. Entity разных типов из остального набора могут вкладываться и пересекаться свободно (как в Telegram).
7. Анти-DoS-лимиты модели (не платформенные): `len([]rune(Text)) <= 65536`, `len(Entities) <= 500`. Платформенные лимиты строже и проверяются адаптерами (`Validate`/`Capabilities`); лимиты модели защищают рендер и хранилище от патологически больших payload'ов через API.

Нарушение любого инварианта — ошибка валидации `422` на уровне API, пост не сохраняется.

## 7. Хештеги

Хештеги — **отдельное поле поста** (`[]string`, без символа `#`, в хранилище — JSON-массив), не часть `Content` (FR-4). Правила подстановки при рендере: адаптер добавляет хештеги в конец текста отдельным абзацем (`\n\n#tag1 #tag2 …`) **до** проверки лимитов длины — хештеги входят в лимит площадки и в счётчики FR-6. Порядок — как ввёл автор. Автодополнение из истории — забота UI ([11-web-ui.md](11-web-ui.md)), модель просто хранит список.

## 8. Контракт рендера и деградация форматирования (FR-14)

Каждый адаптер реализует свой сериализатор `Content → текст площадки` ([04-adapters.md](04-adapters.md)). Для entity, которые площадка не поддерживает (по `Capabilities.SupportedEntities`), применяется режим деградации — настройка per-платформа:

| Режим | Поведение | Дефолт для |
|---|---|---|
| `strip` | убрать аннотацию, оставить чистый текст; для `link` — текст + URL в скобках, если URL не совпадает с текстом | VK |
| `unicode` | псевдо-форматирование через юникод-символы (Mathematical Bold и т.п.); только для `bold`/`italic`; остальные типы деградируют как `strip` | никого; включается осознанно (не-цель 4 ТЗ) |
| `markdown-literal` | оставить символы разметки как есть (`**жирный**`) | площадок v1 нет; задел под git-блог |

Деградация — общая функция ядра `core.Degrade(c Content, supported []EntityType, mode DegradationMode) Content`, чтобы адаптеры не дублировали логику; адаптер вызывает её перед своей сериализацией. Результат деградации виден в preview (FR-5) — это часть контракта честности.

## 9. Конвертации на границах системы

| Конвертация | Где живёт | Когда |
|---|---|---|
| Документ Tiptap (JSON) → `Content` | `internal/web` (сервер, при приёме формы) | M1; единственный источник `Content` из UI |
| `Content` → HTML Bot API | Telegram-адаптер | M1 |
| `Content` → plain text (strip) | ядро (`Degrade`) + VK-адаптер | M2 |
| Telegram entities (UTF-16) → `Content` | `internal/adapter/telegram` (обратная конверсия) | v1.x, зеркалирование FR-21 |
| Markdown (+frontmatter) → `Content` | `internal/core` или CLI-слой | M4, `rupor publish --file` |
| `Content` → markdown | адаптер git-блога | v1.x–v2 |

Каждая конвертация обязана иметь table-driven тесты на: вложенное форматирование, пересекающиеся entities, эмодзи вне BMP, ссылки с юникодом в тексте.

## 10. Приёмочные критерии

- [ ] FR-2: все восемь типов entity создаются в редакторе, переживают round-trip «редактор → API → SQLite → API → редактор» без потерь и публикуются в Telegram с корректным форматированием.
- [ ] FR-4: хештеги хранятся отдельным полем, при публикации добавляются в конец поста и учитываются в счётчиках длины.
- [ ] FR-14: пост с жирным текстом при публикации в VK с режимом `strip` (дефолт) выходит чистым текстом без символов разметки; при явно включённом `unicode` — псевдо-жирным; preview в обоих случаях совпадает с результатом.
- [ ] Инварианты раздела 6 покрыты юнит-тестами `ValidateContent` (включая пересечение одного типа, `code` внутри `bold`, entity за границей текста).
- [ ] `ValidateContent` отвергает `link` с не-http(s) URL (`javascript:…`, относительный путь) и `pre` с `language` вне паттерна — `422` через API без участия Tiptap-конвертера.
- [ ] Конверсия рун → UTF-16 в Telegram-адаптере покрыта тестом с эмодзи вне BMP.
