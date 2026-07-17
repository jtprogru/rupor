# 14 — Конфигурация

- **Статус:** зафиксировано
- **Milestone:** M0 (каркас), пополняется по milestone'ам
- **Покрывает:** NFR-2; FR-8, FR-16 (места настроек); решение D-06
- **Смежные файлы:** [01-architecture.md](01-architecture.md), [09-ads-marking.md](09-ads-marking.md), [12-security.md](12-security.md), [15-deployment.md](15-deployment.md)

## 1. Принципы (NFR-2, D-06)

Конфигурация — один YAML-файл, путь задаётся флагом `--config /etc/rupor/config.yaml`, дефолт — `./config.yaml`. Поверх файла накладываются переменные окружения: **env всегда перекрывает файл**. Других источников (флаги на каждую настройку, remote config) нет и не планируется.

Реализация (D-06): парсинг через `gopkg.in/yaml.v3`, env-override — ручной маппинг в `internal/config`, без viper. Поведение полностью предсказуемо: каждый ключ конфига явно перечислен в структуре Go, каждый env-override — в таблице маппинга.

Схема имён env: `RUPOR_` + путь ключа в верхнем регистре, сегменты через `_`. Пример: `server.base_url` → `RUPOR_SERVER_BASE_URL`. Коллизии от вложенности (когда `a.b_c` и `a_b.c` дали бы одно имя) разрешаются явной таблицей маппинга в коде; чтобы таблица оставалась однозначной, вложенные секции с подчёркиваниями в именах ключей запрещены в схеме конфига (подчёркивания допустимы только в листовых ключах вроде `base_url`).

## 2. Секреты

Три равноправных способа задать секрет (NFR-2):

1. Прямо в YAML-конфиге.
2. В отдельном файле с правами `0600`, который подключается основным конфигом на уровне деплоя (рекомендация для продакшена в доке: секция `auth`/`security` выносится во второй файл, склейка — ответственность оператора; rupor не реализует `include`).
3. Через env-переменные (`RUPOR_AUTH_API_TOKEN=...`) — рекомендуемый способ для docker-compose.

Секретные ключи конфига: `auth.password_hash`, `auth.api_token`, `security.credentials_key`, `notifications.telegram.bot_token`, `notifications.email.password`, `notifications.webhook.secret`. Токены площадок (Telegram bot token, VK access token) в конфиге **не живут**: они хранятся в БД в таблице `accounts`, зашифрованные ключом `security.credentials_key` (AES-256-GCM, D-12, [12-security.md](12-security.md)).

Секреты никогда не пишутся в логи. Это гарантируется машинно: slog-редактор (`internal/obs`) маскирует значения секретных ключей во всех записях на любом уровне логирования; список маскируемых ключей и механика — [12-security.md](12-security.md).

## 3. Полный reference

