# Оглавление методов Bitrix24

Портал — коробка. Подробные параметры находятся в доменных файлах. Транспорт, REST 3.0, batch и пагинация — [rest-v1-v3.md](rest-v1-v3.md); ошибки — [pitfalls.md](pitfalls.md); учётки — [accounts-webhooks.md](accounts-webhooks.md); автоматизация — [n8n-patterns.md](n8n-patterns.md).

«Да» означает точный строковый литерал метода в Python-коде рабочего проекта (пример), поиск 15.12.2026: **49 уникальных методов**. Динамические имена, скрипты вне исследованной области и вызовы из памяти в этот счёт не входят. Путь/строка — свидетельство использования, не успешного запроса.

Статусы: «проверено на коробке» — только историческая проба из памяти, а не проверка в этой работе; «по документации» — не проверено на коробке; «не проверено на коробке (командный опыт; дата не зафиксирована)» — есть вызов, но ни аудит, ни чтение исходника не доказывают совместимость. Датированная пустая проба ниже подтверждает только ответ маршрута, не успешную запись; при `insufficient_scope` проверка параметров и реализации за проверкой прав не выполнена (детали списков — [rest-v1-v3.md](rest-v1-v3.md)). Последний статус оставлен явно, чтобы не выдавать код за живую проверку или за подтверждённую официальную сигнатуру.

## Пример из рабочего проекта: 49 методов из кода

