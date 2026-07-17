# 04 — Контракт адаптера площадки

- **Статус:** зафиксировано
- **Milestone:** M1 (интерфейс), M4+ (новые адаптеры)
- **Покрывает:** FR-19, FR-13 (интерфейсный уровень), FR-14 (адаптерный уровень), FR-20
- **Смежные файлы:** [02-content-model.md](02-content-model.md), [05-adapter-telegram.md](05-adapter-telegram.md), [06-adapter-vk.md](06-adapter-vk.md), [07-publishing.md](07-publishing.md), [22-analytics.md](22-analytics.md)

## 1. Роль и границы

Адаптер — единственное место, где живёт знание о конкретной площадке: её API, лимиты, формат разметки, флоу загрузки медиа, коды ошибок. Ядро оперирует только внутренней моделью ([02-content-model.md](02-content-model.md)) и типами этого файла. Новая площадка = реализация интерфейса + регистрация в registry, без правок ядра (цель 6 ТЗ).

Адаптер **не** решает: когда публиковать (планировщик), сколько раз ретраить (пайплайн, [07-publishing.md](07-publishing.md)), где хранить результат (store). Адаптер решает: как отрендерить, как доставить, как классифицировать ошибку площадки.

## 2. Интерфейс (`internal/adapter`)

```go
// Adapter — контракт площадки. Реализация обязана быть безопасной
// для конкурентного использования (воркер-пул зовёт методы параллельно).
type Adapter interface {
    // Platform — ключ площадки: "telegram", "vk", ...
    Platform() string

    // Capabilities — статичное описание возможностей площадки.
    // Питает preview, счётчики длины и валидацию в UI (FR-5, FR-6).
    Capabilities() Capabilities

    // Validate — предупреждения ДО публикации: превышение лимитов,
    // неподдерживаемые entity, слишком много вложений. Warnings — не ошибки:
    // публикация возможна, но автор предупреждён (FR-6).
    Validate(post core.Post) []Warning

    // Render — детерминированный рендер внутренней модели в payload площадки.
    // Включает деградацию форматирования (core.Degrade), подстановку хештегов
    // и рекламной маркировки. Один и тот же Render обслуживает preview и публикацию.
    Render(post core.Post) (Payload, error)

    // Publish — доставка payload на площадку. Возвращает PostRef или ошибку,
    // обёрнутую в *adapter.Error с классификацией (раздел 4).
    Publish(ctx context.Context, acc Account, p Payload) (PostRef, error)

    // Edit / Delete — правка и удаление опубликованного (FR-15).
    // Если Capabilities().SupportsEdit == false, Edit возвращает ErrUnsupported.
    Edit(ctx context.Context, acc Account, ref PostRef, p Payload) error
    Delete(ctx context.Context, acc Account, ref PostRef) error
}

// Prober — опциональное расширение для идемпотентности (FR-13):
// перед ретраем после таймаута пайплайн проверяет, не дошёл ли пост.
// Реализуется, если API площадки позволяет (Telegram — нет надёжного способа
// для каналов, VK — wall.get по времени/тексту; детали в файлах адаптеров).
type Prober interface {
    Exists(ctx context.Context, acc Account, hint ExistsHint) (*PostRef, error)
}

// HealthChecker — проверка соединения кнопкой Test и фоновым health-чеком (FR-24).
type HealthChecker interface {
    CheckHealth(ctx context.Context, acc Account) error
}

// StatsProvider — опциональное расширение для аналитики аудитории (FR-27, 22-analytics.md):
// снимает метрики официальным API площадки. Площадка без StatsProvider
// в разделе статистики честно показывает «данные недоступны».
type StatsProvider interface {
    // AccountStats — метрики аккаунта (подписчики); вызывается сборщиком по интервалу.
    AccountStats(ctx context.Context, acc Account) (AccountStats, error)
    // PostStats — метрики опубликованного поста по PostRef.
    PostStats(ctx context.Context, acc Account, ref PostRef) (PostStats, error)
}
```

