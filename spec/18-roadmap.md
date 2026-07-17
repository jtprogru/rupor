# 18 — План работ и Definition of Done

- **Статус:** зафиксировано
- **Milestone:** сквозной документ
- **Покрывает:** разделы 8 и 11 ТЗ
- **Смежные файлы:** все файлы спеки; релизный чеклист — совместно с [19-oss.md](19-oss.md)

## 1. M0 — фундамент (≈1–2 недели вечерами)

Цель: `rupor serve` поднимается и показывает пустую страницу; каркас образцовый с первого дня.

| Задача | Спека |
|---|---|
| Репозиторий: LICENSE (MIT), README-заглушка, .gitignore, go.mod | [19-oss.md](19-oss.md) |
| CI (GitHub Actions): golangci-lint, go test, govulncheck, goreleaser snapshot | [15-deployment.md](15-deployment.md) §1, [12-security.md](12-security.md) |
| Каркас бинарника: CLI `serve`/`migrate`/`version`, конфиг YAML+env, валидация при старте | [16-cli.md](16-cli.md), [14-config.md](14-config.md) |
| slog, Prometheus-метрики (каркас), `/healthz` `/readyz` `/metrics` | [13-observability.md](13-observability.md) |
| Хранилище: репозиторные интерфейсы в `core` (D-15), sqlite-бэкенд (PRAGMA, раннер миграций, миграция 0001), контрактная тест-сюита | [03-storage.md](03-storage.md) |
| Типы entity-модели + валидация + деградация (`core.Degrade`) с тестами | [02-content-model.md](02-content-model.md) |
| Интерфейс адаптера, registry, типы ошибок | [04-adapters.md](04-adapters.md) |

Архитектурные решения (в ТЗ — ADR-001 и ADR-002) уже зафиксированы журналом решений: entity-модель — D-05, фронтенд-стек — D-01 ([01-architecture.md](01-architecture.md) §4); отдельные ADR-файлы не заводим, чтобы не плодить дубли.

## 2. M1 — MVP: Telegram (≈2–3 недели)

Цель: rupor реально ведёт Telegram-канал. **Dogfooding начинается здесь** — канал автора переводится на публикацию через rupor.

| Задача | Спека |
|---|---|
| Аутентификация: логин/пароль (argon2id), сессии, CSRF, rate limit, `rupor passwd` | [12-security.md](12-security.md) |
| API ядра: posts CRUD, attachments, accounts, publish | [10-api.md](10-api.md) |
| Пайплайн публикации: очередь, воркер-пул, ретраи с бэкоффом, агрегатный статус | [07-publishing.md](07-publishing.md), [08-scheduler.md](08-scheduler.md) §2–3 |
| Telegram-адаптер: рендер HTML, альбомы, лимиты, маппинг ошибок, Test | [05-adapter-telegram.md](05-adapter-telegram.md) |
| Конструктор: Tiptap → Content, вложения, хештеги, кнопки «Опубликовать»/«В черновики» | [11-web-ui.md](11-web-ui.md) §3–4 |
| Лента со статусами и ручным Retry (S5 в пределах одной площадки) | [11-web-ui.md](11-web-ui.md) §6 |

Выходной критерий: пост с форматированием и тремя фото публикуется в реальный канал из панели; ошибка публикации видна с причиной и добивается кнопкой Retry.

## 3. M2 — VK и рекламная маркировка (≈2–3 недели)

Цель: заявленная главная цель проекта — «пост в TG и VK одной кнопкой» — достигнута.

| Задача | Спека |
|---|---|
| VK-адаптер: токен-флоу, upload фото, wall.post, маппинг ошибок, Exists | [06-adapter-vk.md](06-adapter-vk.md) |
| Деградация форматирования per-платформа в действии (strip для VK) | [02-content-model.md](02-content-model.md) §8 |
| Live preview per-платформа + счётчики длины | [10-api.md](10-api.md) (preview), [11-web-ui.md](11-web-ui.md) §5 |
| Блок рекламы: erid, шаблоны, бейджи, фильтр, CSV-экспорт, неизменяемость | [09-ads-marking.md](09-ads-marking.md) |
| Частичный фейл S5 между площадками: retry только упавшей | [07-publishing.md](07-publishing.md) §2 |

Выходной критерий: сценарий S1 (TG + VK одной кнопкой) и S3 (рекламный пост) проходят на реальных площадках; S5 воспроизведён и закрыт.

## 4. M3 — планировщик и полировка → v1.0 (≈2 недели)

Цель: **v1.0, публичный релиз** + статья-анонс (Хабр / «The Way of SRE»).

