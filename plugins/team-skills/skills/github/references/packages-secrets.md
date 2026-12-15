# Packages, GHCR, secrets, variables и environments

Полномочия — по [authorization.md](authorization.md); значения секретов не читать и не печатать.

## Packages и GHCR

Пакет, репозиторий исходников и Docker image tag — разные объекты. Видимость
репозитория не доказывает видимость пакета. Связь с repo, наследование permissions
и Manage Actions access определяют, может ли workflow другого repo читать пакет.
`GITHUB_TOKEN` принадлежит repo конкретного прогона, не всей организации.
Для публикации обычно нужны `packages: write`, для чтения — `packages: read`
и доступ к самому пакету. Изменять доступ/видимость — отдельное согласование.

```bash
gh api "orgs/$OWNER/packages?package_type=container&per_page=100" --paginate
gh api "orgs/$OWNER/packages/container/$PACKAGE"
gh api "orgs/$OWNER/packages/container/$PACKAGE/versions?per_page=100" --paginate
```

`PACKAGE` URL-кодировать как один segment, если содержит `/`.
Для пользовательского namespace — `users/$OWNER/packages...` вместо `orgs/...`.
Метаданные версий и тегов не являются доказательством успешного pull на целевом узле.

Namespace пакета может отличаться от owner исходников. Анонимный pull одного
пакета не доказывает публичность другого; текущую видимость проверяй отдельно.

### Диагностика pull 401/403

1. Найти точный image namespace/tag/digest, workflow, job и целевой executor.
   Разделить build, push, login и pull: зелёная сборка не доказывает выкат.
2. Проверить наличие тега/версии по метаданным и права actor, доступ пакета
   для вызывающего repo, используемый тип токена. Не выводить credential.
3. 401/403 могут означать отсутствие/истечение credential, недоступный пакет,
   недостаточные permissions, SSO/policy либо неверный namespace. Анонимный
   HTTP 401 от `/v2/` сам по себе не доказывает приватность: registry challenge штатен.
4. Сопоставить работающий и неработающий пакет при той же цепочке login;
   успешный login не гарантирует право pull конкретного пакета.
5. Проверить свежий platform run, фактическую ревизию и health по маршруту доставки;
   токен не менять, пакет не делать публичным как обход ошибки.

Logout после job может оставлять Docker config пустым — это ожидаемо,
не повод сохранять постоянный login. Наличие имени credential не подтверждает
его срок и корректность. Подробные инциденты — [incidents.md](incidents.md).

## Уровни конфигурации

| Уровень | Область применения | Что проверить |
|---|---|---|
| Organization | Выбранные/все repo по policy | visibility и selected repositories |
| Repository | Workflows этого repo | имена и места использования |
| Environment | Job с `environment: NAME` | protection, branches/tags, reviewers и доступность secrets |

Для одинаковых имён более узкий уровень имеет приоритет: env → repo → org;
особенности времени доступности environment variables сверить с docs.github.com.
Перенос секрета в environment без `environment:` у потребителя может сломать цепочку.
Reusable workflow и forwarding проверить по фактическим `workflow_call`/`secrets`,
не считать наличие имени доказательством получения значения.

```bash
gh secret list --repo "$REPO"
gh secret list --org "$OWNER"
gh secret list --repo "$REPO" --env production
gh api "repos/$REPO/actions/variables" --paginate --jq '.variables[].name'
gh api "orgs/$OWNER/actions/variables" --paginate --jq '.variables[].name'
gh api "repos/$REPO/environments/production/variables" --paginate --jq '.variables[].name'
gh api "repos/$REPO/environments" --paginate
```

Secret list показывает имена/метаданные, не значения; GitHub не возвращает
сохранённое значение через Secrets API. Variables предназначены для несекретных
данных и CLI может показывать их значения: в отчёт выводить только нужные имена,
не копировать содержимое без необходимости. Не использовать variable вместо secret.
Наличие имени и updated_at не подтверждает корректность/срок credential.

Задание, ротация и удаление secret — только после отдельного «да» человека по
[authorization.md](authorization.md). Уточнить имя, org/repo/env, потребителей,
план проверки и отката; значения вводятся скрыто/через одобренный защищённый канал,
не через чат, argv, diff, временный общедоступный файл или логи.
Не предлагать фиктивные значения. Base64 — кодирование, не шифрование.
Настройки environments/доступа также не менять ради диагностики.

## Генерируемое окружение сервиса

Если pipeline генерирует env-файл из GitHub secret, ручная правка целевого файла
исчезнет при следующем deploy. Согласуй изменение источника и перевыкат проверенной
ревизии, а не только локальный флаг (проверено командой, 15.12.2026).
При переносе secret проверь имена, workflow, уровни и потребителей. Обещание заполнить
новое хранилище не доказывает перенос; старые копии не удаляй до проверки новых.
Значения не читать и не переносить в отчёт.
