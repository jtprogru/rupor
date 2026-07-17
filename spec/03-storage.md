# 03 — Хранилище

- **Статус:** зафиксировано
- **Milestone:** M0 (схема, миграции), M1–M3 (наполнение)
- **Покрывает:** раздел 6.3 ТЗ; NFR-1 (хранилище), NFR-4; FR-10 (неизменяемость); решения D-02, D-04, D-07, D-09, D-10, D-15
- **Смежные файлы:** [01-architecture.md](01-architecture.md), [07-publishing.md](07-publishing.md), [08-scheduler.md](08-scheduler.md), [12-security.md](12-security.md), [15-deployment.md](15-deployment.md)

## 1. Обзор

Хранилище спроектировано как абстракция с заменяемым бэкендом (D-15): ядро работает только с репозиторными интерфейсами, объявленными в `internal/core`, а конкретная СУБД — деталь реализации пакета `internal/store/<backend>`. Бэкенд v1 — единственный и дефолтный — **SQLite** одним файлом `<data_dir>/rupor.db` (драйвер `modernc.org/sqlite`, без cgo — D-04; чистый `database/sql` — D-02). Медиа — всегда файлы на диске в `<data_dir>/media/` (раздел 5), от бэкенда БД не зависят. Никаких **обязательных** Postgres/Redis/S3 (NFR-1): PostgreSQL появится в v1.x–v2 как опциональная вторая реализация для тех, кому нужна внешняя управляемая БД, — не как требование к инсталляции.

### 1.1. Интерфейсы хранилища (D-15)

Интерфейсы объявляет потребитель (`internal/core`), реализует бэкенд (`internal/store/sqlite`), связывает `cmd/rupor` по ключу `storage.driver` из конфига ([14-config.md](14-config.md)). Набор v1 (сигнатуры уточняются в M0, зона ответственности фиксирована):

```go
type PostStore        interface { ... } // CRUD постов и вложений, фильтры/поиск/пагинация ленты
type PublicationStore interface { ... } // очередь: постановка, ClaimDue, завершение, requeue in_flight при старте
type AccountStore     interface { ... } // подключения площадок, health-статусы
type SessionStore     interface { ... } // сессии: создание, поиск по хэшу, продление, чистка протухших
type SettingsStore    interface { ... } // служебный key-value
type AuditStore       interface { ... } // M4+: аудит-журнал — append-only запись, лента с фильтрами, чистка по ретенции (23-audit-log.md)
```

Контрактные требования к любому бэкенду (ядро опирается на них, а не на свойства SQLite):

1. **Атомарный захват:** `ClaimDue` отдаёт каждую due-задачу ровно одному вызывающему (семантика §4).
2. **Неизменяемость рекламного журнала** (FR-10): защита на уровне схемы/СУБД, не только приложения (§3 — sqlite-реализация триггерами; у другого бэкенда — свои триггеры/constraints).
3. **Транзакционность составных операций:** создание поста с publications, пересчёт агрегатного статуса — атомарны.
4. **Миграции по контракту §6:** свой каталог, та же дисциплина (up-only, отказ при «схема новее бинарника»).

Правила переносимости: SQL живёт **только** в `internal/store/<backend>` — ни строки SQL в ядре, API, адаптерах и UI; интерфейсы оперируют Go-типами (`time.Time`, `[]core.Entity`), маппинг в колонки — забота бэкенда (TEXT RFC 3339 — конвенция sqlite-бэкенда, а не контракта); один общий **контрактный набор тестов** интерфейсов гоняется против каждого бэкенда — v1 против SQLite, будущий postgres обязан пройти его же без правок тестов.

### 1.2. Путь к PostgreSQL (v1.x–v2, ориентир — не обязательство)

`internal/store/postgres` + драйвер (`jackc/pgx`; добавление в allow-list — отдельное решение журнала [01-architecture.md](01-architecture.md) §4); свой каталог миграций `migrations/postgres/` с эквивалентной схемой (`timestamptz` вместо TEXT, `BYTEA` вместо BLOB, свои триггеры неизменяемости); конфиг — `storage.driver: postgres` + секция `storage.postgres.*` (появится вместе с реализацией, [14-config.md](14-config.md)); захват задач — тот же условный UPDATE, при необходимости `FOR UPDATE SKIP LOCKED`; бэкап — `pg_dump` силами оператора вместо §7. Важно: инвариант «один процесс rupor» ([01-architecture.md](01-architecture.md) §5) сохраняется и с PostgreSQL — внешняя БД добавляется ради managed-инфраструктуры и привычных бэкапов, а не ради мультиинстансности.

