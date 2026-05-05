# Сводка фидбека: `fix-app-bugs` + browser extension (последние 3 часа)

## Окно и метод
- Окно выборки: `2026-02-17T15:55:14Z` - `2026-02-17T18:56:34Z`.
- Источник: `~/.codex/sessions/**/*.jsonl` + `~/.codex/archived_sessions/**/*.jsonl`.
- Фильтр: `session_meta.payload.cwd == /Users/vladimirpuskarev/Library/Mobile Documents/com~apple~CloudDocs/Codex/Select Icons`.
- Выборка: только `event_msg.payload.type == agent_message` с упоминаниями `fix-app-bugs`, browser extension/plugin, `browser-fetch`, `terminal-probe`, `CDP`, `headedEvidence`, `appUrl`.
- Примечание: в логах нет отдельного поля с именем sub-agent; поэтому сводка построена по всем чат-сессиям (agent-message) проекта.

## Покрытие (все чаты окна)
| Chat ID | Период (UTC) | Релевантных сообщений |
|---|---|---:|
| `019c6c72-d8c7-72c1-a291-48fca3287b8c` | 16:39:29 - 17:07:39 | 7 |
| `019c6c93-420a-7d33-9f20-943cd2325241` | 17:09:34 - 17:49:25 | 19 |
| `019c6cac-1c8b-7761-b194-884ee20ee88a` | 17:36:26 - 17:43:10 | 7 |
| `019c6cc0-b18a-7551-bfe5-385900567784` | 18:03:01 - 18:40:14 | 6 |
| `019c6ce6-f8e2-7791-abd2-1257bc5023a3` | 18:42:01 - 18:51:39 | 12 |
| `019c6cf2-f38b-70e3-9d17-88fcccc231ee` | 18:54:02 - 18:56:34 | 3 |

## Что сработало стабильно
1. Capability gate в `fix-app-bugs` постоянно использовался как входной шаг перед правками.
2. При корректном `--actual-app-url http://localhost:4173` в чатах стабильно фиксировались `canInstrumentFromBrowser=true`, `mode=browser-fetch`, `checks.appUrl.status=match`.
3. Практика headed-валидации и артефактов (`runtime.json`, `metrics.json`, `summary.json`, скриншоты) применялась регулярно и дала воспроизводимые доказательства.
4. Cleanup дисциплина соблюдалась: в отчётах повторяется `cleanup_guarded.sh --strict` без `BUGFIX_TRACE` хвостов.

## Трение и проблемы (по browser extension/CDP)
1. Зафиксирован случай расхождения readiness: при `canInstrumentFromBrowser=true` одновременно `headedEvidence.ok=false` и `session.state=error` из-за недоступного CDP.
   - Источник: чат `019c6c72...`, `2026-02-17T17:07:39Z` (Residual Risk: headed-подтверждение через плагин недоступно, валидация ушла в headless Playwright).
2. Зафиксирован fallback-сценарий при непереданном `actual-app-url`: `canInstrumentFromBrowser=false`, `mode=terminal-probe`, `checks.appUrl.status=not-provided`; после задания URL режим возвращался в `browser-fetch`.
   - Источник: чат `019c6c93...`, `2026-02-17T17:20:27Z`.
3. При проблемах окружения/инструментов (пример: `pngjs`) агенты обходили это через browser-side вычисления + headed Playwright, то есть закрывали задачу, но с ручной оркестрацией.
   - Источник: чат `019c6ce6...`, `2026-02-17T18:50:12Z`.

## Фидбек по каждому чату
1. `019c6c72...`: сильный плюс capability-вердикта; ключевой минус - `headedEvidence.ok=false` при CDP/session проблеме, browser extension путь для strict headed-доказательства оказался недоступен.
2. `019c6c93...`: позитивно отмечены gate+headed-пайплайн; явно подтверждена полезность проверки `appUrl` (виден как fallback `terminal-probe`, так и успешный возврат в `browser-fetch`).
3. `019c6cac...`: подтверждён evidence-first процесс (гипотезы -> доказательства -> минимальный патч); browser-fetch путь рабочий.
4. `019c6cc0...`: browser-fetch + headed runtime валидация стабильны; основной фидбек без extension-сбоев.
5. `019c6ce6...`: browser-fetch стабилен; при инструментальном ограничении в локальном окружении потребовался ручной обход и альтернативная headed-валидация.
6. `019c6cf2...`: короткий цикл фикса с валидным capability verdict; browser-fetch и appUrl match без замечаний.

## Общие рекомендации из фидбека чатов
1. В bootstrap/reporting добавить единый итоговый флаг готовности к сценарному запуску (учитывающий одновременно `canInstrumentFromBrowser`, `headedEvidence`, `session.state`, CDP health).
2. Добавить авто-recovery для session/CDP при `session.state=error` (stop/ensure/recheck), чтобы убрать ручной glue-код.
3. Добавить штатный единый headed-evidence режим в `fix-app-bugs`, чтобы меньше зависеть от ручных Playwright-обходов.
4. Сохранить текущую жёсткую проверку `appUrl` как обязательный gate (она уже показала практическую пользу).

## Сырые источники
- Агрегированная выборка за окно: `/tmp/fixapp_browser_feedback_last3h.filtered.tsv`
- Сессии проекта за окно:
  - `/Users/vladimirpuskarev/.codex/sessions/2026/02/17/rollout-2026-02-17T19-33-11-019c6c72-d8c7-72c1-a291-48fca3287b8c.jsonl`
  - `/Users/vladimirpuskarev/.codex/sessions/2026/02/17/rollout-2026-02-17T20-08-35-019c6c93-420a-7d33-9f20-943cd2325241.jsonl`
  - `/Users/vladimirpuskarev/.codex/sessions/2026/02/17/rollout-2026-02-17T20-35-44-019c6cac-1c8b-7761-b194-884ee20ee88a.jsonl`
  - `/Users/vladimirpuskarev/.codex/sessions/2026/02/17/rollout-2026-02-17T20-58-13-019c6cc0-b18a-7551-bfe5-385900567784.jsonl`
  - `/Users/vladimirpuskarev/.codex/sessions/2026/02/17/rollout-2026-02-17T21-40-02-019c6ce6-f8e2-7791-abd2-1257bc5023a3.jsonl`
  - `/Users/vladimirpuskarev/.codex/sessions/2026/02/17/rollout-2026-02-17T21-53-07-019c6cf2-f38b-70e3-9d17-88fcccc231ee.jsonl`
