# GitHub

Версия навыка — **1.0.0**, плагин `team-skills` — **2.4.0** или новее.

Модель и объекты GitHub: репозитории, PR и review, Actions, runners, Issues/Projects, milestones, Releases, GHCR и API. Профиль проекта и матрица полномочий; записи только после явного подтверждения. Собственный одноимённый навык имеет приоритет.

## Приоритет и разрешения

Собственный одноимённый навык проекта или пользователя имеет приоритет.
Каталожный вариант используется по явному `/team-skills:github` либо при отсутствии
собственного. Шаг 0 выполняется до любых действий.

Работает в Claude Code и Codex. Сам навык полномочий не выдаёт: commit, push, merge,
PR и любые записи требуют явного «да» человека в текущем диалоге на конкретное действие
и файлы/объекты. Согласие на commit не разрешает push. Сначала чтение и сухой прогон,
после записи — проверка фактического состояния; секреты не выводятся и не сохраняются.
Пути проектных документов берутся из `.claude/team-skills.json`, когда они нужны.
Навык сам Codex не запускает; модель/effort при отдельном поручении задаются явно,
см. [SKILL.md](SKILL.md).

## Использование

- «Объясни состояние этого PR и его checks, только чтение».
- «Найди причину падения указанного Actions run».
- «Сравни milestone и Iteration для нашего процесса».

`github` — модель и объекты GitHub целиком. Процесс одной задачи остаётся в
[github-task](../github-task/README.md): взять, передать, сдать и закрыть после приёмки.
Первую проверку выполняй чтением существующего PR/Issue; живые записи согласуй отдельно.

## Установка

Через marketplace: `/plugin install team-skills@skill-exchange`
после добавления marketplace по корневому README. Вызов — `/team-skills:github`.
Обновление плагина — `/plugin update team-skills@skill-exchange`.

Личная установка из свежей копии каталога: `python cli/skill_exchange.py install github`.
CLI перезаписывает папку: перед установкой прочитай существующее содержимое и сохрани
локальные изменения. В Codex установи путь `plugins/team-skills/skills/github`
через `$skill-installer`; вызов после установки — `$github`.

## Справочники

- [actions-runners.md](references/actions-runners.md)
- [apps-api-limits.md](references/apps-api-limits.md)
- [authorization.md](references/authorization.md)
- [incidents.md](references/incidents.md)
- [issues-projects-milestones.md](references/issues-projects-milestones.md)
- [packages-secrets.md](references/packages-secrets.md)
- [pull-requests.md](references/pull-requests.md)
- [releases-tags.md](references/releases-tags.md)
- [repo-profile.md](references/repo-profile.md)

Автор: kostya.
