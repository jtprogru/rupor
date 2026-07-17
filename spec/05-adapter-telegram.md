# 05 — Адаптер Telegram

- **Статус:** зафиксировано
- **Milestone:** M1
- **Покрывает:** FR-17; FR-6, FR-15 в части Telegram
- **Смежные файлы:** [02-content-model.md](02-content-model.md), [04-adapters.md](04-adapters.md), [07-publishing.md](07-publishing.md), [14-config.md](14-config.md)

## 1. Область

Публикация в Telegram-канал через Bot API; бот — администратор канала с правом постинга. Пакет `internal/adapter/telegram`, `Platform() == "telegram"`. HTTP-клиент — свой поверх stdlib `net/http` (allow-list зависимостей, [04-adapters.md](04-adapters.md) §7 п.5), запросы к `https://api.telegram.org/bot<token>/<method>` (JSON; загрузка фото — multipart/form-data), базовый URL — параметр конструктора, чтобы интеграционные тесты ходили в `httptest`-мок без сети. Таймауты HTTP — из конфига ([14-config.md](14-config.md)); `bot_token` не попадает в логи и сообщения ошибок никогда (NFR-2) — URL метода логируется с маскированным токеном.

Схема `Account.Params`:

| Ключ | Значение |
|---|---|
| `bot_token` | токен бота от BotFather |
| `chat_id` | числовой id канала (`-100…`) или `@username` |

## 2. Подключение и Test

Процедура подключения (идёт в docs, здесь — канон): создать бота у @BotFather → получить токен → добавить бота администратором канала с правом «Post messages» → в rupor создать аккаунт `telegram` с `bot_token` и `chat_id` → кнопка «Test» (FR-24).

`HealthChecker.CheckHealth`: `getMe` (токен валиден, получаем id бота) → `getChat(chat_id)` (канал существует и доступен боту) → `getChatMember(chat_id, <bot id>)` — статус `administrator` и `can_post_messages == true` (проверено 2026-07-16). Любой отказ — ошибка с внятным `Message` («невалидный токен», «канал не найден», «бот не админ / нет права постинга»), классификация — по таблице §7.

## 3. Рендер

`Render` вызывает `core.Degrade` формально (см. §8: Telegram поддерживает все 8 типов entity, деградация не применяется — функция возвращает `Content` без изменений), добавляет хештеги в конец текста (02 §7) и рекламную маркировку ([09-ads-marking.md](09-ads-marking.md)), затем сериализует `Content` в HTML Bot API (parse_mode=HTML, проверено 2026-07-16):

| `core.EntityType` | HTML Bot API |
|---|---|
| `bold` | `<b>…</b>` |
| `italic` | `<i>…</i>` |
| `strikethrough` | `<s>…</s>` |
| `code` | `<code>…</code>` |
| `pre` | `<pre>…</pre>`; с `language` — `<pre><code class="language-<language>">…</code></pre>` |
| `blockquote` | `<blockquote>…</blockquote>` |
| `link` | `<a href="<url>">…</a>` |
| `spoiler` | `<tg-spoiler>…</tg-spoiler>` |

Экранирование: в тексте заменяются только `&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;` (именно в этом порядке — `&` первым); в значении `href` дополнительно `"` → `&quot;`. Больше ничего не экранируется — Bot API других требований не предъявляет (проверено 2026-07-16).

Сериализатор режет текст по границам entity через `[]rune` (оффсеты модели — в рунах, 02 §5). Конверсия оффсетов из рун в UTF-16 code units живёт в этом пакете и **только** в нём (D-05): она нужна для подсчёта длины под лимиты §5 (Telegram считает длину текста и caption в UTF-16 code units, проверено 2026-07-16) и для обратной конверсии Telegram entities → `Content` при зеркалировании (v1.x, 02 §9). Тест конверсии с эмодзи вне BMP (🚀 — одна руна, два code unit) обязателен.

`Payload.PreviewText()` возвращает итоговый видимый текст (с хештегами и маркировкой, без HTML-тегов) — им питаются preview и счётчики (04 §6); длина для счётчиков FR-6 считается в UTF-16 code units.

