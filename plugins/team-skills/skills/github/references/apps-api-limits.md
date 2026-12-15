# Учётки, GitHub Apps, API и лимиты

Полномочия — по [authorization.md](authorization.md); технические scopes не являются согласием на действие.

## Определить actor и вид credential

```bash
gh auth status --hostname github.com
gh api user --jq .login
gh api rate_limit
```

Не применять `--show-token`, `gh auth token` с выводом, `set -x` и чтение файлов
credentials. `gh auth status` показывает состояние входа/scopes, где они доступны;
`GH_TOKEN`/`GITHUB_TOKEN` в окружении могут переопределять сохранённую учётку.
Не печатать значения env. Подтвердить ожидаемый login из контекста человека;
«мои задачи» — задачи этого человека, не автоматически текущего API-актора.
Не выполнять `gh auth switch`: это затрагивает соседние сессии.
Если actor не тот — остановить запись; использовать согласованный механизм
изолированной учётки из `/team-skills:github-task`, затем повторить проверку actor и прав.

| Тип | Где проверять права | Ограничения |
|---|---|---|
| PAT classic | `gh auth status`, scopes в заголовках API, настройки владельца | Scopes широкие; учитываются доступ пользователя, SSO и org policy |
| Fine-grained PAT | Настройки токена владельца: resource owner, repositories, permissions, approval/expiry | Нет универсального списка scopes как у classic; поддержка endpoint зависит от вида токена |
| `GITHUB_TOKEN` | `permissions:` workflow и job, лог подготовки token permissions, настройки repo/org | Ограничен repo и сроком job; событийные ограничения могут запрещать запуск следующего workflow |
| Installation token GitHub App | Installation, выбранные repo, permissions App и запрошенное сужение токена | Действует как установка App, не личный PAT; короткоживущий |

`gh api user` не универсален для installation token; для него проверить доступную
установку/репозитории, например `gh api installation/repositories --paginate`,
и источник токена в workflow. Ошибка `/user` сама по себе не доказывает просрочку.
Для PAT classic при разрешённой диагностике читать безопасные заголовки
`X-OAuth-Scopes`/`X-Accepted-OAuth-Scopes`; отсутствие их у другого типа токена
не означает отсутствие прав. Не считать принятый endpoint доказательством всех permissions.
GitHub App JWT используется для App API, installation token — для repo API;
не подставлять приватный ключ вместо токена и не извлекать его для диагностики.

Пример минимальных permissions job (выбирать по реальной задаче):

```yaml
permissions:
  contents: read
  packages: read
```

Если `permissions` перечислены явно, неперечисленные обычно становятся `none`;
проверить итог на уровне job, reusable workflow, fork PR и org policy.
Не повышать до write «на всякий случай». Для Projects классическому пользовательскому
токену нужен `read:project` для чтения или `project` для записи плюс доступ к доске;
не переносить эти имена scopes на fine-grained/App permissions.
Авторизацию/refresh выполняет человек в своей учётке; код подтверждения агент не вводит.

## App команды

Имя и ID App берутся из проекта. Название reader не доказывает read-only права:
проверь installation, выбранные repo, permissions и источник токена без чтения значения.
Ошибку внешнего reconcile не считай автоматически отказом GitHub App.
Изменение установки/permissions и ротация ключей требуют отдельного «да».

## Лимиты и выбор API

```bash
gh api rate_limit --jq '{core:.resources.core,search:.resources.search,graphql:.resources.graphql}'
gh api "repos/$REPO/issues?state=all&per_page=100" --paginate
gh api "repos/$REPO/pulls/$N"
```

Смотреть `limit`, `remaining`, `used`, `reset` (Unix time UTC) для нужного ресурса.
Primary limits зависят от типа actor, тарифа и endpoint: не фиксировать один
«лимит GitHub» на всё. GraphQL использует стоимость запросов, REST — отдельные
buckets; Search имеет свой более строгий лимит.
Secondary limits/concurrency могут сработать и при ненулевом remaining.
При 403/429 проверить безопасные заголовки `Retry-After`, `X-RateLimit-*` и текст
ошибки; дождаться срока, сократить/кэшировать чтения, не менять токен для обхода.
Не повторять записи циклом и не создавать параллельный шторм запросов.

Под одним токеном параллельные сессии делят лимит GraphQL; `gh pr view/merge`
могут его исчерпать, пока REST ещё доступен. Для чтения перейти на REST pulls,
commits/check-runs и status; правила merge и проверки финального SHA сохраняются,
команда REST не обходит защиту
(проверено командой, 19.11–02.12.2026).
Projects v2 в основном требует GraphQL: REST не заменяет всю функциональность.
При исчерпанном GraphQL отложить операцию с доской, не изобретать REST endpoint.

## Пагинация и поиск

- REST `gh api ... --paginate` следует Link headers. `per_page=100` снижает число
  запросов там, где поддерживается; без пагинации первая страница не полный набор.
- `--jq '.[] | ...'` применяется к каждой странице; не считать length одной страницы
  общим количеством. Для `--slurp` сначала проверить поддержку в `gh api --help`.
- GraphQL с `--paginate` должен иметь переменную `$endCursor` и запрашивать
  `pageInfo { hasNextPage endCursor }` нужной connection. Вложенные connections
  могут требовать собственной пагинации; один флаг не делает все вложенные списки полными.
- `gh issue list`/`gh project item-list` используют `--limit`, не REST `--paginate`.
  Сверять полученное количество с totalCount, прежде чем считать объект отсутствующим.
- Search возвращает максимум 1000 результатов на запрос; это не весь архив.
  Делить по repo/датам/состоянию без потери границ; проверить `incomplete_results`.
  Ограничения Search и синтаксис конкретного поиска сверить с docs.github.com.
- Для инвентаризации использовать списочные endpoints, для discovery — поиск.
  Поиск может индексироваться с задержкой: после записи проверять прямым GET по ID/URL.

Результат диагностики: actor/тип credential без значения, endpoint и ресурс лимита,
время reset, фактическая ошибка, полнота выборки и безопасный следующий шаг.