| Ключ | Тип | Дефолт | Описание | Milestone |
|---|---|---|---|---|
| `server.listen` | string | `":8080"` | Адрес и порт HTTP-сервера | M0 |
| `server.base_url` | string | — (обязателен) | Внешний URL инсталляции за реверс-прокси (`https://rupor.example.com`); нужен для абсолютных ссылок и атрибутов cookie | M0 |
| `server.behind_proxy` | bool | `false` | Доверять заголовку `X-Forwarded-For` от реверс-прокси при определении клиентского IP (влияет на rate limit логина, [12-security.md](12-security.md)); при `false` используется RemoteAddr. За реверс-прокси значение `true` обязательно — иначе лимит логина видит всех клиентов одним IP и блокирует владельца ([12-security.md](12-security.md) §4) | M1 |
| `data_dir` | string | `"./data"` | Каталог данных: media + дефолтное расположение SQLite ([03-storage.md](03-storage.md)) | M0 |
| `storage.driver` | enum | `sqlite` | Бэкенд хранилища (D-15); v1 — только `sqlite`, значение `postgres` появится вместе с реализацией ([03-storage.md](03-storage.md) §1.2) | M0 |
| `storage.sqlite.path` | string | `"<data_dir>/rupor.db"` | Путь к файлу SQLite; дефолт — внутри каталога данных | M0 |
| `auth.username` | string | `"admin"` | Имя единственного пользователя панели | M1 |
| `auth.password_hash` | string | — (обязателен с M1) | Хеш пароля argon2id (D-11); генерируется командой `rupor passwd` ([16-cli.md](16-cli.md)) | M1 |
| `auth.api_token` | string | `""` | Статический токен для API-автоматизации; пустая строка = доступ по API-токену выключен | M1 |
| `security.credentials_key` | string | — (обязателен с M1) | Ключ шифрования credentials площадок: 32 байта в base64 (D-12) | M1 |
| `timezone` | string | системная | IANA-таймзона инсталляции для планировщика и отображения дат (FR-16), напр. `Europe/Moscow` | M0 |
| `scheduler.poll_interval` | duration | `"5s"` | Интервал поллинга due-задач планировщиком (D-13) | M1 |
| `scheduler.workers` | int | `2` | Размер воркер-пула публикаций (D-13) | M1 |
| `scheduler.shutdown_timeout` | duration | `"10s"` | Сколько ждать довершения `in_flight`-задач при graceful shutdown ([08-scheduler.md](08-scheduler.md)) | M1 |
| `publish.retry.base` | duration | `"30s"` | База экспоненциального бэкоффа ретраев ([07-publishing.md](07-publishing.md)) | M1 |
| `publish.retry.cap` | duration | `"30m"` | Потолок интервала между ретраями | M1 |
| `publish.retry.max_attempts` | int | `5` | Максимум автоматических попыток; дальше — только ручной retry | M1 |
| `http_client.timeout` | duration | `"30s"` | Общий таймаут HTTP-клиента адаптеров площадок | M1 |
| `media.max_upload_mb` | int | `20` | Лимит размера загружаемого файла, МБ; разрешённые типы захардкожены: jpeg/png/webp/gif (FR-3) | M1 |
| `ads.templates.<platform>.text` | string | `"Реклама. {advertiser}. erid: {erid}"` | Шаблон маркировки per-платформа с плейсхолдерами `{erid}`, `{advertiser}` (FR-8, [09-ads-marking.md](09-ads-marking.md)) | M2 |
| `ads.templates.<platform>.position` | enum | `end` | Позиция маркировки в посте: `start` \| `end` (FR-8) | M2 |
| `platforms.telegram.long_post_strategy` | enum | `media_plus_message` | Поведение при подписи длиннее 1024: `media_plus_message` (медиа + отдельное сообщение) \| `reject` (FR-17) | M1 |
| `platforms.telegram.disable_link_preview` | bool | `false` | Отключить превью ссылок в постах Telegram | M1 |
| `platforms.vk.degradation` | enum | `strip` | Деградация форматирования для VK: `strip` \| `unicode` \| `markdown-literal` (FR-14) | M2 |
| `logging.level` | enum | `info` | Уровень логирования: `debug` \| `info` \| `warn` \| `error` | M0 |
| `logging.format` | enum | `text` | Формат логов slog: `text` \| `json` (NFR-3) | M0 |
| `metrics.enabled` | bool | `true` | Экспорт Prometheus-метрик на `/metrics` (NFR-3) | M0 |
| `health.check_interval` | duration | `"15m"` | Интервал фоновой проверки подключений площадок `HealthChecker` ([13-observability.md](13-observability.md)); `"0"` = выключено | M3 |
| `notifications.telegram.bot_token` | string | `""` | Бот Telegram-канала уведомлений о сбоях ([21-notifications.md](21-notifications.md)) — отдельный от аккаунтов публикации; пусто = канал выключен | M3 |
| `notifications.telegram.chat_id` | string | `""` | Получатель уведомлений: id чата или `@username` | M3 |
| `notifications.email.smtp_host` | string | `""` | SMTP-хост email-канала уведомлений; пусто = канал выключен | M3 |
| `notifications.email.smtp_port` | int | `587` | SMTP-порт | M3 |
| `notifications.email.username` | string | `""` | SMTP-логин | M3 |
| `notifications.email.password` | string | `""` | SMTP-пароль | M3 |
| `notifications.email.from` | string | `""` | Адрес отправителя | M3 |
| `notifications.email.to` | string | `""` | Адрес получателя | M3 |
| `notifications.email.starttls` | bool | `true` | STARTTLS при отправке; `false` — только для тестовых стендов ([21-notifications.md](21-notifications.md) §3.2) | M3 |
| `notifications.webhook.url` | string | `""` | URL webhook-канала уведомлений; пусто = канал выключен | M3 |
| `notifications.webhook.secret` | string | `""` | Секрет HMAC-SHA256-подписи `X-Rupor-Signature`; пусто = без подписи | M3 |
| `stats.collect_interval` | duration | `"1h"` | Интервал фонового сбора статистики аудитории ([22-analytics.md](22-analytics.md) §4); `"0"` = сбор выключен, слой активности работает всегда | M4 |
| `stats.post_window` | duration | `"720h"` | Окно свежести: per-пост метрики собираются для публикаций моложе этого окна (30 суток) | M4 |
| `audit.retention` | duration | `"8760h"` | Срок хранения записей аудит-журнала ([23-audit-log.md](23-audit-log.md) §5), чистка — на тике планировщика; `"0"` = хранить бессрочно | M4+ |