`Account` — расшифрованные credentials подключения (`internal/adapter`): `ID int64`, `Platform string`, `Params map[string]string` (для Telegram: `bot_token`, `chat_id`; для VK: `access_token`, `owner_id`). Схема params каждой площадки — в её файле спеки.

## 3. Типы

```go
// Capabilities — что умеет площадка. Заполняется константно в адаптере.
type Capabilities struct {
    MaxTextLen        int               // лимит текста без медиа; 0 = без лимита
    MaxCaptionLen     int               // лимит подписи к медиа; 0 = как MaxTextLen
    MaxAttachments    int               // максимум вложений на пост
    SupportedEntities []core.EntityType // подмножество типов из 02-content-model
    SupportsEdit      bool
    SupportsDelete    bool
    DefaultDegradation core.DegradationMode // дефолтный режим для неподдерживаемых entity (FR-14)
}

// Payload — результат Render: непрозрачное для ядра значение,
// которое понимает только Publish/Edit того же адаптера.
// Ядро payload не интерпретирует и не сохраняет — рендер выполняется
// заново при каждой попытке публикации (маркировка и контент берутся из поста).
type Payload interface {
    // PreviewText — текст «как будет на площадке» для FR-5 и счётчиков FR-6.
    PreviewText() string
}

// PostRef — ссылка на опубликованный пост на площадке.
type PostRef struct {
    ID  string // платформенный id (message_id Telegram, "owner_id_post_id" VK)
    URL string // прямая ссылка для UI; пустая, если площадка её не даёт
}

// Warning — предупреждение валидации (не блокирует публикацию).
type Warning struct {
    Code    string // машиночитаемый код: "text_too_long", "entity_unsupported", ...
    Message string // человекочитаемое сообщение для UI (русский)
}

// ExistsHint — данные для эвристического поиска «дошёл ли пост» (Prober.Exists, FR-13):
// точного ключа у площадок нет, поэтому ищем по содержимому и времени.
type ExistsHint struct {
    Text            string    // финальный текст поста (Payload.PreviewText той же попытки)
    AttachmentCount int       // число вложений
    NotBefore       time.Time // created_at публикации: посты старше не рассматриваются
}

// AccountStats / PostStats — снапшоты аудитории (FR-27, 22-analytics.md).
// Поля — указатели: nil = площадка метрику не отдаёт (Telegram Bot API
// не отдаёт просмотров постов) — UI отличает «недоступно» от нуля.
type AccountStats struct {
    Followers *int64
}

type PostStats struct {
    Views    *int64
    Likes    *int64
    Reposts  *int64
    Comments *int64
}
```

## 4. Классификация ошибок

Каждая ошибка `Publish`/`Edit`/`Delete` оборачивается в `*adapter.Error` — это единственный сигнал, по которому пайплайн ([07-publishing.md](07-publishing.md)) решает судьбу задачи:

```go
type ErrorKind string

const (
    ErrRetryable   ErrorKind = "retryable"    // сеть, таймаут, 5xx площадки → авторетрай с бэкоффом
    ErrRateLimited ErrorKind = "rate_limited" // 429/флуд-контроль → ретрай не раньше RetryAfter
    ErrPermanent   ErrorKind = "permanent"    // невалидный токен, нет прав, контент отвергнут → только ручной retry
)

type Error struct {
    Kind       ErrorKind
    RetryAfter time.Duration // только для ErrRateLimited
    Message    string        // причина для UI/лога (без секретов)
    Cause      error
}
```

Правило по умолчанию: всё неопознанное классифицируется как `ErrPermanent` — лучше остановиться и показать причину автору, чем молча долбить API площадки. Таблицы маппинга конкретных кодов — в файлах адаптеров ([05](05-adapter-telegram.md) §7, [06](06-adapter-vk.md) §6).

## 5. Registry

```go
// internal/adapter: реестр заполняется в cmd/rupor при старте — явно, без init()-магии.
func NewRegistry(adapters ...Adapter) *Registry
func (r *Registry) Get(platform string) (Adapter, bool)
func (r *Registry) All() []Adapter
```

