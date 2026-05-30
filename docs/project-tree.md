# Итоговая структура workspace

Этот документ описывает целевое дерево после инициализации документации и будущей Android-инфраструктуры.

## Созданная документационная структура

```text
.
├── AGENTS.md
├── README.md
├── VK_Music_Player.md
└── docs/
    ├── README.md
    ├── project-tree.md
    ├── technical-debt.md
    ├── roadmap/
    │   └── moscow.md
    ├── risks/
    │   └── blind-spots-and-risks.md
    ├── templates/
    │   ├── ADR.md
    │   ├── HANDOFF.md
    │   └── PHASE_REPORT.md
    ├── phase-0-viability/
    │   ├── INSTRUCTIONS.md
    │   └── API_VIABILITY_REPORT.md
    ├── phase-1-architecture/
    │   └── INSTRUCTIONS.md
    ├── phase-2-infrastructure/
    │   └── INSTRUCTIONS.md
    ├── phase-3-auth-data/
    │   └── INSTRUCTIONS.md
    ├── phase-4-playback/
    │   └── INSTRUCTIONS.md
    ├── phase-5-library-ui/
    │   └── INSTRUCTIONS.md
    ├── phase-6-cache-offline/
    │   └── INSTRUCTIONS.md
    ├── phase-7-quality-security/
    │   └── INSTRUCTIONS.md
    └── phase-8-release-observability/
        └── INSTRUCTIONS.md
```

## Целевая структура после Фазы 2

Android/Gradle файлы создаются в Фазе 2, после закрытия API viability и архитектурной фазы.

```text
.
├── app/
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/
│       │   └── res/
│       ├── test/
│       └── androidTest/
├── gradle/
│   └── libs.versions.toml
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── local.properties.example
└── .gitignore
```

## Целевая структура app package

```text
app/src/main/java/<package>/
├── core/
│   ├── auth/
│   ├── database/
│   ├── logging/
│   ├── network/
│   ├── playbackstate/
│   └── security/
├── feature/
│   ├── library/
│   ├── player/
│   ├── settings/
│   └── cache/
└── app/
    ├── MainActivity.kt
    └── VkMusicApp.kt
```

## Правила изменения структуры

- Новые top-level директории добавлять только через ADR или phase report.
- Backend/cloud директории не создавать без отдельного решения Kenny.
- `feature/cache` появляется только в Фазе 6.
- Полный multi-module layout переносится в Фазу 2+ или Фазу 2 продукта, если lean MVP доказал жизнеспособность.
