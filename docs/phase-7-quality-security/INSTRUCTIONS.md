# Фаза 7 — Quality, Security и Performance

## Goal

Проверить приложение перед release candidate: тесты, security/privacy review, performance, accessibility, regression и технический долг.

## Agents

- `QA Automation Agent` — automated tests and reports.
- `Security Auditor` — OWASP MASVS, secrets, logs.
- `Performance Agent` — startup, memory, scrolling, playback stability.
- `Accessibility Agent` — basic A11y.
- `Lead Architect Agent` — debt review.

## Local Skills

- JUnit.
- Turbine.
- MockWebServer.
- Compose UI tests.
- Room migration tests.
- Android profiler/manual performance checks.
- OWASP MASVS checklist.

## Dependencies

- Фазы 3-5 закрыты для lean MVP.
- Фаза 6 закрыта, если cache включен в release candidate.
- Все ADR доступны.

## Execution Steps

1. Запустить unit tests.
2. Запустить contract tests против mock API.
3. Запустить Compose UI smoke tests.
4. Проверить manual playback matrix.
5. Проверить offline matrix, если cache включен.
6. Выполнить secret scan вручную по workspace.
7. Проверить redaction логов.
8. Проверить debug/release различия.
9. Выполнить OWASP MASVS light checklist.
10. Проверить startup, memory, list scrolling.
11. Составить defect list и technical debt list.
12. Заблокировать release, если есть critical/high security или crash bugs.

## Definition of Done

- Unit/contract/UI smoke tests пройдены или documented exceptions приняты Kenny.
- Security Auditor подтвердил отсутствие секретов в repo/logs.
- Нет critical playback crash.
- Нет known issue, который ломает auth или первый старт трека.
- Performance не хуже MVP thresholds.
- Technical debt зафиксирован.

## Quality Checklist

- Token redaction работает.
- Signed URL redaction работает.
- Release build не содержит debug export by default.
- EULA показывается до auth.
- User data не уходит во внешние сервисы.
- Cache files остаются внутренними.

## Wake Next

- При успешной приемке разбудить `Release Agent` и `Observability Agent`.
- При блокерах вернуть фазу владельцу соответствующего компонента.

## Artifacts

- Test report.
- Security review.
- Performance notes.
- Technical debt list.
- Phase report.
