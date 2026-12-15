# Бизнес-процессы

Пути и клиентские обёртки ниже — пример из рабочего проекта, не требования к структуре проекта.

Портал `bitrix.express-bankrot.ru` — коробка. Наличие метода в коде не доказывает успешный вызов на текущей версии портала. Новые возможности ниже — **по документации, не проверено на коробке**; точные сигнатуры, которых нет в аудите, сверить по ссылке. Источник обновления: командный аудит от 15.12.2026.

Версии REST, ответы, пагинация и batch: [rest-v1-v3.md](rest-v1-v3.md). Политика записей: [SKILL.md](../SKILL.md); учётки: [accounts-webhooks.md](accounts-webhooks.md). Здесь приведены примеры legacy-вызовов из рабочего проекта; их нельзя механически переносить в REST 3.0. (документация: https://apidocs.bitrix24.ru/api-reference/rest-v3.html)

## Границы подтверждения

Среди 49 литералов методов в коде рабочего проекта нет `bizproc.*`. Старые числа «151 шаблон / 49 на сделках / 23 типа» не являются текущей инвентаризацией. Ниже сохранены справочные сценарии legacy API: **по документации, не проверено на коробке**, перед записью сверить сигнатуру и права приложения. (проверено командой, 15.12.2026; документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html)

## Основные методы

| Метод | Назначение / параметры legacy-примера | Источник |
|---|---|---|
| `bizproc.workflow.start` | `TEMPLATE_ID`, `DOCUMENT_ID`, `PARAMETERS`; результат — ID экземпляра | (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.template.list` | `filter`, `select` — шаблоны, тип документа, параметры/переменные/константы; сверить доступные поля | (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.instances.list` | `filter`, `select` — экземпляры; формат фильтра документа сверить по ссылке | (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.terminate` | `ID`, `STATUS` — остановка конкретного экземпляра | (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.task.list` | `filter`, `select` — задания БП, например фильтр пользователя | (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.task.complete` | `TASK_ID`; остальные параметры определяются типом задания, сверить по ссылке | (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.template.add` | Добавление шаблона в контексте приложения, точное тело сверить по ссылке | (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.template.update` | Изменение шаблона, проверить принадлежность приложению и права | (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |

Задание БП (`bizproc.task.*`) отличается от задачи сотруднику (`tasks.*`); последние полностью описаны в [tasks.md](tasks.md). Ответы `yes/no/ok/cancel` не универсальны для всех типов задания: читать его контракт. (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html)

## Документы CRM

Legacy-пример запуска для сделки; значения шаблона/документа брать из фактической конфигурации, не из примера. (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html)

```json
{
  "TEMPLATE_ID": 123,
  "DOCUMENT_ID": ["crm", "CCrmDocumentDeal", "DEAL_456"],
  "PARAMETERS": {"Variable1": "value1"}
}
```

| Сущность | Пример DOCUMENT_ID legacy CRM |
|---|---|
| Сделка | `["crm","CCrmDocumentDeal","DEAL_456"]` |
| Лид | `["crm","CCrmDocumentLead","LEAD_456"]` |
| Контакт | `["crm","CCrmDocumentContact","CONTACT_456"]` |
| Компания | `["crm","CCrmDocumentCompany","COMPANY_456"]` |

Форматы — справочные, сверить по документации; `DOCUMENT_TYPE` шаблона и `DOCUMENT_ID` экземпляра не взаимозаменяемы. Для смарт-процесса и задачи не переносить старую догадку `CCrmDocumentItem{entityTypeId}`/`CCrmDocumentTask`: точного подтверждения в доступном аудите нет. Сначала получить реальный тип документа/шаблон на нужном портале. (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html)

## Приложения и безопасная обработка

Для `bizproc.workflow.template.add/update` нужен контекст приложения; проверять принадлежность шаблона приложению и права по документации конкретного метода. Старое утверждение «UI-импортированные шаблоны вообще нельзя менять программно» не переносить на серверный PHP API коробки. `ACCESS_DENIED` сам по себе не доказывает запрет всех `bizproc.*` для вебхуков. [Учётки](accounts-webhooks.md), [ловушки](pitfalls.md). (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html)

Для остановки БП сначала собрать экземпляры со всех страниц, проверить документ каждого и сформировать конкретный план; выполнять только разрешённую операцию по политике [SKILL.md](../SKILL.md), затем перечитать состояние. Нельзя превращать пример «остановить все» в автоматический массовый terminate. Batch/частичные ошибки — [rest-v1-v3.md](rest-v1-v3.md). (документация: https://apidocs.bitrix24.ru/api-reference/bizproc/index.html ; https://apidocs.bitrix24.ru/api-reference/rest-v3.html)

Новое из аудита относится прежде всего к REST 3.0 и CRM; аудит не подтверждает перенос всех `bizproc.*` в `/rest/api/`. Наличие метода и формат проверять в OpenAPI установленной коробки. (документация: https://apidocs.bitrix24.ru/api-reference/rest-v3.html)
