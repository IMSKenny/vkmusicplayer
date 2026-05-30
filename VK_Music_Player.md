# VK Music Player — Техническое задание

**Платформа:** Android APK  
**Версия документа:** 1.6  
**Дата:** май 2026

---

> ⚠️ **Главный риск:** приложение зависит от VK Audio API, который не предназначен для сторонних клиентов и может быть ограничен в любой момент. Разработка идёт в три фазы: **Фаза 0** (проверка API) → **Фаза 1** (MVP) → **Фаза 2** (полная архитектура). К следующей фазе переходим только при успехе предыдущей.

---

## 1. Общее описание

Обёртка над VK API с фокусом на музыке: стриминг, фоновое воспроизведение, кэширование для офлайн-доступа, управление личной библиотекой.

---

## 2. Фаза 0 — Проверка жизнеспособности API (1–2 нед.)

**Обязательно до написания кода.** Цель: убедиться, что API вообще стабильно работает для наших сценариев.

| Проверка | Результат |
|---|---|
| Методы `audio.*` доступны для типа приложения | Да / Нет |
| Audio URL обновляются без блокировок | Да / Нет |
| Массовое воспроизведение 50+ треков без captcha/бана | Да / Нет |
| Rate limit не мешает нормальному использованию | Да / Нет |
| Долгосрочная стабильность (2–4 недели наблюдения) | Да / Нет |
| `audio.search` и `getRecommendations` доступны | Да / Нет |

**Если 2+ пункта «Нет» — пересмотреть feasibility проекта.**

По итогам Фазы 0 определить: какие методы реально работают, какой формат отдаёт аудио (MP3 / AAC / HLS), каков реальный lifetime signed URL.

---

## 3. Фаза 1 — MVP

### Что входит

- Авторизация VK OAuth (short-lived token + graceful re-auth)
- Список треков «Моя музыка»
- Воспроизведение: стриминг + фоновый режим
- Мини-плеер
- Базовая персистентность очереди (SavedStateHandle)
- Простое кэширование треков
- Офлайн-воспроизведение (вкладка «Кэш»)
- Material 3 Design System (тема, типографика)
- Базовый A11y (contentDescription на ключевых элементах плеера)
- Запрос отключения Battery Optimization при первом запуске
- Legal disclaimer / EULA при первом запуске

### Что НЕ входит в MVP

- Вкладка «Альбомы»
- Рекомендации / «Предложенное»
- Глобальный поиск
- Полная модульность и Clean Architecture
- MVI / UDF (достаточно MVVM)
- Feature flags
- Checksum validation кэша
- Полная персистентность очереди (восстановление после ребута — Фаза 2, базовая через SavedStateHandle — MVP)
- Сложный sync layer
- Structured logging / telemetry
- Root detection, anti-debug, SQLCipher, certificate pinning

> MVP — это проверка: «можем ли мы стабильно играть музыку лучше официального клиента?». Архитектуру полируем только после ответа «да».

---

## 4. Технический стек

### MVP (Фаза 1)

| Параметр | Значение |
|---|---|
| Платформа | Android 8.0+ (API 26), target API 34 |
| Язык | Kotlin |
| UI | Jetpack Compose + **Material 3** |
| Design System | Material 3 Theme, типографическая шкала M3, spacing scale |
| Архитектура | Feature-based + MVVM (без full Clean Architecture) |
| State | StateFlow + immutable UI state |
| Воспроизведение | ExoPlayer (Media3) + MediaSessionService |
| Локальная БД | Room Database |
| Сеть | Retrofit 2 + OkHttp |
| DI | Hilt |
| Фоновые задачи | WorkManager |
| Изображения | Coil |
| Хранение токена | EncryptedSharedPreferences (AES-256) |
| Пагинация | Paging 3 |
| Mock API | WireMock или MockWebServer — для разработки без лимитов VK |

### Добавляется в Фазе 2

| Компонент | Описание |
|---|---|
| Архитектура | UDF/MVI для player module, full multi-module |
| Обфускация | R8 / ProGuard |
| Аналитика | Firebase Crashlytics |
| Шифрование БД | SQLCipher — только при наличии реальной необходимости |

