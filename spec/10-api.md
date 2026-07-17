# 10 — HTTP API

- **Статус:** зафиксировано
- **Milestone:** M1 (ядро), M2–M3 (пополнение)
- **Покрывает:** раздел 7 ТЗ; серверная часть FR-1, FR-5, FR-6, FR-23, FR-24
- **Смежные файлы:** [02-content-model.md](02-content-model.md), [04-adapters.md](04-adapters.md), [07-publishing.md](07-publishing.md), [11-web-ui.md](11-web-ui.md), [12-security.md](12-security.md)

## 1. Принципы

REST поверх JSON (UTF-8), префикс `/api/v1`. Роутинг — stdlib `net/http` с паттернами Go 1.22 (`GET /api/v1/posts/{id}`), без внешнего роутера (D-03). Тела запросов и ответов — JSON; `Content-Type: application/json; charset=utf-8`. Тело любого JSON-запроса ограничено 1 МБ (`http.MaxBytesReader`) — превышение отдаёт `413 payload_too_large`; для multipart-загрузок действует отдельный лимит `media.max_upload_mb` ([12-security.md](12-security.md) §4).

Единый envelope ошибок для всех кодов 4xx/5xx:

```json
{"error": {"code": "validation_failed", "message": "erid обязателен для рекламного поста", "details": [{"field": "ad.erid", "message": "не может быть пустым"}]}}
```

`code` — машиночитаемый идентификатор (snake_case), `message` — человекочитаемый текст на русском для показа в UI, `details` — опциональный массив уточнений (при ошибках валидации — по полю на элемент).

Пагинация ленты — курсорная: `?limit=` (дефолт 20, максимум 100) + `?cursor=` (opaque-строка, внутри — `created_at` + `id` последнего элемента страницы: keyset-пагинация по паре, сортировка `created_at DESC, id DESC`, курсор стабилен и при совпадающих `created_at`). Offset-пагинации нет. Ответ любого списка:

```json
{"items": [...], "next_cursor": "eyJpZCI6NDF9"}
```

`next_cursor` отсутствует (или `null`) на последней странице; клиент передаёт его в следующий запрос как есть, не интерпретируя.

## 2. Аутентификация

Два равноправных механизма (раздел 7 ТЗ, детали и криптография — [12-security.md](12-security.md)):

- **Session cookie** для UI: выдаётся `POST /api/v1/auth/login`, атрибуты `HttpOnly`, `Secure`, `SameSite=Lax`. Все мутации (POST/PATCH/DELETE) под cookie требуют CSRF-токен; его отсутствие или несовпадение — `403 csrf_failed`.
- **Статический Bearer-токен** для автоматизации: `Authorization: Bearer <auth.api_token>` ([14-config.md](14-config.md)). CSRF-токен под Bearer не требуется. Пустой `auth.api_token` в конфиге полностью отключает Bearer-доступ. Сравнение токена — константное по времени; неудачные Bearer-попытки учитываются тем же rate limiter'ом, что и логин ([12-security.md](12-security.md) §4), — иначе статический токен перебирался бы без ограничений.

Запрос к любому `/api/v1/*` без валидной сессии и без валидного токена — `401 unauthorized`. `POST /api/v1/auth/login` защищён rate limit'ом (NFR-6, лимиты — [12-security.md](12-security.md)); превышение — `429 rate_limited`.

## 3. Представление поста в JSON

Одно каноничное представление для всех ответов API (значения статусов — из [07-publishing.md](07-publishing.md) §1–2, `content` — из [02-content-model.md](02-content-model.md) §3, поля — из [03-storage.md](03-storage.md); `ad.details` соответствует колонке `ad_details`):

