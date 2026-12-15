---
name: github
description: >-
  Понимать модель GitHub и работать с его сущностями, состоянием и полномочиями.
  Применять для github, гитхаб, репозиторий, ветка, PR, пулл-реквест, мерж,
  ревью, CI, actions, workflow, раннер, issue, задача на гитхабе, доска,
  project, milestone, майлстоун, веха, релиз, тег, ghcr, пакет,
  секрет репозитория, environment, защита ветки, ruleset, gh.
---

# GitHub

## Шаг 0 — приоритет собственного навыка (обязательно)

Если пользователь не вызвал `/team-skills:github` явно, проверь одноимённый
навык проекта (`.claude/skills/github/SKILL.md`) и пользователя
(`~/.claude/skills/github/SKILL.md`; в Codex — соответствующий каталог skills).
Если он существует, остановись и сообщи, что собственный `/github` имеет приоритет.
Дальше используй его; каталожный вариант доступен по явному `/team-skills:github`.

## Правила каталога

Этот навык работает в Claude Code и Codex и сам не выдаёт полномочий.
Для commit, push, merge, создания/мержа PR, удаления веток/worktree и любых записей
нужно явное «да» человека в текущем диалоге на конкретное действие и список файлов
или объектов. Согласие на commit не разрешает push. Профиль, cron, `--yes`, согласие
на план и постоянное согласие из другого контура этого подтверждения не заменяют.
Полномочия и маршрут задаёт CLAUDE.md проекта/пользователя; если там нет постоянного
согласия, каждое внешнее действие требует отдельного «да». Каталожное правило выше
строже и сохраняется при использовании этого варианта навыка.

Основной сценарий не требует `.claude/team-skills.json`. Если нужен проектный документ,
его путь берётся только из соответствующего ключа профиля версии 1: не угадывай пути конкретного проекта.
Без ключа сообщи о пропущенном поиске и продолжай по переданным материалам.
Команда доставки — `commands.push`, при отсутствии `/team-skills:safe-push`;
выбор команды не заменяет согласие.
Навык сам Codex не запускает. Если отдельным поручением нужен запуск, модель и effort
задаются явно: аргументы вызова → `.claude/codex.json` (`model`, `effort`) →
`gpt-6-luna` / `medium`; настройки из пользовательского config.toml не подставляются.


## Модель GitHub

```text
Аккаунт / организация → участники, команды → репозиторий
  ├─ refs: ветки / теги → коммиты → дерево файлов
  ├─ PR: head → base; дифф → ревью + checks/statuses → merge commit
  ├─ Actions: workflow → run (attempt) → job → step; artifacts
  │    └─ hosted / self-hosted runner; environment → secrets / variables
  ├─ Issues → labels, assignees, milestone
  ├─ Releases ← теги → коммиты
  └─ Packages (GHCR) ↔ связанный репозиторий и отдельные права пакета
Организация / пользователь → Projects v2 → элементы разных репозиториев
  └─ поля (Status, Iteration и другие), представления (views)
PAT / GITHUB_TOKEN / installation token App → API permissions + scope
Branch protection + rulesets → ограничения refs, checks, review, merge
```

Project item может ссылаться на Issue/PR или быть draft item; статус доски не равен состоянию Issue.
Release — объект с описанием и assets, тег — git ref; удалить одно не значит удалить другое.
Check run и commit status — разные каналы результатов; зелёный run не доказывает выполнение всех required checks.
Workflow — YAML в git, run — конкретное выполнение; повтор меняет attempt, а входные внешние данные могут измениться.

В таблице `{o}`, `{r}`, `{n}`, `{sha}`, `{branch}`, `{run}` — подстановки, не буквальные аргументы.
Все команды чтения `gh api` ниже используют GET; для списков добавляй `--paginate`.
«Кто может менять» описывает технические права; согласие на действие сверяй отдельно.

| Сущность | Где живёт | Как прочитать | Кто может менять технически |
|---|---|---|---|
| Аккаунт, организация | GitHub owner | `gh api user`; `gh api orgs/{o}` | Владелец аккаунта / org owners |
| Участники, команды | Организация | `gh api orgs/{o}/members`; `gh api orgs/{o}/teams` | Org owners, team maintainers в своей области |
| Репозиторий | Owner/name | `gh repo view {o}/{r} --json nameWithOwner,defaultBranchRef,visibility` | Роли и токены с соответствующими permissions; настройки обычно admin |
| Ветки, теги, коммиты | Git refs / objects | `gh api repos/{o}/{r}/branches`; `gh api repos/{o}/{r}/tags`; `gh api repos/{o}/{r}/commits/{sha}` | Contents write с учётом защиты |
| PR, review | Репозиторий | `gh api repos/{o}/{r}/pulls/{n}`; `gh api repos/{o}/{r}/pulls/{n}/reviews` | Автор / reviewers / write, согласно защите |
| Checks, statuses | Commit SHA | `gh api repos/{o}/{r}/commits/{sha}/check-runs`; `gh api repos/{o}/{r}/commits/{sha}/status` | Уполномоченные Apps / workflows / токены |
| Workflow, run | Репозиторий Actions | `gh workflow list -R {o}/{r}`; `gh run list -R {o}/{r}` | Actions write; изменение YAML требует права записи кода |
| Job, step, artifact | Run / attempt | `gh api repos/{o}/{r}/actions/runs/{run}/jobs`; `gh api repos/{o}/{r}/actions/runs/{run}/artifacts` | Workflow создаёт; управление run/artifacts по Actions permissions |
| Runner | GitHub-hosted либо org/repo self-hosted | `gh api repos/{o}/{r}/actions/runners`; `gh api orgs/{o}/actions/runners` | Repo admin / org owner или делегированная роль |
| Environment, secrets, variables | Repo / org / environment | `gh api repos/{o}/{r}/environments`; `gh secret list -R {o}/{r}`; `gh api repos/{o}/{r}/actions/variables --jq ".variables[].name"` | Соответствующие admin permissions; значения не выводить |
| Issue, метки, milestone | Репозиторий | `gh issue view {n} -R {o}/{r}`; `gh api repos/{o}/{r}/labels`; `gh api repos/{o}/{r}/milestones` | Автор и роли issues/triage/write по операции |
| Projects v2, поля, views | User / org, не репозиторий | `gh project list --owner {o}`; `gh project field-list {n} --owner {o}` | Project write/admin, отдельные от repo права |
| Release | Репозиторий, ссылка на tag | `gh release list -R {o}/{r}`; `gh release view {tag} -R {o}/{r}` | Contents write с учётом правил тегов |
| Package | User / org registry | `gh api orgs/{o}/packages?package_type=container` | Отдельные package permissions / наследование |
| PAT, App, GITHUB_TOKEN | User / installation / job | `gh auth status`; `gh api installation/repositories` (с installation token) | Владелец токена / App / installation; не печатать токены |
| Protection, rulesets | Branch / repo / org | `gh api repos/{o}/{r}/branches/{branch}/protection`; `gh api repos/{o}/{r}/rulesets` | Repo admin / org owner, согласно полномочиям |