| Задача | Спека |
|---|---|
| Отложенные посты: scheduled, вкладка очереди (список + календарь), правка/отмена до срока | [08-scheduler.md](08-scheduler.md), [11-web-ui.md](11-web-ui.md) §8 |
| Уведомления о сбоях публикации: каналы tg/email/webhook, `POST /api/v1/notifications/test` | [21-notifications.md](21-notifications.md) |
| Edit/Delete опубликованного по кнопке per-платформа | [07-publishing.md](07-publishing.md) §6 |
| Health площадок: фоновая проверка, индикация в настройках | [13-observability.md](13-observability.md) §4, [11-web-ui.md](11-web-ui.md) §7 |
| Дока деплоя: docker-compose, Caddy/nginx, бэкапы, systemd | [15-deployment.md](15-deployment.md) |
| README с гифкой и quickstart, docs/, SECURITY.md, шаблоны issue | [19-oss.md](19-oss.md) |
| Прогон DoD-чеклиста (раздел 6) целиком | этот файл |

## 5. M4+ — по обратной связи

Порядок — по issue-голосованию, когда появятся внешние пользователи ([20-risks.md](20-risks.md), правило скоупа):

- Аналитика, слой 1 — активность из собственной БД: `/api/v1/stats/*`, экран `/stats` — [22-analytics.md](22-analytics.md) §2
- Аналитика, слой 2 — аудитория площадок: `StatsProvider`, снапшоты, сборщик — [22-analytics.md](22-analytics.md) §3–4
- Аудит-журнал действий: append-only `audit_log`, `GET /api/v1/audit`, экран `/audit`, ретенция — [23-audit-log.md](23-audit-log.md)
- Мультитенантность в пределах инсталляции (v2.0 — мажор: меняется модель auth): учётки в БД, роли, изоляция ресурсов, персональные API-токены — [24-multi-tenancy.md](24-multi-tenancy.md)
- Зеркалирование TG→VK — [17-mirroring.md](17-mirroring.md)
- `rupor publish --file` + Obsidian-воркфлоу — [16-cli.md](16-cli.md) §3
- Новые адаптеры: Mastodon (самый дешёвый), git-блог, Bluesky, X — [04-adapters.md](04-adapters.md) §8
- Видео и документы во вложениях (FR-3 v1.x) — [03-storage.md](03-storage.md) (attachments.kind)
- PostgreSQL-бэкенд хранилища (по спросу: managed-БД, привычные бэкапы) — [03-storage.md](03-storage.md) §1.2
- OIDC — [12-security.md](12-security.md) §2 (интерфейс Authenticator)
- MCP-сервер `rupor mcp` — [16-cli.md](16-cli.md) §5
- Слоты публикации: предустановленные времена и постановка «в ближайший свободный слот» — [11-web-ui.md](11-web-ui.md) §8
- Загрузка вложений по URL (`POST /api/v1/attachments` с `{"url": …}`; потребует anti-SSRF-проработки — [12-security.md](12-security.md) §4) — [10-api.md](10-api.md)
- Расширение уведомлений: health-события аккаунтов, дайджесты — [21-notifications.md](21-notifications.md) §1
- Kubernetes/Helm-чарт (по спросу; v1 — бинарник и docker-compose, [15-deployment.md](15-deployment.md))

## 6. Definition of Done v1.0 (раздел 11 ТЗ, проверяемый чеклист)

Каждый пункт проверяется вручную на staging-VPS перед тегом v1.0.0:

- [ ] Пост с жирным текстом, ссылкой, тремя фото, пятью хештегами и рекламной маркировкой собирается в конструкторе за ≤ 2 минуты (секундомер, человек, видевший панель впервые после README).
- [ ] Этот пост публикуется в Telegram-канал и VK-сообщество одной кнопкой; в обеих лентах — корректное оформление и маркировка.
- [ ] Preview обеих площадок до публикации визуально совпадает с фактическим результатом на площадках.
- [ ] Статусы и прямые ссылки на обе публикации видны в ленте панели.
- [ ] Сервис развёрнут на чистой VPS через docker-compose по инструкции README человеком, который видит проект впервые, за ≤ 15 минут ([15-deployment.md](15-deployment.md) §9).
- [ ] `/metrics` скрейпится Prometheus'ом; метрики публикаций и глубины очереди меняются ([13-observability.md](13-observability.md) §6).
- [ ] Тест отказа: VK-токен ломается намеренно → пост уходит в TG, VK-задача падает с причиной → токен чинится → Retry доводит пост в VK без дубля в Telegram (S5, FR-13).
- [ ] В том же тесте отказа настроенный канал уведомлений (Telegram) приносит сообщение о сбое с причиной и ссылкой на пост ([21-notifications.md](21-notifications.md)).
- [ ] Бэкап снят и восстановлен по инструкции; пост-история и медиа на месте ([03-storage.md](03-storage.md) §7).

## 7. Приёмочные критерии

- [ ] Каждый milestone закрывается только при зелёных приёмочных критериях всех файлов спеки, задействованных в его таблице.
- [ ] Расхождение реализации со спекой, найденное в ходе milestone'а, фиксируется правкой спеки до мержа кода (spec-first, [01-architecture.md](01-architecture.md) §5).
- [ ] v1.0.0 тегируется только после прохождения всех восьми пунктов DoD-чеклиста раздела 6.
