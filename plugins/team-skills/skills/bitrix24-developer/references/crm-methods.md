# CRM: сделки, контакты, реквизиты и активности

Портал `bitrix.express-bankrot.ru` — коробка. Наличие метода в коде не доказывает успешный вызов на текущей версии портала. Новые возможности ниже — **по документации, не проверено на коробке**; точные сигнатуры, которых нет в аудите, сверить по ссылке. Источник обновления: командный аудит от 15.12.2026.

Версии REST, ответы, пагинация и batch: [rest-v1-v3.md](rest-v1-v3.md). Политика записей: [SKILL.md](../SKILL.md); учётки: [accounts-webhooks.md](accounts-webhooks.md). Здесь приведены примеры legacy-вызовов из рабочего проекта; их нельзя механически переносить в REST 3.0. (документация: https://apidocs.bitrix24.ru/api-reference/rest-v3.html)

## Пример из рабочего проекта: вызовы

Пример из рабочего проекта; таблица описывает фактические аргументы, а не гарантии прав или результата. (пример из рабочего проекта)

| Метод | Параметры в рабочем проекте | Источник |
|---|---|---|
| `crm.deal.list` | `filter`, `order`, `select`, иногда `start`; поиск по `CONTACT_ID`, ИНН, `CATEGORY_ID`, `STAGE_SEMANTIC_ID='P'` | (пример из рабочего проекта) |
| `crm.deal.get` | `id`; NPS также передаёт `select` | (пример из рабочего проекта) |
| `crm.deal.add` | `fields=deal_data` | (пример из рабочего проекта) |
| `crm.deal.update` | `id`, `fields`; авторизация, NPS и другие UF-поля | (пример из рабочего проекта) |
| `crm.deal.contact.items.get` | `id=deal_id` | (пример из рабочего проекта) |
| `crm.contact.list` | `filter.UF_CRM_INN`, `select=[ID,NAME,LAST_NAME,PHONE,UF_CRM_INN]`; отчёты имеют свои фильтры | (пример из рабочего проекта) |
| `crm.contact.get` | `ID` в ContactsAPI, `id` в других вызовах | (пример из рабочего проекта) |
| `crm.contact.add` | `fields=contact_data` | (пример из рабочего проекта) |
| `crm.contact.update` | `id`, `fields` | (пример из рабочего проекта) |
| `crm.lead.add` | `fields=lead_data` | (пример из рабочего проекта) |
| `crm.requisite.add` | `fields=requisite_data` | (пример из рабочего проекта) |
| `crm.requisite.list` | `filter={ENTITY_TYPE_ID:3, ENTITY_ID:str(contact_id)}`, `select=[ID,PRESET_ID,RQ_INN]` | (пример из рабочего проекта) |
| `crm.address.add` | `fields={TYPE_ID,ENTITY_TYPE_ID,ENTITY_ID,COUNTRY,CITY,ADDRESS_1,ADDRESS_2}`; default `TYPE_ID=4` | (пример из рабочего проекта) |
| `crm.duplicate.findbycomm` | `type='PHONE'`, `values=[phone]`, `entity_type='CONTACT'` | (пример из рабочего проекта) |
| `crm.status.list` | `filter.ENTITY_ID='DEAL_STAGE_'+category_id`; фактические аргументы рабочего проекта, успешный ответ на коробке не подтверждён; проверка справочника — ниже | (пример из рабочего проекта) |
| `crm.activity.add` | `fields`: `OWNER_TYPE_ID=2`, `OWNER_ID`, `TYPE_ID=6`, `PROVIDER_ID=IMOPENLINES_SESSION`, `SUBJECT`, `DESCRIPTION`, `DESCRIPTION_TYPE=1`, `DIRECTION=2`, `COMMUNICATIONS=[{VALUE,ENTITY_ID,ENTITY_TYPE_ID:3}]` | (пример из рабочего проекта) |
| `crm.activity.list` | `filter={OWNER_ID,OWNER_TYPE_ID}`, `order.ID=DESC`, `select`; для ОЛ — см. [openlines-im.md](openlines-im.md) | (пример из рабочего проекта) |
| `crm.timeline.comment.add` | `fields={ENTITY_ID,ENTITY_TYPE_ID,COMMENT}`, опционально `AUTHOR_ID` | (пример из рабочего проекта) |

`crm.activity.add` в этом коде создаёт CRM-запись: это не доказательство существования живой сессии ОЛ; заглушки с `ASSOCIATED_ENTITY_ID=0` исключать из session-gate. Коды `TYPE_ID`/`DIRECTION` выше скопированы как аргументы, а не как универсальная расшифровка типов. [Ловушки](pitfalls.md). (проверено командой, 09.07.2026)

## Поля, связи и поиск

Для сделки полезны `ID`, `TITLE`, `CATEGORY_ID`, `STAGE_ID`, `STAGE_SEMANTIC_ID`, `CONTACT_ID`, `ASSIGNED_BY_ID`, `OPPORTUNITY`, `UF_*`; конкретный набор задаёт `select`. Получать метаданные через `crm.deal.fields`, не угадывать UF-имена. (документация: https://apidocs.bitrix24.ru/api-reference/crm/deals/index.html)

`PHONE`/`EMAIL` контакта — массивы объектов `{VALUE, VALUE_TYPE}`. Передача `PHONE` в `crm.contact.update` заменяет существующий набор; в коде это отдельно оговорено для демо-контактов. [Ловушки](pitfalls.md). (пример из рабочего проекта)

Для ИНН контакта читать реквизиты с `ENTITY_TYPE_ID=3` и явным `select.RQ_INN`, проверять все записи на валидные 10/12 цифр. Пресет физлица `5` не является достаточным фильтром: ИНН встречается в других пресетах. (пример из рабочего проекта)

`crm.deal.contact.items.get` нужен для нескольких контактов; одного `CONTACT_ID` недостаточно. Пример из рабочего проекта: клиентскую сделку получают через `DealsAPI.resolve_client_deal(deal_id, contact_id)`: сначала закреплённый `deal_id`, затем допустимый fallback. [Ловушки](pitfalls.md). (проверено командой, 06.10.2026)

Лиды используют поле статуса `STATUS_ID`; справочник статусов — `crm.status.list` с `ENTITY_ID=STATUS`. Компании: `crm.company.list/get/add/update`, поля через `crm.company.fields`. Эти методы не входят в 49 литералов кода; перед применением сверить сигнатуры и права. (документация: https://apidocs.bitrix24.ru/api-reference/crm/leads/index.html ; https://apidocs.bitrix24.ru/api-reference/crm/companies/index.html)

## Дополнительные legacy-методы

Эти методы не найдены среди 49 литералов; **по документации, не проверено на коробке**. Сигнатуры ниже — справочные, перед вызовом сверить по ссылке.

| Метод | Назначение / параметры | Источник |
|---|---|---|
| `crm.deal.fields` / `crm.deal.userfield.list` | Метаданные сделки / список пользовательских полей; фильтры второго метода сверить по ссылке | (документация: https://apidocs.bitrix24.ru/api-reference/crm/deals/index.html) |
| `crm.contact.fields` / `crm.lead.fields` | Метаданные соответствующей сущности | (документация: https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.lead.list/get/update` | Для list — `filter`, `select`, `order`, `start`; get — `id`; update — `id`, `fields` | (документация: https://apidocs.bitrix24.ru/api-reference/crm/leads/index.html) |
| `crm.deal.contact.items.set` | `id`, `items=[{CONTACT_ID,SORT,IS_PRIMARY}]`; задаёт набор связей | (документация: https://apidocs.bitrix24.ru/api-reference/crm/deals/index.html) |
| `crm.contact.company.add` | `id` контакта, `fields.COMPANY_ID` | (документация: https://apidocs.bitrix24.ru/api-reference/crm/contacts/index.html) |
| `crm.timeline.logmessage.add` | Лог таймлайна, не комментарий; точную структуру `fields` сверить по ссылке | (документация: https://apidocs.bitrix24.ru/api-reference/crm/timeline/index.html) |

## Воронки и категории портала

Снимок `crm.category.list {entityTypeId:2}` от 14.07.2026; не актуальная инвентаризация. (проверено командой, 14.07.2026)

| CATEGORY_ID | Воронка |
|---|---|
| 0 | Системная |
| 4 | БФЛ |
| 10 | ОП |
| 27 | ПС |
| 38 | ВБФЛ |
| 39 | Разовые услуги |
| 40 | Instagram |
| 42 | Вебинар |
| 44 | Арбитра |
| 45 | Защита кредитора |
| 47 | ВКИ |
| 51 | Партнёры |

`crm.status.list {filter:{ENTITY_ID:'DEAL_STAGE_4'}}` — фактический запрос рабочего проекта, **успешный ответ на коробке не подтверждён**. В официальном примере `crm.status.entity.types` для категории `1` возвращается `ID='DEAL_STAGE_1'`, а `C1` — отдельный префикс кодов стадий. Это документальное основание для формата без `C`, а не проверка категории `4` нашего портала. (документация: https://apidocs.bitrix24.ru/api-reference/crm/status/crm-status-entity-types.html)

Перед обновлением сделок БФЛ вызвать `crm.status.entity.types` без параметров, найти объект с `ENTITY_TYPE_ID=2`, `CATEGORY_ID=4` и передать его `ID` в `filter.ENTITY_ID` метода `crm.status.list`. Старый навык (до 15.12.2026) указывал `DEAL_STAGE_C4` — это расходится с документальным примером; не выбирать между ним и `DEAL_STAGE_4` без ответа портала. Проверить непустой список стадий нужной воронки; при пустом или неоднозначном ответе остановить обновление сделок. Стадии вроде `C4:NEW`/`C4:WON` читать из `STATUS_ID`, не вычислять по `SORT`. **На коробке этот порядок здесь не проверен.** (документация: https://apidocs.bitrix24.ru/api-reference/crm/status/crm-status-entity-types.html ; https://apidocs.bitrix24.ru/api-reference/crm/status/crm-status-list.html)

Пример из рабочего проекта: в клиентском резолвинге приоритет БФЛ→ОП→ПС (`4,10,27`), но это не whitelist. С 16.07 дефолт `CLIENT_DEAL_CATEGORY_IDS` допускает все воронки; отдельные БФЛ-процессы сохраняют собственный фильтр. [Ловушки](pitfalls.md). (проверено командой, 16.07.2026)

## АУ и документы сделки

| Поле | Смысл / использование | Источник |
|---|---|---|
| `UF_CRM_1738061874` | АУ, привязка к сотруднику; реквизиты сопоставлять по согласованному справочнику проекта | (проверено командой, 28.06.2026) |
| `UF_CRM_1777465083` | ФИО АУ текстом, грязные значения; не ключ сопоставления | (проверено командой, 28.06.2026) |
| `UF_CRM_1733917289002`, `UF_CRM_1772178139` | СРО, не конкретный АУ | (проверено командой, 28.06.2026) |
| `UF_CRM_1601916846` | URL папки для валидатора/doc-injector | (проверено командой, 06.10.2026) |
| `UF_CRM_1751266413` | ID папки клиентской загрузки (`FIELD_DOCUMENTS_FOLDER`), обычно «Неразобранное» | (проверено командой, 06.10.2026) |
| `UF_CRM_1746431476` | Папка legacy-чеков | (проверено командой, 06.10.2026) |

Папки не взаимозаменяемы; при пустом ID загрузки fallback с 06.10 ищет «Неразобранное» по ссылке, а не по ФИО. [Диск](disk.md), [ловушки](pitfalls.md). (проверено командой, 06.10.2026)

## Таймлайн и обновления документации

`crm.timeline.comment.list` на коробке игнорирует `filter[>ID]`; `order.ID=DESC` работает. Не переносить курсорную схему `crm.deal.list` на таймлайн. Для полного обхода проверить страницы с `start`, кратным 50; гарантии полного обхода из памяти нет (`start=5` игнорировался). [Ловушки](pitfalls.md). (проверено командой, 27.10.2026)

По документации, не проверено на коробке: CRM REST 3.0 пополнился карточками, полями, воронками, активностями, email, историей, корзиной и чатами. Аудит не содержит точных имён/сигнатур этих новых методов: сверить по журналу и OpenAPI портала; не добавлять придуманные имена. Смарт-процессы — [smart-processes.md](smart-processes.md). (документация: https://apidocs.bitrix24.ru/whats-new.html ; https://apidocs.bitrix24.ru/api-reference/rest-v3.html)