```json
{
  "id": 42,
  "content": {
    "text": "Вышел rupor 1.0 — подробности в блоге",
    "entities": [
      {"type": "bold", "offset": 6, "length": 9},
      {"type": "link", "offset": 33, "length": 5, "url": "https://jtprogru.dev/posts/rupor-1-0/"}
    ]
  },
  "hashtags": ["golang", "selfhosted"],
  "ad": {"erid": "2VtzqwErid", "advertiser": "ООО Ромашка", "details": "ИНН 7700000000"},
  "status": "partially_published",
  "scheduled_at": null,
  "published_at": "2026-07-16T12:00:05Z",
  "created_at": "2026-07-16T11:58:00Z",
  "updated_at": "2026-07-16T12:00:07Z",
  "attachments": [
    {"id": 7, "mime": "image/jpeg", "width": 1280, "height": 720, "size_bytes": 245123, "position": 0, "url": "/api/v1/attachments/7/file"}
  ],
  "publications": [
    {"id": 101, "platform": "telegram", "account_id": 1, "status": "done", "platform_post_url": "https://t.me/mychannel/123", "error": null, "error_kind": null, "attempts": 1, "published_at": "2026-07-16T12:00:05Z"},
    {"id": 102, "platform": "vk", "account_id": 2, "status": "failed", "platform_post_url": null, "error": "invalid access token", "error_kind": "permanent", "attempts": 1, "published_at": null}
  ]
}
```

Для нерекламного поста `ad` равен `null`. Таймстампы — RFC 3339 UTC. `attachments[].url` — относительный путь маршрута отдачи файла `GET /api/v1/attachments/{id}/file` (§4); аутентификация на нём обязательна, как и на остальных `/api/v1`-endpoints.

## 4. Endpoints

Сводная таблица (детали и примеры — ниже):

| Метод и путь | Назначение | Milestone |
|---|---|---|
| `POST /api/v1/auth/login`, `POST /api/v1/auth/logout` | вход/выход | M1 |
| `POST /api/v1/posts` | создать пост (draft/schedule/publish) | M1 (schedule — M3) |
| `GET /api/v1/posts`, `GET /api/v1/posts/{id}` | лента с фильтрами, один пост | M1 |
| `GET /api/v1/posts/export.csv` | CSV-экспорт ленты с теми же фильтрами | M2 |
| `PATCH /api/v1/posts/{id}` | правка draft/scheduled | M1 |
| `POST /api/v1/posts/{id}/publish` | публикация draft / доп. площадок | M1 |
| `POST /api/v1/posts/{id}/edit-on-platform` | правка опубликованного per-платформа | M3 |
| `DELETE /api/v1/posts/{id}` | удаление, опционально на площадках | M3 |
| `POST /api/v1/posts/preview` | рендер под площадки без сохранения | M2 |
| `POST /api/v1/publications/{id}/retry` | ручной retry упавшей задачи | M1 |
| `POST /api/v1/attachments`, `DELETE /api/v1/attachments/{id}` | загрузка/удаление вложений | M1 |
| `GET /api/v1/attachments/{id}/file` | отдача файла вложения | M1 |
| `GET/POST /api/v1/accounts`, `PATCH/DELETE /api/v1/accounts/{id}`, `POST /api/v1/accounts/{id}/test` | подключения площадок | M1 (PATCH — M3) |
| `POST /api/v1/notifications/test` | тестовая отправка во все настроенные каналы уведомлений | M3 |
| `GET /api/v1/stats/summary`, `GET /api/v1/stats/platforms` | статистика: сводная и в разрезе площадок | M4 |
| `GET /api/v1/audit` | аудит-журнал действий: фильтры + пагинация | M4+ |
| `GET /api/v1/meta` | таймзона и версия инсталляции (для API-клиентов и CLI) | M4 |
| `GET /healthz`, `GET /readyz`, `GET /metrics` | служебные, вне `/api/v1` | M0 |

### Аутентификация