## 4. Публикация

Выбор метода по вложениям поста (все — с parse_mode=HTML):

| Вложения | Метод | Детали |
|---|---|---|
| нет | `sendMessage` | превью ссылок: `link_preview_options.is_disabled` (бывш. `disable_web_page_preview`, проверено 2026-07-16) из настройки `platforms.telegram.disable_link_preview` |
| 1 фото | `sendPhoto` | текст — в `caption` |
| 2–10 фото | `sendMediaGroup` | массив `InputMediaPhoto`, `caption` + `parse_mode` только у первого элемента; файлы через multipart `attach://` (проверено 2026-07-16) |

Хештеги и маркировка уже в тексте после `Render` (02 §7) — `Publish` ничего к тексту не добавляет. `PostRef.ID` — `message_id` первого сообщения; для альбома и режима `media_plus_message` (§5) адаптер дописывает остальные `message_id` через запятую (первый — канонический; ядро `ID` не интерпретирует, 04 §3, а `Edit`/`Delete` этого же адаптера формат понимают). `PostRef.URL`: для публичного канала — `https://t.me/<username>/<message_id>` (username из `getChat`), для приватного (`-100…`) — `https://t.me/c/<внутренний id>/<message_id>`.

## 5. Лимиты и стратегия длинных постов

Лимиты Bot API (проверено 2026-07-16): текст `sendMessage` — 4096, `caption` — 1024, альбом — до 10 элементов. Превышение `MaxTextLen` без медиа стратегией не лечится: `Validate` даёт warning `text_too_long` до публикации (FR-6), попытка публикации вернёт 400 → `ErrPermanent`.

Превышение `MaxCaptionLen` у поста с медиа управляется настройкой `platforms.telegram.long_post_strategy` ([14-config.md](14-config.md)):

| Значение | Поведение |
|---|---|
| `media_plus_message` (дефолт) | текст не обрезается: медиа уходят `sendPhoto`/`sendMediaGroup` **без** caption, следом `sendMessage` с полным текстом; `PostRef` указывает на первое сообщение (медиа). Честная оговорка: на площадке это два сообщения, а не один пост с подписью — preview обязан показывать именно так (FR-5) |
| `reject` | `Validate` даёт warning `caption_too_long` до публикации (FR-6); `Publish` при превышении возвращает `ErrPermanent` без обращения к API |

`Validate` также предупреждает: `too_many_attachments` (>10), и это исчерпывающий список warning-кодов Telegram-адаптера v1.

## 6. Edit и Delete (FR-15)

`SupportsEdit == true`, `SupportsDelete == true`. Правка (проверено 2026-07-16):

- пост без медиа — `editMessageText` (с parse_mode=HTML и теми же `link_preview_options`);
- пост с медиа — `editMessageCaption` первого сообщения альбома; в режиме `media_plus_message` — `editMessageText` второго сообщения (полный текст) — `message_id` берётся из `PostRef.ID` (§4);
- **состав медиа не меняется**: заменить/добавить/убрать фото в опубликованном альбоме через Bot API нельзя (`editMessageMedia` меняет только одиночный элемент и не меняет состав альбома; проверено 2026-07-16) — UI честно показывает «правка медиа-состава на Telegram невозможна, только текст/подпись» (FR-15).

Ограничения Bot API: бот правит только собственные сообщения; для постов в канале, где бот админ, лимита давности на edit нет (проверено 2026-07-16). Удаление — `deleteMessage` по каждому `message_id` из `PostRef.ID`; админ с правом `can_delete_messages` удаляет сообщения канала без ограничения по возрасту (проверено 2026-07-16). Частичный успех удаления альбома (часть сообщений удалена, на очередном — ошибка) отдаётся как ошибка соответствующего вида §7 — пайплайн ([07-publishing.md](07-publishing.md)) решает про ретрай; `deleteMessage` уже удалённого сообщения возвращает 400 `message to delete not found` — адаптер трактует это как успех (идемпотентность удаления).

## 7. Классификация ошибок

