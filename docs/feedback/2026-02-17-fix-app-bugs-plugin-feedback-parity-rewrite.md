# Feedback: Browser Plugin + `fix-app-bugs` (parity rewrite, 2026-02-17)

## Контекст

- Проект: `/Users/vladimirpuskarev/Library/Mobile Documents/com~apple~CloudDocs/Codex/Select Icons`
- Задача: полная переделка под watch-like parity + доказательная валидация через browser plugin и `$fix-app-bugs`.
- Актуальный evidence-bundle:
  - `/Users/vladimirpuskarev/Library/Mobile Documents/com~apple~CloudDocs/Codex/Select Icons/logs/browser-debug/manual-headed-parity/20260217T154831Z/summary.json`
  - `/Users/vladimirpuskarev/Library/Mobile Documents/com~apple~CloudDocs/Codex/Select Icons/logs/browser-debug/manual-headed-parity/20260217T154831Z/metrics.json`
  - `/Users/vladimirpuskarev/Library/Mobile Documents/com~apple~CloudDocs/Codex/Select Icons/logs/browser-debug/manual-headed-parity/20260217T154831Z/runtime.json`

## Что сработало хорошо

1. Capability gate от `bootstrap_guarded` полезный и информативный.
   - Подтверждено: `browserInstrumentation.canInstrumentFromBrowser=true`, `mode=browser-fetch`, `checks.appUrl.status=match`.
2. Preflight + debug/query probe работают стабильно.
   - `preflight.status=204`, `debugPost.status=202`, `query.status=200`.
3. Требование headed-подтверждения в скилле правильное.
   - В этом кейсе именно headed-run дал финальные артефакты и валидную проверку поведения.
4. Формат артефактов (`runtime.json`, `metrics.json`, `summary.json`, `before/after`) удобен для handoff и ретроспектив.

## Проблемы / трение

1. Разрыв между capability и реальной исполнимостью.
   - При `canInstrumentFromBrowser=true` одновременно `checks.tools.cdp.ok=false` и `session.state=error`.
   - Это создает ambiguous state: режим nominally browser-fetch, но CDP фактически недоступен.
2. `terminal_probe_pipeline` в этом прогоне был заблокирован:
   - `session ensure failed: status=503 code=CDP_UNAVAILABLE message=Unable to connect to CDP`.
3. Headed evidence пришлось собирать вручную (Playwright script), а не штатным pipeline.
4. Ошибки lifecycle сессии видны, но не хватает автоматического self-healing шага до запуска сценариев.

## Фидбек по плагину (Browser Extension/Core)

1. Плюсы:
   - хороший bootstrap-контракт;
   - полезные поля диагностики (`checks.appUrl`, `checks.tools`, `session`, `headedEvidence`).
2. Минусы:
   - нет авто-ремедиации при `CDP_UNAVAILABLE` в момент запуска сценария;
   - состояние `session.state=error` не триггерит автоматический recovery path;
   - `browser-fetch` readiness стоит разделить на:
     - transport/config readiness;
     - runtime/cdp readiness.

## Фидбек по скиллу `fix-app-bugs`

1. Скилл хорошо задает дисциплину:
   - capability verdict перед инструментированием;
   - жёсткое требование reproducible evidence;
   - явный fallback policy.
2. Практический gap:
   - fallback-путь иногда тоже зависит от проблемного session/CDP lifecycle.
3. В текущем кейсе скилл отработал как guardrail, но финальное закрытие пришлось делать hybrid-способом (manual headed parity bundle).

## Рекомендации (приоритет)

1. Добавить `bootstrap_guarded --auto-recover-session`:
   - если `session.state=error` или `cdp.ok=false`, автоматически выполнить stop + ensure + health-check и вернуть итоговый статус.
2. Добавить в `terminal_probe_pipeline` флаг `--force-new-session`:
   - stop active session -> ensure new -> run scenarios (атомарно).
3. Добавить режим `--headed-evidence-run` в `fix-app-bugs`:
   - единая команда, которая делает headed snapshot + runtime/metrics/summary без ручного orchestration.
4. Добавить явный финальный verdict в bootstrap:
   - `readyForScenarioRun=true|false` (с учетом CDP и session state), чтобы избежать ложного ощущения readiness.

## Выводы

1. Плагин и скилл уже полезны для evidence-driven QA и дают сильный диагностический каркас.
2. Главное узкое место сейчас - session/CDP lifecycle: именно оно ломает полностью автоматический сценарный прогон.
3. Для визуальных parity-задач стоит добавить first-class headed automation внутри `fix-app-bugs`, чтобы убрать ручной glue-код и сократить время закрытия задачи.
