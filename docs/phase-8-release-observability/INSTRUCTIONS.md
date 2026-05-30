# Фаза 8 — Release и Observability

## Goal

Подготовить APK к личному распространению: release checklist, diagnostics, rollback, known issues и handoff Kenny.

## Agents

- `Release Agent` — APK artifact, signing process, changelog.
- `Observability Agent` — diagnostic logs and export.
- `Documentation Agent` — user-facing notes.
- `Project Manager Agent` — final go/no-go.

## Local Skills

- Gradle release build.
- APK signing.
- Git tags.
- Changelog.
- Local diagnostic bundle.

## Dependencies

- Фаза 7 закрыта.
- Нет release-blocking security/QA issues.
- Signing secrets доступны локально вне repo.

## Execution Steps

1. Проверить release checklist.
2. Собрать release APK.
3. Убедиться, что signing key не попал в repo.
4. Подготовить changelog.
5. Подготовить known issues.
6. Проверить debug/release logging behavior.
7. Проверить diagnostic export в debug.
8. Создать rollback plan: предыдущий APK, git tag, migration caveats.
9. Сформировать final phase report.
10. Передать Kenny итоговый пакет.

## Definition of Done

- APK artifact создан.
- Release notes готовы.
- Known issues перечислены.
- Rollback plan готов.
- Логи privacy-safe.
- Kenny получает clear install/test instructions.

## Quality Checklist

- Release APK не требует debug secrets.
- Нет реальных токенов в artifact/logs.
- Version name/code обновлены.
- Changelog соответствует изменениям.
- Rollback возможен без потери критичных данных.

## Wake Next

- Если release принят: закрыть цикл и открыть planning для следующей фазы.
- Если release отклонен: вернуть в Фазу 7 или конкретному feature agent.

## Artifacts

- APK artifact.
- Release notes.
- Known issues.
- Rollback checklist.
- Final phase report.