- **`POST /api/v1/auth/login`** — вход. Запрос: `{"username": "admin", "password": "..."}` (проверка по `auth.username` / `auth.password_hash`). Ответ `204` + `Set-Cookie` с сессией. Коды: `204`, `401` (неверная пара), `429` (rate limit).
- **`POST /api/v1/auth/logout`** — выход, инвалидация сессии. Ответ `204`. Коды: `204`, `401`.

### Посты

- **`POST /api/v1/posts`** — создание поста в любом из трёх сценариев кнопок FR-1. Запрос:

```json
{
  "content": {"text": "Вышел rupor 1.0 — подробности в блоге", "entities": [{"type": "bold", "offset": 6, "length": 9}]},
  "hashtags": ["golang", "selfhosted"],
  "ad": {"erid": "2VtzqwErid", "advertiser": "ООО Ромашка", "details": "ИНН 7700000000"},
  "attachment_ids": [7, 8],
  "targets": [1, 2],
  "action": "publish",
  "scheduled_at": null
}
```

  `scheduled_at` обязателен при `action=schedule` (RFC 3339, в будущем); `targets` — id аккаунтов, обязателен при `schedule`/`publish` и сохраняется в `posts.target_account_ids` — для `scheduled`-поста именно отсюда планировщик берёт цели при срабатывании ([08-scheduler.md](08-scheduler.md) §2); `ad` опционален (`null` = не реклама). Для рекламного поста `erid`/`advertiser` обязательны и при `publish`, и при `schedule` ([09-ads-marking.md](09-ads-marking.md) §1). Ответы (тело — пост §3): `action=draft` → `201` и пост в `draft`; `action=schedule` → `201` и пост в `scheduled`; `action=publish` → `202` и пост в `publishing` с созданными `publications` в `pending`. Коды: `201`/`202`, `422` (инварианты `Content` из 02 §6; `erid`/`advertiser` при рекламе — 09 §1; `scheduled_at` в прошлом).
