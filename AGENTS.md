# AGENTS.md — рабочий гайд для агентных инструментов

## 1. О проекте

**rupor** — self-hosted сервис кросспостинга на Go: пост собирается один раз в админ-панели и публикуется в Telegram, VK (и далее по списку адаптеров) одной кнопкой. Один статический бинарник, SQLite, embed-фронтенд, целевой профиль — VPS 1 vCPU / 512 MB.

Единственный источник требований — **[spec/README.md](spec/README.md)** и файлы `spec/`. Перед любой содержательной задачей читай профильный файл спеки; исходного ТЗ вне `spec/` не существует.

## 2. Карта: делаешь X → читай

| Задача | Обязательное чтение |
|---|---|
| Любая работа впервые в сессии | [spec/README.md](spec/README.md) (карта + матрица) |
| Модель контента, форматирование, рендер | [spec/02-content-model.md](spec/02-content-model.md) |
| Схема БД, миграции, очередь, медиа | [spec/03-storage.md](spec/03-storage.md) |
| Новый адаптер или правка существующего | [spec/04-adapters.md](spec/04-adapters.md) + профильный [05](spec/05-adapter-telegram.md)/[06](spec/06-adapter-vk.md) |
| Публикация, статусы, ретраи, edit/delete | [spec/07-publishing.md](spec/07-publishing.md) |
| Отложенные посты, воркеры | [spec/08-scheduler.md](spec/08-scheduler.md) |
| Рекламная маркировка | [spec/09-ads-marking.md](spec/09-ads-marking.md) |
| HTTP API | [spec/10-api.md](spec/10-api.md) |
| Панель, шаблоны, Tiptap | [spec/11-web-ui.md](spec/11-web-ui.md) |
| Auth, сессии, секреты, шифрование | [spec/12-security.md](spec/12-security.md) |
| Логи, метрики, health | [spec/13-observability.md](spec/13-observability.md) |
| Конфиг (канон ключей!) | [spec/14-config.md](spec/14-config.md) |
| Сборка, релиз, деплой | [spec/15-deployment.md](spec/15-deployment.md) |
| CLI-команды | [spec/16-cli.md](spec/16-cli.md) |
| Уведомления о сбоях публикации | [spec/21-notifications.md](spec/21-notifications.md) |
| Аналитика: статистика, StatsProvider, снапшоты | [spec/22-analytics.md](spec/22-analytics.md) |
| Аудит-журнал действий | [spec/23-audit-log.md](spec/23-audit-log.md) |
| Мультитенантность: пользователи, роли, изоляция (v2) | [spec/24-multi-tenancy.md](spec/24-multi-tenancy.md) |
| Выбор следующей задачи | [spec/18-roadmap.md](spec/18-roadmap.md) |

## 3. Границы скоупа

Не-цели v1 (дословно из спеки, не обсуждаются в рамках задач): не SMM-комбайн (без A/B, воронок, комментарий-менеджмента и рекомендаций «когда постить»; базовая статистика площадок — есть, [spec/22-analytics.md](spec/22-analytics.md)), не публичный SaaS (без самостоятельной регистрации и биллинга; мультитенантность в пределах инсталляции — v2 по [spec/24-multi-tenancy.md](spec/24-multi-tenancy.md), учётки заводит оператор), не блочный редактор уровня Notion, не обход ограничений площадок. Новая функциональность появляется только через issue + правку [spec/18-roadmap.md](spec/18-roadmap.md) — агент не расширяет скоуп по собственной инициативе, даже если «удобно сделать заодно».

## 4. Зафиксированные технические решения

Журнал D-01…D-19 — [spec/01-architecture.md](spec/01-architecture.md) §4. Краткая выжимка: SSR html/template + HTMX, Tiptap — единственный JS-island; хранилище — за репозиторными интерфейсами в `core`, SQL только в `internal/store/<backend>`, v1-бэкенд — SQLite, PostgreSQL добавляется второй реализацией без правок ядра (D-15); чистый `database/sql` без sqlc; роутер — stdlib `net/http` (Go 1.22+ паттерны); SQLite-драйвер `modernc.org/sqlite` (без cgo); entity-модель с оффсетами в рунах; YAML + ручной env-override; очередь = таблица `publications`; правки опубликованного — по кнопке per-платформа; медиа — оригинал + очищаемый кэш; свой раннер миграций; argon2id; AES-256-GCM для credentials; in-proc тикер-планировщик; prometheus/client_golang; уведомления о сбоях — best-effort каналы tg/email/webhook, email через stdlib `net/smtp` (D-16); аналитика — SQL-агрегаты по своим таблицам + опциональный `StatsProvider` адаптера со снапшотами аудитории (D-17); аудит-журнал — append-only `audit_log` с закрытым словарём действий, запись в одной транзакции с мутацией (D-18); мультитенантность v2 — учётки в БД, роли admin|author, изоляция по владельцу как контракт хранилища, персональные API-токены хэшами (D-19).