### Структура проекта (MVP)

```
app/
├── feature_player/    — ExoPlayer, MediaSession, PlayerViewModel
├── feature_library/   — «Моя музыка», Paging, поиск
├── feature_cache/     — вкладка «Кэш», WorkManager
├── core_network/      — Retrofit, OkHttp, VK API
└── core_db/           — Room, CachedTrack
```

Полная модульность (auth, feature-search, feature-albums и т.д.) — Фаза 2.

---

## 5. Ограничения VK Audio API и риски

### Технические ограничения

- Audio URL — подписанные ссылки с коротким временем жизни (точный TTL выяснить в Фазе 0)
- VK может отдавать AAC, HLS/M3U8 вместо MP3
- Методы рекомендаций и поиска могут быть ограничены
- DRM и зашифрованные HLS-манифесты — возможный сценарий

### Anti-ban стратегия (API Safety Layer)

VK банит не только за превышение RPS. Нужна осторожная стратегия запросов:

- Рандомизированные задержки между запросами (jitter)
- Адаптивный throttling: снижать частоту при ошибках 429/flood
- Request priority queue (см. раздел 14)
- Не использовать агрессивную пагинацию в фоне
- Background refresh — только при активном foreground или зарядке
- Минимизировать количество запросов во время воспроизведения: обновлять URL только при необходимости

### Fallback-поведение

| Ситуация | Поведение |
|---|---|
| Трек недоступен / заблокирован | Плейсхолдер, пропуск в очереди |
| Audio URL истёк | Авто-обновление через `audio.getById` |
| API вернул ошибку доступа | Сообщение пользователю, не крашиться |
| Captcha | WebView с капчей |
| Rate limit / flood | Exponential backoff: 1с → 2с → 4с → 8с, max 3 попытки |
| VK API недоступен полностью | Офлайн-режим, воспроизведение из кэша |

### Правовые риски

- Юридическая консультация до публичного релиза
- Не публиковать в Google Play без разрешения VK
- Распространять только как APK для личного использования
- Определить политику: cache TTL, запрет экспорта медиафайлов

---

## 6. Авторизация

- **OAuth 2.0, Authorization Code Flow + PKCE** (Implicit Flow — deprecated, не использовать)
- Scope: `audio` (**без `offline`** — этот scope официально deprecated с 2018 года и не выдаёт refresh token)
- Токен: `EncryptedSharedPreferences` (AES-256)
- `FLAG_SECURE` на экране авторизации

### Актуальный flow токенов VK

VK выдаёт **short-lived access token** (~24 часа) без официального refresh token для обычных пользователей. Это означает:

- Повторная авторизация через VK ID SDK или WebView OAuth при истечении токена
- Тихий re-auth невозможен — потребуется явное взаимодействие пользователя
- Хранить `expires_in` рядом с токеном и заранее (за 30 мин) предупреждать пользователя

> Уточнить актуальный механизм в Фазе 0: проверить, выдаёт ли VK ID SDK refresh token или только short-lived access token.

### TokenManager — State Machine

Критичный компонент. Управляет жизненным циклом токена:

```
Valid → NearExpiry → ReAuthRequired → [show re-auth screen]
      ↘ Expired    → [redirect to login]
      ↘ Revoked    → [redirect to login]
      ↘ CaptchaRequired → [show captcha WebView]
```

Обязательно обрабатывать:
- `401` во время воспроизведения → показать non-blocking баннер «Требуется повторный вход», не прерывать текущий трек
- Гонки при параллельных запросах в состоянии `ReAuthRequired` (очередь ждёт, не дублировать вызовы)
- Отзыв токена с другого устройства
- Captcha в момент запроса

---

## 7. Навигация

### Шапка (TopBar)

- 🔍 Поиск (Фаза 2) — на MVP просто иконка-заглушка
- Аватар / имя пользователя

### Вкладки

