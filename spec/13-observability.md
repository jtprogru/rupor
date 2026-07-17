# 13 — Наблюдаемость

- **Статус:** зафиксировано
- **Milestone:** M0 (каркас), пополняется по milestone'ам
- **Покрывает:** NFR-3; FR-24 (health площадок); решение D-14
- **Смежные файлы:** [07-publishing.md](07-publishing.md), [08-scheduler.md](08-scheduler.md), [10-api.md](10-api.md), [14-config.md](14-config.md), [21-notifications.md](21-notifications.md)

## 1. Логи

Логирование — `log/slog` из stdlib, без сторонних логгеров. Настройка централизована в `internal/obs` ([01-architecture.md](01-architecture.md) §3): формат `text | json` и уровень — из конфига `logging.format` / `logging.level` ([14-config.md](14-config.md)); handler создаётся один раз при старте и передаётся компонентам через wiring в `cmd/rupor`.

Канонические поля каждой записи: `time`, `level`, `msg`, `component` — источник записи из фиксированного словаря (`api | core | scheduler | store | media | notify | stats | audit | adapter.telegram | adapter.vk | …`). Контекстные поля, добавляемые там, где применимы: `post_id`, `publication_id`, `platform`, `attempt`, `duration_ms`, `error`. Имена полей — единые по всему коду; новые поля добавляются в этот список, а не изобретаются на месте.

Секреты в логи не попадают никогда (NFR-2): все записи проходят через slog-редактор из [12-security.md](12-security.md), который маскирует значения секретных ключей конфига и расшифрованные credentials площадок на любом уровне, включая `debug`. Содержимое постов в логи тоже не пишется — только идентификаторы.

Правило уровней:

- `debug` — детали HTTP-обменов с площадками: метод, URL, код ответа, длительность; без тел запросов/ответов, в которых могут быть токены.
- `info` — события жизненного цикла: пост создан/запланирован/опубликован, задача публикации `done`, старт/стоп планировщика и сервера.
- `warn` — ретраи (`retry_wait` с причиной и номером попытки), rate limit площадки, деградации (промах кэша медиа, «опубликован с опозданием»).
- `error` — permanent-ошибки задач публикации и внутренние сбои (ошибка SQLite, паника воркера, невозможность записать медиа).

Access-лог HTTP — одна строка на запрос на уровне `info`: `method`, `path`, `status`, `duration_ms`. Query string в лог **не пишется** — в ней бывают поисковые строки автора (FR-23), это лишние персональные данные в логах.

## 2. Метрики (D-14)

Экспорт через `prometheus/client_golang` (D-14), регистрация и хендлер `/metrics` — в `internal/obs`. Таблица ниже — **полный канонический список метрик v1**; остальные файлы спеки ([07-publishing.md](07-publishing.md), [08-scheduler.md](08-scheduler.md)) ссылаются сюда и не определяют собственных имён. Новая метрика = правка этой таблицы.

| Имя | Тип | Лейблы | Что измеряет |
|---|---|---|---|
| `rupor_publications_total` | counter | `platform`, `status="done\|failed"` | Завершённые (терминальные) задачи публикации |
| `rupor_publication_attempts_total` | counter | `platform`, `result="success\|retryable\|rate_limited\|permanent"` | Попытки публикации по исходам ([07-publishing.md](07-publishing.md) §2) |
| `rupor_publish_duration_seconds` | histogram | `platform` | Длительность вызова `Publish` адаптера; бакеты 0.1–30 s |
| `rupor_adapter_errors_total` | counter | `platform`, `kind` | Ошибки адаптеров по классификации `error_kind` |
| `rupor_queue_depth` | gauge | `state="scheduled_posts\|due_publications\|retry_wait"` | Глубина очереди; обновляется на каждом тике планировщика |
| `rupor_scheduler_tick_duration_seconds` | histogram | — | Длительность полного тика планировщика ([08-scheduler.md](08-scheduler.md) §2) |
| `rupor_scheduler_last_tick_timestamp_seconds` | gauge | — | Unix-время последнего завершённого тика; основа алерта «планировщик умер» |
| `rupor_account_health` | gauge | `platform`, `account_id` | Здоровье аккаунта площадки: 1 = ok, 0 = error (FR-24) |
| `rupor_http_requests_total` | counter | `method`, `route`, `code` | HTTP-запросы к API и UI |
| `rupor_http_request_duration_seconds` | histogram | `route` | Длительность обработки HTTP-запроса |
| `rupor_notifications_total` | counter | `channel="telegram\|email\|webhook"`, `result="ok\|error"` | Отправки уведомлений о сбоях публикации ([21-notifications.md](21-notifications.md) §4) |
| `rupor_stats_collect_total` | counter | `platform`, `result="ok\|error"` | Циклы сбора статистики аудитории, M4 ([22-analytics.md](22-analytics.md) §4) |
| `rupor_audit_events_total` | counter | `action` | Записанные события аудит-журнала, M4+ ([23-audit-log.md](23-audit-log.md) §3 — словарь `action` закрыт) |
| `go_*`, `process_*` | — | — | Стандартные коллекторы client_golang (goroutines, GC, RSS, FDs) |