Все ошибки заворачиваются в `*adapter.Error` (04 §4). Маппинг ответов Bot API (`ok == false` + `error_code`/`description`; проверено 2026-07-16):

| Условие | `ErrorKind` | Детали |
|---|---|---|
| сетевая ошибка, таймаут, HTTP 5xx | `ErrRetryable` | авторетрай с бэкоффом |
| 429 Too Many Requests | `ErrRateLimited` | `RetryAfter` — из `parameters.retry_after` (секунды) |
| 400 `chat not found`, `can't parse entities`, `MESSAGE_TOO_LONG`, невалидный файл | `ErrPermanent` | `Message` — человекочитаемая причина: «канал не найден: проверьте chat_id», «ошибка разметки: <description>» и т.п. |
| 401 Unauthorized | `ErrPermanent` | «невалидный bot_token» |
| 403 Forbidden (бот не в канале / нет прав / кикнут) | `ErrPermanent` | «бот не администратор канала или лишён права постинга» |
| всё прочее | `ErrPermanent` | правило по умолчанию 04 §4 |

`Prober` **не реализуется**: у Bot API нет надёжного способа найти собственный пост в канале постфактум (нет метода чтения истории канала ботом; `getUpdates`/webhook после таймаута ответа не гарантируют доставку `channel_post`; проверено 2026-07-16). Компенсация: короткие HTTP-таймауты на запись (меньше окна ретрая) и честное признание в [07-publishing.md](07-publishing.md) — таймаут после фактически успешного `sendMessage` может дать дубль при авторетрае, для Telegram этот риск принят.

## 8. Capabilities

| Поле | Значение | Основание (проверено 2026-07-16) |
|---|---|---|
| `MaxTextLen` | 4096 | лимит текста `sendMessage` |
| `MaxCaptionLen` | 1024 | лимит `caption` |
| `MaxAttachments` | 10 | лимит `sendMediaGroup` |
| `SupportedEntities` | все 8 типов из 02 §2 | HTML Bot API покрывает весь набор (§3) |
| `SupportsEdit` | `true` | §6 |
| `SupportsDelete` | `true` | §6 |
| `DefaultDegradation` | `strip` (формально) | не применяется: `SupportedEntities` полон, `core.Degrade` — no-op |

## 9. Приёмочные критерии

- [ ] FR-17: пост с жирным, курсивом, ссылкой, блоком кода с языком и 3 фото публикуется одним `sendMediaGroup`-альбомом с корректной HTML-подписью у первого элемента; `PostRef.URL` открывает пост в канале.
- [ ] FR-17: пост длиннее 1024 с медиа при дефолтной стратегии `media_plus_message` уходит как медиа + отдельное сообщение с полным текстом; `PostRef` указывает на первое сообщение; preview показывает оба сообщения.
- [ ] 02 §5: конверсия рун → UTF-16 покрыта тестом с эмодзи вне BMP — entity после эмодзи 🚀 рендерится и считается в лимитах без смещения.
- [ ] Экранирование: текст с `&`, `<`, `>` внутри и вне entity публикуется без `can't parse entities` (table-driven тест `Render`).
- [ ] FR-6: `Validate` даёт warnings `text_too_long` / `caption_too_long` / `too_many_attachments` до публикации; при `long_post_strategy: reject` публикация сверхлимитного поста не обращается к API и возвращает `ErrPermanent`.
- [ ] Ответ 429 с `parameters.retry_after` маппится в `ErrRateLimited` с заполненным `RetryAfter`, и задача уходит в `retry_wait` с `next_attempt_at` из него ([07-publishing.md](07-publishing.md)); 5xx/сеть → `ErrRetryable`; 400/401/403 → `ErrPermanent` с внятным `Message` (тесты через `httptest`-мок, без сети).
- [ ] FR-15: редактирование текста опубликованного поста работает (`editMessageText`/`editMessageCaption`); UI показывает, что правка медиа-состава на Telegram невозможна; удаление удаляет все сообщения публикации, повторное удаление — успех.
- [ ] FR-24: «Test» на аккаунте с ботом-не-админом возвращает ошибку «бот не администратор канала или лишён права постинга», с валидными правами — успех.
