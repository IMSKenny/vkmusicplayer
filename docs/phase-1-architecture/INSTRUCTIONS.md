# Фаза 1 — Архитектура Lean MVP

## Goal

Сжать исходное ТЗ до реализуемого lean MVP, зафиксировать архитектурные решения и убрать противоречия до начала кода.

## Agents

- `Lead Architect Agent` — владелец архитектурного решения.
- `MoSCoW Planner` — приводит scope к `Must/Should/Could/Won't`.
- `ADR Scribe` — фиксирует решения.
- `QA Lead Agent` — проверяет acceptance criteria.
- `Security & Compliance Auditor` — проверяет privacy/security/legal ограничения.

## Local Skills

- Android architecture review.
- ADR writing.
- Threat modeling light.
- Test strategy design.

## Dependencies

- Закрытая Фаза 0 с `Go` или `Go with limitations`.
- `docs/roadmap/moscow.md`.
- `docs/risks/blind-spots-and-risks.md`.

## Execution Steps

1. Прочитать Phase 0 report и ограничения.
2. Обновить `docs/roadmap/moscow.md`, если Phase 0 изменила feasibility.
3. Зафиксировать lean MVP: auth, library, playback, background, logs.
4. Оставить cache/offline в Фазе 1.5, если нет отдельного решения Kenny.
5. Создать ADR по MVP boundaries.
6. Создать ADR по storage strategy для playback state: DataStore или Room, не `SavedStateHandle`.
7. Создать ADR по API Safety Layer: throttling, backoff, priority.
8. Определить core/feature package boundaries.
9. Определить acceptance criteria для MVP.
10. Передать архитектурный пакет в Фазу 2.

## Definition of Done

- Lean MVP scope не противоречит MoSCoW.
- Кэш явно вынесен в отдельную фазу или обоснован как Must через ADR.
- Все high-impact решения имеют ADR.
- QA acceptance criteria измеримы.
- Security Auditor подтвердил, что архитектура не хранит секреты в repo.

## Quality Checklist

- Нет скрытого backend/cloud scope.
- Нет silent re-auth без официальной поддержки VK.
- Нет обхода DRM.
- Playback state persistence не завязана на `SavedStateHandle`.
- Все future features помечены как Should/Could/Won't.

## Wake Next

- Разбудить `Gradle Agent` и `CI Agent` для Фазы 2.
- Передать список ADR и MVP acceptance criteria.

## Artifacts

- ADR по MVP boundaries.
- ADR по playback state persistence.
- ADR по API Safety Layer.
- Обновленный `docs/roadmap/moscow.md`, если нужно.
- Phase report.
