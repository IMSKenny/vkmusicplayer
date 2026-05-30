# Фаза 5 — Library UI и Player UI

## Goal

Реализовать пользовательский интерфейс lean MVP: EULA, auth states, «Моя музыка», мини-плеер, полноэкранный плеер, error/loading states.

## Agents

- `Compose UI Agent` — экраны и навигация.
- `Design System Agent` — Material 3 theme, typography, spacing.
- `Accessibility Agent` — content descriptions, touch targets.
- `QA Lead Agent` — UI acceptance.

## Local Skills

- Jetpack Compose.
- Material 3.
- Paging 3 Compose.
- Coil.
- Compose UI tests.

## Dependencies

- Фаза 4 закрыта или имеет стабильный player API.
- Auth/data/playback states доступны как Flow/StateFlow.
- MoSCoW подтверждает lean MVP scope.

## Execution Steps

1. Создать Material 3 theme и базовую навигацию.
2. Реализовать EULA screen до авторизации.
3. Реализовать auth states: logged out, loading, authorized, re-auth required.
4. Реализовать экран «Моя музыка» с paging list.
5. Реализовать loading, empty, offline, error states.
6. Реализовать мини-плеер.
7. Реализовать полноэкранный плеер.
8. Подключить player controls: play/pause/next/previous/seek.
9. Добавить content descriptions для ключевых controls.
10. Написать UI smoke tests.

## Definition of Done

- Пользователь может принять EULA и пройти auth flow.
- Пользователь видит библиотеку и запускает трек.
- Мини-плеер отражает текущий track state.
- Полноэкранный плеер управляет playback.
- Re-auth/error/loading states понятны.
- UI не содержит вкладку «Альбомы» как активную MVP-фичу.

## Quality Checklist

- Нет маркетингового landing page вместо приложения.
- Текст не перекрывает controls.
- Touch targets достаточны.
- Loading/error states не пустые.
- UI не обещает cache/offline до Фазы 6.

## Wake Next

- Если lean MVP закрыт: разбудить `QA Automation Agent`.
- Если Kenny подтвердил Фазу 1.5: разбудить `Cache Agent`.

## Artifacts

- Compose UI implementation.
- UI smoke tests.
- Accessibility checklist.
- Phase report.
