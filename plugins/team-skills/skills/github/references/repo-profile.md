# Профиль репозитория

Полномочия на запись — по [authorization.md](authorization.md); профиль составляется чтением.
Цель — понять владельца, назначение, ветки, защиту и способ доставки до изменения.
Локальный файл или старая заметка не подтверждает текущее состояние GitHub.

## Процедура по запросу

Задать `REPO=owner/repository` из URL/поручения. Проверить API-актора по
[apps-api-limits.md](apps-api-limits.md), прочитать проектный CLAUDE.md и профиль доставки.

```bash
gh repo view "$REPO" --json nameWithOwner,url,description,visibility,isArchived,isFork,defaultBranchRef,viewerPermission
gh api "repos/$REPO" --jq '{full_name,visibility,archived,default_branch,permissions,owner:.owner.login}'
BASE=$(gh repo view "$REPO" --json defaultBranchRef --jq .defaultBranchRef.name)
gh api "repos/$REPO/rulesets" --paginate
gh api "repos/$REPO/branches/$BASE/protection"
gh api "repos/$REPO/teams" --paginate
gh api "repos/$REPO/collaborators?affiliation=all&per_page=100" --paginate
```

Для ветки с `/` закодировать имя в URL как один path segment. Не угадывать `main`:
default branch может быть `master`. `viewerPermission` и `.permissions` относятся
к текущей учётке, не доказывают владение продуктом или разрешение на действие.
`visibility` — public/private/internal; fork/archived влияют на доступные операции.
403 означает недостаточные права; 404 может скрывать недоступный объект, а не
доказывать отсутствие protection. Записать неполноту профиля.

Список rulesets ещё не раскрывает всех правил: прочитать каждый применимый по ID.
Для repo ruleset — `gh api "repos/$REPO/rulesets/$RULESET_ID"`;
для унаследованного org ruleset —
`gh api "orgs/$OWNER/rulesets/$RULESET_ID"` при доступе.
Проверить источник, enforcement (`active`/`evaluate`/`disabled`), include/exclude
refs, bypass actors; evaluate не равен блокирующей защите.
Classic branch protection и rulesets могут действовать одновременно.

Фиксировать обязательные checks (точные context/app), strict/up-to-date,
required approvals, CODEOWNERS review, dismissal старых approvals, resolved conversations,
merge queue/разрешённые методы merge, запреты force-push/удаления и bypass.
Ноль approvals в API не отменяет требуемое процессом независимое ревью.
Зелёный произвольный job не доказывает прохождение обязательного check.
Checks на финальном SHA и merge — [pull-requests.md](pull-requests.md).

CODEOWNERS искать в default branch: `.github/CODEOWNERS`, затем корень `CODEOWNERS`,
затем `docs/CODEOWNERS` (используется первый найденный файл).

```bash
gh api -X GET "repos/$REPO/contents/.github/CODEOWNERS" -f ref="$BASE" \
  -H 'Accept: application/vnd.github.raw+json'
```

При подтверждённом отсутствии проверить следующие пути. Не читать секретные файлы
при осмотре дерева. CODEOWNERS определяет запрос review по путям, не бизнес-владельца;
проверить валидность логинов/команд и связь с правилом обязательного review.
Команды из `/teams` и collaborators трактовать как фактический доступ; не считать
каждого collaborator ответственным. Для приватного списка может понадобиться
администратор: не расширять права ради профиля.

Читать README, CONTRIBUTING, CLAUDE.md, `.github/workflows/` и реестр сервиса:
что делает repo, где задачи, кто отвечает, куда ведёт merge, какие workflows
вызываются, какое окружение/пакет/health. Проверять имена секретов, не значения.
Actions/раннеры — [actions-runners.md](actions-runners.md), Packages/env —
[packages-secrets.md](packages-secrets.md).

Выход профиля: дата UTC, repo/URL, назначение и источник, владелец продукта,
API-актор и доступ, visibility/archive/fork, default branch, эффективные ограничения,
checks/review, CODEOWNERS, команды/коллабораторы (без лишних персональных данных),
доска Issues, путь доставки и неизвестные пункты. Разделить «прочитано сейчас»,
«из локальной памяти» и «не удалось проверить».

## Каталог команды

Если у команды есть реестр репозиториев, читай его как датированный указатель:
владелец продукта, назначение, repo и маршрут доставки. Не назначай владельца по
автору коммита, CODEOWNERS или членству в организации. Не угадывай login по имени.
Состав repo, тариф, rulesets, checks и видимость подтверждай текущим API.
Наличие PR-правила с нулём approvals не доказывает наличие CI или независимого review.
Доски и номера полей не являются глобальным шаблоном, см.
[issues-projects-milestones.md](issues-projects-milestones.md).