### 1.3. SQLite-бэкенд: подключение

Обязательные PRAGMA при открытии соединения:

```sql
PRAGMA journal_mode = WAL;      -- конкурентное чтение при записи
PRAGMA busy_timeout = 5000;     -- ждать блокировку, а не падать SQLITE_BUSY
PRAGMA foreign_keys = ON;       -- FK в SQLite выключены по умолчанию
PRAGMA synchronous = NORMAL;    -- безопасно в WAL, дешевле FULL
```

Пишущее соединение — одно (`db.SetMaxOpenConns` для writer-пула = 1); при одном процессе и целевом профиле 1 vCPU этого достаточно и это снимает все вопросы конкурентной записи в SQLite.

Конвенции схемы sqlite-бэкенда: все таймстампы — `TEXT` в RFC 3339 UTC (`2026-07-16T12:00:00Z`); JSON — в `TEXT`-колонках; булевы значения — `INTEGER` 0/1; денормализации нет — объёмы (сотни постов в год) не оправдывают.

### 1.4. Расширения схемы после v1.0

- **Аудит-журнал (M4+, FR-28):** таблица `audit_log` — модель события и индексы описаны в [23-audit-log.md](23-audit-log.md) §2, каноническое DDL добавляется сюда миграцией milestone'а аудита (SQL живёт только в этом файле). Контрактные требования §1.1 при этом пополняются двумя пунктами: append-only аудита (UPDATE запрещён на уровне СУБД — триггер по образцу §3; DELETE — только чистка по ретенции приложением) и запись события в одной транзакции с мутацией (расширение п. 3).
- **Мультитенантность (v2.0, FR-29):** таблицы `users`/`api_tokens`, колонки `owner_user_id`/`user_id`, миграция single → multi и контрактное требование изоляции по владельцу — [24-multi-tenancy.md](24-multi-tenancy.md) §3, §5; DDL — миграцией v2.0 здесь же. Контрактная тест-сюита пополняется обязательными тестами изоляции.

## 2. DDL

