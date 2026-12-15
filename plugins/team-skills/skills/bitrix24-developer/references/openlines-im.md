# Открытые линии, чаты и лента

Портал `bitrix.express-bankrot.ru` — коробка. Наличие метода в коде не доказывает успешный вызов на текущей версии портала. Статусы пустых вызовов 15.12.2026 приведены у опробованных методов, остальные возможности — **по документации, не проверено на коробке**; точные сигнатуры, которых нет в аудите, сверить по ссылке. Источник обновления: командный аудит от 15.12.2026.

Версии REST, ответы, пагинация и batch: [rest-v1-v3.md](rest-v1-v3.md). Политика записей: [SKILL.md](../SKILL.md); учётки: [accounts-webhooks.md](accounts-webhooks.md). Здесь приведены примеры legacy-вызовов из рабочего проекта; их нельзя механически переносить в REST 3.0. (документация: https://apidocs.bitrix24.ru/api-reference/rest-v3.html)

## Пример из рабочего проекта: методы

| Метод | Аргументы в коде | Источник |
|---|---|---|
| `crm.activity.list` | `filter.PROVIDER_ID=IMOPENLINES_SESSION`, `COMPLETED=N`, иногда `RESPONSIBLE_ID`; `select`, `start` | (пример из рабочего проекта) |
| `imopenlines.session.open` | `USER_CODE`; клиент принимает ответ с `chatId`/`CHAT_ID`/`chat_id` или числовое значение | (пример из рабочего проекта) |
| `imopenlines.session.start` | `CHAT_ID=int(chat_id)`; открывает новую сессию существующего чата | (пример из рабочего проекта) |
| `imopenlines.operator.transfer` | `CHAT_ID`, `TRANSFER_ID=operator_id` | (пример из рабочего проекта) |
| `imopenlines.bot.session.transfer` | `CHAT_ID`, `USER_ID`, `LEAVE='Y'` | (пример из рабочего проекта) |
| `imopenlines.crm.chat.get` | `CRM_ENTITY_TYPE='DEAL'`, `CRM_ENTITY=deal_id`, `ACTIVE_ONLY='N'` | (пример из рабочего проекта) |
| `imopenlines.crm.chat.user.add` | `USER_ID`, `CHAT_ID`; в обёртке аргумент `message` не используется | (пример из рабочего проекта) |
| `imopenlines.network.message.add` | `CODE=line_id`, `USER=user_info`, `MESSAGE` | (пример из рабочего проекта) |
| `im.message.add` | `DIALOG_ID='chat'+chat_id`, `MESSAGE` | (пример из рабочего проекта) |
| `im.notify.system.add` | `to=user_id`, `message`, `type='SYSTEM'` | (пример из рабочего проекта) |

`imopenlines.bot.session.transfer` — альтернативный перевод через ботный API; наличие обёртки не доказывает права назначить любого оператора или перевести на любого бота. Для перевода именно на бота сначала сверить поддерживаемую цель и контекст по документации; параметр `BOT_ID` здесь не выдумывать. (документация: https://apidocs.bitrix24.ru/api-reference/imopenlines/index.html)

## Перечисление сессий: исправленная схема

`imopenlines.session.list` не существует на проверенном портале (`ERROR_METHOD_NOT_FOUND`). Использовать `crm.activity.list` с `PROVIDER_ID=IMOPENLINES_SESSION`. (проверено командой, 06.07.2026, 13.11.2026)

```json
{
  "filter": {"PROVIDER_ID": "IMOPENLINES_SESSION"},
  "select": ["ID", "ASSOCIATED_ENTITY_ID", "PROVIDER_PARAMS", "RESPONSIBLE_ID", "COMPLETED", "OWNER_ID", "OWNER_TYPE_ID", "CREATED", "END_TIME"],
  "order": {"ID": "ASC"},
  "start": 0
}
```

Смысл идентификаторов по поправке от 05.10: `ASSOCIATED_ENTITY_ID` — **SESSION_ID**, не CHAT_ID. Четвёртый сегмент `PROVIDER_PARAMS.USER_CODE` — ID клиента Bitrix, не сессии. Для истории — `imopenlines.session.history.get {SESSION_ID: ASSOCIATED_ENTITY_ID}`; для CHAT_ID — `session.open {USER_CODE: ...}`. [Ловушки](pitfalls.md). (проверено командой, 05.10/13.11.2026)

`COMPLETED=N` само по себе недостаточно: заглушки CRM имеют `ASSOCIATED_ENTITY_ID=0`. Для зеркала нужен session-gate с реальной сессией; ошибки закрывают доступ к отправке. Пример из рабочего проекта: старые данные `raw_dialogs` могут содержать чужие сессии из ошибочного разбора USER_CODE, не использовать их для выводов по клиентам без исправления выгрузки. [Ловушки](pitfalls.md). (проверено командой, 13.11.2026, 09.07.2026)

`session.start` меняет состояние контакт-центра. Авто-реопен после автозакрытия создавал пустые неотвеченные сессии; текущая логика проверяет историю и длительность тишины. Перевод может отказать, если оператор не в очереди; повторная авторизация клиента не гарантирует создание нового OL-чата. [Ловушки](pitfalls.md). (проверено командой, 05.10.2026, 01.07.2026)

## Чтение и отправка IM

| Метод | Статус пробы |
|---|---|
| `im.dialog.messages.get` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `im.disk.folder.get` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `im.disk.file.commit` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |

Проба не подтверждает чтение сообщений или запись вложений с реальными ID.

`im.dialog.messages.get` читает сообщения по `DIALOG_ID`; для группового чата значение `chat<ID>`. Чужой OL-чат может дать `ACCESS_ERROR`, даже если обычные CRM-методы доступны. `session.history.get` требует права истории/просмотра или доступ к CRM-сущности; не считать scope достаточным. (проверено командой, 05.10.2026)

История OL возвращает `message` как карту ID→`{id,chatid,senderid,date,text}`, для пустой сессии возможен `[]`. Роли определять по `users`: `connector`/`extranet` — клиент, `senderid=0` — системный/ботный отправитель; не считать все положительные ID операторами. (проверено командой, 06.07/05.10.2026)

`im.message.add` игнорирует `AUTHOR_ID`: автор — владелец используемой авторизации. Смена поля не даёт отправку от другого человека. [Учётки](accounts-webhooks.md), [ловушки](pitfalls.md). (проверено командой, 30.07.2026)

На коробке текст с подстрокой `delete` в любом регистре отклоняется с вводящей в заблуждение `IM_MESSAGE_DELETE_RESTRICTED`. Переформулировать текст; это не ошибка операции удаления. [Ловушки](pitfalls.md). (проверено командой, 20.08.2026)

В OL поддерживаются BB-коды (`[b]...[/b]`), в том числе через коннектор; Markdown-звёздочки не замена. `im.message.add SYSTEM=Y` не отменяет проверку доступа к чату. (проверено командой, 27.08.2026, 09.07/02.12.2026)

Коннекторные сообщения — входящие для OL и могут подсветить «Неотвеченные». `imconnector.send.messages` относится к отдельному OAuth-контуру и session-gate; не использовать как «тихую» служебную заметку. В июльской заметке «тихого поста нет» есть уточнение 02.12 о собственном боте через `imbot.message.add`, по исходникам, без живой пробы; не переносить его на обычный `im.message.add`. (проверено командой, 02.12.2026)

## Лента

Проверенный `log.blogpost.add`: `POST_TITLE`, **`POST_MESSAGE`**, `DEST=['UA']` для всех сотрудников. `DETAIL_TEXT` приводит к generic-ошибке добавления. Не публиковать тест всем; адресаты должны соответствовать задаче. (проверено командой, 27.07.2026)

Вложение: `FILES=[["имя.pdf","<base64>"]]`; чтение поста `log.blogpost.get {POST_ID:...}` показывает `UF_BLOG_POST_FILE`. `log.blogpost.delete` принимает `POST_ID`; это описание метода, не разрешение на удаление. Чатовые файлы в той же заметке: `im.disk.folder.get (CHAT_ID)` → `disk.folder.uploadfile` → `im.disk.file.commit (UPLOAD_ID)`; полную сигнатуру commit сверить по ссылке. (проверено командой, 27.11.2026; документация: https://apidocs.bitrix24.ru/api-reference/im/index.html)

## Новое по документации

- `im.dialog.messages.search` — поиск сообщений; точную сигнатуру сверить по ссылке. v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`. (документация: https://apidocs.bitrix24.ru/whats-new.html)
- `imopenlines.v2.*` — статусы шести методов ниже; параметры и успешное чтение статистики этой пробой не проверены. [Точные имена из официального обзора](https://apidocs.bitrix24.ru/api-reference/imopenlines/statistics/index.html).

| Метод | Статус пробы |
|---|---|
| `imopenlines.v2.Stat.get` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `imopenlines.v2.Operator.list` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `imopenlines.v2.Session.list` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `imopenlines.v2.Session.Stat.get` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `imopenlines.v2.Session.Rating.list` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `imopenlines.v2.Session.Transfer.list` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |

- Обновлены методы сообщений/вложений и события чатов/OL; версии модулей проверять отдельно. Подписки — [apps-events.md](apps-events.md), чат задачи — [tasks.md](tasks.md). (документация: https://apidocs.bitrix24.ru/whats-new.html)
