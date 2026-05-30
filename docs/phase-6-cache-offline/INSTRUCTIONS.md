# Фаза 6 — Cache и Offline Playback

## Goal

Реализовать Фазу 1.5: локальное кэширование треков, вкладку «Кэш», offline playback, управление размером и безопасную запись файлов.

## Agents

- `Cache Agent` — cache repository и Room metadata.
- `WorkManager Agent` — download scheduling.
- `Storage Safety Agent` — filesDir, atomic writes, cleanup.
- `Playback Integration Agent` — cache-first playback.
- `QA Lead Agent` — offline acceptance.

## Local Skills

- Room.
- WorkManager.
- Android internal storage `filesDir`.
- Atomic file writes.
- Network constraints and retry policy.

## Dependencies

- Lean MVP работает стабильно.
- Фаза 4 player поддерживает local file playback.
- Фаза 3 data layer имеет typed errors.

## Execution Steps

1. Создать cache metadata schema.
2. Хранить аудио в `filesDir`, не `cacheDir`.
3. Реализовать atomic write: `.tmp` file -> rename.
4. Реализовать download worker с max 2 parallel jobs.
5. Поддержать retry до 3 раз с exponential backoff.
6. Реализовать cache-first playback.
7. Реализовать вкладку «Кэш».
8. Реализовать удаление одного трека и очистку всего кэша.
9. Реализовать storage limit и LRU cleanup.
10. Реализовать orphan cleanup.
11. Добавить offline tests и manual airplane mode QA.

## Definition of Done

- Трек можно сохранить в кэш.
- Кэшированный трек воспроизводится без сети.
- Неполная загрузка не появляется как валидный track.
- При нехватке места пользователь получает понятную ошибку.
- LRU cleanup работает.
- Кэш не экспортирует медиафайлы наружу.

## Quality Checklist

- Используется `filesDir`, не `cacheDir`.
- Нет записи в MediaStore.
- Нет внешних storage permissions без ADR.
- `.tmp` файлы чистятся.
- Cache metadata и файлы синхронизированы.
- Signed URL не сохраняется как постоянный secret.

## Wake Next

- Разбудить `QA Automation Agent`, `Security Auditor`, `Performance Agent`.

## Artifacts

- Cache implementation.
- Offline QA report.
- Room migration tests.
- Phase report.