Референс-схема v1 в диалекте sqlite-бэкенда (разбивается на миграции по мере milestone'ов, итоговое состояние такое); имена таблиц/колонок и допустимые значения статусов — часть общего контракта, на них ссылается вся спека, другой бэкенд обязан их сохранить:

```sql
CREATE TABLE schema_migrations (
    version    INTEGER PRIMARY KEY,
    applied_at TEXT NOT NULL
);

CREATE TABLE posts (
    id           INTEGER PRIMARY KEY,
    text         TEXT NOT NULL DEFAULT '',
    entities     TEXT NOT NULL DEFAULT '[]',  -- JSON-массив Entity (02-content-model §3)
    hashtags     TEXT NOT NULL DEFAULT '[]',  -- JSON-массив строк без '#'
    target_account_ids TEXT NOT NULL DEFAULT '[]', -- JSON-массив id аккаунтов, выбранных для публикации; для scheduled-постов — источник целей на срабатывании (08-scheduler §2)
    is_ad        INTEGER NOT NULL DEFAULT 0,
    erid         TEXT,                        -- только при is_ad = 1
    advertiser   TEXT,                        -- наименование рекламодателя
    ad_details   TEXT,                        -- свободные реквизиты (ИНН и т.п.)
    status       TEXT NOT NULL DEFAULT 'draft'
                 CHECK (status IN ('draft','scheduled','publishing',
                                   'published','partially_published','failed')),
    scheduled_at TEXT,                        -- для status = scheduled
    published_at TEXT,                        -- первый успешный переход в published/partially_published
    created_at   TEXT NOT NULL,
    updated_at   TEXT NOT NULL
);
CREATE INDEX idx_posts_status       ON posts (status);
CREATE INDEX idx_posts_scheduled_at ON posts (scheduled_at) WHERE status = 'scheduled';
CREATE INDEX idx_posts_is_ad        ON posts (is_ad, created_at);

CREATE TABLE attachments (
    id         INTEGER PRIMARY KEY,
    post_id    INTEGER REFERENCES posts(id) ON DELETE CASCADE, -- NULL = загружено, но ещё не привязано к посту (флоу: upload → attachment_id → создание поста)
    kind       TEXT NOT NULL DEFAULT 'image' CHECK (kind IN ('image')), -- v1.x: 'video','document'
    file_path  TEXT NOT NULL,   -- относительный путь внутри media/orig/
    mime       TEXT NOT NULL,
    position   INTEGER NOT NULL, -- порядок в альбоме, с 0
    width      INTEGER,
    height     INTEGER,
    size_bytes INTEGER NOT NULL,
    created_at TEXT NOT NULL
);
CREATE INDEX idx_attachments_post ON attachments (post_id, position);

CREATE TABLE accounts (
    id                INTEGER PRIMARY KEY,
    platform          TEXT NOT NULL,           -- ключ адаптера: 'telegram', 'vk'
    display_name      TEXT NOT NULL,           -- «Мой канал», задаёт автор
    credentials       BLOB NOT NULL,           -- JSON params, шифрован AES-256-GCM (12-security §6)
    health_status     TEXT NOT NULL DEFAULT 'unknown'
                      CHECK (health_status IN ('ok','error','unknown')),
    health_error      TEXT,
    health_checked_at TEXT,
    created_at        TEXT NOT NULL
);

CREATE TABLE publications (
    id                INTEGER PRIMARY KEY,
    post_id           INTEGER NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
    account_id        INTEGER NOT NULL REFERENCES accounts(id),
    platform          TEXT NOT NULL,           -- дублируется из account для журнала (FR-10)
    status            TEXT NOT NULL DEFAULT 'pending'
                      CHECK (status IN ('pending','in_flight','retry_wait','done','failed','deleted')),
    platform_post_id  TEXT,                    -- PostRef.ID после успеха
    platform_post_url TEXT,                    -- PostRef.URL
    error             TEXT,                    -- последняя ошибка (Message из adapter.Error)
    error_kind        TEXT,                    -- retryable | rate_limited | permanent
    attempts          INTEGER NOT NULL DEFAULT 0,
    next_attempt_at   TEXT,                    -- когда задачу можно брать (бэкофф, rate limit)
    created_at        TEXT NOT NULL,
    updated_at        TEXT NOT NULL,
    published_at      TEXT                     -- момент успешной доставки
);
CREATE INDEX idx_publications_due  ON publications (status, next_attempt_at);
CREATE INDEX idx_publications_post ON publications (post_id);
CREATE UNIQUE INDEX idx_publications_post_account ON publications (post_id, account_id); -- одна задача на пару (пост, аккаунт): дубли отбивает схема, не только приложение

CREATE TABLE sessions (
    token_hash TEXT PRIMARY KEY,  -- sha256 от cookie-токена (12-security §2)
    csrf_token TEXT NOT NULL,     -- синхронизирующий CSRF-токен сессии (12-security §4)
    created_at TEXT NOT NULL,
    expires_at TEXT NOT NULL,
    last_seen_at TEXT NOT NULL
);

CREATE TABLE settings (
    key   TEXT PRIMARY KEY,
    value TEXT NOT NULL
);

-- v1.x (FR-21/22), создаётся миграцией milestone'а зеркалирования:
-- CREATE TABLE mirror_rules (
--     id INTEGER PRIMARY KEY,
--     source_account_id INTEGER NOT NULL REFERENCES accounts(id),
--     target_account_ids TEXT NOT NULL,      -- JSON-массив id
--     skip_hashtags TEXT NOT NULL DEFAULT '[]',
--     delay_seconds INTEGER NOT NULL DEFAULT 0,
--     moderation INTEGER NOT NULL DEFAULT 0, -- 1 = в черновики на подтверждение
--     enabled INTEGER NOT NULL DEFAULT 1,
--     created_at TEXT NOT NULL
-- );
```

## 3. Неизменяемость рекламного журнала (FR-10)

Контрактное требование к любому бэкенду (§1.1, п. 2): после публикации рекламные поля поста и ссылки на публикации фиксируются на уровне СУБД, а не только приложением. Реализация sqlite-бэкенда — триггеры:

```sql
CREATE TRIGGER trg_posts_ad_immutable
BEFORE UPDATE OF is_ad, erid, advertiser, ad_details ON posts
WHEN old.published_at IS NOT NULL
     AND (old.is_ad = 1 OR new.is_ad = 1)
BEGIN
    SELECT RAISE(ABORT, 'ad fields are immutable after publication');
END;

CREATE TRIGGER trg_publications_ref_immutable
BEFORE UPDATE OF platform_post_id, platform_post_url, platform ON publications
WHEN old.status IN ('done','deleted') AND old.platform_post_id IS NOT NULL
     AND (new.platform_post_id IS NOT old.platform_post_id
          OR new.platform_post_url IS NOT old.platform_post_url
          OR new.platform IS NOT old.platform)
BEGIN
    SELECT RAISE(ABORT, 'publication ref is immutable after success');
END;

CREATE TRIGGER trg_posts_ad_no_delete
BEFORE DELETE ON posts
WHEN old.is_ad = 1
     AND EXISTS (SELECT 1 FROM publications WHERE post_id = old.id AND status = 'done')
BEGIN
    SELECT RAISE(ABORT, 'ad post cannot be deleted while published anywhere');
END;

CREATE TRIGGER trg_publications_ad_no_delete
BEFORE DELETE ON publications
WHEN old.status = 'done'
     AND (SELECT is_ad FROM posts WHERE id = old.post_id) = 1
BEGIN
    SELECT RAISE(ABORT, 'ad publication cannot be deleted while done');
END;
```

Guard `old.published_at IS NOT NULL` (а не `old.status IN (...)`) закрывает окно, когда пост временно возвращается в `publishing` при добавлении площадок ([07-publishing.md](07-publishing.md) §1); условие `old.is_ad = 1 OR new.is_ad = 1` дополнительно запрещает превращать уже опубликованный пост в рекламный задним числом (журнал получил бы erid, которого не было в публикации). DELETE-триггеры — та же защита от правки мимо приложения: рекламный пост и его `done`-публикации физически неудаляемы, пока пост опубликован хотя бы на одной площадке.

Удаление рекламного поста из панели — soft-нюанс: строка `posts` с `is_ad = 1` и её `publications` не удаляются физически, пока пост опубликован хотя бы на одной площадке (выгрузка для РКН/ФАС, FR-9); сначала удаление на площадках (успешный `adapter.Delete` переводит публикацию `done → deleted`, [07-publishing.md](07-publishing.md) §2, ссылки при этом сохраняются для журнала), затем — из базы: когда `done`-строк не осталось, DELETE-триггеры пропускают удаление. Детали флоу — [07-publishing.md](07-publishing.md).

## 4. Очередь публикаций (D-07)

Таблица `publications` и есть очередь; отдельной таблицы jobs нет. Семантика ниже — контракт `PublicationStore` (§1.1), обязательный для любого бэкенда; SQL в примерах — реализация sqlite-бэкенда:

- **Постановка:** ядро создаёт строку `pending` на каждую пару (пост, аккаунт) при команде публикации. Инвариант: строки `publications` существуют только у постов в статусе `publishing` и позже — у `scheduled`-поста цели хранятся в `posts.target_account_ids`, задачи создаёт планировщик в момент перехода в `publishing` ([08-scheduler.md](08-scheduler.md) §2); досрочно созданная pending-строка была бы немедленно подобрана воркером.
- **Выборка due-задач** (воркером, [08-scheduler.md](08-scheduler.md)): `status IN ('pending','retry_wait') AND (next_attempt_at IS NULL OR next_attempt_at <= :now)`, порядок по `created_at`.
- **Захват:** `UPDATE publications SET status = 'in_flight', updated_at = :now WHERE id = :id AND status IN ('pending','retry_wait')` — при одном процессе и одном writer этого достаточно, распределённые локи не нужны.
- **Завершение:** успех → `done` + `platform_post_id`/`url`/`published_at`; ошибка → `retry_wait` c `next_attempt_at` (retryable/rate_limited) или `failed` (permanent). Формула бэкоффа — [07-publishing.md](07-publishing.md) §4.
- **Рестарт процесса (NFR-4):** состояние очереди в БД, не в памяти. При старте все строки, зависшие в `in_flight` (процесс упал посреди попытки), переводятся в `retry_wait` с `next_attempt_at = now`, `error_kind = 'retryable'` и `error = 'прервано рестартом процесса'` — значения прошлой попытки недостоверны и не должны влиять на путь повтора. Попытка будет повторена; идемпотентность обеспечивает вызов `Prober.Exists` перед любой повторной попыткой ([07-publishing.md](07-publishing.md) §5, FR-13).

## 5. Медиа на диске (D-09)

```
<data_dir>/
├── rupor.db            (+ rupor.db-wal, rupor.db-shm)
└── media/
    ├── orig/           — оригиналы, источник правды; бэкапится
    │   └── <attachment_id>.<ext>       — имя файла = id строки attachments
    └── cache/          — пережатые версии per-платформа; воспроизводимо, можно чистить
        └── <platform>/<attachment_id>.<ext>
```

Оригинал пишется при загрузке (валидация типа/размера — [12-security.md](12-security.md) §4, лимиты — [14-config.md](14-config.md)); имя файла — только `id` + расширение из MIME, пользовательское имя в путь не попадает никогда. Кэш наполняется лениво адаптером при первой публикации, если площадке нужна переупаковка; промах кэша — пережать из оригинала заново. Удаление поста удаляет его файлы из `orig/` и `cache/` (с учётом ограничения раздела 3 для рекламы). Команда/фоновая чистка кэша безопасна в любой момент. Вложения-сироты (`post_id IS NULL` дольше 24 часов — файл загружен, но пост так и не создан) удаляются вместе с файлами на тике планировщика ([08-scheduler.md](08-scheduler.md)) — брошенные загрузки не забивают диск.

## 6. Миграции (D-10)

- Файлы `migrations/sqlite/NNNN_<slug>.sql` (нумерация с `0001`), embed через `embed.FS`, только up — отката нет, откат = восстановление из бэкапа. У каждого бэкенда — свой каталог миграций (`migrations/<backend>/`) и свой ряд версий в `schema_migrations`; дисциплина этого раздела — часть контракта хранилища (§1.1, п. 4).
- Раннер (~50 строк в `internal/store`, общий для бэкендов): читает `schema_migrations`, применяет недостающие по порядку, каждую — в транзакции (DDL транзакционен и в SQLite, и в PostgreSQL), записывает `version` + `applied_at`.
- Запуск: автоматически при `rupor serve` (до готовности `/readyz`) и вручную `rupor migrate` ([16-cli.md](16-cli.md)). Дырка в нумерации или уже применённая версия с другим содержимым — фатальная ошибка старта. Если в `schema_migrations` есть версия выше максимальной, известной бинарнику, — тоже отказ старта с внятной ошибкой «схема БД новее бинарника, обновите rupor или восстановите бэкап» (защита от запуска старого бинарника поверх новой схемы, [15-deployment.md](15-deployment.md)).

## 7. Бэкап и восстановление (NFR-4)

Процедура для дефолтного sqlite-бэкенда (с внешним PostgreSQL бэкап БД — `pg_dump` силами оператора, §1.2; `media/orig/` бэкапится одинаково при любом бэкенде). Бэкап = копия каталога данных: снапшот SQLite через `.backup` (безопасен при работающем сервисе, в отличие от `cp` живого файла) + `media/orig/` (кэш не бэкапится — воспроизводим):

```bash
#!/bin/sh
# пример для доки; полный вариант — 15-deployment.md
set -eu
DATA=/var/lib/rupor
DEST=/backup/rupor/$(date +%F)
mkdir -p "$DEST"
sqlite3 "$DATA/rupor.db" ".backup '$DEST/rupor.db'"
rsync -a "$DATA/media/orig/" "$DEST/media/orig/"
cp /etc/rupor/config.yaml "$DEST/config.yaml"  # без security.credentials_key бэкап БД не расшифровать (12-security §6)
```

Восстановление: остановить сервис, положить `rupor.db` и `media/orig/` на место, запустить — миграции при старте догонят схему при необходимости.

## 8. Приёмочные критерии

- [ ] NFR-1: свежая инсталляция стартует с пустым `data_dir` — база и каталоги media создаются автоматически, миграции применяются до готовности `/readyz`.
- [ ] NFR-4: `kill -9` процесса посреди публикации → после рестарта задача из `in_flight` доезжает ретраем, без дублей (интеграционный тест с мок-площадкой).
- [ ] FR-10: `UPDATE posts SET erid = ...` для опубликованного рекламного поста падает с ошибкой триггера; то же для `platform_post_id` успешной публикации; `DELETE` строки опубликованного рекламного поста и его `done`-публикации падает с ошибкой DELETE-триггера, а после перевода всех публикаций в `deleted` удаление проходит; `UPDATE posts SET is_ad = 1` для уже опубликованного нерекламного поста также отбивается.
- [ ] Повторная постановка задачи на пару (пост, аккаунт) с существующей строкой `publications` отбивается UNIQUE-индексом `idx_publications_post_account` (контрактный тест).
- [ ] Бэкап-скрипт из раздела 7, снятый под нагрузкой (публикация в процессе), восстанавливается в консистентное состояние.
- [ ] Миграции: повторный запуск `rupor migrate` — no-op; изменённый файл уже применённой миграции — фатальная ошибка.
- [ ] Загруженный файл с именем `../../etc/passwd.jpg` сохраняется как `<id>.jpg` — пользовательские имена не влияют на путь.
- [ ] D-15: вне `internal/store/` нет ни строки SQL — проверяется grep-линтом в CI; ядро компилируется без импорта `internal/store` (интерфейсы — в `core`).
- [ ] D-15: контрактный набор тестов хранилища оформлен как переиспользуемая тест-сюита, параметризованная реализацией, и проходит против sqlite-бэкенда (включая атомарность ClaimDue и триггеры FR-10).