```
┌─────────────────────────────────────┐
│  🔍                        [аватар] │
├─────────────┬──────────┬────────────┤
│  Моя музыка │  Альбомы │    Кэш     │
├─────────────┴──────────┴────────────┤
│                                     │
│         контент вкладки             │
│                                     │
└─────────────────────────────────────┘
          [ мини-плеер ]
```

> «Альбомы» — Фаза 2. На MVP вкладка есть, но показывает заглушку «Скоро».

### Offline banner

При отсутствии сети — плашка «Нет подключения. Доступна только кэшированная музыка».

### Error UX

| Ситуация | Отображение |
|---|---|
| VK API недоступен | Экран ошибки + «Повторить» |
| Токен истёк | Редирект на авторизацию |
| Нестабильная сеть | Toast + graceful retry |
| Стрим прерван | Автопереподключение + индикатор буферизации |
| Пустой список | Заглушка с иллюстрацией |
| Первая загрузка | Skeleton loading |

---

## 8. Вкладка «Моя музыка»

### Содержимое

Список треков (`audio.get`) с пагинацией через Paging 3 (по 50 треков, prefetch при прокрутке).  
Каждый трек: обложка, название, исполнитель, длительность, кнопка **«⬇»**, **«•••»**.

### Стратегия синхронизации

| Триггер | Действие |
|---|---|
| Открытие приложения | Загрузить первую страницу, если кэш устарел (> 30 мин) |
| Pull-to-refresh | Принудительное обновление с первой страницы |
| Foreground после фона (> 10 мин) | Тихое обновление первой страницы |
| Background | Не синхронизировать (экономия заряда и лимита API) |

Source of truth: **remote** (при наличии сети), **local** (офлайн).

### Поиск

- Строка поиска под шапкой
- Фильтрация локально по загруженным данным
- Pull-to-refresh

### Секция «Предложенное» *(Фаза 2)*

- По исполнителю: `audio.getRecommendations`
- По стилю: `audio.search` + genre

### Действия над треком

Свайп-действия + контекстное меню **«•••»**:

- Воспроизвести
- Добавить в очередь
- Кэшировать (**«⬇»**)
- Удалить из моей музыки (`audio.delete`)
- Поделиться

---

## 9. Вкладка «Альбомы» *(Фаза 2)*

Сетка альбомов (`audio.getAlbums`). Экран альбома: обложка, треки, кнопки «Воспроизвести всё / Перемешать / Кэшировать альбом».

---

## 10. Вкладка «Кэш»

### Содержимое

Офлайн-треки из Room DB. Работает без сети полностью.

### Шапка

- Индикатор памяти: «Занято X МБ из Y ГБ»
- Кнопка «Очистить всё» с подтверждением

### Поиск и сортировка

Локальный поиск по названию и исполнителю. Сортировка: по дате / исполнителю / названию.

### Действия над треком

- Воспроизвести офлайн
- Удалить из кэша
- Добавить в мою музыку VK (`audio.add`)
- Массовое удаление: долгий тап → чекбоксы → «Удалить выбранные»

---

## 11. Глобальный поиск *(Фаза 2)*

🔍 из шапки. Фильтры: Все / Треки / Исполнители / Альбомы / Моя музыка / Кэш.  
Debounce 300 мс. История 20 запросов.

---

## 12. Абстракция источника музыки

Вместо одного «god interface» — три узких контракта:

```kotlin
// Разрешение stream URL (VK, local, etc.)
interface StreamResolver {
    suspend fun resolveUrl(track: Track): Result<String>
    suspend fun refreshUrl(track: Track): Result<String>
}

// Источник треков для библиотеки
interface TrackSource {
    fun getPagedTracks(ownerId: Long): PagingSource<Int, Track>
    suspend fun addTrack(track: Track): Result<Unit>
    suspend fun removeTrack(track: Track): Result<Unit>
}

// Источник для поиска
interface SearchSource {
    suspend fun search(query: String, offset: Int): Result<List<Track>>
    suspend fun getRecommendations(offset: Int): Result<List<Track>>
}
```