- **`GET /api/v1/posts`** — лента с фильтрами FR-23: `?status=` (значение из state-машины 07 §1), `?platform=` (ключ адаптера: `telegram`, `vk`), `?ad=true|false`, `?from=` / `?to=` (RFC 3339, по `created_at`), `?q=` (поиск по тексту `posts.text`), плюс пагинация §1. Фильтры комбинируются (AND). Пример: `GET /api/v1/posts?status=published&ad=true&from=2026-01-01T00:00:00Z&limit=50`. Ответ `200`: `{"items": [<пост §3>, ...], "next_cursor": "..."}`; сортировка — по `created_at` по убыванию. Неизвестное значение фильтра (`status=foo`) — `422`.
- **`GET /api/v1/posts/export.csv`** — CSV-экспорт ленты для отчётности ([11-web-ui.md](11-web-ui.md)): те же фильтры, что у `GET /api/v1/posts` (`status`, `platform`, `ad`, `from`, `to`, `q`), без пагинации. Ответ `200`, `Content-Type: text/csv; charset=utf-8`; колонки: `post_id`, `created_at`, `published_at`, `is_ad`, `erid`, `advertiser`, `platform`, `status`, `platform_post_url` — по строке на каждую публикацию поста. Аутентификация обязательна (cookie или Bearer). Свободнотекстовые значения, начинающиеся с `=`, `+`, `-`, `@`, экранируются префиксом `'` — защита от formula injection при открытии в Excel ([09-ads-marking.md](09-ads-marking.md) §4). Коды: `200`, `422` (неизвестное значение фильтра).
- **`GET /api/v1/posts/{id}`** — один пост. Ответ `200` (JSON §3) или `404`.
- **`PATCH /api/v1/posts/{id}`** — правка черновика или запланированного: любые поля из тела `POST /posts`, включая `scheduled_at`. Ответ `200` с обновлённым постом. Коды: `200`, `404`, `409` (статус не `draft`/`scheduled`), `422` (валидация). Правило разграничения кодов: правка любого поля поста в статусе `published`/`partially_published` — всегда `409 status_conflict`, конфликт статуса срабатывает раньше валидации payload; `422` возвращается только для невалидного payload при создании или правке черновика/запланированного. [09-ads-marking.md](09-ads-marking.md) §5 следует этому же правилу; триггеры БД (03 §3) остаются последним рубежом.
- **`POST /api/v1/posts/{id}/publish`** — публикация черновика или добавление площадок. Запрос: `{"account_ids": [2]}`. Допустим для поста в `draft`, `failed`, `published`, `partially_published` (последние два — «добавление площадок»: переходы в `publishing` зафиксированы в state-машине 07 §1, `published_at` при этом сохраняется). Создаёт `publications` `pending` только для перечисленных аккаунтов, у которых ещё нет задачи по этому посту. Ответ `202` с постом в `publishing`. Коды: `202`, `404`, `409` (недопустимый переход state-машины 07 §1), `422` (реклама без `erid`/`advertiser` — 09 §1).
- **`POST /api/v1/posts/{id}/edit-on-platform`** — правка опубликованного per-платформа (D-08, [07-publishing.md](07-publishing.md) §6): разовая синхронная операция `Render` → `adapter.Edit`. Запрос: `{"publication_id": 101}`. Ответ `200`: `{"status": "ok"}`; ошибка адаптера отдаётся сразу: `502` с `message` из `adapter.Error`. Коды: `200`, `404`, `409` (publication не `done` или `SupportsEdit == false`), `502`.
- **`DELETE /api/v1/posts/{id}`** — удаление. Query: `?delete_on_platforms=true|false` (дефолт `false`); при `true` сначала `adapter.Delete` для `done`-публикаций (успех переводит их в `deleted` — 07 §2), затем удаление из базы. Подтверждение — забота UI. Ответ `204`. Коды: `204`, `404`, `409` (пост в `publishing` с активными задачами — 07 §6; рекламный пост опубликован хотя бы на одной площадке при `delete_on_platforms=false` — ограничение 03 §3), `502` (площадка отказала в удалении).
- **`POST /api/v1/posts/preview`** — рендер без сохранения (FR-5/FR-6). Запрос: как у `POST /posts`, но без `action` (лишние поля игнорируются); в БД не пишет ничего. Ответ `200` — массив по выбранным площадкам, всё из `Render`/`Validate`/`Capabilities` адаптера (04 §6):

```json
{"items": [{"platform": "vk", "preview_text": "Вышел rupor 1.0 …\n\n#golang #selfhosted\n\nРеклама. ООО Ромашка. erid: 2VtzqwErid", "warnings": [{"code": "entity_unsupported", "message": "VK не поддерживает жирный текст — будет убран"}], "length": 96, "limits": {"max_text_len": 0, "max_caption_len": 0}}]}
```

### Публикации

- **`POST /api/v1/publications/{id}/retry`** — ручной retry (FR-12, S5): переводит задачу `failed → pending` (07 §2, `attempts` сохраняется). Ответ `202` с постом §3. Коды: `202`, `404`, `409` (задача не в `failed`).

### Вложения

- **`POST /api/v1/attachments`** — загрузка файла, `multipart/form-data`, поле `file`. Валидация типа/размера — [12-security.md](12-security.md) §4, лимит — `media.max_upload_mb`, типы jpeg/png/webp/gif (FR-3). Ответ `201`: `{"id": 7, "mime": "image/jpeg", "width": 1280, "height": 720, "size_bytes": 245123, "position": 0, "url": "/api/v1/attachments/7/file"}`. Коды: `201`, `413` (размер), `422` (тип/содержимое).
- **`GET /api/v1/attachments/{id}/file`** — отдача файла вложения: тело ответа — байты файла, `Content-Type` — из `mime` вложения. Аутентификация обязательна (cookie или Bearer). Именно на этот маршрут указывает `attachments[].url` в JSON-представлении поста (§3). Коды: `200`, `404`.
- **`DELETE /api/v1/attachments/{id}`** — удаление вложения; только пока пост не опубликован (или вложение не привязано к посту). Ответ `204`. Коды: `204`, `404`, `409` (пост вне `draft`/`scheduled`).

