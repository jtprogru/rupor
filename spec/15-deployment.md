# 15 — Развёртывание и эксплуатация

- **Статус:** зафиксировано
- **Milestone:** M0 (goreleaser snapshot), M3 (полная документация деплоя)
- **Покрывает:** NFR-1, NFR-5, NFR-7; FR-25 в части «обязательный HTTPS за реверс-прокси»
- **Смежные файлы:** [03-storage.md](03-storage.md), [12-security.md](12-security.md), [13-observability.md](13-observability.md), [14-config.md](14-config.md), [19-oss.md](19-oss.md)

## 1. Артефакты релиза (NFR-7)

- **Бинарник.** Один статический Go-бинарник (`CGO_ENABLED=0`, драйвер SQLite без cgo — D-04) для `linux/amd64`, `linux/arm64` и `darwin/arm64` (последний — для локальной разработки, не «поддерживаемая платформа эксплуатации»). Внутри — embed фронтенда, миграций и базы таймзон (`import _ "time/tzdata"`): в scratch/distroless нет tzdata, и без embed любое значение `timezone`, кроме UTC, валило бы старт ([14-config.md](14-config.md)). Снаружи ничего не нужно.
- **Сборка.** goreleaser; конфиг `.goreleaser.yaml` в корне репозитория с первого дня, в CI начиная с M0 гоняется `goreleaser release --snapshot` — сборка релизных артефактов проверяется на каждом PR, а не в день релиза. Версия/коммит/дата вшиваются через ldflags (их читает `rupor version`, [16-cli.md](16-cli.md)).
- **Docker-образ.** База — `scratch` или distroless (`static`): в образе только бинарник и ca-certificates. Multi-arch manifest `amd64` + `arm64`. Теги: точный semver (`v1.2.3`), мажор-минор (`1.2`), `latest` на последний стабильный релиз. Публикация — `ghcr.io/jtprogru/rupor`.
- **Способы установки:** `docker` / `docker compose` (основной путь, раздел 2); прямое скачивание релизного архива:

```bash
curl -fsSL https://github.com/jtprogru/rupor/releases/latest/download/rupor_linux_amd64.tar.gz | tar -xz rupor
sudo install -m 0755 rupor /usr/local/bin/rupor
```

- В перспективе (v1.x) — Homebrew tap `jtprogru/tap` по аналогии со srekit; goreleaser умеет публиковать формулу автоматически, поэтому это дешёвая опция, но в скоуп v1.0 она не входит.

## 2. docker-compose.example.yml

Файл `docker-compose.example.yml` лежит в корне репозитория (гигиена из ТЗ §9); содержимое ниже — источник правды для него.

```yaml
# rupor — пример docker-compose. Скопируйте в docker-compose.yml; секреты — в .env рядом (14-config.md).
services:
  rupor:
    image: ghcr.io/jtprogru/rupor:latest   # для продакшена зафиксируйте точный тег, напр. :v1.0.0
    restart: unless-stopped
    volumes:
      - ./data:/data                       # каталог данных: rupor.db + media/ (03-storage.md §5)
      - ./config.yaml:/etc/rupor/config.yaml:ro  # конфиг; можно обойтись только env (14-config.md §5)
    command: ["serve", "--config", "/etc/rupor/config.yaml"]
    environment:
      RUPOR_DATA_DIR: /data
      # Секреты — только через .env, не в этом файле (env перекрывает config.yaml):
      RUPOR_SECURITY_CREDENTIALS_KEY: ${RUPOR_SECURITY_CREDENTIALS_KEY}
      RUPOR_AUTH_PASSWORD_HASH: ${RUPOR_AUTH_PASSWORD_HASH}
      GOMEMLIMIT: 200MiB                   # мягкий потолок памяти Go-рантайма (NFR-5, раздел 7)
    ports:
      - "127.0.0.1:8080:8080"              # наружу НЕ публикуем: только через реверс-прокси с HTTPS (раздел 3)

  # Опциональный реверс-прокси рядом (если нет внешнего): Caddy сам получит и продлит TLS.
  # caddy:
  #   image: caddy:2
  #   restart: unless-stopped
  #   ports: ["80:80", "443:443"]
  #   volumes:
  #     - ./Caddyfile:/etc/caddy/Caddyfile:ro
  #     - caddy_data:/data      # + объявить caddy_data в top-level volumes
```

## 3. Реверс-прокси и HTTPS (FR-25)

rupor слушает plain HTTP на `server.listen` и **не** терминирует TLS сам: обязательный HTTPS обеспечивает реверс-прокси, а `server.base_url` в конфиге ([14-config.md](14-config.md)) указывает внешний https-URL — от него зависят абсолютные ссылки и атрибуты cookie.

