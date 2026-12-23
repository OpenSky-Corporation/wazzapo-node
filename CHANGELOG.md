# Изменения

Версии по semver: 0.x может менять методы между минорными версиями, с 1.0 только добавляем.

## 0.3.1 (23.12.2026)

Дополнено:

- Событие вебхука `message.deleted`: клиент или менеджер удалил сообщение (только по явной подписке).
- Событие `message.edited` приходит и из Instagram: клиент изменил сообщение в Direct.
- `message.story_reply` в событии `message.incoming` и `story_reply` у сообщений истории диалога: клиент ответил на историю Instagram (id и ссылка, ссылка Meta живёт около суток).
- `deleted_at` у сообщений истории диалога.

## 0.3.0 (23.12.2026)

Новые методы:

- `client.conversations.sendMessage()`: ответить в диалог текстом или файлом, можно цитатой (`POST /conversations/{conversation_id}/messages`).
- `client.conversations.updateMessage()`: изменить своё отправленное сообщение (`PATCH /conversations/{conversation_id}/messages/{message_id}`).
- `client.conversations.deleteMessage()`: удалить своё сообщение (`DELETE /conversations/{conversation_id}/messages/{message_id}`).

Дополнено:

- Событие вебхука `message.edited`: клиент или менеджер изменил сообщение (только по явной подписке).
- `message.reply_to` в событиях `message.incoming` и `message.outgoing`: на какое сообщение ответили цитатой.
- `reply_to`, `is_edited` и `edited_at` у сообщений в истории диалога.
- Коды ошибок `message_not_found` и `not_editable`.

## 0.2.0 (21.12.2026)

Новые методы:

- `client.embed.createLink()`: ссылка на окно чата Wazzapo для сотрудника вашей CRM (`POST /embed/links`).
- `client.embed.listUsers()` и `listUsersAll()`: сотрудники CRM с доступом к окну (`GET /embed/users`).
- `client.embed.deleteUser()`: убрать сотрудника CRM и освободить место тарифа (`DELETE /embed/users/{crm_user_id}`).
- `client.contacts.upsert()`: создать или изменить контакт по номеру (`POST /contacts/upsert`).
- `client.messages.list()` и `listAll()`: сообщения всех диалогов аккаунта (`GET /messages`).
- `client.account.get()`: чей ключ, тариф и среда, для проверки подключения (`GET /account`).

Дополнено:

- `body_parameters` у шаблона в `messages.send`: короткая запись значений переменных текста.
- Канал `messenger` в фильтрах `channel` у номеров и диалогов.
- `crm_user` у отправителя в событиях вебхуков: сотрудник CRM, написавший из окна.
- Коды ошибок `embed_sites_not_set`, `seats_exhausted`, `crm_user_not_found`.
- README: раздел «Окно чата в CRM».

Прежние методы и их аргументы не изменились.

## 0.1.2 (23.10.2026)

- Безопасность: переадресацию клиент проходит сам и только на тот же адрес сервера. Ответ 3xx на другой хост
  завершает запрос ошибкой `ConnectionError` с кодом `REDIRECT_BLOCKED`, и ключ API туда не уходит. Раньше `fetch`
  шёл по переадресации сам и отправлял заголовок `X-API-Key` на новый адрес.

## 0.1.1 (19.10.2026)

- README: первый пример берёт номера WhatsApp фильтром `channel: "whatsapp"`. Раньше он искал `provider_type === "meta_cloud"`, а у номеров там `whatsapp_business`, и пример падал.
- Примеры: бот с кнопками, заявка с сайта в сделку, приём вебхуков (папка examples, в пакет не входит).

## 0.1.0 (19.10.2026)

Первый выпуск для API v2 Wazzapo.

- Все 49 методов API v2: номера, сообщения, шаблоны, медиа, контакты, воронки, сделки, задачи,
  диалоги, команда, вебхуки. Типы и подсказки по-русски из описания API.
- Повторы при 429, 5xx и сбое сети с учётом Retry-After, Idempotency-Key на каждый POST.
- Ошибки по классам: OutsideWindowError, TemplateError, UsageLimitError, RateLimitError и другие.
- Списки через `for await`: `listAll`, `listMessagesAll`, `listDeliveriesAll`.
- Проверка подписи вебхуков: `@wazzapo/sdk/webhooks` (Node.js). Пустой секрет и тело не JSON дают
  `WebhookVerificationError`, несколько подписей через запятую, константа `DELIVERY_ID_HEADER`.
- `signal` отменяет и запрос, и паузу между повторами; `timeout` действует до конца чтения ответа.
- Фильтры-перечисления (`status`, `category` у шаблонов) типизированы литералами, `details` у
  `UsageLimitError` с типом; повтор `next_cursor` останавливает обход с кодом `PAGINATION_LOOP`.
- ESM и CommonJS, Node.js 20+, без зависимостей.
