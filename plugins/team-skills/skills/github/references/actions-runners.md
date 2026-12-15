# Actions, раннеры и доставка

Сначала [полномочия](authorization.md); dispatch, retry и cancel — изменения, а не диагностика.
В примерах `repo=OWNER/REPO`, `sha` — проверенный commit SHA, `run` — конкретный run ID.

## Workflow → run → job → step

Workflow — YAML в `.github/workflows/`; триггеры и inputs читай в версии нужного ref.
Run имеет `head_sha`, event, branch, status, conclusion, attempt; job исполняется на runner и содержит steps.
Повтор run сохраняет связь с исходным событием, но внешние теги образов/зависимости могут уже измениться.

```bash
gh workflow list -R "$repo"
gh workflow view ci.yml -R "$repo" --yaml
gh run list -R "$repo" --commit "$sha" --json databaseId,workflowName,event,headSha,headBranch,status,conclusion,url
gh run view "$run" -R "$repo"
gh api --paginate "repos/$repo/actions/runs/$run/jobs"
gh run view "$run" -R "$repo" --log-failed
```

Выбирай run по SHA + workflow + event, а не верхнюю строку списка. Проверь attempt и время; если вывод усечён, используй пагинацию REST.
Логи могут содержать чувствительные данные: не публикуй их целиком, в отчёт бери очищенный фрагмент ошибки.

## Пример из рабочего проекта: агрегирующий check

Пример из рабочего проекта (снимок на 15.12.2026, не шаблон для других репозиториев): `ci.yml` — PR в `main`, dispatch и reusable call; `deploy-prod.yml` — push `main` / dispatch с `image_tag`;
`nightly.yml` — schedule/dispatch; `quality.yml` — только ручной запуск.
Источник: (командный опыт; дата не зафиксирована).

Legacy required check называется **`Smoke gate (pytest + Django check)`**. Это имя нельзя считать названием всех реальных тестов.
В локальном `ci.yml` gate зависит от `smoke` (`Smoke checks`) и отражает его результат; deploy вызывает CI как reusable workflow.
При красном gate читай рабочий job, его upstream dependencies и шаги; причины бывают инфраструктурными до запуска pytest.
Источники: (проверено командой, 19.10/06.11.2026);
(командный опыт; дата не зафиксирована).
Обязательность и источник check подтверждаются текущей защитой repo, а не только именем job.

## Retry и cancel

```bash
gh run rerun "$run" -R "$repo" --failed
gh run cancel "$run" -R "$repo"
```

Повторять только после разбора причины и проверки побочных действий job. Повтор deploy может вновь перезапустить прод.
Старый deploy, тянущий `latest`, способен выкатить более новый чужой PR; после retry сверяй OCI revision реально запущенного образа.
Не запускай лишний повтор красного run, если его код уже доставлен другим run.
(проверено командой, 04.11.2026)

Отменяй только свои идентифицированные запуски; одна общая учётка у нескольких сессий не доказывает владение run.
Чужой deploy не отменять. Отличай ручную cancel по аннотации от timeout, runner shutdown и GitHub incident.
Если обычная отмена своего run не завершает `if: always()` job, force-cancel возможен только после проверки последствий:
`gh api -X POST "repos/$repo/actions/runs/$run/force-cancel"`.
(проверено командой, 21.09/06.10/21.10.2026, 05–10.11.2026, 06.11.2026)

## Dispatch и rollback

Сначала прочитай `workflow_dispatch.inputs`, default branch и guard workflow. Обычный dispatch:

```bash
gh workflow run deploy-prod.yml -R "$repo" --ref "$base"
```

Это запускает workflow на текущем ref, а не гарантированно на ранее запомненном SHA: после запуска сверь `head_sha`.
Пример из рабочего проекта: при rollback передавай **прошлый проверенный рабочий тег**, а не `latest`:

```bash
gh workflow run deploy-prod.yml -R "$repo" --ref "$base" -f image_tag="$image_tag"
```

Непустой `image_tag` в локальном workflow рабочего проекта пропускает сборку и разворачивает выбранный образ.
До запуска проверь наличие образа и связь с рабочей ревизией; после — run, pull/restart, revision и health.
Необратимые изменения данных не лечатся сменой image tag автоматически.
(командный опыт; дата не зафиксирована)

После merge нет run → сначала проверь текущие `paths`/`paths-ignore` и состав коммита, затем перечитай список по SHA, учти задержку push-триггера; затем проверь отсутствие активного подходящего deploy и решай о dispatch.
Ручной dispatch не-main мог упасть на guard, но заставить старый deploy пропустить pull по stale-check.
Зелёный run без нужной ревизии на проде не считается доставкой.
Исторические заметки о path filters не подтверждают их актуальность; читай целевой ref.
(проверено командой, 14–21.10.2026)
(проверено командой, 17.09.2026, 13.11.2026)

## Concurrency и ресурсы

Прочитай `concurrency.group`, expression и `cancel-in-progress` на уровне workflow/job.
Это ограничение одновременных запусков в группе, а не гарантия доставки всех коммитов по очереди.
Общая group с cancel может погасить чужой run; изменение её семантики требует анализа всех триггеров и PR.
Пример из рабочего проекта: CI и nightly имеют `cancel-in-progress: true`, deploy и quality — `false`.
(командный опыт; дата не зафиксирована)

Queued не значит failed: проверь labels, group access, online/busy, параллельную нагрузку и лимиты hosted minutes.
Hosted runner выдаётся GitHub; self-hosted использует нашу машину и её состояние между jobs.
Чтение инвентаря: `gh api --paginate "repos/$repo/actions/runners"`; на уровне org — `gh api --paginate orgs/OWNER/actions/runners`.
Self-hosted runner с Docker-доступом и слабой изоляцией может давать доступ к хосту;
selected group сама по себе не изолирует код writers разрешённых repo.
Не запускай непроверенный чужой workflow на таком раннере и не публикуй детали доступа в Issue.
Изменение registrations, labels, groups и изоляции — только отдельное «да» человека.
(проверено командой, 02.12.2026)

Очередь и тяжёлые сборки диагностируй, не «лечи» удалением чужих jobs/кэшей/volumes.
Гипотеза общего buildx state в параллельных CI не была полностью доказана; проверять конфигурацию прежде изменения.
(проверено командой, 17.11.2026, 19.10.2026)

## Артефакты

```bash
gh api --paginate "repos/$repo/actions/runs/$run/artifacts"
gh run download "$run" -R "$repo" --name ARTIFACT_NAME --dir /tmp/github-artifact-review
```

Сверь artifact ID, имя, run/SHA, expiry и источник. Загружай в отдельный каталог, осмотри до выполнения содержимого.
Артефакт тестового отчёта не является Package/GHCR-образом и не подтверждает production revision.
Удаление artifact/cache и изменение retention не входят в read-only диагностику.
