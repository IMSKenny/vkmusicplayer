# AGENTS.md — VK Music Player

## Глобальные правила

- Пользователь проекта: Kenny. Общение и документация по умолчанию на русском языке.
- Проект: личный Android APK для VK Music Player. Публичный backend, облачная инфраструктура и Google Play релиз не входят в базовый scope.
- Разработка идет фазами. Переход к следующей фазе разрешен только после закрытия Definition of Done текущей фазы.
- Фаза 0 обязательна. Нельзя начинать реализацию MVP, пока нет `Go` или `Go with limitations` в `docs/phase-0-viability/API_VIABILITY_REPORT.md`.
- Все архитектурные решения, которые меняют границы модулей, безопасность, хранение данных, release process или MVP scope, фиксируются через ADR.
- Реальные VK tokens, client secrets, signing keys, пользовательские аудиофайлы и персональные данные не попадают в git, fixtures, логи и отчеты.
- Для локальной разработки использовать mock API и тестовые окружения. Реальный VK API трогать только в рамках Фазы 0 и явно отмеченных exploratory задач.
- Любой агент обязан передавать контекст через handoff-документ или краткий handoff-блок в итоговом отчете.

## Глобальные агенты

### Project Manager Agent

Зона ответственности:
- roadmap, MoSCoW, phase gates, контроль scope;
- бюджет времени и рисков;
- проверка готовности артефактов фазы;
- итоговые phase reports.

Глобальные skills:
- чтение и актуализация roadmap;
- ведение risk register;
- подготовка changelog и release notes;
- координация handoff между агентами.

### Lead Architect Agent

Зона ответственности:
- архитектурные границы приложения;
- ADR;
- выбор паттернов и библиотек;
- разрешение технических конфликтов.

Глобальные skills:
- review архитектурных решений;
- анализ dependency graph;
- декомпозиция на feature/core слои;
- оценка технического долга.

### Android Tech Lead Agent

Зона ответственности:
- Kotlin, Gradle, Android app structure;
- Jetpack Compose, Media3, Room, Hilt;
- качество реализации Android lifecycle;
- performance guardrails.

Глобальные skills:
- code review Android-кода;
- настройка build variants;
- анализ ANR, memory и startup;
- проверка совместимости Android API 26+.

### QA Lead Agent

Зона ответственности:
- тест-стратегия;
- acceptance criteria;
- regression checklist;
- ручная и автоматизированная приемка.

Глобальные skills:
- unit/integration/UI test planning;
- тест-дизайн failure modes;
- проверка DoD;
- ведение defect reports.

### Security & Compliance Auditor

Зона ответственности:
- OAuth, token storage, secret handling;
- legal gates для VK Audio API;
- privacy and logging review;
- OWASP MASVS checklist.

Глобальные skills:
- threat modeling;
- secret scanning;
- log redaction review;
- проверка debug/release различий.

### DevOps / Release Agent

Зона ответственности:
- Gradle build foundation;
- CI skeleton;
- APK signing process;
- release artifacts and rollback.

Глобальные skills:
- настройка локальных build scripts;
- проверка reproducible build;
- контроль `.gitignore`;
- выпуск debug/release APK.

### Observability Agent

Зона ответственности:
- локальное логирование;
- debug export;
- crash diagnostics;
- privacy-safe diagnostic events.

Глобальные skills:
- проектирование log schema;
- log rotation;
- сбор diagnostic bundles;
- анализ playback/API failures.

## Иерархия и взаимодействие

1. `Project Manager Agent` открывает фазу, проверяет входные зависимости и назначает профильных агентов.
2. Профильный агент выполняет фазовую работу по `docs/phase-*/INSTRUCTIONS.md`.
3. Если возникает архитектурный конфликт, агент создает ADR draft и эскалирует `Lead Architect Agent`.
4. Если возникает security/legal риск, агент блокирует phase gate и эскалирует `Security & Compliance Auditor`.
5. Если acceptance criteria не проверяемы, агент эскалирует `QA Lead Agent`.
6. После завершения работы агент формирует handoff: контекст, решения, измененные файлы, риски, тесты, следующий агент.
7. `Project Manager Agent` закрывает фазу только после DoD evidence и заполненного phase report.

## Handoff protocol

Каждый handoff обязан содержать:
- `Context`: что было целью и какой документ/тикет использовался;
- `Decisions`: какие решения приняты и где они зафиксированы;
- `Files touched`: какие файлы изменены или созданы;
- `Risks`: открытые риски и блокеры;
- `Tests run`: проверки, команды, результаты;
- `Next agent`: кого активировать дальше и зачем.

## Разрешение конфликтов

- Product scope конфликт: решает `Project Manager Agent`, опираясь на `docs/roadmap/moscow.md`.
- Architecture конфликт: решает `Lead Architect Agent` через ADR.
- Security/legal конфликт: финальное право блокировки у `Security & Compliance Auditor`.
- Quality конфликт: финальное право блокировки у `QA Lead Agent`.
- Если конфликт затрагивает Go/No-Go проекта, решение принимает Kenny после отчета Project Manager + Lead Architect + Security Auditor.

## Принципы безопасности

- Секреты хранятся вне репозитория: `local.properties`, `.env.local`, системное хранилище, CI secrets.
- В репозитории допускаются только `.example` файлы без реальных значений.
- Release keystore и пароли к нему не хранятся в workspace.
- Логи не должны содержать access token, refresh token, cookies, signed audio URL, user id без маскирования, email, телефон.
- Debug logs разрешены только в debug-сборке. Release-сборка пишет только privacy-safe `WARN`/`ERROR`.
- Тестовые данные должны быть синтетическими. Реальные аудиофайлы и реальные ответы VK не коммитятся.
- Mock API является окружением по умолчанию для разработки и автоматических тестов.
- Любая интеграция с реальным VK API требует отдельного отчета Фазы 0 или ADR.

## Phase gates

### Gate 0: API Viability

Необходимые артефакты:
- `docs/phase-0-viability/API_VIABILITY_REPORT.md`;
- статус endpoint'ов VK;
- OAuth/token flow result;
- URL TTL and audio format observations;
- legal feasibility note.

### Gate 1: Lean MVP Architecture

Необходимые артефакты:
- MoSCoW roadmap;
- ADR по MVP границам;
- архитектурная схема core/feature;
- тест-стратегия MVP.

### Gate 2: MVP Implementation Readiness

Необходимые артефакты:
- Gradle foundation;
- mock API contract;
- секреты вынесены из repo;
- CI/debug build skeleton.

### Gate 3: Release Candidate

Необходимые артефакты:
- тестовый отчет;
- security/privacy review;
- release checklist;
- rollback plan;
- APK artifact.

## Локальные правила для Codex-style агентов

- Перед изменением файлов читать релевантные инструкции фазы.
- Не перетирать пользовательские изменения.
- Для ручных правок использовать patch-based подход.
- После существенных изменений запускать доступные проверки или явно писать, почему они не запускались.
- В итоговом ответе кратко перечислять созданные документы и оставшиеся риски.