Ключ — `Platform()`. Дубликат ключа при регистрации — паника при старте (ошибка программиста, не runtime-условие). UI строит список доступных площадок из `All()`, а чекбоксы конкретного поста — из пересечения с подключёнными аккаунтами.

## 6. Как Capabilities питает UI

- **Счётчики (FR-6):** UI берёт `MaxTextLen`/`MaxCaptionLen` выбранных площадок и показывает счётчик под каждой; длина считается по `PreviewText()` рендера (уже с хештегами и маркировкой), а не по исходному тексту.
- **Preview (FR-5):** `POST /api/v1/posts/preview` вызывает `Render` каждой выбранной площадки и возвращает `PreviewText()` + warnings из `Validate`.
- **Форма (FR-1):** при выборе площадки без `SupportsEdit` UI заранее показывает пометку «правка после публикации невозможна» (FR-15).
- **Вложения (FR-3):** минимальный `MaxAttachments` среди выбранных площадок ограничивает зону загрузки.

## 7. Как написать адаптер (чеклист; источник будущего docs/adapters.md)

1. Пакет `internal/adapter/<platform>`, тип, реализующий `Adapter`; `HealthChecker` обязателен, `Prober` и `StatsProvider` — по возможности API ([22-analytics.md](22-analytics.md) §3).
2. Заполнить `Capabilities` константно; каждое значение — со ссылкой на официальную документацию площадки и датой проверки.
3. Реализовать `Render`: вызвать `core.Degrade` с `SupportedEntities` и настроенным режимом, добавить хештеги и маркировку ([09-ads-marking.md](09-ads-marking.md)), сериализовать в формат площадки.
4. Классифицировать **все** известные ошибки API в таблицу `код → ErrorKind` (раздел 4); неизвестные — `ErrPermanent`.
5. HTTP-клиент — поверх stdlib `net/http` с таймаутами из конфига; SDK площадок не подключаем (allow-list зависимостей, [01-architecture.md](01-architecture.md) §6).
6. Тесты: table-driven на `Render` (вложенное форматирование, эмодзи вне BMP, лимиты, деградация), на маппинг ошибок; интеграционные — через `httptest`-мок API площадки, без сети.
7. Зарегистрировать в `cmd/rupor`, добавить схему `Account.Params` и процедуру подключения в файл спеки `spec/NN-adapter-<platform>.md`.

## 8. Кандидаты v1.x–v2 (FR-20)

| Площадка | Оценка сложности | Заметки |
|---|---|---|
| Mastodon/Fediverse | низкая | простое API со статусами, идеологически близко self-hosted аудитории; первый кандидат |
| Git-блог (Hugo) | низкая | `Content → markdown` + commit/push или webhook; не сетевая площадка, а файловый выхлоп |
| Bluesky (AT Protocol) | средняя | rich text через facets — ложится на entity-модель |
| Twitter/X | средняя | API платный — в доке честная пометка |
| Дзен, Boosty | неизвестно | публичного API нет/нестабилен; ждём спроса через issue |

Приоритет — по issue-голосованию, когда появятся внешние пользователи.

## 9. Приёмочные критерии

- [ ] FR-19: Telegram- и VK-адаптеры реализуют интерфейс раздела 2 без единого platform-specific типа в сигнатурах ядра; появление третьего адаптера (мок в тестах) не требует правок вне его пакета и `cmd/rupor`.
- [ ] FR-19: preview и счётчики UI построены исключительно на `Capabilities()` и `Render` — в коде UI нет захардкоженных лимитов площадок.
- [ ] FR-13: пайплайн перед автоматическим ретраем задачи, упавшей по таймауту, вызывает `Prober.Exists` (если реализован) и не создаёт дубль.
- [ ] FR-14: режим деградации настраивается per-платформа и применяется через общий `core.Degrade` (нет копий логики в адаптерах).
- [ ] Все ошибки адаптеров в тестах маппятся в один из трёх `ErrorKind`; неизвестный код ошибки площадки даёт `ErrPermanent`.
