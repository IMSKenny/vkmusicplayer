# Фаза 2 — Инфраструктура и Build Foundation

## Goal

Подготовить Android workspace для разработки: Gradle foundation, базовая структура app, build variants, mock/test foundation, secret hygiene и минимальный CI/local check workflow.

## Agents

- `Gradle Agent` — Android Gradle structure.
- `CI Agent` — локальные/CI проверки.
- `Build Repro Agent` — воспроизводимость сборки.
- `Security Auditor` — secret hygiene.

## Local Skills

- Android Gradle Plugin.
- Kotlin Gradle Plugin.
- Gradle Version Catalog.
- `.gitignore`, `local.properties.example`.
- GitHub Actions или локальный check script, если CI не подключается.

## Dependencies

- Фаза 1 закрыта.
- ADR по MVP boundaries.
- Решение по target SDK и min SDK.

## Execution Steps

1. Создать Android project skeleton.
2. Настроить Kotlin, Compose, Material 3, Media3, Room, Hilt, Retrofit dependencies.
3. Настроить debug/release build variants.
4. Создать `local.properties.example` без секретов.
5. Обновить `.gitignore`: local properties, keystore, build outputs, IDE caches.
6. Добавить foundation для unit и androidTest.
7. Добавить MockWebServer dependency для contract tests.
8. Добавить базовую log redaction policy в документацию или кодовый интерфейс.
9. Проверить, что проект собирается в debug без реальных VK secrets.
10. Передать Фазе 3 готовый foundation.

## Definition of Done

- Debug build запускается без реальных VK secrets.
- Release secrets не находятся в repo.
- Есть базовая структура `app/src/main`, `app/src/test`, `app/src/androidTest`.
- Есть test dependencies.
- Есть команда локальной проверки.
- CI или локальный check workflow описан.

## Quality Checklist

- `.gitignore` покрывает keystore и secret files.
- `local.properties.example` содержит только placeholders.
- Build не требует реального VK API.
- Dependencies соответствуют ADR.
- Нет лишнего cloud/backend setup.

## Wake Next

- Разбудить `Auth Agent`, `VK API Agent`, `Room Schema Agent`, `Mock API Agent`.

## Artifacts

- Android/Gradle skeleton.
- Secret hygiene checklist.
- Phase report.
