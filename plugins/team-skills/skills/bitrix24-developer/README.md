# Bitrix24 Developer

Версия навыка — **2.0.0**, плагин `team-skills` — **2.4.0** или новее.

Bitrix24 REST v1/3.0: CRM, задачи, чат, сдача результата и файлы, Диск, ОЛ и БП. Рецепты коробки express-bankrot.ru с сухим прогоном, проверкой автора и явным подтверждением записей. Собственный одноимённый навык имеет приоритет.

## Приоритет и разрешения

Собственный одноимённый навык проекта или пользователя имеет приоритет.
Каталожный вариант используется по явному `/team-skills:bitrix24-developer` либо при отсутствии
собственного. Шаг 0 выполняется до любых действий.

Работает в Claude Code и Codex. Сам навык полномочий не выдаёт: commit, push, merge,
PR и любые записи требуют явного «да» человека в текущем диалоге на конкретное действие
и файлы/объекты. Согласие на commit не разрешает push. Сначала чтение и сухой прогон,
после записи — проверка фактического состояния; секреты не выводятся и не сохраняются.
Пути проектных документов берутся из `.claude/team-skills.json`, когда они нужны.
Навык сам Codex не запускает; модель/effort при отдельном поручении задаются явно,
см. [SKILL.md](SKILL.md).

## Использование

- «Прочитай задачу, её чат и результаты, без записей».
- «Подготовь сухой прогон сдачи результата с Markdown-файлом».
- «Разбери несовпадение REST v1 и REST 3.0 на коробке».

Справочники сохраняют технические ловушки `bitrix.express-bankrot.ru`: результат
через REST 3.0, attachId/diskId, замена списка вложений, chatId, пагинация и batch.
Константы воронок, типов и UF-полей относятся к этому порталу; перед записью их
нужно перепроверить. Примеры транспорта из рабочего проекта не задают структуру другого проекта.
Датированные пробы из исходников не являются проверкой текущего доступа или успешной записи.

## Установка

Через marketplace: `/plugin install team-skills@skill-exchange`
после добавления marketplace по корневому README. Вызов — `/team-skills:bitrix24-developer`.
Обновление плагина — `/plugin update team-skills@skill-exchange`.

Личная установка из свежей копии каталога: `python cli/skill_exchange.py install bitrix24-developer`.
CLI перезаписывает папку: перед установкой прочитай существующее содержимое и сохрани
локальные изменения. В Codex установи путь `plugins/team-skills/skills/bitrix24-developer`
через `$skill-installer`; вызов после установки — `$bitrix24-developer`.

## Справочники

- [accounts-webhooks.md](references/accounts-webhooks.md)
- [api-methods.md](references/api-methods.md)
- [apps-events.md](references/apps-events.md)
- [bizproc.md](references/bizproc.md)
- [crm-methods.md](references/crm-methods.md)
- [disk.md](references/disk.md)
- [n8n-patterns.md](references/n8n-patterns.md)
- [openlines-im.md](references/openlines-im.md)
- [pitfalls.md](references/pitfalls.md)
- [rest-v1-v3.md](references/rest-v1-v3.md)
- [smart-processes.md](references/smart-processes.md)
- [tasks.md](references/tasks.md)

Автор: kostya.
