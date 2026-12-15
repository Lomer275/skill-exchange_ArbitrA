# Git tags, GitHub Releases и выпуск

Полномочия на создание/изменение сущностей — по [authorization.md](authorization.md).
Git tag указывает на Git-объект; GitHub Release — публикация, связанная с тегом,
с заметками и assets. Тег Docker image — отдельная ссылка registry; совпадение
строк имён не доказывает одинаковый исходный коммит или фактический выкат.

## Чтение и подготовка

```bash
gh release list --repo "$REPO" --limit 100
gh release view "$TAG" --repo "$REPO" --json tagName,name,isDraft,isPrerelease,publishedAt,targetCommitish,url,assets
gh api "repos/$REPO/tags?per_page=100" --paginate
gh api "repos/$REPO/git/ref/tags/$TAG"
```

Теги с `/` корректно кодировать для endpoint; annotated tag через `git/ref`
указывает сначала на tag object: разыменовать его, не принять его SHA за commit.
`targetCommitish` релиза не заменяет проверку фактического commit тега.
Перед выпуском установить default branch, PR, проверенный head и **merge SHA**,
проверки/review и процедуру проекта — [pull-requests.md](pull-requests.md).

В этом каталожном процессе тег берётся с коммита слитого PR; основная ветка меняется через
PR, включая revert/релиз. Не тегировать локальный непроверенный head и не
переносить существующий tag. Правило не даёт разрешения публиковать Release
(проверено командой, 06.12.2026).

## Создание после разрешения

`TAG`, `MERGE_SHA`, заголовок и прочитанный `NOTES_FILE` согласованы.
Если тега нет, `--target` задаёт точный коммит, вместо неявного tip default branch:

```bash
gh release create "$TAG" --repo "$REPO" --target "$MERGE_SHA" \
  --title "$TITLE" --notes-file "$NOTES_FILE"
```

Если проверенный tag уже существует, требовать его наличие:

```bash
gh release create "$TAG" --repo "$REPO" --verify-tag \
  --title "$TITLE" --notes-file "$NOTES_FILE"
```

`--draft` и `--prerelease` использовать только по согласованному виду выпуска.
Draft тоже создаёт сущность GitHub. Assets добавлять только из просмотренных файлов,
без credentials, конфигураций с секретами и клиентских данных.
После записи перечитать release и ref тега, сверить commit/режим/notes/assets.
При timeout сначала чтение результата, не второй release или новый tag.
Release published не означает установленную версию на production.

## Образы и откат

Пример из рабочего проекта: исторический image tag `main-<sha>` позволяет выбрать собранную ревизию;
ручной dispatch «Deploy to prod» с `image_tag=main-<sha>` пропускает сборку и
выкатывает указанный образ. Сверить актуальный workflow и длину SHA тега:
не строить tag из догадки (проверено командой, 07.07.2026).
Нельзя ожидать, что tag равен full Git SHA или остаётся неизменным по свойствам registry.
Для точной идентичности фиксировать digest и revision label.

Перед rollback определить предыдущий рабочий image/digest, совместимость схемы
и внешние эффекты. Команду dispatch брать из текущего workflow и проекта;
откат образа не отменяет миграции/записи данных автоматически.
Маршрут выпуска и регистрации сервисов задаёт проект: нужны цель, среда,
журнал, hashes и health, затем сопоставление установленного SHA.
Конфликты полномочий решает [authorization.md](authorization.md).
Не подменять журналированный revert произвольным повтором старого workflow.

Повтор старого deploy может тянуть **новый `latest`** и выкатить более поздний PR.
После rerun проверять фактическую revision и сообщать, что установлено, а не только
название прогона; чужой красный run не повторять ради косметики
(проверено командой, 04.11.2026).
Actions и разбор ошибок — [actions-runners.md](actions-runners.md),
[incidents.md](incidents.md).