**Кардинальность.** Значения лейблов — только из фиксированных словарей: `platform` — ключи adapter registry, `status`/`result`/`kind`/`state` — закрытые enum'ы, `route` — **шаблон** пути (`/api/v1/posts/{id}`), никогда не сырой путь. Идентификаторы постов и публикаций в лейблы не попадают. Единственное исключение — `account_id` в `rupor_account_health`: аккаунтов единицы, кардинальность фиксирована и мала.

## 3. Health-эндпоинты

- `GET /healthz` — liveness: всегда `200 OK`, пока процесс жив и HTTP-слой отвечает; никаких проверок зависимостей — падение SQLite не повод убивать процесс рестарт-петлёй.
- `GET /readyz` — readiness: `200`, когда миграции применены ([03-storage.md](03-storage.md) §6) и хранилище отвечает на `SELECT 1` (сконфигурированный бэкенд, D-15); иначе `503` с причиной в теле.
- Оба эндпоинта живут **вне** `/api/v1` и не требуют аутентификации ([10-api.md](10-api.md)).
- `GET /metrics` — без аутентификации, но включается ключом `metrics.enabled` ([14-config.md](14-config.md)); при `false` отвечает `404`. Наружу за реверс-прокси `/metrics` не публикуется — скрейпить изнутри сети; рекомендация и примеры конфигов прокси — [15-deployment.md](15-deployment.md).

## 4. Health площадок (FR-24)

Фоновая проверка: `HealthChecker` прогоняет каждый аккаунт из `accounts` через дешёвый вызов адаптера (`getMe` для Telegram, `groups.getById` для VK — детали в файлах адаптеров) с периодом из ключа `health.check_interval` ([14-config.md](14-config.md), duration, дефолт `15m`; значение `"0"` выключает фоновую проверку).

Результат пишется в `accounts.health_status` / `health_error` / `health_checked_at` ([03-storage.md](03-storage.md) §2) и одновременно выставляет `rupor_account_health{platform, account_id}` в 1 или 0. Кнопка «Test» в настройках аккаунта (FR-24, `POST /api/v1/accounts/{id}/test`) выполняет **тот же код** проверки по требованию — расхождения между фоновым чеком и кнопкой быть не может по построению.

## 5. Готовые алерты

Примеры PromQL для документации деплоя (пороги — отправная точка, оператор подстраивает под себя):

```promql
# Планировщик молчит дольше двух интервалов поллинга (дефолт poll_interval = 5s)
time() - rupor_scheduler_last_tick_timestamp_seconds > 10

# Появились permanent-ошибки публикации за последние 15 минут
increase(rupor_publication_attempts_total{result="permanent"}[15m]) > 0

# Аккаунт площадки нездоров (протух токен и т.п.)
rupor_account_health == 0

# Очередь ретраев растёт полчаса подряд — площадка лежит или задачи не разгребаются
rupor_queue_depth{state="retry_wait"} > 0 and delta(rupor_queue_depth{state="retry_wait"}[30m]) > 0
```

## 6. Приёмочные критерии

- [ ] NFR-3: `/healthz`, `/readyz` и `/metrics` отвечают начиная с M0; `/readyz` возвращает `503` до применения миграций и `200` после.
- [ ] Каждая метрика из таблицы §2 существует в выводе `/metrics` и изменяется в интеграционном тесте: публикация через мок-адаптер двигает `rupor_publications_total`, `rupor_publication_attempts_total`, `rupor_publish_duration_seconds` и `rupor_queue_depth`.
- [ ] `metrics.enabled: false` отключает `/metrics` (404), не затрагивая `/healthz` и `/readyz`.
- [ ] `logging.format: json` даёт валидный JSON в каждой строке вывода (тест парсит весь вывод построчно); `text` — человекочитаемый формат slog.
- [ ] Access-лог запроса `GET /api/v1/posts?q=секретный+поиск` содержит `path=/api/v1/posts` и не содержит query string.
- [ ] Секреты (токены, `credentials_key`, password hash) не встречаются в логах ни на одном уровне, включая `debug` с логированием HTTP-обменов — совместно с тестом slog-редактора из [12-security.md](12-security.md).
- [ ] `route` в HTTP-метриках — шаблон (`/api/v1/posts/{id}`), а не сырой путь: тест дёргает два разных id и видит одну серию.
- [ ] Кнопка «Test» аккаунта и фоновый `HealthChecker` вызывают один и тот же код проверки; результат обоих виден в `accounts.health_*` и `rupor_account_health` (FR-24).