### Аккаунты площадок

- **`GET /api/v1/accounts`** — список подключений. Ответ `200`: `{"items": [{"id": 1, "platform": "telegram", "display_name": "Мой канал", "health_status": "ok", "health_error": null, "health_checked_at": "2026-07-16T11:00:00Z", "created_at": "…"}]}`. Credentials в ответах не появляются никогда.
- **`POST /api/v1/accounts`** — подключение площадки. Запрос:

```json
{"platform": "telegram", "display_name": "Мой канал", "params": {"bot_token": "123456:ABC…", "chat_id": "@mychannel"}}
```

  `params` передаются в открытом виде и шифруются на сервере ключом `security.credentials_key` до записи в `accounts.credentials`; схема params — по платформе (Telegram: `bot_token`, `chat_id`; VK: `access_token`, `owner_id` — 04 §2). Ответ `201` (аккаунт без `params`). Коды: `201`, `422` (неизвестная платформа, неполные params по схеме адаптера).
- **`PATCH /api/v1/accounts/{id}`** — правка подключения: `display_name` и/или `params` (`params` заменяются целиком и перешифровываются, частичного мержа нет; в ответах не появляются). Сценарий — ротация протухшего или скомпрометированного токена без удаления аккаунта: журнал `publications` сохраняется, обходной путь «создать новый аккаунт рядом» не нужен. Ответ `200` (аккаунт без `params`). Коды: `200`, `404`, `422` (неполные `params` по схеме адаптера).
- **`DELETE /api/v1/accounts/{id}`** — удаление подключения. Коды: `204`, `404`, `409` (по аккаунту существуют `publications` — журнал не рвём; для ротации токена есть `PATCH`).
- **`POST /api/v1/accounts/{id}/test`** — проверка соединения кнопкой Test (FR-24): вызов `HealthChecker.CheckHealth` (04 §2), результат пишется в `health_status`/`health_error`/`health_checked_at`. Ответ `200`: `{"status": "ok", "error": null}` либо `{"status": "error", "error": "chat not found"}`. Коды: `200`, `404`.

### Уведомления

- **`POST /api/v1/notifications/test`** — тестовое событие во все настроенные каналы уведомлений о сбоях ([21-notifications.md](21-notifications.md) §6). Каналы настраиваются только в конфиге — API их не создаёт и не редактирует. Ответ `200`: `{"items": [{"channel": "telegram", "status": "ok", "error": null}, {"channel": "webhook", "status": "error", "error": "connection refused"}]}` — по элементу на настроенный канал; без настроенных каналов — пустой `items`. Коды: `200`.

### Статистика

- **`GET /api/v1/stats/summary?from=&to=`** — сводная статистика ([22-analytics.md](22-analytics.md) §5): активность из собственной БД за период (посты, публикации по статусам, ретраи, доля рекламы, задержка отложенных) + суммарные подписчики по последним снапшотам. Дефолт периода — последние 30 дней. Коды: `200`, `422` (невалидный период).
- **`GET /api/v1/stats/platforms?from=&to=`** — та же статистика в разрезе площадок + аудитория per-площадка (подписчики и дельта за период, просмотры/реакции, где площадка отдаёт); `null` = данные недоступны, UI не показывает их нулями. Примеры JSON обоих ответов — [22-analytics.md](22-analytics.md) §5. Коды: `200`, `422`.

### Аудит

- **`GET /api/v1/audit`** — лента аудит-журнала ([23-audit-log.md](23-audit-log.md) §6): фильтры `?from=`/`?to=` (RFC 3339, по `occurred_at`), `?action=`, `?resource_type=`, `?resource_id=`, `?auth_via=` — комбинируются (AND); пагинация — курсорная по §1, сортировка `occurred_at DESC, id DESC`. Ответ `200`: `{"items": [<событие, поля — 23 §2>], "next_cursor": "…"}`. Журнал read-only — endpoints записи/правки/удаления не существует. Коды: `200`, `422` (неизвестное значение фильтра).

