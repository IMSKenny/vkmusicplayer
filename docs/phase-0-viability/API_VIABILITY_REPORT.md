# API Viability Report

## Summary

Status: `Not started`

Decision: `Pending`

Prepared by:

Date:

## Scope

Проверить, можно ли безопасно и стабильно строить личный Android APK вокруг VK Audio API.

## OAuth / Token Flow

| Проверка | Результат | Evidence | Комментарий |
|---|---|---|---|
| VK ID/OAuth flow доступен | Not tested |  |  |
| Access token выдается | Not tested |  |  |
| `expires_in` известен | Not tested |  |  |
| Refresh token доступен | Not tested |  |  |
| Re-auth UX понятен | Not tested |  |  |

## Audio Endpoints

| Endpoint | Status | Evidence | Ограничения |
|---|---|---|---|
| `audio.get` | Not tested |  |  |
| `audio.getById` | Not tested |  |  |
| `audio.add` | Not tested |  |  |
| `audio.delete` | Not tested |  |  |
| `audio.search` | Not tested |  | Фаза 2 |
| `audio.getAlbums` | Not tested |  | Фаза 2 |
| `audio.getRecommendations` | Not tested |  | Фаза 2 |
| `users.get` | Not tested |  |  |

Status values: `works`, `limited`, `unavailable`, `not tested`.

## Stream URL

| Проверка | Результат | Evidence | Комментарий |
|---|---|---|---|
| Playable URL присутствует | Not tested |  |  |
| URL refresh через `audio.getById` работает | Not tested |  |  |
| Observed TTL | Not tested |  |  |
| Истекший URL обрабатывается предсказуемо | Not tested |  |  |

## Audio Formats

| Формат | Наблюдался | Media3 support | Комментарий |
|---|---|---|---|
| MP3 | Not tested | Yes |  |
| AAC | Not tested | Yes |  |
| HLS/M3U8 | Not tested | Yes |  |
| AES-128 HLS | Not tested | Conditional | Нужен доступный key URI |
| DRM/недоступные ключи | Not tested | No bypass | Только graceful skip |

## Rate Limit / Captcha / Blocking

| Сценарий | Результат | Evidence | MVP поведение |
|---|---|---|---|
| Нормальная пагинация | Not tested |  |  |
| 50+ последовательных треков | Not tested |  |  |
| `error_code 6` | Not tested |  | Backoff + jitter |
| HTTP 429 | Not tested |  | Backoff + jitter |
| Captcha | Not tested |  | Re-auth/captcha UX |
| Access denied | Not tested |  | User-visible error |

## Legal / Compliance Notes

- Публичный релиз не рассматривается в MVP.
- APK предназначен для личного использования.
- Кэш не должен экспортировать медиафайлы.
- Требуется отдельное решение перед любым публичным распространением.

## Go / No-Go Criteria

`Go`, если:
- `audio.get` стабильно работает;
- playable URL доступны;
- Media3 может воспроизводить основной формат;
- token expiry можно обработать понятным re-auth;
- legal risk приемлем для личного APK.

`Go with limitations`, если:
- streaming работает, но часть endpoints ограничена;
- кэш или поиск нужно отложить;
- HLS/DRM требует graceful skip.

`No-Go`, если:
- нет стабильного доступа к библиотеке;
- нет playable URL;
- auth flow непригоден;
- legal risk неприемлем даже для личного APK.

## Final Decision

Decision: `Pending`

Rationale:

Next phase:
