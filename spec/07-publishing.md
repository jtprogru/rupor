# 07 — Публикация и жизненный цикл поста

- **Статус:** зафиксировано
- **Milestone:** M1 (пайплайн, ретраи), M3 (edit/delete)
- **Покрывает:** FR-11–FR-13, FR-15, S5; решение D-08
- **Смежные файлы:** [03-storage.md](03-storage.md), [04-adapters.md](04-adapters.md), [08-scheduler.md](08-scheduler.md), [09-ads-marking.md](09-ads-marking.md), [21-notifications.md](21-notifications.md)

## 1. State-машина поста (FR-11)

Статусы — ровно те, что в CHECK-констрейнте `posts.status` ([03-storage.md](03-storage.md) §2): `draft | scheduled | publishing | published | partially_published | failed`.

```mermaid
stateDiagram-v2
    [*] --> draft: создание поста
    draft --> publishing: «Опубликовать»
    draft --> scheduled: «Запланировать»
    scheduled --> draft: отмена
    scheduled --> publishing: наступило время (планировщик)
    publishing --> published: все publications done
    publishing --> partially_published: часть done, остальные failed
    publishing --> failed: все publications failed
    partially_published --> published: успешный ручной retry упавших
    failed --> publishing: ручной retry
    published --> publishing: добавление площадок
    partially_published --> publishing: добавление площадок
```

| Из | Событие | Guard | В | Side-effects |
|---|---|---|---|---|
| — | создание поста | валидный контент | `draft` | INSERT в `posts`; `created_at = updated_at = now` |
| `draft` | кнопка «Опубликовать» | выбрана ≥ 1 площадка с подключённым аккаунтом | `publishing` | создание строк `publications` со статусом `pending` на каждую пару (пост, аккаунт); `updated_at = now` |
| `draft` | кнопка «Запланировать» | `scheduled_at` в будущем | `scheduled` | запись `scheduled_at`; `updated_at = now` |
| `scheduled` | отмена автором | время ещё не наступило | `draft` | `scheduled_at = NULL`; `updated_at = now` |
| `scheduled` | наступило время | `scheduled_at <= now` | `publishing` | планировщик ([08-scheduler.md](08-scheduler.md)) создаёт `publications` `pending`; `updated_at = now` |
| `publishing` | завершилась последняя задача | все `publications` поста `done` | `published` | `published_at = now`, если ещё пуст; `updated_at = now` |
| `publishing` | завершилась последняя задача | есть `done` и есть `failed`, активных нет | `partially_published` | `published_at = now`, если ещё пуст; `updated_at = now` |
| `publishing` | завершилась последняя задача | все `publications` поста `failed` | `failed` | `updated_at = now` |
| `partially_published` | успешный ручной retry последних упавших задач | после завершения все `publications` `done` | `published` | `updated_at = now` (`published_at` уже установлен) |
| `failed` | кнопка «Повторить» | есть `failed`-задачи | `publishing` | выбранные `failed`-задачи → `pending` (§2); `updated_at = now` |
| `published` | добавление площадок (`POST /posts/{id}/publish`, [10-api.md](10-api.md)) | у перечисленных аккаунтов нет задач по посту | `publishing` | новые строки `publications` `pending`; `published_at` **сохраняется**; `updated_at = now` |
| `partially_published` | добавление площадок | то же | `publishing` | то же |

Черновик (`draft`) можно свободно редактировать и удалять. Запланированный пост (`scheduled`) можно отредактировать или отменить до наступления времени (FR-16, детали окна и гонки «редактирование vs срабатывание» — [08-scheduler.md](08-scheduler.md)). Недопустимые переходы (например, `published → draft`) отвергаются ядром с ошибкой.

## 2. State-машина задачи публикации

Одна строка `publications` = одна площадка одного поста (S5): повторная публикация затрагивает только упавшую задачу и не создаёт дублей на площадках, где задача уже `done`. Статусы — из CHECK-констрейнта `publications.status`: `pending | in_flight | retry_wait | done | failed | deleted`.

| Из | Событие | Guard | В | Side-effects |
|---|---|---|---|---|
| `pending` | воркер захватил задачу | `next_attempt_at IS NULL OR next_attempt_at <= now` (выборка — 03 §4) | `in_flight` | `attempts += 1`; `updated_at = now` |
| `in_flight` | `Publish` успешен (или `Prober.Exists` нашёл пост, §5) | — | `done` | запись `platform_post_id`, `platform_post_url` из `PostRef`; `published_at = now`; `updated_at = now`; пересчёт агрегата (§3) |
| `in_flight` | `ErrRetryable` / `ErrRateLimited` | `attempts < max` (§4) | `retry_wait` | `error`, `error_kind`, `next_attempt_at` по формуле §4; `updated_at = now` |
| `in_flight` | `ErrPermanent`, либо любая ошибка при `attempts >= max` | — | `failed` | `error`, `error_kind`; `updated_at = now`; пересчёт агрегата (§3); уведомление о сбое ([21-notifications.md](21-notifications.md)) |
| `retry_wait` | наступил `next_attempt_at` | воркер захватил (03 §4) | `in_flight` | `attempts += 1`; `updated_at = now` |
| `failed` | кнопка «Повторить» | — | `pending` | `next_attempt_at = NULL`; `attempts` **обнуляется** — задача снова получает полный бюджет автопопыток (история попыток остаётся в логах и метриках); `updated_at = now` |
| `in_flight` | рестарт процесса | процесс упал посреди попытки | `retry_wait` | `next_attempt_at = now`, `error_kind = 'retryable'` (03 §4 — прошлые значения недостоверны); дальше — путь идемпотентности §5 |
| `done` | «Удалить на площадке» успешен (§6) | — | `deleted` | `updated_at = now`; `platform_post_id`/`platform_post_url` **сохраняются** (журнал FR-10) |

`deleted` — терминальный статус успешного удаления с площадки: ссылки публикации остаются в журнале, а в пересчёте агрегатного статуса поста (§3) `deleted`-задачи не участвуют (статус поста не меняют).

## 3. Пайплайн попытки

Внутри `in_flight` воркер выполняет последовательность:

1. Загрузить пост, вложения и расшифрованный `Account` из store.
2. `adapter.Validate(post)` — warnings пишутся в лог структурно; публикацию не блокируют (FR-6).
3. `adapter.Render(post)` — внутри рендера: деградация форматирования (`core.Degrade`), подстановка хештегов и рекламной маркировки ([09-ads-marking.md](09-ads-marking.md)). Рендер выполняется **заново при каждой попытке** — `Payload` не хранится ([04-adapters.md](04-adapters.md) §3), контент и маркировка всегда берутся из актуального состояния поста.
4. Идемпотентная проверка через `Prober.Exists`, если применимо (§5).
5. `adapter.Publish(ctx, acc, payload)` → при успехе задача завершается `done` с записью `PostRef` (`platform_post_id`, `platform_post_url`).

**Агрегатный статус поста** пересчитывается после каждого терминального завершения задачи (`done` или `failed`), не при захвате. Правила:

- есть хотя бы одна задача в `pending | in_flight | retry_wait` → статус поста не меняется (остаётся `publishing` или `partially_published`);
- активных нет, все задачи `done` → `published`;
- активных нет, есть `done` и есть `failed` → `partially_published`;
- активных нет, все задачи `failed` → `failed`.

## 4. Ретраи (FR-12)

Автоматические ретраи — **только** для `ErrRetryable` и `ErrRateLimited` ([04-adapters.md](04-adapters.md) §4). `ErrPermanent` → задача сразу `failed`, без автопопыток — дальше только ручной «Повторить».

Формула бэкоффа для `ErrRetryable`:

```
delay = min(30s * 2^(attempts-1), 30m), джиттер ±20%
next_attempt_at = now + delay
```

Для `ErrRateLimited`: `next_attempt_at = now + max(delay, RetryAfter)` — уважаем указание площадки, но не приходим раньше собственного бэкоффа.

Максимум автоматических попыток — **5**. После пятой неудачи задача переходит в `failed` с сохранёнными `error` и `error_kind`; дальше только ручной retry — он обнуляет `attempts` и даёт задаче полный бюджет автопопыток заново (§2): иначе ручной повтор, упавший на транзиентной сетевой ошибке, немедленно возвращался бы в `failed`.

Все параметры — из конфига ([14-config.md](14-config.md)) с дефолтами: `base = 30s`, `cap = 30m`, `max_attempts = 5`.

## 5. Идемпотентность (FR-13)

Целевой сценарий: `Publish` ушёл на площадку, площадка пост создала, но ответ потерялся (таймаут) — адаптер вернул `ErrRetryable`, слепой повтор создаст дубль.

