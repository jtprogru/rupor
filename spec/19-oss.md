# 19 — Open source: гигиена проекта

- **Статус:** зафиксировано
- **Milestone:** M0 (лицензия, каркас), M3 (полный состав к релизу v1.0)
- **Покрывает:** раздел 9 ТЗ; риск 4 (расползание скоупа)
- **Смежные файлы:** [12-security.md](12-security.md), [15-deployment.md](15-deployment.md), [18-roadmap.md](18-roadmap.md), [20-risks.md](20-risks.md)

## 1. Лицензия

MIT, файл `LICENSE` в корне с первого коммита. Обоснование: максимальная переиспользуемость «коллегами по цеху» без юридических вопросов; проект не содержит ноу-хау, которое имело бы смысл защищать copyleft'ом.

## 2. Состав репозитория

С первого дня (M0):

```
LICENSE
README.md                  — позиционирование, гифка (с M3), quickstart
AGENTS.md                  — рабочий гайд для агентных инструментов
CONTRIBUTING.md            — как собрать, как прогнать тесты, как предложить фичу
SECURITY.md                — приватный репорт уязвимостей (раздел 4)
config.example.yaml        — из 14-config §4, проходит валидацию как есть
docker-compose.example.yml — из 15-deployment §2
.github/ISSUE_TEMPLATE/    — bug_report.md, feature_request.md, new_platform.md
.github/workflows/         — ci.yml (lint+test+govulncheck), release.yml (goreleaser)
spec/                      — эта спецификация; источник правды по требованиям
docs/                      — пользовательская документация (раздел 3)
```

README обязан дословно содержать раздел «Не-цели» из [README.md](README.md) спеки (риск 4): не SMM-комбайн, не публичный SaaS (без самостоятельной регистрации и биллинга; мультитенантность в пределах инсталляции — v2, [24-multi-tenancy.md](24-multi-tenancy.md)), не блочный редактор, не обход ограничений площадок.

## 3. Пользовательская документация `docs/`

Пишется к M3 (часть DoD: развёртывание за 15 минут по инструкции):

| Файл | Содержание | Источник |
|---|---|---|
| `docs/deploy.md` | docker-compose, systemd, Caddy/nginx, бэкапы | [15-deployment.md](15-deployment.md) |
| `docs/configuration.md` | reference конфига, env-переменные, секреты | [14-config.md](14-config.md) |
| `docs/platforms/telegram.md` | подключение бота, права, лимиты | [05-adapter-telegram.md](05-adapter-telegram.md) |
| `docs/platforms/vk.md` | получение токена (с датой актуальности!), подключение | [06-adapter-vk.md](06-adapter-vk.md) |
| `docs/adapters.md` | «как написать адаптер» — главная точка роста сообщества | [04-adapters.md](04-adapters.md) §7 |
| `docs/ads.md` | маркировка рекламы + юридический дисклеймер дословно | [09-ads-marking.md](09-ads-marking.md) §6 |

Правило: `docs/` — производная от `spec/`; при расхождении сначала правится спека, затем дока (spec-first).

## 4. SECURITY.md

Сервис хранит токены площадок — к безопасности отнесутся серьёзно, и мы тоже. Содержание: (1) поддерживаемые версии (последний минор); (2) контакт для приватного репорта — email jtprogru@gmail.com (позже — GitHub private vulnerability reporting, включить в настройках репо); (3) обещание ответа в 7 дней; (4) просьба не открывать публичные issue до фикса. Процессная часть и модель угроз — [12-security.md](12-security.md).

## 5. Версионирование и changelog

- Semver: `v0.x` до v1.0 (M0–M3, ломать можно), с v1.0.0 — совместимость API и конфига в пределах мажора; схема БД — up-only миграции, «вниз» = бэкап ([03-storage.md](03-storage.md) §6).
- Changelog — release notes goreleaser из conventional commits (`feat:`/`fix:`/`docs:`/`chore:`); отдельный CHANGELOG.md не ведём — источник один.
- Релиз = тег `vX.Y.Z` → CI собирает бинарники (amd64/arm64) + Docker-образ + release notes ([15-deployment.md](15-deployment.md) §1).

## 6. Управление скоупом (риск 4)

Классическая смерть таких проектов — «а давай ещё воронки и A/B-тесты» (базовая статистика площадок — в скоупе с v0.4, [22-analytics.md](22-analytics.md), но её границы зафиксированы там же). Механика защиты:

1. Раздел «Не-цели» в README — дословно из спеки; ссылка на него — первый ответ в любом идейном issue.
2. Новые фичи — только через issue с обоснованием; фича принимается в работу только после появления в [18-roadmap.md](18-roadmap.md) (правка спеки — часть акцепта).
3. Приоритет новых площадок — issue-голосование ([04-adapters.md](04-adapters.md) §8).
4. Правки `spec/` — обычный PR-процесс; решение из журнала [01-architecture.md](01-architecture.md) §4 меняется только с обоснованием в PR.

## 7. Приёмочные критерии

- [ ] M0: LICENSE, CONTRIBUTING.md, config.example.yaml, docker-compose.example.yml, шаблоны issue и CI существуют и рабочие с первого публичного коммита.
- [ ] M3: README содержит гифку, quickstart и дословный раздел «Не-цели»; все шесть файлов docs/ из раздела 3 написаны.
- [ ] SECURITY.md существует с M0; private vulnerability reporting включён в настройках GitHub-репозитория.
- [ ] Релиз по тегу собирает artefacts для linux amd64/arm64 + multi-arch Docker-образ с release notes без ручных шагов.
- [ ] config.example.yaml из репозитория проходит `rupor serve`-валидацию (с подставленными секретами) — проверяется в CI.
