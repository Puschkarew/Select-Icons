---
title: "feat: Interactive icon magnification playground"
type: feat
date: 2026-02-16
---

# feat: Interactive icon magnification playground

## Overview
Создать desktop-first playground для интерактивной сетки иконок 8x8 (64 иконки), где масштаб каждой иконки зависит от расстояния до курсора. Цель v1: максимальный контроль эффекта в реальном времени через control panel.

## Problem Statement / Motivation
Нужен быстрый способ визуально исследовать поведение эффекта «как в Apple Watch» без искажения формы иконок. Текущий фокус — личные эксперименты, поэтому важнее гибкость параметров, чем презентационный слой.

## Proposed Solution
Control-First интерфейс: одна интерактивная сцена с сеткой и расширенная панель настроек.

Обязательные контролы v1:
- фон сцены;
- цвет иконок;
- радиус влияния курсора;
- сила эффекта;
- минимальный и максимальный размер иконок;
- spacing между иконками;
- presets;
- randomize;
- reset;
- export/import настроек.

## User Flow Overview (SpecFlow)
1. Пользователь открывает playground и сразу видит сетку 8x8.
2. Двигает курсор по сцене и наблюдает масштабирование ближайших иконок.
3. Меняет параметры в панели и мгновенно видит результат на той же сцене.
4. Сохраняет удачную конфигурацию через export или возвращается к default/reset.

## Flow Permutations Matrix
| Контекст | Ожидаемое поведение |
| --- | --- |
| First run | Дефолтный набор параметров, эффект активен сразу |
| Returning run (после import) | Восстановление загруженной конфигурации и ожидаемое поведение |
| Быстрое движение курсора | Плавный отклик без «дёрганий» и без деформации иконок |
| Экстремальные значения radius/strength | Эффект остаётся управляемым, без «ломающейся» сетки |

## Missing Elements & Gaps (from SpecFlow)
- Для v1 закрыто в реализации: формат export/import зафиксирован и добавлены ограничения контролов через диапазоны слайдеров.
- Отложено после v1: расширенный schema-versioning для миграций будущих версий.

## Decisions Finalized During Review
1. Если уникальных иконок меньше 64, на v1 допускаются повторы для заполнения сетки 8x8.
2. Цвет иконок в v1 поддерживает только single-color tint.
3. Персистентность в v1: без auto-save, только ручной export/import.
4. При невалидном import показывается ошибка, а текущее состояние сцены сохраняется без изменений.

## Remaining Open Question
1. Нет открытых блокирующих вопросов для v1.

## Technical Considerations
- Масштабируется целая иконка как единый объект; aspect ratio всегда фиксирован.
- Диапазон размеров v1: 64x64 .. 120x120 px (конфигурируемо в контролах).
- Если уникальных ассетов меньше 64, сетка заполняется повторяющимися иконками.
- Режим цвета v1: single-color tint.
- Персистентность v1: только manual export/import, без auto-save.
- Invalid import должен обрабатываться без потери текущих настроек.
- Формат import/export v1: `{\"version\":1,\"settings\":{...}}`.
- Визуальная непрерывность при движении курсора важнее дополнительных режимов.
- Приоритет UX панели: быстрый цикл «подкрутил параметр → увидел результат».

## Acceptance Criteria
- [x] На сцене отображается сетка 8x8 с 64 иконками.
- [x] Если уникальных иконок меньше 64, допускаются повторы до полного заполнения 8x8.
- [x] При приближении курсора иконки увеличиваются по непрерывной функции расстояния.
- [x] Иконки не искажаются при масштабировании (сохраняются пропорции).
- [x] Поддерживаются контролы: background, icon color (single-color tint), radius, strength, min size, max size, spacing.
- [x] Поддерживаются actions: presets, randomize, reset, export/import.
- [x] Диапазон размеров по умолчанию соответствует 64x64 .. 120x120.
- [x] Изменения контролов применяются сразу, без перезагрузки сцены.
- [x] Настройки не сохраняются автоматически между сессиями; восстановление только через ручной import.
- [x] Невалидный import показывает ошибку и не меняет текущую сцену.

## Validation Strategy
- Функциональная проверка пользовательских потоков из раздела User Flow Overview.
- Проверка крайних комбинаций параметров (минимум/максимум радиуса, силы, размеров, spacing).
- Проверка восстановления состояния после export/import.
- Визуальная проверка отсутствия деформации иконок на всём диапазоне значений.

### Auto-Routing Decision Trace
- triggerMatched: false
- triggerClass: non-runtime (planning context)
- ruleId: default-no-route
- autoInvoked: false
- modeSelected: core
- fallbackUsed: false
- killSwitchState: enabled (default; `EVERY_AUTO_ROUTING_ENABLED` unset)

## Success Metrics
- Пользователь может быстро добиться желаемого визуального поведения через controls без правки кода.
- Все обязательные параметры доступны и предсказуемо влияют на результат.
- Сцена остаётся стабильной на крайних значениях контролов.

## Dependencies & Risks
- Ассеты иконок должны быть доступны в согласованном формате и размере.
- Риск перегруженного control-panel при слишком большом числе опций.
- Риск неочевидного поведения при экстремальных параметрах без UX-ограничений.

## Implementation Scope (File-Oriented Draft)
- `src/playground/icon-grid.*`: отображение и реактивная модель сетки 8x8.
- `src/playground/cursor-effect.*`: модель влияния distance -> scale.
- `src/playground/control-panel.*`: UI контролов и presets/randomize/reset.
- `src/playground/settings-io.*`: export/import и валидация формата.
- `src/playground/state.*`: центральное состояние параметров.

## References & Research
### Internal References
- Brainstorm context: `docs/brainstorms/2026-02-16-select-icons-interactive-playground-brainstorm.md`

### Local Research Notes
- В текущем репозитории не найдено `CLAUDE.md`, `README`, `.github` templates или `docs/solutions/*`.
- Институциональные learnings по этой теме отсутствуют в текущей папке проекта.

## Next Step Options
1. Run `/prompts:deepen-plan` for deeper comparative analysis and risk hardening.
2. Run `/prompts:workflows-work` to start implementation.
3. Run `/prompts:technical_review` for technical critique before coding.