| Метод | Раздел (командный опыт; дата не зафиксирована) | Используется в коде рабочего проекта | Статус и источник |
|---|---|---|---|
| `crm.activity.add` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.activity.list` | [crm-methods.md](crm-methods.md) | да | проверено на коробке; проверено командой, 06.07/05.10.2026; пример из рабочего проекта |
| `crm.address.add` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.contact.add` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.contact.get` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.contact.list` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.contact.update` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.deal.add` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.deal.contact.items.get` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.deal.get` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.deal.list` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.deal.update` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.duplicate.findbycomm` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.item.add` | [smart-processes.md](smart-processes.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.item.list` | [smart-processes.md](smart-processes.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.item.update` | [smart-processes.md](smart-processes.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.lead.add` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.requisite.add` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.requisite.list` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.status.list` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `crm.timeline.comment.add` | [crm-methods.md](crm-methods.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `disk.attachedObject.get` | [disk.md](disk.md) | да | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; пример из рабочего проекта |
| `disk.file.get` | [disk.md](disk.md) | да | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; пример из рабочего проекта |
| `disk.file.markdeleted` | [disk.md](disk.md) | да | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; пример из рабочего проекта |
| `disk.folder.addsubfolder` | [disk.md](disk.md) | да | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; пример из рабочего проекта |
| `disk.folder.get` | [disk.md](disk.md) | да | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; пример из рабочего проекта |
| `disk.folder.getchildren` | [disk.md](disk.md) | да | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; пример из рабочего проекта |
| `disk.folder.uploadfile` | [disk.md](disk.md) | да | проверено на коробке; проверено командой, 12.07.2026; пример из рабочего проекта |
| `disk.storage.getstorage` | [disk.md](disk.md) | да | нет на коробке на маршруте v1 (ошибка `ERROR_METHOD_NOT_FOUND`, HTTP 404); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; пример из рабочего проекта |
| `im.message.add` | [openlines-im.md](openlines-im.md) | да | проверено на коробке; проверено командой, 30.07.2026; пример из рабочего проекта |
| `im.notify.system.add` | [openlines-im.md](openlines-im.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `imopenlines.bot.session.transfer` | [openlines-im.md](openlines-im.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `imopenlines.crm.chat.get` | [openlines-im.md](openlines-im.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `imopenlines.crm.chat.user.add` | [openlines-im.md](openlines-im.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `imopenlines.network.message.add` | [openlines-im.md](openlines-im.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `imopenlines.operator.transfer` | [openlines-im.md](openlines-im.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `imopenlines.session.open` | [openlines-im.md](openlines-im.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `imopenlines.session.start` | [openlines-im.md](openlines-im.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `task.checklistitem.add` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `task.checklistitem.complete` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `task.checklistitem.getlist` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `task.checklistitem.renew` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `task.commentitem.add` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `tasks.task.add` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `tasks.task.complete` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `tasks.task.delete` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `tasks.task.get` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `tasks.task.list` | [tasks.md](tasks.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |
| `user.get` | [apps-events.md](apps-events.md) | да | не проверено на коробке (командный опыт; дата не зафиксирована); пример из рабочего проекта |

## Основные справочные методы

«Нет» относится только к ограниченному поиску выше, а не ко всему рабочему проекту/n8n/портальному PHP. Для справочных методов без точной сигнатуры в аудите — сверить по ссылке перед использованием.

| Метод | Раздел (командный опыт; дата не зафиксирована) | Используется в коде рабочего проекта | Статус и источник |
|---|---|---|---|
| `bizproc.task.complete` | [bizproc.md](bizproc.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.task.list` | [bizproc.md](bizproc.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.instances.list` | [bizproc.md](bizproc.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.start` | [bizproc.md](bizproc.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.template.add` | [bizproc.md](bizproc.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.template.list` | [bizproc.md](bizproc.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.template.update` | [bizproc.md](bizproc.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `bizproc.workflow.terminate` | [bizproc.md](bizproc.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/bizproc/index.html) |
| `crm.category.list` | [crm-methods.md](crm-methods.md) | нет | проверено на коробке; проверено командой, 14.07.2026 |
| `crm.company.add` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.company.fields` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.company.get` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.company.list` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.company.update` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.contact.company.add` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.contact.fields` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.deal.contact.items.set` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.deal.fields` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.deal.userfield.list` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.item.fields` | [smart-processes.md](smart-processes.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html) |
| `crm.item.get` | [smart-processes.md](smart-processes.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html) |
| `crm.lead.fields` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.lead.get` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.lead.list` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.lead.update` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.timeline.comment.list` | [crm-methods.md](crm-methods.md) | нет | проверено на коробке; проверено командой, 27.10.2026 |
| `crm.timeline.logmessage.add` | [crm-methods.md](crm-methods.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/index.html) |
| `crm.type.list` | [smart-processes.md](smart-processes.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/crm/universal/index.html) |
| `disk.file.delete` | [disk.md](disk.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/disk/index.html) |
| `disk.file.moveto` | [disk.md](disk.md) | нет | проверено на коробке; проверено командой, 14.07.2026 |
| `disk.file.search` | [disk.md](disk.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/whats-new.html) |
| `disk.folder.delete` | [disk.md](disk.md) | нет | нет на коробке на маршруте v1 (ошибка `ERROR_METHOD_NOT_FOUND`, HTTP 404); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/disk/index.html) |
| `disk.folder.sharetouser` | [disk.md](disk.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/whats-new.html) |
| `disk.storage.getchildren` | [disk.md](disk.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/disk/index.html) |
| `disk.storage.getlist` | [disk.md](disk.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/disk/index.html) |
| `event.bind` | [apps-events.md](apps-events.md) | нет | проверено на коробке; проверено командой, 13.05.2026 |
| `event.get` | [apps-events.md](apps-events.md) | нет | проверено на коробке; проверено командой, 13.05.2026 |
| `im.dialog.messages.get` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/im/index.html) |
| `im.dialog.messages.search` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/whats-new.html) |
| `im.disk.file.commit` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/im/index.html) |
| `im.disk.folder.get` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/im/index.html) |
| `imopenlines.v2.Stat.get` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/imopenlines/statistics/index.html) |
| `imopenlines.v2.Operator.list` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/imopenlines/statistics/index.html) |
| `imopenlines.v2.Session.list` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/imopenlines/statistics/index.html) |
| `imopenlines.v2.Session.Stat.get` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/imopenlines/statistics/index.html) |
| `imopenlines.v2.Session.Rating.list` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/imopenlines/statistics/index.html) |
| `imopenlines.v2.Session.Transfer.list` | [openlines-im.md](openlines-im.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/imopenlines/statistics/index.html) |
| `im.message.update` | [openlines-im.md](openlines-im.md) | нет | проверено на коробке; проверено командой, 20.08.2026 |
| `imopenlines.session.history.get` | [openlines-im.md](openlines-im.md) | нет | проверено на коробке; проверено командой, поправка 05.10.2026 |
| `log.blogpost.add` | [openlines-im.md](openlines-im.md) | нет | проверено на коробке; проверено командой, 27.07/27.11.2026 |
| `log.blogpost.delete` | [openlines-im.md](openlines-im.md) | нет | проверено на коробке; проверено командой, 27.11.2026 |
| `log.blogpost.get` | [openlines-im.md](openlines-im.md) | нет | проверено на коробке; проверено командой, 27.11.2026 |
| `placement.bind` | [apps-events.md](apps-events.md) | нет | проверено на коробке; проверено командой, 20.08.2026 |
| `tasks.task.chat.message.send` | [tasks.md](tasks.md) | нет | нет на коробке на маршруте v1 (ошибка `ERROR_METHOD_NOT_FOUND`, HTTP 404); v3: есть, но вебхуку не хватает прав (`BITRIX_REST_V3_EXCEPTION_INSUFFICIENTSCOPEEXCEPTION`, HTTP 403); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/tasks/) |
| `tasks.task.file.attach` | [tasks.md](tasks.md) | нет | нет на коробке на маршруте v1 (ошибка `ERROR_METHOD_NOT_FOUND`, HTTP 404); v3: есть, но вебхуку не хватает прав (`BITRIX_REST_V3_EXCEPTION_INSUFFICIENTSCOPEEXCEPTION`, HTTP 403); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/tasks/) |
| `tasks.task.result.addfromchatmessage` | [tasks.md](tasks.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); v3: есть, но вебхуку не хватает прав (`BITRIX_REST_V3_EXCEPTION_INSUFFICIENTSCOPEEXCEPTION`, HTTP 403); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/tasks/) |
| `tasks.task.result.list` | [tasks.md](tasks.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); v3: есть, но вебхуку не хватает прав (`BITRIX_REST_V3_EXCEPTION_INSUFFICIENTSCOPEEXCEPTION`, HTTP 403); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/tasks/) |
| `tasks.task.result.add` | [tasks.md](tasks.md) | нет | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); v3: есть, но вебхуку не хватает прав (`BITRIX_REST_V3_EXCEPTION_INSUFFICIENTSCOPEEXCEPTION`, HTTP 403); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; [документация](https://apidocs.bitrix24.ru/api-reference/tasks/) |
| `tasks.task.update` | [tasks.md](tasks.md) | нет | по документации, не проверено на коробке; [документация](https://apidocs.bitrix24.ru/api-reference/tasks/) |
| `user.current` | [apps-events.md](apps-events.md) | нет | проверено на коробке; проверено командой, 20.08.2026 |

## Семейства без точных имён в аудите

- `imopenlines.v2.*`: точные имена и статусы шести пустых вызовов 15.12.2026 — [openlines-im.md](openlines-im.md): v1 — есть, но вебхуку не хватает прав (`insufficient_scope`); v3 — нет на коробке на этом маршруте (`BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`).
- Новые CRM REST 3.0 и восстановление версий Диска: аудит не перечисляет точных сигнатур. [CRM](crm-methods.md), [Диск](disk.md), [REST](rest-v1-v3.md). По документации, не проверено на коробке; [источник](https://apidocs.bitrix24.ru/whats-new.html).
- `imconnector.send.messages` и `imbot.message.add`: дополнительный контекст из памяти/коннектора — [openlines-im.md](openlines-im.md); не включены в счёт 49 точных литералов. Подтверждение и ограничения различаются, см. доменный файл.
- Все задачи, чат, результаты, файлы, чек-листы и события задач — [tasks.md](tasks.md). Здесь только маршрутизация, параметры не дублируются.
