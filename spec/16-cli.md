# 16 — CLI

- **Статус:** зафиксировано
- **Milestone:** M0 (`serve`, `migrate`, `version`), M1 (`passwd`), M4 (`publish --file`, `accounts test`)
- **Покрывает:** раздел 6.4 ТЗ (CLI); задел M4 (`publish --file`, интеграция с Obsidian)
- **Смежные файлы:** [02-content-model.md](02-content-model.md), [03-storage.md](03-storage.md), [10-api.md](10-api.md), [14-config.md](14-config.md)

## 1. Принципы

- Один бинарник с подкомандами: `rupor <команда> [флаги]` — тот же артефакт, что и сервис ([15-deployment.md](15-deployment.md) §1), никакого отдельного «клиентского» бинарника.
- Общий флаг `--config` (путь к `config.yaml`, дефолт `./config.yaml` — семантика целиком из [14-config.md](14-config.md) §1, включая env-override `RUPOR_*`); флаги парсятся stdlib `flag`, без cobra — allow-list зависимостей [01-architecture.md](01-architecture.md) §6 не расширяется ради CLI.
- Вывод — человекочитаемый текст в TTY; машинных форматов (`--json`) в v1 нет — для автоматизации есть HTTP API ([10-api.md](10-api.md)). Диагностика — в stderr, полезный вывод (хеш, таблица, версия) — в stdout.
- Коды возврата: `0` — успех, `1` — ошибка выполнения (сеть, БД, отказ площадки), `2` — ошибка использования (неизвестный флаг, невалидный входной файл, отсутствующий аргумент). `rupor` без команды и `rupor <команда> -h` печатают usage; запрошенная справка — код `0`, ошибка использования — `2`.

Сводка команд по milestone'ам:

| Команда | Milestone | Нужен запущенный сервис |
|---|---|---|
| `rupor serve` | M0 | — (это и есть сервис) |
| `rupor migrate` | M0 | нет (прямой доступ к `data_dir`) |
| `rupor version` | M0 | нет |
| `rupor passwd` | M1 | нет |
| `rupor publish --file` | M4 | да (через HTTP API) |
| `rupor accounts test` | M4 | да (через HTTP API) |

## 2. Команды v1

- **`rupor serve`** — запуск сервиса: загрузка и валидация конфига ([14-config.md](14-config.md) §5) → применение миграций ([03-storage.md](03-storage.md) §6) → HTTP-сервер; `/readyz` становится зелёным только после миграций. `SIGINT`/`SIGTERM` → graceful shutdown по [08-scheduler.md](08-scheduler.md) §3: тикер останавливается первым, `in_flight`-задачи дожидаются с таймаутом, затем закрывается HTTP.
- **`rupor migrate`** — применить недостающие миграции к `<data_dir>/rupor.db` и выйти. Нужна для CI и инициализации `data_dir` без запуска сервиса; идемпотентна (повторный запуск — no-op, [03-storage.md](03-storage.md) §6).
- **`rupor version`** — версия, коммит и дата сборки, вшитые через ldflags goreleaser ([15-deployment.md](15-deployment.md) §1); работает без конфига.
- **`rupor passwd`** (M1) — интерактивно спрашивает пароль дважды (без эха), при совпадении печатает argon2id-хеш в PHC-формате для ключа `auth.password_hash` ([14-config.md](14-config.md), D-11). В конфиг сама не пишет — оператор вставляет строку в `config.yaml` или в `RUPOR_AUTH_PASSWORD_HASH`; так команда не нуждается в правах на конфиг и не портит чужой YAML.

## 3. Команды M4