Типы `duration` — строки в формате Go `time.ParseDuration` (`30s`, `5m`, `1h30m`). Ключи секции `ads.templates` — идентификаторы платформ из adapter registry (`telegram`, `vk`); незаданная платформа наследует дефолтный шаблон.

## 4. config.example.yaml

Файл `config.example.yaml` лежит в корне репозитория и является каноническим примером; содержимое ниже — источник правды для него.

```yaml
# rupor — пример конфигурации. Скопируйте в config.yaml и заполните секреты.
# Любой ключ можно переопределить env-переменной: server.base_url → RUPOR_SERVER_BASE_URL.

server:
  listen: ":8080"                      # адрес HTTP-сервера
  base_url: "https://rupor.example.com" # внешний URL за реверс-прокси (для ссылок и cookie)
  behind_proxy: false                  # доверять X-Forwarded-For от реверс-прокси (клиентский IP для rate limit логина)

data_dir: "./data"                     # каталог данных: media + (по умолчанию) файл SQLite

storage:
  driver: sqlite                       # бэкенд хранилища; v1 — только sqlite (D-15)
  sqlite:
    path: ""                           # путь к файлу БД; пусто = <data_dir>/rupor.db

# Таймзона инсталляции (IANA). Если не задана — берётся системная.
timezone: "Europe/Moscow"

auth:
  username: "admin"
  # Хеш пароля argon2id. Сгенерировать: rupor passwd
  password_hash: "CHANGE_ME"
  # Статический токен для API-автоматизации. Пусто = доступ по токену выключен.
  api_token: ""

security:
  # Ключ шифрования credentials площадок: 32 байта в base64.
  # Сгенерировать: openssl rand -base64 32
  credentials_key: "CHANGE_ME"

scheduler:
  poll_interval: "5s"                  # как часто планировщик опрашивает очередь
  workers: 2                           # воркеры публикации (2–4 достаточно)
  shutdown_timeout: "10s"              # ожидание довершения in_flight-задач при graceful shutdown

publish:
  retry:
    base: "30s"                        # база экспоненциального бэкоффа
    cap: "30m"                         # потолок интервала между попытками
    max_attempts: 5                    # дальше — только ручной «Повторить»

http_client:
  timeout: "30s"                       # общий таймаут запросов к API площадок

media:
  max_upload_mb: 20                    # лимит загрузки; типы фиксированы: jpeg/png/webp/gif

ads:
  templates:
    telegram:
      text: "Реклама. {advertiser}. erid: {erid}"
      position: end                    # start | end
    vk:
      text: "Реклама. {advertiser}. erid: {erid}"
      position: end

platforms:
  telegram:
    long_post_strategy: media_plus_message  # media_plus_message | reject
    disable_link_preview: false
  vk:
    degradation: strip                 # strip | unicode | markdown-literal

logging:
  level: info                          # debug | info | warn | error
  format: text                         # text | json

metrics:
  enabled: true                        # Prometheus на /metrics

health:
  check_interval: "15m"                # фоновая проверка подключений площадок; "0" = выключено

# Уведомления о сбоях публикации (21-notifications.md).
# Канал включён, если его секция заполнена; частично заполненная секция — ошибка старта.
notifications:
  telegram:
    bot_token: ""                      # отдельный бот для уведомлений; пусто = канал выключен
    chat_id: ""                        # id чата или @username
  email:
    smtp_host: ""                      # пусто = канал выключен
    smtp_port: 587
    username: ""
    password: ""
    from: ""
    to: ""
    starttls: true                     # false — только для тестовых стендов
  webhook:
    url: ""                            # пусто = канал выключен
    secret: ""                         # HMAC-подпись X-Rupor-Signature; пусто = без подписи

stats:
  collect_interval: "1h"               # фоновый сбор статистики аудитории (22-analytics.md); "0" = выключено
  post_window: "720h"                  # per-пост метрики — для публикаций моложе окна (30 суток)

audit:
  retention: "8760h"                   # хранение аудит-журнала (23-audit-log.md); "0" = бессрочно
```

