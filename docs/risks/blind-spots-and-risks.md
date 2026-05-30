# Слепые зоны и риски

## 1. VK API и legal feasibility

Риск: VK Audio API может быть недоступен, ограничен, изменен или юридически неприемлем для стороннего клиента.

Mitigation:
- Фаза 0 обязательна.
- Реализацию MVP не начинать без Go/No-Go.
- Не использовать формулировку «обход бана» в рабочих документах; использовать `API Safety Layer`.
- Не публиковать APK публично без отдельного legal decision.

Интеграция:
- `phase-0-viability` владеет проверками API.
- `Security & Compliance Auditor` имеет право блокировки.

## 2. Observability

Риск: без диагностики невозможно понять, почему ломается playback, URL refresh, auth или HLS.

Mitigation:
- В MVP заложить локальное структурированное логирование.
- В debug-сборке добавить export логов.
- В release-сборке не писать sensitive data.
- Crashlytics оставить для private beta или Фазы 2.

Интеграция:
- Схема логов проектируется в `phase-2-infrastructure`.
- Реализация playback/auth событий в `phase-3-auth-data` и `phase-4-playback`.
- Проверка privacy логов в `phase-7-quality-security`.

## 3. Rollback и Disaster Recovery

Риск: без rollback невозможно безопасно откатить сломанный APK или миграцию Room.

Mitigation:
- Каждый release artifact связывать с git tag.
- Для Room миграций писать migration tests.
- Хранить release notes и known issues.
- Signing key хранить вне repo и резервировать отдельно от workspace.

Интеграция:
- `phase-2-infrastructure` определяет build/release layout.
- `phase-7-quality-security` проверяет миграции.
- `phase-8-release-observability` выпускает rollback checklist.

## 4. Безопасность

Риск: утечка VK token, signed audio URL, user data или release key.

Mitigation:
- Secret files только локально.
- `.example` файлы без реальных значений.
- Redaction для logs и handoff.
- `FLAG_SECURE` на auth screen.
- OWASP MASVS checklist перед release candidate.

Интеграция:
- `AGENTS.md` фиксирует правила.
- `phase-3-auth-data` реализует token storage.
- `phase-7-quality-security` проводит audit.

## 5. DDoS, bots и abuse protection

Риск: запрос звучит как backend/product concern, но текущий scope — личный APK без собственного backend.

Mitigation:
- Не проектировать backend-защиту в MVP.
- Вместо этого реализовать client-side throttling, backoff, jitter и request priority.
- Любой backend требует отдельного ADR и нового threat model.

Интеграция:
- `phase-3-auth-data` реализует API safety.
- `phase-0-viability` измеряет лимиты VK.

## 6. FinOps

Риск: подключение облаков, CI minutes, Crashlytics или платных сервисов может незаметно создать расходы.

Mitigation:
- По умолчанию инфраструктурные расходы равны нулю.
- CI и внешние сервисы подключать только через ADR.
- Для личного APK использовать локальные сборки и локальные логи.

Интеграция:
- `Project Manager Agent` проверяет cost impact в ADR.
- `phase-2-infrastructure` избегает облачных зависимостей по умолчанию.

## 7. Product Analytics

Риск: внешняя аналитика может нарушить privacy expectations личного APK.

Mitigation:
- В MVP только локальные diagnostic events.
- Любая внешняя аналитика должна быть opt-in.
- A/B tests не входят в MVP.

Интеграция:
- `phase-8-release-observability` описывает diagnostic bundle.
- Фаза 2 может добавить privacy-safe analytics через ADR.

## 8. Технический долг

Риск: MVP быстро обрастет временными решениями вокруг VK API, playback и cache.

Mitigation:
- Все временные решения помечать в phase reports.
- Для крупных компромиссов создавать ADR.
- Каждая фаза имеет debt review.
- Refactor budget планировать после lean MVP и после Фазы 1.5.

Интеграция:
- `Lead Architect Agent` владеет debt review.
- `Project Manager Agent` переносит debt items в roadmap.

## 9. API versioning и контракты

Риск: собственного backend нет, но VK-like responses должны быть стабильны для тестов.

Mitigation:
- OpenAPI не нужен для MVP без backend.
- Хранить mock contracts и fixtures без реальных данных.
- Для VK error mapping вести contract tests.

Интеграция:
- `phase-3-auth-data` создает MockWebServer contracts.
- `phase-7-quality-security` проверяет contract tests.