**Allow-list прямых Go-зависимостей:** `modernc.org/sqlite`, `gopkg.in/yaml.v3`, `golang.org/x/crypto`, `github.com/prometheus/client_golang`. Добавление зависимости или ревизия решения D-NN — только через правку спеки в том же PR, с обоснованием; молча — никогда.

## 5. Конвенции Go-кода

- Layout: `cmd/rupor` + `internal/{core,store,adapter,scheduler,api,web,config,auth,media,notify,stats,obs}` ([spec/01-architecture.md](spec/01-architecture.md) §3). Правило зависимостей: `core` не импортирует `store`/`api`/`web`; адаптеры знают только `core` и `adapter`; SQL — только внутри `internal/store/<backend>` (D-15), появление SQL в другом пакете — блокер ревью.
- `gofmt` обязателен, линт — `golangci-lint` (конфиг в репо); `CGO_ENABLED=0` всегда — код, требующий cgo, не принимается.
- Ошибки: обёртка с контекстом (`fmt.Errorf("...: %w", err)`), ошибки адаптеров — только через `adapter.Error` с классификацией ([spec/04-adapters.md](spec/04-adapters.md) §4).
- Тесты: table-driven; адаптеры тестируются через `httptest`-моки API площадок, сеть в тестах запрещена; конвертации контента обязаны иметь round-trip тесты ([spec/02-content-model.md](spec/02-content-model.md) §9).
- Логи — только через настроенный slog с полями из [spec/13-observability.md](spec/13-observability.md) §1; секреты в логах — критический баг ([spec/12-security.md](spec/12-security.md) §5).
- Бюджет ресурсов: 1 vCPU / 512 MB; решения, требующие фоновой прожорливости, отклоняются.

## 6. Правила коммитов

- Conventional Commits: `feat:`, `fix:`, `docs:`, `test:`, `refactor:`, `chore:` (+ scope по пакету: `feat(adapter/vk): ...`). Язык сообщений — английский. Коммиты атомарные: одна логическая правка = один коммит.
- **Запрещены любые маркеры участия AI**: никаких `Co-Authored-By: Claude`, `Generated with ...` и подобных трейлеров — ни в коммитах, ни в PR-описаниях.
- Changelog собирается из сообщений коммитов (goreleaser) — пиши их как строки будущих release notes.

## 7. Порядок работы по milestone'ам

Текущий этап и состав работ — [spec/18-roadmap.md](spec/18-roadmap.md) (M0 → M1 → M2 → M3 → v1.0). Задача считается завершённой, когда выполнены приёмочные критерии профильного файла спеки (последний раздел каждого файла). Spec-first: если реализация требует отступить от спеки — сначала PR-правка спеки (см. раздел 8), потом код; «поправлю спеку потом» не бывает.

## 8. Правила изменения spec/

- Новое техническое решение → строка D-NN в журнале [spec/01-architecture.md](spec/01-architecture.md) §4 + правка профильного файла.
- Новый риск или закрытие вопроса → [spec/20-risks.md](spec/20-risks.md) (единственный файл, правится без PR-дискуссии).
- Изменение покрытия требований → синхронно обновить матрицу в [spec/README.md](spec/README.md) §6 и шапку «Покрывает» файла.
- Markdown в спеке — без хардврапа: один абзац = одна длинная строка; язык — русский.
- Факты о внешних API (лимиты, флоу, коды ошибок) — всегда с пометкой «(проверено YYYY-MM-DD)».

## 9. Команды разработки

Заполняется в M0 при появлении Makefile/CI. Ожидаемый набор: `make lint`, `make test`, `make build`, локальный запуск `go run ./cmd/rupor serve --config config.yaml`. До M0 — раздел-заглушка; не выдумывай команды, которых нет.