- **`rupor publish --file post.md --to telegram,vk [--schedule "2026-08-01 12:00"] [--draft]`** — публикация поста из файла: automation-сценарии и связка с Obsidian (ТЗ 6.4). Формат файла — YAML frontmatter + markdown-тело (раздел 4).
  - Frontmatter несёт `targets` (список платформ), `schedule`, `ad: {erid, advertiser}`, `hashtags`; флаг `--to` перекрывает `targets` из файла, `--schedule` — поле `schedule` (приоритет как у env над конфигом: явное из командной строки сильнее файла).
  - Markdown-тело конвертируется в `Content` (конвертация «Markdown (+frontmatter) → Content» из [02-content-model.md](02-content-model.md) §9) строго в пределах закрытого набора entity из [02-content-model.md](02-content-model.md) §2: bold/italic/strikethrough/code/pre/blockquote/link/spoiler.
  - Конструкции вне набора (заголовки, списки, таблицы, изображения) — ошибка с внятным сообщением, что именно и в какой строке не поддерживается, и кодом возврата `2`; молчаливой деградации нет — это та же философия «честной деградации» из [01-architecture.md](01-architecture.md) §5, только на входе.
  - `--schedule` — время в `timezone` инсталляции (FR-16); `--draft` — сохранить черновиком без публикации; `--draft` и `--schedule` взаимоисключающие (одновременно — код `2`).
  - Вложения: frontmatter-поле `images:` со списком локальных путей к файлам; CLI загружает каждый через `POST /api/v1/attachments` ([10-api.md](10-api.md)), затем создаёт пост с полученными `attachment_ids` (порядок вложений — как в списке). Несуществующий путь или неподдерживаемый тип файла — ошибка с кодом `2` до каких-либо запросов к API.
- Команда работает **через HTTP API** ([10-api.md](10-api.md)): `POST /api/v1/posts`, — а не напрямую с БД. Прямая запись в SQLite мимо работающего процесса ломала бы инварианты ядра (один writer, [03-storage.md](03-storage.md) §1) и пайплайн публикации; следствие — для `publish` сервис должен быть запущен. Адрес API задаётся флагом `--server` (дефолт `http://127.0.0.1:8080` — доступ с localhost мимо реверс-прокси); токен — из `auth.api_token` конфига либо env `RUPOR_AUTH_API_TOKEN`.
- **`rupor accounts test [--id N]`** — прогнать HealthChecker ([04-adapters.md](04-adapters.md)) для всех аккаунтов или одного `--id`; выполняется тоже через API (`POST /api/v1/accounts/{id}/test`). Вывод — таблица: `ID`, `PLATFORM`, `NAME`, `STATUS` (`ok`/`error`), `ERROR`. Код возврата `1`, если хотя бы один аккаунт вернул `error`, — удобно для мониторинга кроном.

## 4. Пример post.md

```markdown
---
targets: [telegram, vk]
schedule: "2026-08-01 12:00"    # опционально; время в timezone инсталляции
hashtags: [sre, observability]  # без '#'
images:                         # опционально; локальные пути, загружаются через POST /api/v1/attachments
  - ./img/alerting-cover.png
ad:                             # опционально; включает рекламную маркировку (FR-7)
  erid: "2VtzqwArBcD"
  advertiser: "ООО Пример"
---
Вышел новый пост про алертинг: **сигнал** вместо шума.

Подробности — в [блоге](https://example.com/alerts), код `alertctl` внутри.
```

## 5. v2 (вне скоупа v1)

`rupor mcp` — MCP-сервер поверх того же HTTP API (ТЗ 6.4): подготовка и публикация постов агентом. Здесь только упоминание как ориентир проектирования: всё, что умеет CLI, должно выражаться через публичный API — тогда MCP-слой становится тонкой обёрткой.

## 6. Приёмочные критерии

- [ ] `rupor serve --config config.yaml` на чистом `data_dir` создаёт базу, применяет миграции и поднимается до `/readyz` = 200; `SIGTERM` завершает процесс gracefully (лог фиксирует остановку тикера и дожидание задач).
- [ ] `rupor migrate` идемпотентен: второй запуск подряд — no-op с кодом `0`.
- [ ] `rupor passwd` выдаёт PHC-строку argon2id, с которой (вставленной в `auth.password_hash`) логин в панель проходит.
- [ ] `rupor version` печатает версию/коммит/дату из ldflags и работает без файла конфига.
- [ ] `rupor publish --file` с markdown вне поддерживаемого набора entity (например, заголовок `## ...`) падает с кодом `2` и сообщением, называющим неподдерживаемую конструкцию и строку.
- [ ] `rupor publish --file` при остановленном сервисе падает с кодом `1` и внятным сообщением «сервис недоступен», а не трогает `rupor.db` напрямую.
- [ ] `rupor accounts test` возвращает `1` при протухшем токене одного из аккаунтов и печатает таблицу со статусами всех.
