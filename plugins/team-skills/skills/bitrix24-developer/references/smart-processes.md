# Смарт-процессы CRM

Портал `bitrix.express-bankrot.ru` — коробка. Наличие метода в коде не доказывает успешный вызов на текущей версии портала. Новые возможности ниже — **по документации, не проверено на коробке**; точные сигнатуры, которых нет в аудите, сверить по ссылке. Источник обновления: командный аудит от 15.12.2026.

Версии REST, ответы, пагинация и batch: [rest-v1-v3.md](rest-v1-v3.md). Политика записей: [SKILL.md](../SKILL.md); учётки: [accounts-webhooks.md](accounts-webhooks.md). Здесь приведены примеры legacy-вызовов из рабочего проекта; их нельзя механически переносить в REST 3.0. (документация: https://apidocs.bitrix24.ru/api-reference/rest-v3.html)

## Пример из рабочего проекта: метрики

Пример из рабочего проекта: команда метрик реализует поиск по ключу периода, затем update найденного элемента либо add нового. Фактический `entityTypeId`, имя UF-поля периода и `fields` задаёт конфигурация команды; не подставлять старый ID процесса наугад. (пример из рабочего проекта)

| Метод | Аргументы рабочего проекта | Источник |
|---|---|---|
| `crm.item.list` | `entityTypeId`, `filter={period_key_field:period_key_value}`, `select=['id',period_key_field]` | (пример из рабочего проекта) |
| `crm.item.update` | `entityTypeId`, `id=existing_id`, `fields` | (пример из рабочего проекта) |
| `crm.item.add` | `entityTypeId`, `fields` | (пример из рабочего проекта) |

Наличие вызова в коде не является живой проверкой. Алгоритм list→add не даёт атомарный upsert при параллельных запусках; не обещать отсутствие дублей только по этому механизму. (пример из рабочего проекта)

## Известные смарт-процессы портала

Справочно, из навыка до 15.12.2026 (составлен летом 2026). Перед записью сверить `crm.type.list`: ID мог измениться.

| Смарт-процесс | entityTypeId |
|---|---|
| Мониторинг КадАрбитр | 1094 |
| ЕФРСБ / Федресурс | 1122 |
| Конверсия сотрудников | 1104 |
| Логи встреч / договоров | 1112 |

## Метаданные перед записью

| Метод | Legacy-параметры / назначение | Статус / источник |
|---|---|---|
| `crm.type.list` | Список типов, прочитать `entityTypeId` и настройки | По документации, не проверено на коробке (документация: https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html) |
| `crm.item.fields` | `{entityTypeId:...}` — имена, типы и enum-значения полей | По документации, не проверено на коробке (документация: https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html) |
| `crm.item.get` | `{entityTypeId:...,id:...}` | По документации, не проверено на коробке (документация: https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html) |
| `crm.category.list` | `{entityTypeId:...}` — категории типа | По документации для смарт-процессов, не проверено на коробке (документация: https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html) |
| `crm.status.list` | Справочник стадий по `filter.ENTITY_ID`; конкретный ENTITY_ID сверить для типа/категории | Вызов есть для сделок, не подтверждает фильтр смарт-процесса (документация: https://apidocs.bitrix24.ru/api-reference/crm/status/index.html) |

Legacy `crm.item.*` использует camelCase (`entityTypeId`, `assignedById`, `stageId`), а не схему `crm.deal.*`. Имена пользовательских полей брать из `crm.item.fields`, не строить из entityTypeId: старые примеры `ufCrm_1_*`, `ufCrm40_*` не универсальны. Для enum передаётся идентификатор варианта из метаданных. (документация: https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html)

Стадия может выглядеть `DT<entityTypeId>_<categoryId>:<код>`, но суффикс — код, не вычисленный SORT. Получать реальные значения/категории; прежние 1094/1122/1104/1112 из июльского справочника — кандидаты для чтения, не подтверждённая текущая карта портала. (документация: https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html)

## Чтение и обновление

Пример legacy `crm.item.list`: значения фильтра/полей заменить фактическими метаданными. (документация: https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html)

```json
{
  "entityTypeId": 1094,
  "order": {"id": "ASC"},
  "filter": {"assignedById": "<USER_ID>"},
  "select": ["id", "title", "categoryId", "stageId", "assignedById"],
  "start": 0
}
```

Прочитать все страницы, затем собрать план обновления; после записи перечитать элементы. Форма результата, пагинация и batch различаются между legacy и REST 3.0, см. [rest-v1-v3.md](rest-v1-v3.md); n8n-поток — [n8n-patterns.md](n8n-patterns.md). Пауза 300 мс из старого рецепта не является универсальным лимитом API. (документация: https://apidocs.bitrix24.ru/api-reference/rest-v3.html)

Для связей с контактами читать доступные `contactId`/`contactIds` по метаданным и контракту метода; старый неподтверждённый `crm.item.link.list` здесь не рекомендован. Бизнес-процессы — [bizproc.md](bizproc.md), общие ошибки выбора сущности — [pitfalls.md](pitfalls.md). (документация: https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html)

CRM REST 3.0 развивается отдельно; список новых CRM-возможностей в аудите не доказывает перенос каждого `crm.item.*`. По документации, не проверено на коробке: сверить версию модуля и OpenAPI перед выбором нового метода. (документация: https://apidocs.bitrix24.ru/whats-new.html ; https://apidocs.bitrix24.ru/api-reference/rest-v3.html)