**Caddy** (рекомендуемый вариант — автоматический TLS без единой настройки):

```
rupor.example.com {
    @metrics path /metrics
    respond @metrics 403                # метрики наружу не публикуем (13-observability.md)
    header Strict-Transport-Security "max-age=31536000"
    reverse_proxy 127.0.0.1:8080
}
```

**nginx** (server-блок; сертификаты — certbot или свои):

```nginx
server {
    listen 443 ssl;
    server_name rupor.example.com;
    # ssl_certificate / ssl_certificate_key — certbot или свои
    client_max_body_size 21m;  # согласовано с media.max_upload_mb (дефолт 20) + запас на multipart-обвязку
    add_header Strict-Transport-Security "max-age=31536000" always;

    location /metrics {        # метрики наружу не публикуем (13-observability.md)
        deny all;
    }

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Host $host;
    }
}
```

Рекомендация для любого прокси: `/metrics` не публиковать наружу — либо `deny`/эквивалент на прокси (как выше), либо скрейпить мимо прокси напрямую с localhost/приватной сети; детали и альтернатива с отдельным listen-адресом — [13-observability.md](13-observability.md).

## 4. Каталог данных

Layout `data_dir` — целиком из [03-storage.md](03-storage.md) §5: `rupor.db` (+ `rupor.db-wal`, `rupor.db-shm`) и `media/` с подкаталогами `orig/` (оригиналы, источник правды) и `cache/` (пережатые версии per-платформа, воспроизводимо, можно чистить). Права на `data_dir` — `0700`, владелец — пользователь, под которым работает процесс: внутри лежат зашифрованные credentials площадок и сессии, лишним читателям там делать нечего. В Docker каталог данных — volume (`./data:/data` из раздела 2) с `RUPOR_DATA_DIR=/data`. Переезд инсталляции на другой сервер = перенос каталога данных + файла `config.yaml` (или env-набора) — больше у rupor состояния нет.

## 5. Бэкап и восстановление (NFR-4)

Процедура для дефолтного sqlite-бэкенда; при внешнем PostgreSQL (v1.x–v2, D-15) бэкап БД делается штатным `pg_dump` силами оператора, а `media/orig/` бэкапится так же. Полный вариант скрипта из [03-storage.md](03-storage.md) §7 (снапшот SQLite через `.backup` — безопасен при работающем сервисе; `media/cache/` не бэкапится — воспроизводим из оригиналов). Вместе с данными бэкапится конфиг (или `.env`): в `data_dir` нет `security.credentials_key`, а без ключа `accounts.credentials` из восстановленной БД нерасшифруемы ([12-security.md](12-security.md) §6):

```bash
#!/bin/sh
set -eu
DATA="${RUPOR_DATA_DIR:-/var/lib/rupor}"
DEST="/backup/rupor/$(date +%F)"
mkdir -p "$DEST"
sqlite3 "$DATA/rupor.db" ".backup '$DEST/rupor.db'"
rsync -a "$DATA/media/orig/" "$DEST/media/orig/"
cp /etc/rupor/config.yaml "$DEST/config.yaml"  # без security.credentials_key бэкап БД не расшифровать (12-security §6)
find /backup/rupor -mindepth 1 -maxdepth 1 -type d -mtime +30 -exec rm -rf {} +  # ротация: 30 дней
```

Расписание — systemd-timer (предпочтительно: `Persistent=true` догоняет пропуски после даунтайма) или cron:

```ini
# rupor-backup.service: [Service] Type=oneshot, ExecStart=/usr/local/bin/rupor-backup.sh
# /etc/systemd/system/rupor-backup.timer
[Timer]
OnCalendar=daily
Persistent=true
[Install]
WantedBy=timers.target
```

Эквивалент в cron: `30 3 * * * /usr/local/bin/rupor-backup.sh`.

**Восстановление, пошагово:** (1) остановить сервис (`docker compose stop rupor` или `systemctl stop rupor`); (2) положить `rupor.db` из бэкапа на место `<data_dir>/rupor.db`, удалив старые `rupor.db-wal`/`rupor.db-shm`; (3) восстановить `media/orig/` (`rsync -a` из бэкапа); (4) запустить сервис — миграции при старте догонят схему при необходимости ([03-storage.md](03-storage.md) §7); (5) проверить `/readyz` и открыть панель.

**Проверка бэкапа** — раз в квартал (бэкап, который ни разу не восстанавливали, — это не бэкап): восстановиться во временный каталог и убедиться в целостности базы: `sqlite3 /tmp/restore-test/rupor.db "PRAGMA integrity_check;"` должен вернуть `ok`.

