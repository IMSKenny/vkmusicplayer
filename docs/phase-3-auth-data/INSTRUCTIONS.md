# Фаза 3 — Auth и Data Layer

## Goal

Реализовать auth/data foundation для lean MVP: безопасный token lifecycle, VK API client, typed errors, mock contracts и локальное хранение минимального состояния.

## Agents

- `Auth Agent` — OAuth/VK ID, token lifecycle.
- `VK API Agent` — Retrofit/OkHttp клиент и error mapping.
- `Room Schema Agent` — локальные сущности для MVP.
- `Mock API Agent` — MockWebServer contracts.
- `Security Auditor` — токены, redaction, privacy.

## Local Skills

- Retrofit + OkHttp.
- EncryptedSharedPreferences или approved encrypted storage.
- DataStore или Room для playback state.
- MockWebServer.
- Kotlin coroutines, Flow, Result/typed errors.

## Dependencies

- Фаза 2 закрыта.
- Phase 0 evidence по OAuth и endpoint'ам.
- ADR по API Safety Layer.
- ADR по playback state persistence.

## Execution Steps

1. Реализовать `AuthManager` state machine: `Authorized`, `NearExpiry`, `Expired`, `ReAuthRequired`.
2. Хранить token и expiry в encrypted storage.
3. Исключить token из логов и exception messages.
4. Реализовать `VkAudioClient` для endpoints MVP.
5. Реализовать typed error mapping: token expired, rate limited, captcha, access denied, unavailable.
6. Реализовать API Safety Layer: backoff, jitter, retry policy, request priority hooks.
7. Создать mock responses для success и основных VK errors.
8. Реализовать локальное хранение current track/position.
9. Написать unit/contract tests.
10. Передать Фазе 4 API для stream resolving и auth state.

## Definition of Done

- Auth state machine покрыта unit tests.
- Token expiry и re-auth scenarios покрыты tests.
- VK error mapping покрыт tests.
- Mock API работает без реального VK.
- Логи не содержат секреты.
- Playback state persistence готова для player layer.

## Quality Checklist

- Нет refresh token assumptions без evidence.
- Нет signed audio URL в логах.
- Retry policy не создает aggressive polling.
- Captcha/access denied не приводят к crash.
- Реальные API responses не закоммичены без redaction.

## Wake Next

- Разбудить `Media3 Agent` и `AudioFocus Agent` для Фазы 4.

## Artifacts

- Auth/data implementation.
- Mock contracts.
- Unit/contract test report.
- Phase report.