## Контекст команды

Owner, default branch, доски, App и инфраструктура берутся из проекта и текущего API.
Не подставляй `main`, `master` или owner по привычке. Организация команды и namespace
образа GHCR могут различаться; права пакета проверяются отдельно.

## Порядок работы

1. Прочитай инструкции проекта и `gh auth status` без `--show-token`; определи точный `OWNER/REPO`. Не открывай файлы с credentials.
2. Собери [профиль репозитория](references/repo-profile.md): default branch, protection/rulesets, checks, CODEOWNERS, роль, workflow и последствия merge. Локальная память не подтверждает текущее состояние GitHub.
3. Выбери сущность и нужный справочник из таблицы ниже. Читай только нужную ветку инструкции.
4. Сверь операцию с [матрицей полномочий](references/authorization.md). Широкие scopes токена не дают согласия. При нехватке разрешения подготовь конкретное предложение и останови зависимое изменение.
5. Выполни разрешённое действие; не обходи отказ защиты или инструмента другой командой.
6. Перечитай объект через API: проверь ID/URL, SHA, итоговое состояние; после merge проверь доставку и здоровье целевого сервиса.
7. Отчитайся результатом: что изменилось, подтверждающий SHA/run/URL, фактические проверки и что осталось непроверенным.

## Маршруты

| Задача | Справочник |
|---|---|
| Кто вправе менять; постоянное согласие; конфликт правил | [authorization.md](references/authorization.md) |
| Основная ветка, каталог, protection, rulesets, CODEOWNERS, доступы | [repo-profile.md](references/repo-profile.md) |
| Ветка, PR, review, checks, merge, revert, закрытие | [pull-requests.md](references/pull-requests.md) |
| Actions, workflow/run/job, раннер, dispatch, retry, artifact | [actions-runners.md](references/actions-runners.md) |
| Issues, метки, assignees, Projects v2, поля, views, milestones / вехи | [issues-projects-milestones.md](references/issues-projects-milestones.md) |
| GHCR, Packages, secrets, variables, environments | [packages-secrets.md](references/packages-secrets.md) |
| Тег, Release, assets, связь с образом и rollback | [releases-tags.md](references/releases-tags.md) |
| PAT, GITHUB_TOKEN, Apps, REST/GraphQL, лимиты, пагинация | [apps-api-limits.md](references/apps-api-limits.md) |
| Симптом, причина, проверенный способ избежать ошибки | [incidents.md](references/incidents.md) |

## Десять главных граблей

Подробности и датированные источники каждого пункта — [incidents.md](references/incidents.md).

1. Общий GraphQL-лимит исчерпан → чтение REST; merge с SHA только при выполненных гейтах.
2. Зелёный старый SHA при BEHIND → обновить ветку, повторить CI и ревью изменений.
3. Если проект использует merge-on-green, проверь его гейты; ручной merge может повторить полный CI.
4. Rerun старого deploy с `latest` может доставить чужой более новый PR.
5. Зелёный deploy не доказывает pull/restart и нужную ревизию на проде.
6. Merge может запускать deploy и прерывать действия клиентов; проверь workflow.
7. `close --delete-branch` удаляет head на origin; долгоживущие ветки сохранять.
8. Required check может агрегировать другие jobs: причину отказа ищи в рабочем job и шагах.
9. Self-hosted Docker runner — чувствительная инфраструктура; настройки только с отдельным «да».
10. Код 0 сканера / успешный импорт / старый каталог не доказывают чистоту и полноту результата.

## Другие навыки

`github` объясняет модель и объекты GitHub целиком. `github-task` остаётся отдельным
навыком процесса одной задачи: взять, передать, сдать и закрыть после приёмки.
Для этого процесса используй `/team-skills:github-task`; здесь справочники CLI и состояний.
Не заводи второй жизненный цикл задач.
Коммит и секрет-гейт — `/team-skills:safe-push` с подтверждением конкретных действий.
Доставку выполняй по процедуре целевого проекта; этот навык не заменяет её.