## 6. Systemd-юнит (установка без Docker)

```ini
# /etc/systemd/system/rupor.service
[Unit]
Description=rupor — self-hosted crossposting service
After=network-online.target
Wants=network-online.target

[Service]
User=rupor                     # альтернатива: DynamicUser=yes + StateDirectory=rupor
ExecStart=/usr/local/bin/rupor serve --config /etc/rupor/config.yaml
Restart=on-failure
Environment=GOMEMLIMIT=200MiB
MemoryMax=256M
ProtectSystem=strict           # вся ФС read-only для процесса…
ReadWritePaths=/var/lib/rupor  # …кроме data_dir
NoNewPrivileges=yes

[Install]
WantedBy=multi-user.target
```

`User=rupor` — выделенный системный пользователь, владелец `data_dir` (`/var/lib/rupor`, права `0700` — раздел 4); допустим `DynamicUser=yes`. `ProtectSystem=strict` делает всю ФС read-only для процесса, `ReadWritePaths` открывает на запись ровно `data_dir` — значение должно совпадать с `data_dir` из конфига. `MemoryMax=256M` — жёсткая страховка бюджета NFR-5: до неё процесс не должен доходить никогда (мягкий потолок — `GOMEMLIMIT`, раздел 7), а если дошёл — пусть лучше упадёт и рестартует (`Restart=on-failure`), чем задушит VPS.

## 7. Ресурсный бюджет (NFR-5)

Целевой профиль — VPS 1 vCPU / 512 MB RAM ([01-architecture.md](01-architecture.md) §5). Ожидаемое поведение: **idle RSS < 50 MB** (в отсутствие работы — только редкий поллинг планировщика и health-чеки); пики памяти и CPU — при публикации альбома, когда пережатие изображений в `media/cache/` — самая дорогая операция сервиса (несколько десятков МБ на декод крупного изображения, обрабатываются последовательно в пределах воркера). Во все примеры юнитов и композа закладывается `GOMEMLIMIT=200MiB` — мягкий потолок Go-рантайма, заставляющий GC ужиматься до того, как сработает жёсткий `MemoryMax`/лимит контейнера, и оставляющий запас остальной системе на 512 MB-машине.

## 8. Обновление и откат

Обновление: заменить бинарник (или тег образа) → рестарт сервиса → миграции применяются автоматически на старте, до готовности `/readyz` ([03-storage.md](03-storage.md) §6) — отдельного шага «накатить миграции» при обновлении нет (для CI/предварительной проверки есть `rupor migrate`, [16-cli.md](16-cli.md)). Откат бинарника на предыдущую версию безопасен только в пределах одной версии схемы БД: миграции up-only (D-10), и если новая версия успела применить миграцию, старый бинарник со старой схемой не встретится — откат в этом случае означает восстановление `data_dir` из бэкапа, снятого до обновления (поэтому бэкап перед мажорным обновлением обязателен). Semver-политика: патчи и минорные версии обновляются без ручных действий; перед мажорной версией — читать release notes, там перечисляются несовместимые изменения и ручные шаги.

## 9. Приёмочные критерии

- [ ] NFR-1: `docker compose up -d` из `docker-compose.example.yml` на чистой VPS (заполнены только `.env` и минимальный `config.yaml`) доводит до рабочей панели ≤ 5 минут; проверка DoD — незнакомый с проектом человек разворачивает по README за ≤ 15 минут.
- [ ] Релизный бинарник статический: `ldd rupor` → `not a dynamic executable`; собран с `CGO_ENABLED=0` под linux/amd64 и linux/arm64.
- [ ] `docker manifest inspect ghcr.io/jtprogru/rupor:latest` показывает мульти-арх (amd64 + arm64); goreleaser snapshot собирается в CI с M0.
- [ ] Бэкап-скрипт из раздела 5, снятый при работающем сервисе, восстанавливается по шагам раздела 5; `PRAGMA integrity_check` на восстановленной базе возвращает `ok`.
- [ ] NFR-5: idle RSS < 50 MB подтверждён на VPS с 512 MB RAM; публикация поста с альбомом из 10 изображений не упирается в `MemoryMax=256M`.
- [ ] FR-25: в доке рабочие примеры Caddy и nginx из раздела 3; `/metrics` через прокси из примеров недоступен снаружи.
- [ ] Обновление на версию с новой миграцией: рестарт применяет миграцию до `/readyz`; запуск предыдущего бинарника поверх новой схемы завершается внятной ошибкой, а не тихой порчей данных (поведение раннера зафиксировано в [03-storage.md](03-storage.md) §6: версия в `schema_migrations` выше максимальной известной бинарнику — отказ старта).
