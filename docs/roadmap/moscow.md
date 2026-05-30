# MoSCoW Roadmap

## Контекст

Проект ориентирован на личный Android APK. MVP должен проверить ядро: авторизация, получение библиотеки, стабильное воспроизведение и фоновый режим. Кэш и офлайн важны, но вынесены в отдельную фазу после доказательства жизнеспособности VK API.

## Must Have — Фаза 0

- Проверить доступность `audio.get`.
- Проверить получение playable audio URL.
- Проверить OAuth/VK ID flow и срок жизни токена.
- Проверить lifetime signed audio URL.
- Проверить форматы аудио: MP3, AAC, HLS/M3U8.
- Проверить реакции VK на rate limit, captcha, token expiry.
- Зафиксировать legal feasibility для личного APK.
- Принять Go/No-Go решение.

## Must Have — Lean MVP

- Android-приложение на Kotlin.
- Jetpack Compose + Material 3.
- EULA/legal disclaimer до авторизации.
- VK OAuth/VK ID авторизация.
- Безопасное хранение access token.
- Экран «Моя музыка».
- Загрузка первой страницы библиотеки через `audio.get`.
- Пагинация списка.
- Воспроизведение трека.
- Мини-плеер.
- Полноэкранный плеер.
- Фоновое воспроизведение через Media3 + MediaSessionService.
- Медиа-уведомление с управлением.
- Audio Focus handling.
- Обработка expired stream URL через `audio.getById`, если endpoint доступен.
- Graceful handling ошибок VK API, сети, HLS/DRM.
- Сохранение текущего трека и позиции в DataStore или Room.
- Локальное диагностическое логирование без sensitive data.
- Debug export логов.
- Mock API для разработки и тестов.

## Should Have — Фаза 1.5

- Кэширование отдельных треков.
- Вкладка «Кэш».
- Offline playback из `filesDir`.
- WorkManager downloads.
- Atomic write через `.tmp` и rename.
- Ограничение размера кэша.
- LRU cleanup.
- Local cache search.
- Battery Optimization prompt.
- Базовый A11y checklist.

## Could Have — Фаза 2

- Вкладка «Альбомы».
- Глобальный поиск.
- Рекомендации.
- Drag-and-drop очереди.
- Полная персистентность очереди после reboot.
- Resumable downloads через Range headers.
- Crashlytics для приватной beta.
- Feature flags.
- SQLCipher при доказанной необходимости.
- Certificate pinning при публичном/полупубличном распространении.

## Won't Have в MVP

- Публикация в Google Play.
- Собственный backend.
- Экспорт аудиофайлов наружу.
- Обход DRM.
- Silent re-auth без официальной поддержки VK.
- Полная Clean Architecture/multi-module структура.
- Глобальный поиск.
- Альбомы.
- Рекомендации.
- A/B tests и внешняя продуктовая аналитика.

## Phase roadmap

| Фаза | Название | Результат |
|---|---|---|
| 0 | Viability | Go/No-Go по VK API и legal feasibility |
| 1 | Architecture | ADR и lean MVP architecture |
| 2 | Infrastructure | Android/Gradle/CI foundation |
| 3 | Auth/Data | AuthManager, VK client, storage contracts |
| 4 | Playback | Media3 playback и background service |
| 5 | Library UI | Compose screens и player UI |
| 6 | Cache/Offline | Кэш и offline playback |
| 7 | Quality/Security | Тесты, hardening, performance |
| 8 | Release/Observability | APK, release checklist, rollback |
