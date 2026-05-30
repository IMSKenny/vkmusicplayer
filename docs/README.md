# Документация VK Music Player

Эта директория содержит рабочие инструкции для фаз разработки, шаблоны отчетов и документы управления рисками.

## Карта документов

- `roadmap/moscow.md` — приоритеты фич и фаз.
- `risks/blind-spots-and-risks.md` — слепые зоны, риски и интеграция mitigations в фазы.
- `project-tree.md` — целевая структура workspace и будущего Android-проекта.
- `technical-debt.md` — реестр технического долга.
- `templates/ADR.md` — шаблон архитектурного решения.
- `templates/HANDOFF.md` — шаблон передачи контекста между агентами.
- `templates/PHASE_REPORT.md` — шаблон отчета о закрытии фазы.
- `phase-0-viability/` — проверка VK API, OAuth, legal feasibility.
- `phase-1-architecture/` — архитектура lean MVP.
- `phase-2-infrastructure/` — Gradle, CI, build foundation.
- `phase-3-auth-data/` — auth и data слой.
- `phase-4-playback/` — Media3 playback.
- `phase-5-library-ui/` — Compose UI.
- `phase-6-cache-offline/` — кэш и offline playback.
- `phase-7-quality-security/` — тестирование, security, performance.
- `phase-8-release-observability/` — release, observability, rollback.

## Порядок работы

1. Идти строго по фазам.
2. Перед фазой читать ее `INSTRUCTIONS.md`.
3. После фазы заполнять `templates/PHASE_REPORT.md`.
4. Архитектурные решения фиксировать через `templates/ADR.md`.
5. Передавать контекст следующему агенту через `templates/HANDOFF.md`.

## Phase gate policy

Фаза считается закрытой только если:

- выполнен DoD;
- заполнены обязательные артефакты;
- QA Lead не блокирует приемку;
- Security Auditor не блокирует по privacy/security/legal причинам;
- Project Manager зафиксировал следующий шаг.
