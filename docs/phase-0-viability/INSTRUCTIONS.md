# Фаза 0 — API Viability

## Goal

Проверить, жизнеспособен ли проект до начала разработки Android MVP. Главный результат фазы — доказательный `Go`, `Go with limitations` или `No-Go` по VK Audio API, OAuth flow, stream URL и legal feasibility.

## Agents

- `API Research Agent` — проверяет VK audio endpoints и форматы ответов.
- `OAuth Probe Agent` — проверяет VK ID/OAuth flow и срок жизни токенов.
- `Playback Probe Agent` — проверяет playable URL, HLS/AAC/MP3, URL refresh.
- `Compliance Scout` — фиксирует legal ограничения для личного APK.
- `Risk Analyst` — собирает итоговый risk summary.

## Local Skills

- Анализ VK API и актуального OAuth flow.
- Ручные exploratory проверки на тестовом аккаунте.
- MockWebServer или lightweight scripts для фиксации контрактов.
- Redaction логов и ответов API перед сохранением.

## Dependencies

- Исходное ТЗ: `VK_Music_Player.md`.
- Глобальные правила: `AGENTS.md`.
- Шаблон отчета: `docs/phase-0-viability/API_VIABILITY_REPORT.md`.

## Execution Steps

1. Прочитать `VK_Music_Player.md`, разделы 2, 5, 6, 18.
2. Подготовить тестовый VK account/app configuration без коммита секретов.
3. Проверить OAuth/VK ID flow: тип токена, `expires_in`, наличие/отсутствие refresh механизма.
4. Проверить `audio.get`: доступность, параметры, пагинацию, shape response.
5. Проверить получение playable URL и фактический формат аудио.
6. Измерить lifetime signed URL минимум на нескольких треках.
7. Проверить `audio.getById` как механизм refresh URL.
8. Проверить поведение при rate limit: `error_code 6`, HTTP 429, captcha.
9. Проверить недоступные/DRM/HLS треки и expected fallback.
10. Заполнить `API_VIABILITY_REPORT.md` с evidence и redacted examples.
11. Сформировать phase report и передать `Project Manager Agent`.

## Definition of Done

- Заполнен `API_VIABILITY_REPORT.md`.
- Для каждого endpoint указано: `works`, `limited`, `unavailable`, `not tested`.
- Указаны фактические audio formats.
- Указан observed URL TTL.
- Указан OAuth/token lifecycle.
- Описаны blocking risks.
- Принято одно решение: `Go`, `Go with limitations`, `No-Go`.

## Quality Checklist

- Нет реальных токенов, cookies, signed URLs или персональных данных.
- Все примеры ответов API отредактированы.
- Проверки воспроизводимы другим агентом.
- Не сделаны выводы без evidence.
- Legal risk явно описан, даже если решение `Go`.

## Wake Next

- При `Go` или `Go with limitations`: разбудить `Lead Architect Agent` для Фазы 1.
- При `No-Go`: разбудить `Project Manager Agent` для пересмотра scope или остановки проекта.

## Artifacts

- `docs/phase-0-viability/API_VIABILITY_REPORT.md`
- Phase report по шаблону `docs/templates/PHASE_REPORT.md`
- ADR, если принято ограничивающее архитектурное решение.
