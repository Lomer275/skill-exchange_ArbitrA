# Диск: папки, файлы и прикреплённые объекты

Портал `bitrix.express-bankrot.ru` — коробка. Наличие метода в коде не доказывает успешный вызов на текущей версии портала. Статусы пустых вызовов 15.12.2026 приведены у опробованных методов, остальные возможности — **по документации, не проверено на коробке**; точные сигнатуры, которых нет в аудите, сверить по ссылке. Источник обновления: командный аудит от 15.12.2026.

Версии REST, ответы, пагинация и batch: [rest-v1-v3.md](rest-v1-v3.md). Политика записей: [SKILL.md](../SKILL.md); учётки: [accounts-webhooks.md](accounts-webhooks.md). Здесь приведены примеры legacy-вызовов из рабочего проекта; их нельзя механически переносить в REST 3.0. (документация: https://apidocs.bitrix24.ru/api-reference/rest-v3.html)

## Пример из рабочего проекта: методы

| Метод | Аргументы / использование | Источник |
|---|---|---|
| `disk.folder.getchildren` | `id=str(parent_id)`, `filter={NAME:name,TYPE:'folder'}` — поиск дочерней папки | (пример из рабочего проекта); v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `disk.folder.addsubfolder` | `id=str(parent_id)`, `data={NAME:name}` | (пример из рабочего проекта); v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `disk.folder.get` | `id=folder_id` | (пример из рабочего проекта); v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `disk.folder.uploadfile` | `id=folder_id`, `data={NAME:filename}`, `fileContent=[filename,base64]`; один путь задаёт `generateUniqueName=True` | (пример из рабочего проекта) |
| `disk.file.get` | `id=file_id`; затем скачивание по `DOWNLOAD_URL` | (пример из рабочего проекта); v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `disk.file.markdeleted` | `id=file_id`; код вызывает при удалении файла | (пример из рабочего проекта); v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `disk.attachedObject.get` | `id=attached_object_id`; чтение `OBJECT_ID` или fallback `FILE_ID`, метаданных/ссылки | (пример из рабочего проекта); v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `disk.storage.getstorage` | `entityType='CRM_DEAL'`, `entityId=str(deal_id)`; далее `ROOT_OBJECT.ID` для upload | (пример из рабочего проекта); нет на коробке на маршруте v1 (ошибка `ERROR_METHOD_NOT_FOUND`, HTTP 404); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |

`disk.storage.getstorage` выше — зафиксированный вызов проекта, не доказательство поддержанной сигнатуры на коробке: пустая проба 15.12.2026 вернула `ERROR_METHOD_NOT_FOUND` на v1 и `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION` на v3 (оба HTTP 404). Не путать `disk.folder.uploadfile` с устаревшими примерами индекса `disk.file.upload`/`disk.folder.add`; использовать фактический механизм доменного класса. (пример из рабочего проекта)

## Идентификаторы и папки сделки

ID прикреплённого объекта и Disk file ID различаются. `disk.attachedObject.get` разрешает первый в `OBJECT_ID`; детали вложений задачи — только в [tasks.md](tasks.md). Не записывать произвольный Disk ID в произвольное CRM file-поле: сначала проверить его метаданные/тип. (документация: https://apidocs.bitrix24.ru/api-reference/disk/index.html)

`DOWNLOAD_URL` может содержать авторизацию; не печатать и не сохранять его в отчётах. Клиент проверяет HTTP 200 и отклоняет HTML вместо бинарного файла. (пример из рабочего проекта)

Две папки сделки различаются: `UF_CRM_1601916846` — URL для валидатора, `UF_CRM_1751266413` — ID для клиентской загрузки. Дополнительная legacy-папка чеков — `UF_CRM_1746431476`. Fallback при пустом ID ищет «Неразобранное» через URL, не ФИО. [CRM](crm-methods.md), [ловушки](pitfalls.md). (проверено командой, 06.10.2026)

Снимок структуры Общего диска: storage `11`, корень `19`, клиентская папка с подпапками «Неразобранное», «Документы от ОП/МС/Юриста», «БФЛ Плюс». Схема не единая: нельзя предполагать существование всех подпапок. (проверено командой, 14–27.07.2026)

## Права, перемещение и удаление

`ACCESS_DENIED` при upload может означать ACL Диска; успешное чтение сделки не доказывает права записи в папку. Потеря прав владельцем вебхука приводила к системному отказу всех загрузок; scope и ACL проверяются раздельно. [Ловушки](pitfalls.md), [учётки](accounts-webhooks.md). (проверено командой, 12.07.2026)

`movedocs` — портальный инструмент под сессией сотрудника, не REST-placement внутри папки Диска; использует PHP `File::moveTo` с проверкой прав. `disk.file.moveto` также проверялся вебхуком на откате. Не путать интерфейсное расширение с возможностью встроить произвольную REST-вкладку в Диск. [Ловушки](pitfalls.md). (проверено командой, 14–27.07.2026)

Статусы пустых вызовов удаления (реальное удаление не выполнялось):

| Метод | Статус пробы |
|---|---|
| `disk.file.delete` | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |
| `disk.folder.delete` | нет на коробке на маршруте v1 (ошибка `ERROR_METHOD_NOT_FOUND`, HTTP 404); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK` |

`disk.file.markdeleted` и `disk.file.delete` — разные методы; наличие обёртки не разрешает необратимое удаление. Перед изменением читать объект и его родителя; для папок учитывать содержимое и правила записей из ядра. Сигнатуры удаления/перемещения сверить по документации. (документация: https://apidocs.bitrix24.ru/api-reference/disk/index.html)

## Справочные методы и новое

| Метод | Назначение | Статус / источник |
|---|---|---|
| `disk.storage.getlist` | Список доступных хранилищ | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; сверить сигнатуру (документация: https://apidocs.bitrix24.ru/api-reference/disk/index.html) |
| `disk.storage.getchildren` | Содержимое корня хранилища | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; сверить сигнатуру (документация: https://apidocs.bitrix24.ru/api-reference/disk/index.html) |
| `disk.file.search` | Поиск файлов | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; точные параметры в аудите отсутствуют (документация: https://apidocs.bitrix24.ru/whats-new.html) |
| `disk.folder.sharetouser` | Доступ к папке пользователю | v1: есть, но вебхуку не хватает прав (`insufficient_scope`, HTTP 401); нет на коробке на маршруте v3 (ошибка `BITRIX_REST_V3_EXCEPTION_METHODNOTFOUNDEXCEPTION`, HTTP 404); проба 15.12.2026: пустой вызов `{}`, вебхук из `BITRIX_WEBHOOK`; точные параметры сверить по ссылке (документация: https://apidocs.bitrix24.ru/whats-new.html) |

Аудит отмечает восстановление версий и обновления методов папок/файлов, но не приводит точных сигнатур. Не придумывать имя метода восстановления. По документации, не проверено на коробке. (документация: https://apidocs.bitrix24.ru/whats-new.html)

Старые паузы 500 мс/3000 мс не считать лимитами API: в источниках нет подтверждения универсального правила. Обходить все страницы выбранной версии REST; размер пакета и обработку ошибок брать из [rest-v1-v3.md](rest-v1-v3.md), n8n — [n8n-patterns.md](n8n-patterns.md). (документация: https://apidocs.bitrix24.ru/api-reference/rest-v3.html)