`VkStreamResolver`, `VkTrackSource`, `VkSearchSource` — реализации для VK.  
В будущем можно добавить `LocalTrackSource` без изменения остального кода.

---

## 13. Контракты репозиториев

```kotlin
interface AudioRepository {
    fun getPagedTracks(ownerId: Long): PagingSource<Int, Track>
    suspend fun getStreamUrl(track: Track): Result<String>
    suspend fun addToLibrary(track: Track): Result<Unit>
    suspend fun removeFromLibrary(track: Track): Result<Unit>
}

interface CacheRepository {
    fun getCachedTracks(): Flow<List<CachedTrack>>
    suspend fun cacheTrack(track: Track): Result<Unit>
    suspend fun deleteCachedTrack(trackId: Long): Result<Unit>
    suspend fun getCachedFile(trackId: Long): File?
    fun getCacheSize(): Flow<Long>
}

interface PlayerRepository {
    val playerState: StateFlow<PlayerState>
    val currentQueue: StateFlow<List<Track>>
    suspend fun play(track: Track, queue: List<Track>)
    suspend fun pause()
    suspend fun next()
    suspend fun previous()
    suspend fun seekTo(positionMs: Long)
    fun setRepeatMode(mode: RepeatMode)
    fun setShuffle(enabled: Boolean)
}
```

---

## 14. Архитектура плеера

### PlayerState (State Machine)

```
Idle → Loading → Buffering → Playing → Paused → Error
                     ↑______________|
```

### Типизированные ошибки

```kotlin
sealed class PlaybackError {
    object StreamUnavailable : PlaybackError()
    object UrlExpired : PlaybackError()
    object NetworkLost : PlaybackError()
    data class Unknown(val cause: Throwable) : PlaybackError()
}

sealed class ApiError {
    object RateLimited : ApiError()
    object TokenExpired : ApiError()
    object AudioUnavailable : ApiError()
    data class HttpError(val code: Int) : ApiError()
}

sealed class CacheError {
    object DiskFull : CacheError()
    object FileCorrupted : CacheError()
    object DownloadFailed : CacheError()
}
```

### События плеера

```kotlin
sealed class PlayerEvent {
    data class TrackChanged(val track: Track) : PlayerEvent()
    data class BufferingChanged(val percent: Int) : PlayerEvent()
    data class PlaybackError(val error: PlaybackError) : PlayerEvent()
    object QueueExhausted : PlayerEvent()
    object SessionLost : PlayerEvent()
}
```

### Prefetch стратегия

- Буферизация текущего трека: минимум 30 сек вперёд
- Prefetch следующего трека в очереди: начинать при остатке ≤ 60 сек
- Обновление expired URL: при остатке ≤ 30 сек до истечения
- Cache-first: если трек есть в кэше — воспроизводить из файла, не стримить

### Request priority queue

| Тип запроса | Приоритет |
|---|---|
| Обновление URL текущего трека | Highest |
| Prefetch URL следующего трека | High |
| Ручное скачивание (кнопка «⬇») | Medium |
| Фоновая пагинация списка | Low |
| Sync / refresh метаданных | Lowest |

---

## 15. Мини-плеер и полноэкранный плеер

### Мини-плеер

Панель над навигацией при активном воспроизведении:

- Обложка, название, исполнитель (бегущая строка)
- Кнопки: «⏸/▶», «⏭»
- Тапабельный прогресс-бар

### Полноэкранный плеер

- Большая обложка (анимация при смене)
- Прогресс-бар с таймкодами
- «⏮» / «⏸/▶» / «⏭», повтор, shuffle
- **«♡»** — лайк, **«⬇»** — кэшировать, **«•••»** — меню

### Очередь воспроизведения

- Свайп вверх из плеера
- Drag-and-drop, удаление свайпом
- **Персистентность в MVP (минимум):** сохранять текущий трек + позицию через `SavedStateHandle` в `onStop()` — выживает при config changes и сворачивании. Без этого UX воспринимается как сломанный
- **Персистентность Фаза 2 (полная):** сохранение всей очереди + shuffle state в Room DB, восстановление после ребута

---