Механика: перед **любой повторной попыткой** (`attempts > 0`, независимо от `error_kind`) пайплайн (шаг 4 в §3) вызывает `Prober.Exists(ctx, acc, hint)`, если адаптер реализует интерфейс `Prober` ([04-adapters.md](04-adapters.md) §2). Условие сознательно не сужается до «предыдущая ошибка была retryable»: различить таймаут и иную сетевую ошибку надёжно нельзя, после рестарта процесса `error_kind` вообще недостоверен (03 §4 — крах мог случиться до записи ошибки или оставить значение позапрошлой попытки), а лишний вызов `Exists` дёшев и безопасен — поэтому проверяем перед каждым повтором. Состав `ExistsHint` зафиксирован в [04-adapters.md](04-adapters.md) §3. Результат:

- пост **найден** → задача завершается `done` с найденным `PostRef`, без повторной отправки;
- пост не найден или `Exists` вернул ошибку → обычный `Publish` (риск дубля не хуже, чем без проверки).

Если адаптер `Prober` не реализует (Telegram — нет надёжного способа для каналов), остаётся честный остаточный риск дубля, минимизированный разумными HTTP-таймаутами клиента.

После рестарта процесса зависшие `in_flight`-задачи переводятся в `retry_wait` с `next_attempt_at = now` (03 §4) и идут ровно этим же путём: сначала `Exists`, потом `Publish`.

## 6. Edit/Delete опубликованного (FR-15, D-08)

**Решение D-08** (вопрос 5 раздела 10 ТЗ): правка опубликованного поста распространяется на площадку **только по явной кнопке per-платформа**, никакой автосинхронизации. Автоматика — ловушка: расхождение контента между площадками после публикации — нормальное состояние, а не ошибка.

- Кнопка «Обновить на площадке» / «Удалить на площадке» активна только для площадок, чей адаптер объявляет `SupportsEdit` / `SupportsDelete` в `Capabilities()`; для остальных UI честно показывает «правка невозможна» ([04-adapters.md](04-adapters.md) §6).
- Правка выполняется как **разовая синхронная операция**, не задача очереди: `Render(post)` → `adapter.Edit(ctx, acc, ref, payload)`. Ошибка показывается автору сразу в UI; статусы `publications` при этом **не меняются** — пост остаётся опубликованным со старым содержимым на площадке.
- Удаление поста — с подтверждением, опционально с флагом «удалить на площадках» (`DELETE /posts/{id}`, [10-api.md](10-api.md)): сначала `adapter.Delete(ctx, acc, ref)` для отмеченных площадок — успех переводит публикацию `done → deleted` (§2), — затем удаление из базы. Пост с активными задачами (`pending`/`in_flight`/`retry_wait`) не удаляется — `409` до завершения публикации: иначе каскадное удаление вырвало бы строку задачи из-под воркера, и пост появился бы на площадке без записи о нём в базе.
- Для рекламных постов действует ограничение [03-storage.md](03-storage.md) §3: строка `posts` с `is_ad = 1` и её `publications` не удаляются из базы, пока пост опубликован хотя бы на одной площадке — сначала удаление на площадках, потом из базы; на уровне СУБД это отбивают DELETE-триггеры (удаление проходит, когда `done`-публикаций не осталось).

## 7. Приёмочные критерии

- [ ] S5 воспроизводится интеграционным тестом: TG-задача `done`, VK-задача `failed` → пост `partially_published` → ручной retry только VK → пост `published`, в мок-Telegram не появилось второго сообщения.
- [ ] State-машина поста покрыта юнит-тестами: каждый переход из таблицы §1 проходит, недопустимые переходы (`published → draft` и т.п.) отвергаются с ошибкой.
- [ ] Бэкофф детерминированно тестируем: clock и источник джиттера инжектируются, тест проверяет ряд задержек 30s → 60s → 120s → ... с капом 30m.
- [ ] `ErrRateLimited` с `RetryAfter = 61s` даёт `next_attempt_at ≥ now + 61s` независимо от значения формулы бэкоффа.
- [ ] После 5 неудачных автопопыток задача в `failed` с заполненными `error` и `error_kind`; ручной «Повторить» переводит её в `pending` и обнуляет `attempts` — доступен полный бюджет автопопыток.
- [ ] Перед любой повторной попыткой (включая первую после рестарта процесса, когда `error_kind` был перезаписан на `retryable`) у адаптера с `Prober` вызывается `Exists`; найденный пост завершает задачу `done` с его `PostRef` без вызова `Publish` (FR-13).
- [ ] Редактирование поста, опубликованного в VK (SupportsEdit) и на площадке X без edit: UI показывает кнопку для VK и пометку «правка невозможна» для X; `Edit` уходит только в VK.
