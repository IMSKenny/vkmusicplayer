# Фаза 4 — Playback и Background Audio

## Goal

Реализовать стабильное воспроизведение: Media3/ExoPlayer, MediaSessionService, notification controls, Audio Focus, refresh expired URL и graceful failure modes.

## Agents

- `Media3 Agent` — ExoPlayer и MediaSessionService.
- `AudioFocus Agent` — interruptions, calls, headphones, Bluetooth.
- `Queue State Agent` — очередь, current track, position.
- `Observability Agent` — playback diagnostics.
- `QA Lead Agent` — manual playback matrix.

## Local Skills

- AndroidX Media3.
- MediaSessionService.
- Foreground service notification.
- AudioFocusRequest.
- Android lifecycle testing.

## Dependencies

- Фаза 3 закрыта.
- Доступен `StreamResolver` или equivalent API.
- Доступно локальное хранилище playback state.

## Execution Steps

1. Создать player controller поверх Media3.
2. Реализовать player state machine: idle, loading, buffering, playing, paused, error.
3. Подключить stream resolving через data layer.
4. Реализовать refresh expired URL через `audio.getById`, если возможно.
5. Реализовать graceful skip для unavailable/DRM/HLS errors.
6. Настроить MediaSessionService.
7. Настроить foreground notification controls.
8. Реализовать Audio Focus handling.
9. Сохранять current track и position.
10. Добавить diagnostic events без sensitive data.
11. Провести manual QA на foreground/background/lock screen/headphones.

## Definition of Done

- Трек стартует из библиотеки.
- Playback продолжается в фоне.
- Notification controls работают.
- Audio Focus корректно ставит паузу/возобновляет.
- Expired URL refresh не крашит приложение.
- DRM/unavailable track приводит к user-visible error или skip.
- Current track/position сохраняются.

## Quality Checklist

- Foreground service не держит CPU без необходимости.
- Нет network retry loop во время playback.
- Нет crash при потере сети.
- Нет signed URL в diagnostic logs.
- Поведение при user swipe from recents описано и проверено.

## Wake Next

- Разбудить `Compose UI Agent` и `Design System Agent` для Фазы 5.

## Artifacts

- Playback implementation.
- Manual QA playback matrix.
- Unit tests для player state machine.
- Phase report.