## 16. Фоновое воспроизведение

- `MediaSessionService` (Foreground Service)
- Уведомление: обложка, название, кнопки управления
- Медиа-контролы на экране блокировки
- Bluetooth/наушники: `KEYCODE_MEDIA_*`, reconnect при переподключении
- Пауза при звонке, возобновление после (`AudioFocusRequest`)
- Battery: корректные wakelock, не держать CPU без необходимости

### Lifecycle diagram

```
App launch
    └→ MediaSessionService.onCreate()
           └→ ExoPlayer init
           └→ Restore last track + position (SavedStateHandle)

Process death / low memory
    └→ Service survives (foreground)
    └→ Playback continues

User swipes app from recents
    └→ Service stops → playback stops
    └→ MVP: сохранить last track + position через SavedStateHandle
    └→ Фаза 2: сохранить всю очередь в Room DB

Device reboot
    └→ No auto-resume (MVP)
    └→ Фаза 2: WorkManager boot receiver → restore session
```

---

## 17. Система кэширования

### Принцип

Аудиофайл → внутреннее хранилище + метаданные в Room DB.

### Storage strategy

- Путь: `/data/data/<package>/files/music/<sha256_hash>` — **использовать `filesDir`, не `cacheDir`**
- > ⚠️ `cacheDir` предназначен для временных данных и может быть **очищен системой без предупреждения** при нехватке места. Скачанная музыка — пользовательский контент, должен храниться в `filesDir` или `getDir("music_persistent")`
- **Атомарная запись:** скачивать во временный `.tmp` файл → переименовывать после завершения (предотвращает corruption при обрыве)
- При нехватке места: сначала попытка LRU-очистки, при неудаче — `CacheError.DiskFull` + уведомить пользователя
- Scoped Storage: только `filesDir`, без `MediaStore`, разрешения не нужны

### Процесс кэширования

1. Нажатие **«⬇»** → проверка дубликата по `file_hash`
2. Создание задачи WorkManager
3. Скачивание в `.tmp` → атомарное переименование
4. Запись метаданных в Room DB
5. Трек появляется во вкладке «Кэш»

> Checksum validation — Фаза 2. В MVP достаточно проверки успешности загрузки.

### Download Scheduler (WorkManager)

| Параметр | Значение |
|---|---|
| Параллельных загрузок | Максимум 2 |
| Wi-Fi only | Настраивается пользователем |
| Только при зарядке | Настраивается пользователем |
| Retry при ошибке сети | До 3 раз, exponential backoff |
| Resumable downloads | Range headers (Фаза 2) |
| Приоритет | Ниже воспроизведения (см. раздел 14) |

### Таблица `CachedTrack` (Room)

| Поле | Тип | Описание |
|---|---|---|
| `id` | Long PK | VK track ID |
| `owner_id` | Long | VK owner ID |
| `title` | String | Название |
| `artist` | String | Исполнитель |
| `duration` | Int | Длительность (сек) |
| `file_path` | String | Путь к файлу |
| `file_hash` | String | SHA-256 имя файла |
| `mime_type` | String | Формат (audio/mp4, audio/mpeg…) |
| `cover_path` | String? | Путь к обложке |
| `album_title` | String? | Альбом |
| `cached_at` | Long | Timestamp добавления |
| `last_played_at` | Long | Timestamp воспроизведения (LRU) |
| `file_size` | Long | Размер (байт) |
| `vk_added` | Boolean | Добавлен в мою музыку VK |

### Управление памятью

- Лимит: **1 / 2 / 5 / 10 ГБ / Без ограничений**
- При достижении лимита — LRU по `last_played_at`
- Периодическая сверка файлов на диске с Room DB (orphan cleanup)

### Offline-first политика

| Сценарий | Source of truth |
|---|---|
| Есть кэш + офлайн | Файл из кэша |
| Есть кэш + онлайн | Файл из кэша + тихий refresh метаданных |
| URL стрима истёк | Обновить через `audio.getById` |
| Трек удалён из VK, есть в кэше | Оставить, пометить «недоступен в VK» |
| Файл повреждён | Пометить невалидным, предложить перекачать |