## 5. Валидация при старте

- **Отсутствующий файл конфига** — ошибка старта с внятным сообщением (какой путь искали, как указать `--config`). Исключение: если все обязательные ключи заданы через env, отсутствие файла допустимо — сценарий «чистый docker без volume под конфиг».
- **Неизвестный ключ в YAML** — ошибка старта: декодер `yaml.v3` работает в строгом режиме (`KnownFields(true)`), сообщение называет неизвестный ключ. Это защита от опечаток (`schedular:` не должен молча игнорироваться).
- **Невалидные значения** — ошибка старта: строка не парсится как duration, `timezone` не находится в базе IANA, `security.credentials_key` после base64-декодирования не равен 32 байтам, `position`/`degradation`/`long_post_strategy`/`logging.*` вне enum, `storage.driver` вне списка реализованных бэкендов (в v1 — только `sqlite`), `scheduler.workers` < 1, отсутствует обязательный ключ milestone'а.
- **Частично заполненная секция канала уведомлений** — ошибка старта: канал либо выключен (ключи секции пусты), либо заполнен полностью; сообщение перечисляет недостающие ключи ([21-notifications.md](21-notifications.md) §5).
- Валидация собирает **все** проблемы и выводит их одним списком, а не падает на первой — оператор чинит конфиг за один заход.
- Env-переменные проходят ту же валидацию, что и значения из файла, после наложения override.

## 6. Приёмочные критерии

- [ ] Env перекрывает файл: при `logging.level: info` в файле и `RUPOR_LOGGING_LEVEL=debug` в окружении сервис логирует на уровне debug (юнит-тест `internal/config`).
- [ ] Опечатка в ключе YAML (`schedular:`) валит старт с ошибкой, в тексте которой назван неизвестный ключ.
- [ ] Конфиг с тремя ошибками одновременно (невалидный duration, неизвестная TZ, короткий `credentials_key`) даёт одно сообщение со всеми тремя проблемами.
- [ ] Секреты (`auth.password_hash`, `auth.api_token`, `security.credentials_key`, расшифрованные credentials площадок) не встречаются в выводе логов ни на одном уровне, включая debug — тест на slog-редактор ([12-security.md](12-security.md)).
- [ ] `config.example.yaml` из раздела 4 проходит валидацию как есть после подстановки сгенерированных секретов вместо `CHANGE_ME`.
- [ ] Старт без файла конфига, но с полным набором обязательных ключей в env — успешен; без файла и без env — ошибка с указанием искомого пути.