### Мета

- **`GET /api/v1/meta`** — метаданные инсталляции для API-клиентов: `{"timezone": "Europe/Moscow", "version": "1.2.3"}`. Нужен CLI для интерпретации `--schedule` в таймзоне инсталляции ([16-cli.md](16-cli.md) §3). Аутентификация обязательна. Коды: `200`.

### Служебные (вне `/api/v1`, без аутентификации)

- **`GET /healthz`** — liveness; **`GET /readyz`** — readiness (миграции применены, БД доступна); **`GET /metrics`** — Prometheus (NFR-3), отдаётся только при `metrics.enabled: true`, иначе `404`.

### v2 (мультитенантность, FR-29)

Составы `/api/v1/users`, `/api/v1/users/me`, `/api/v1/tokens` и правило «чужой ресурс — `404`» зафиксированы в [24-multi-tenancy.md](24-multi-tenancy.md) §5–6 и переносятся сюда при реализации тем же PR (spec-first); тогда же таблица §5 пополняется случаем `403 forbidden` для не-admin на маршрутах управления пользователями.

## 5. Семантика ошибок

| Код | `error.code` (типовой) | Когда |
|---|---|---|
| 400 | `bad_request` | синтаксически битый JSON, нечитаемый multipart |
| 401 | `unauthorized` | нет валидной сессии и Bearer-токена |
| 403 | `csrf_failed` | мутация под cookie без валидного CSRF-токена |
| 404 | `not_found` | нет поста/публикации/аккаунта/вложения |
| 409 | `status_conflict` | конфликт статуса: PATCH published-поста, retry не-`failed` задачи, удаление аккаунта с publications, ограничение рекламы 03 §3 |
| 413 | `payload_too_large` | файл больше `media.max_upload_mb` или JSON-тело больше 1 МБ (§1) |
| 422 | `validation_failed` | нарушение инвариантов `Content` (02 §6), пустой `erid`/`advertiser` при `is_ad` (09 §1), неизвестная платформа |
| 429 | `rate_limited` | rate limit `POST /auth/login` |

Warnings ≠ ошибки (04 §2): превышение лимита площадки — `Warning {code, message}` в ответе preview, публикация не блокируется (FR-6); исключение — явные reject-стратегии площадки (например `platforms.telegram.long_post_strategy: reject`), где отказ приходит как ошибка публикации от адаптера, а не как 4xx на создание поста.

## 6. Приёмочные критерии

- [ ] Каждый endpoint раздела 4 покрыт httptest-тестом: happy path + основные коды ошибок из его списка.
- [ ] `POST /api/v1/posts` с `action=publish` создаёт строки `publications` в `pending` и возвращает `202` с постом в статусе `publishing`.
- [ ] `POST /api/v1/posts/preview` не выполняет ни одной записи в БД (проверяется тестом на пустоту изменений после вызова); `preview_text` получен из того же `Render`, что и публикация.
- [ ] Фильтры `GET /api/v1/posts` комбинируются: `?status=published&ad=true&from=…&to=…&q=…` отдаёт пересечение условий; пагинация `limit`/`cursor` стабильна при вставке новых постов.
- [ ] Bearer-токен из `auth.api_token` работает для всех `/api/v1`-endpoints без CSRF-токена; мутация под cookie без CSRF-токена — `403`.
- [ ] Пустой `auth.api_token` отключает Bearer-доступ: запрос с любым токеном — `401`.
- [ ] `PATCH /api/v1/accounts/{id}` с новыми `params` перешифровывает credentials; следующий вызов адаптера использует новый токен, старый нигде не сохраняется и не появляется в ответах.