---

## 18. VK API

| Метод | Назначение |
|---|---|
| `audio.get` | Треки пользователя / альбома |
| `audio.getAlbums` | Альбомы пользователя |
| `audio.search` | Глобальный поиск |
| `audio.getRecommendations` | Рекомендации |
| `audio.add` | Добавить в мою музыку |
| `audio.delete` | Удалить из моей музыки |
| `audio.getById` | Получить / обновить URL трека |
| `users.get` | Данные профиля |

Rate limit: официально 3 запроса/сек, на практике допустим burst до 5–10. Использовать **адаптивный throttling**, реагирующий на `error_code: 6` (Too many requests) или HTTP 429 — не жёсткий фиксированный лимит.

### Маппинг VK error_code → ApiError

| VK error_code | Значение | Поведение |
|---|---|---|
| 5 | Авторизация провалена / токен невалиден | → TokenManager: Expired |
| 6 | Слишком много запросов | → backoff + jitter |
| 14 | Captcha required | → TokenManager: CaptchaRequired |
| 15 | Доступ запрещён | → показать сообщение |
| 100 | Неверный параметр | → логировать, не ретраить |
| 113 | Неверный user id | → логировать |

### DRM и зашифрованные HLS-манифесты

VK периодически переходит на AES-128 encrypted HLS. Media3 поддерживает его нативно при наличии ключей, но если ключи обфусцированы или недоступны:

| Ситуация | Поведение |
|---|---|
| AES-128 HLS, ключ доступен | Воспроизводить через Media3 прозрачно |
| Ключ недоступен / DRM ошибка | Graceful skip: пропустить трек, показать «Трек недоступен», не крашиться |
| `ExoPlaybackException` при парсинге манифеста | Поймать, логировать, пропустить трек |

---

## 19. Минимальная telemetry (MVP)

Без Firebase — достаточно локального логирования для дебага:

| Событие | Зачем |
|---|---|
| Playback failure + причина | Диагностика проблем стриминга |
| Stream URL refresh (success/fail) | Понять lifetime URL |
| Token re-auth triggered | Диагностика auth |
| Cache download fail + error | Понять проблемы загрузки |
| VK API error_code | Анализ поведения API |
| DRM/HLS decode error | Понять частоту зашифрованного контента |

### Экспорт логов

В debug-сборке — кнопка «Поделиться логами» в настройках:
- Логи пишутся в файл `/filesDir/logs/app.log` (ротация, max 5 МБ)
- Кнопка открывает `ShareIntent` → отправить в Telegram / почту для диагностики
- В release-сборке: только `WARN` и `ERROR` уровни, без `DEBUG`

В Фазе 2 — Firebase Crashlytics + структурированные логи.

---

## 20. Безопасность (MVP)

- Токен: `EncryptedSharedPreferences`
- HTTPS для всех запросов
- `FLAG_SECURE` на экране авторизации
- R8/ProGuard в release-сборке
- Медиафайлы в `filesDir` (недоступны другим приложениям)

> Root detection, anti-debug, SQLCipher, certificate pinning — оценить в Фазе 2. Для MVP и личного использования избыточны.

---

## 21. Battery Optimization

`MediaSessionService` критичен для фонового воспроизведения. На многих OEM (Xiaomi, Samsung, Huawei) агрессивные battery killers убивают сервис даже при foreground.

При первом запуске приложения:
- Показать объяснительный экран: «Для стабильного фонового воспроизведения разрешите работу в фоне»
- Открыть системный экран `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`
- Если пользователь отказал — показывать повторную просьбу при первом обрыве фонового воспроизведения

---

## 22. Legal / EULA

При первом запуске приложения показывать disclaimer (обязательно до авторизации):

```
Это неофициальное приложение для личного использования.
Оно не аффилировано с ВКонтакте.
Использование VK Audio API в сторонних приложениях
может нарушать Правила использования ВКонтакте.
Кэширование музыки предназначено исключительно для
личного офлайн-прослушивания.
Кнопка [Принять] / [Выйти]
```

