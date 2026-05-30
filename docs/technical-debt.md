# Technical Debt Register

## Правила

- Любой осознанный компромисс фиксируется здесь или в phase report.
- Debt item должен иметь owner, фазу возврата и критерий закрытия.
- Debt без owner считается блокером phase gate.

## Debt Items

| ID | Фаза | Описание | Причина | Owner | Вернуться в | Статус |
|---|---|---|---|---|---|---|
| TD-001 | Planning | MVP scope в исходном ТЗ перегружен кэшем и offline | Снижать риск до proof of playback | Project Manager Agent | Фаза 6 | Open |
| TD-002 | Planning | `SavedStateHandle` в исходном ТЗ не подходит для надежной playback persistence | Нужен DataStore или Room ADR | Lead Architect Agent | Фаза 1 | Open |
| TD-003 | Planning | Observability пока локальная, без Crashlytics | Личный APK без внешних сервисов | Observability Agent | Фаза 8 / Private beta | Open |

## Closure Criteria

- `TD-001`: cache/offline реализованы или явно исключены после lean MVP.
- `TD-002`: принят ADR по playback state persistence и реализовано выбранное хранилище.
- `TD-003`: выбран final diagnostics подход для release candidate.
