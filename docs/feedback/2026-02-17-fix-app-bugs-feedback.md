# Feedback: `fix-app-bugs` (2026-02-17)

## Контекст

- Проект: `/Users/vladimirpuskarev/Library/Mobile Documents/com~apple~CloudDocs/Codex/Select Icons`
- Цель: визуальная доводка watch-like механики и валидация через `fix-app-bugs` + browser extension.

## Что сработало хорошо

- `bootstrap_guarded --apply-recommended` корректно синхронизировал `.codex/browser-debug.json` (`appUrl` на `http://localhost:4173`).
- Capability verdict детальный и полезный: `canInstrumentFromBrowser`, `mode`, `headedEvidence`, `checks.appUrl`.
- Артефакты `runtime.json / metrics.json / summary.json` удобны для доказательной валидации.
- Явная проверка headed режима действительно помогла избежать ложных выводов по headless-скриншотам.

## Проблемы, которые были

1. Нестабильность CDP доступности между прогонами.
   - Симптом: после успешного bootstrap следующий шаг иногда падал с `CDP_UNAVAILABLE` или `ECONNREFUSED`.
   - Последствие: приходилось повторно поднимать Chrome и/или делать повторный bootstrap.

2. `terminal_probe_pipeline --session-id auto` по умолчанию переиспользует активную сессию.
   - Симптом: stale session, `snapshot` с `422`, `WebSocket connection closed`.
   - Обход: вручную вызывать `/session/stop` и запускать pipeline с `--no-reuse-active`.

3. `--no-reuse-active` без остановки текущей сессии даёт `409 SESSION_ALREADY_RUNNING`.
   - Требуется ручной pre-step остановки сессии.

4. Команда `navigate` в сценарии периодически возвращала `422`.
   - Обход: заранее открывать таб через CDP `/json/new?...`, затем в сценарии использовать `wait/evaluate/snapshot`.

5. Длинные `evaluate`-скрипты на `requestAnimationFrame` могли уходить в timeout.
   - Причина: background throttling/состояние вкладки.
   - Обход: сократить сценарий и использовать короткие `setTimeout`-шаги.

6. Core API не всегда стабильно доступен без повторного bootstrap.
   - Практически это привело к шаблону: `bootstrap -> scenario` почти перед каждым прогоном.

## Что улучшить в `fix-app-bugs`

1. Добавить флаг в pipeline: `--force-new-session` (авто-остановка active session + новый `session/ensure`).
2. Добавить флаг: `--open-tab-if-missing` (через CDP `json/new`) вместо ручного шага.
3. В `runtime.json` сохранять полное тело ошибки для `422` (не только `HTTP Error 422`).
4. Добавить в `visual_debug_start.py` встроенный сценарий для drag/parity (без кастомного JSON каждый раз).
5. Явно логировать lifecycle core agent (почему порт 4678 перестал отвечать между шагами).

## Общий вывод

`fix-app-bugs` полезен и рабочий для evidence-driven валидации, но для визуальных drag-сценариев сейчас требует заметного ручного orchestration вокруг CDP/session lifecycle.