Политика кэша:
- Кэшированные треки не предназначены для распространения
- Cache TTL: треки, не воспроизводившиеся более 30 дней, помечаются для очистки (настраивается)

---

## 23. Нефункциональные требования

| Параметр | Цель |
|---|---|
| Холодный старт | ≤ 2 сек |
| Прокрутка списка | 60 fps при 5000+ треков |
| Размер APK | ≤ 40 МБ |
| Потребление RAM | ≤ 200 МБ во время воспроизведения |
| ANR rate | < 0.3% сессий |
| Сканирование кэша | ≤ 500 мс для 1000 треков |
| Офлайн-доступность | 100% функций кэша без сети |

---

## 24. Тестирование

| Тип | Что покрывается |
|---|---|
| Unit | TokenManager, PlayerStateMachine, CacheRepository, StreamResolver |
| Integration | Room DB, WorkManager, VkTrackSource |
| Contract (Mock API) | WireMock / MockWebServer — тесты против стабильного контракта, без реального VK API |
| UI (Compose) | Навигация, мини-плеер, экран кэша |
| Playback | AudioFocus, прерывания, HLS, URL refresh, DRM graceful skip |
| Offline | Воспроизведение без сети, sync, LRU |

Цель: **≥ 60% unit-тестами** для domain и data слоёв.

> Mock API (WireMock) используется в Фазе 1 для разработки без лимитов VK: симулирует все endpoint'ы, включая ошибки (error_code 6, 14, 5), expired URL и DRM-ответы.

---

## 25. Настройки

- **Кэш:** лимит, Wi-Fi only, charging only, очистить, cache TTL
- **Воспроизведение:** качество (128 / 256 / 320 kbps), нормализация, кроссфейд *(Фаза 2)*
- **Внешний вид:** тема (светлая / тёмная / системная)
- **Аккаунт:** профиль, выйти
- **Диагностика:** экспорт логов (debug-сборка)

---

## 26. Уведомления

| Тип | Описание |
|---|---|
| Медиа-уведомление | Foreground: обложка, название, кнопки |
| Прогресс загрузки | X% + отмена |
| Загрузка завершена | «Трек сохранён» |
| Ошибка загрузки | «Ошибка» + Retry |
| Требуется вход | Non-blocking баннер при истечении токена |

---

## 27. Этапы разработки

### Фаза 0 — API Viability (1–2 нед.)

Исследование: endpoints, rate limits, URL lifetime, форматы аудио, риск бана, актуальный OAuth flow (VK ID SDK).  
**Go / No-go решение перед стартом разработки.**

### Фаза 1 — MVP (16–24 нед. / 1 разработчик)

| Этап | Задачи | Срок |
|---|---|---|
| Фундамент | Feature-based структура; MVVM + Hilt; Room; Retrofit; PKCE OAuth; TokenManager; Mock API | 3–4 нед. |
| Плеер | PlayerStateMachine; ExoPlayer + HLS + DRM fallback; MediaSessionService; AudioFocus; prefetch; URL refresh; SavedStateHandle | 5–7 нед. |
| Библиотека + Кэш | Paging 3; «Моя музыка»; WorkManager; filesDir; atomic writes; offline policy; sync | 4–6 нед. |
| Полировка MVP | EULA; Battery Optimization; Error UX; telemetry + log export; тесты; ProGuard; APK | 3–4 нед. |

### Фаза 2 — Full (8–12 нед. после MVP)

| Этап | Задачи | Срок |
|---|---|---|
| Альбомы + Поиск | Вкладка Альбомы; глобальный поиск | 3–4 нед. |
| Рекомендации | «Предложенное»; feature flags | 2 нед. |
| Качество | Полная модульность; Crashlytics; полный A11y; security hardening; полная queue persistence | 3–4 нед. |

---

**Итого Фаза 1: ~4–6 месяцев** (1 разработчик)  
**Итого Фаза 1+2: ~6–9 месяцев** (1 разработчик)  
**При команде 3 человека: ~3–4 месяца**
