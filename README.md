# VK Music Player Workspace

Документационный workspace для разработки личного Android APK `VK Music Player` с помощью Codex-style мультиагентной системы или команды разработчиков.

Основное ТЗ: [VK_Music_Player.md](VK_Music_Player.md)

## Статус проекта

Текущий этап: подготовка документации и агентной структуры.

Разработка приложения не должна начинаться до завершения Фазы 0 и решения `Go` или `Go with limitations`.

## Ключевые решения

- Продуктовая модель: личный APK, не публичный сервис.
- MVP: lean MVP без обязательного кэша.
- Кэш и офлайн: отдельная Фаза 1.5.
- Агентная модель: Codex-style агенты + human-readable инструкции.
- Язык проекта: русский.

## Навигация

- [AGENTS.md](AGENTS.md) — роли, правила и протоколы агентной работы.
- [docs/README.md](docs/README.md) — карта документации.
- [docs/roadmap/moscow.md](docs/roadmap/moscow.md) — приоритизация MoSCoW.
- [docs/risks/blind-spots-and-risks.md](docs/risks/blind-spots-and-risks.md) — слепые зоны и риски.
- [docs/phase-0-viability/INSTRUCTIONS.md](docs/phase-0-viability/INSTRUCTIONS.md) — первая обязательная фаза.

## Правило старта

Первый исполнитель должен начать с:

1. Прочитать `AGENTS.md`.
2. Прочитать `VK_Music_Player.md`.
3. Прочитать `docs/phase-0-viability/INSTRUCTIONS.md`.
4. Заполнить `docs/phase-0-viability/API_VIABILITY_REPORT.md`.
5. Получить Go/No-Go решение.

## Ожидаемая будущая структура кода

```text
app/
  src/
    main/
    test/
    androidTest/
```

Кодовая структура создается в фазе инфраструктуры. Этот workspace сначала фиксирует правила, scope и phase gates.
