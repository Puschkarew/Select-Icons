---
title: "feat: SVG pack upload and adaptive icon spacing"
type: feat
date: 2026-02-17
---

# feat: SVG pack upload and adaptive icon spacing

## Enhancement Summary
**Deepened on:** 2026-02-17
**Sections enhanced:** 7
**Research agents used:** repo scan + targeted standards/docs deepening (MDN, web.dev)

### Key Improvements
1. Добавлен формальный pipeline валидации и безопасной обработки SVG-файлов.
2. Добавлены правила устойчивости для `localStorage` (unavailable/quota/corrupted payload).
3. Уточнены требования к плавности анимации и тестам на отсутствие пересечений под экстремальными параметрами.

### New Considerations Discovered
- `accept` в file input только подсказывает тип и не заменяет проверку содержимого файла.
- Web Storage может быть недоступен в отдельных контекстах и бросать ошибки при записи.
- SVG через `innerHTML` требует sanitation-подхода (denylist active-content), даже без strict allowlist.

## Section Manifest (Deepen Pass)
Section 1: Upload and parsing flow - входные ограничения, валидация SVG, partial success UX.  
Section 2: Persistence and recovery - стратегия хранения, quota/fallback, восстановление состояния.  
Section 3: Adaptive spacing behavior - формализация расчёта шага и гарантия non-overlap.  
Section 4: Validation strategy - стресс-сценарии, негативные кейсы, производительность.  
Section 5: Risk hardening - security/perf/reliability уточнения.

## Overview
Добавить в существующий playground две связанные возможности:
1) загрузку пользовательского SVG-набора через multi-select;
2) адаптивные отступы между иконками при увеличении (без наложений), сохранив текущий `spacing` как базовое значение.

Фича должна поддерживать быстрый экспериментальный workflow: выбрал свои иконки, обновил страницу, продолжил с тем же набором. Во время hover-эффекта сцена остаётся фиксированного размера и без скролла, а иконки могут выходить за визуальные границы сцены.

## Problem Statement / Motivation
Сейчас пользователь может подменить иконки только ручной правкой `ICON_VARIANTS` в коде, что ломает быстрый цикл эксперимента. Также `spacing` сейчас статичен: при сильном увеличении локально растёт визуальный риск наложений, и нет явной гарантии постоянного разрыва между соседями на пике эффекта.

Нужно перевести этот сценарий в UI и зафиксировать управляемое правило: базовый отступ задаётся вручную, а при росте иконок фактический отступ растёт пропорционально масштабу и уважает пользовательский минимум зазора.

## Proposed Solution
- Добавить действие загрузки SVG-пака (multi-select) в блок Actions.
- Ввести модель пользовательского icon pack: валидные SVG из выбора файлов становятся источником для сетки 8x8 (повтор при количестве < 64).
- Добавить автосохранение icon pack в `localStorage` и восстановление при старте приложения.
- Добавить новый контрол `minimum gap` (минимальный зазор).
- Оставить существующий `spacing` как базовый отступ в состоянии покоя.
- В интерактивной фазе рассчитывать эффективный шаг сетки из пропорционального роста + ограничения минимальным зазором, чтобы иконки никогда не наезжали друг на друга.

### Research Insights
**Best Practices**
- В UI использовать `input[type=file]` с `multiple` и `accept=".svg,image/svg+xml"`, но воспринимать это только как hint, а не как гарантию валидности.
- Читать содержимое файла через `Blob.text()` и отдельно валидировать, что это корректный SVG-документ.
- Перед вставкой SVG в DOM применять sanitation pipeline (denylist): исключать `script`, event-handler атрибуты (`on*`) и потенциально опасные элементы (`foreignObject`).
- Использовать явный partial-success статус: сколько файлов применено, сколько отклонено и почему.

**Implementation Details (Plan-Level)**
```js
// Pseudocode for upload pipeline
onUpload(files):
  results = []
  for file in files:
    if results.length == 64: break
    text = await file.text()
    svgDoc = parseSvg(text)            // DOMParser(image/svg+xml)
    if !isValid(svgDoc): reject("invalid SVG")
    sanitized = sanitizeSvg(svgDoc)    // drop script/on*/foreignObject
    results.push(serialize(sanitized))

  if results.empty(): keepCurrentPack()
  else applyPack(results)
  persistPackSafely(results)
  showStatus(appliedCount, rejectedCount, reasons)
```

**Edge Cases**
- Пустой выбор файлов: состояние не меняется.
- Все SVG невалидны: текущий набор сохраняется, показывается ошибка.
- В наборе >64 валидных SVG: использовать только первые 64 с явным уведомлением.
- Upload во время активного pointer hover: перерасчёт должен быть атомарным, без промежуточных артефактов.

## Research Consolidation
### Repository patterns (local)
- Источник иконок сейчас статический: `ICON_VARIANTS` в `app.js`.
- Логика раскладки сетки централизована в `layoutGrid()` в `app.js`.
- Логика увеличения иконок централизована в `updateScales()` + `animate()` в `app.js`.
- Панель контролов и actions задаются в `index.html`.
- В `styles.css` иконки масштабируются через CSS transform и имеют фиксированную базовую ширину/высоту через `--icon-size`.

### Institutional learnings
- Папка `docs/solutions/` отсутствует.
- `docs/solutions/patterns/critical-patterns.md` отсутствует.
- Дополнительных институциональных ограничений для этой фичи не найдено.

### External research decision
- Базовый план: внешний ресерч был пропущен как необязательный.
- Deepen pass: выполнен targeted ресерч по Web API и browser constraints (file input, SVG parsing, storage limits, animation loop) для снижения рисков.

## User Flow Overview (SpecFlow)
1. Пользователь открывает playground, видит текущий набор иконок (дефолтный или восстановленный).
2. Пользователь нажимает Upload и выбирает несколько `.svg` файлов.
3. Приложение валидирует выбор, применяет набор к сетке, сообщает статус (успех/частичные пропуски).
4. Пользователь двигает курсор по сцене: иконки увеличиваются, фактический отступ растёт вместе с масштабом, пересечений нет.
5. Пользователь меняет `spacing` (база) и `minimum gap` (нижняя граница зазора), сразу видит эффект.
6. Пользователь обновляет страницу и получает тот же загруженный набор из `localStorage`.

## Flow Permutations Matrix
| Контекст | Ожидаемое поведение |
| --- | --- |
| First run, без загрузки | Отображается встроенный дефолтный набор иконок |
| Upload: 1–63 валидных SVG | Список повторяется до заполнения 64 ячеек |
| Upload: 64+ валидных SVG | Используются первые 64 иконки в порядке выбора |
| Upload: часть файлов невалидна | Валидные применяются, невалидные пропускаются, статус сообщает причину |
| Reload после успешной загрузки | Набор восстанавливается из `localStorage` |
| Corrupted localStorage payload | Без падения: fallback на дефолтный набор + статус |
| Hover при максимальном увеличении | Иконки могут выходить за границы сцены, но не пересекаются |
| Изменение `minimum gap` во время hover | Минимальный разрыв между соседями немедленно пересчитывается |

## Missing Elements & Gaps (from SpecFlow)
- **Validation Rules**: нужно формально определить критерий валидного SVG (минимум: parseable `<svg>...</svg>`).
- **Error UX**: нужен единый формат сообщений для частично успешной загрузки.

## Decisions Finalized During Planning
1. **Upload format**: только multi-select SVG в этой итерации.
2. **Pack cardinality rule**: приложение хранит и использует максимум 64 валидных иконки; лишние игнорируются с уведомлением.
3. **Persistence**: icon pack хранится только в `localStorage` (без расширения JSON export/import в этой фазе).
4. **Adaptive spacing scope**: применяется глобально к шагу всей сетки во время интеракции (YAGNI и предсказуемое поведение).
5. **Gap behavior rule**: `spacing` задаёт базу в покое, а в интеракции фактический шаг растёт пропорционально масштабу и не опускается ниже ограничения `minimum gap`.
6. **Scene constraint**: размер сцены не меняется из-за hover-эффекта; переполнение иконок за границы сцены допустимо.
7. **Sanitization policy**: для SVG применяется denylist active-content sanitation; strict allowlist не вводится в этой итерации.
8. **Storage budget**: максимум 64 иконки, до 128KB на SVG, до 3MB суммарно в сериализованном payload; превышения отклоняются с сообщением.

## Technical Considerations
- Добавляется новый UI-контрол `minimum gap` с отображением значения, аналогично текущим range-контролам.
- Настройки получают новую версию схемы (например, `SETTINGS_VERSION = 2`) и backward-compatible import для старой версии.
- Новый `localStorage` ключ для icon pack должен быть независим от JSON import/export настроек.
- При восстановлении pack из `localStorage` нужна валидация структуры, чтобы исключить падения на битых данных.
- Расчёт позиционирования должен учитывать:
  - базовый шаг (`minSize + spacing`);
  - пропорциональное увеличение шага на основе текущего масштаба;
  - ограничение минимального зазора (`minimum gap`) между соседями.
- Плавность анимации должна сохраниться при перерасчёте координат (без визуальных «рывков»).
- Для global-spacing режима используется детерминированная формула шага:
  - `baseStep = minSize + spacing`
  - `sMax = max(currentScale_i)` по всем иконкам на кадре
  - `safetyStep = minSize * sMax + minimumGap`
  - `effectiveStep = max(baseStep, safetyStep)`
  Это гарантирует отсутствие пересечений в сетке при выбранной глобальной стратегии.

### Research Insights
**Storage Resilience**
- `localStorage` хранит только строки: для pack нужен компактный сериализуемый формат и жёсткое ограничение по размеру payload.
- Добавить capability-check для storage и безопасный fallback (in-memory), если storage недоступен.
- Оборачивать `setItem` в `try/catch` с отдельной обработкой `QuotaExceededError` и `SecurityError`.

**Animation & Layout Stability**
- Вынести вычисление эффективного шага в отдельную функцию и вызывать его в одном месте на кадр.
- Обновлять геометрию иконок батчем (без многократных layout-trigger операций внутри кадра).
- Нормализовать расчёт с учётом high-refresh дисплеев: проверять стабильность поведения на 60/120 Гц.

**Security Guardrails for SVG**
- Рассматривать пользовательский SVG как недоверенный ввод и не пропускать активный контент в DOM (denylist-policy).
- Документировать scope sanitation в README, чтобы поведение было прозрачным для пользователя.

## Acceptance Criteria
- [ ] В Actions есть загрузка пользовательских SVG через multi-select.
- [ ] Upload-контрол задаёт `multiple` и ограничение `accept` на SVG-форматы.
- [ ] После выбора файлов сетка 8x8 рендерит загруженный набор в порядке выбора.
- [ ] Если валидных иконок меньше 64, они повторяются до заполнения всех ячеек.
- [ ] Если валидных иконок больше 64, используются первые 64; пользователь получает уведомление.
- [ ] Невалидные SVG не ломают приложение: пропускаются и отражаются в статусе.
- [ ] SVG sanitation удаляет активный контент (скрипты/обработчики событий) перед рендерингом.
- [ ] Загруженный набор автоматически сохраняется в `localStorage` и восстанавливается после reload.
- [ ] При недоступном `localStorage` приложение продолжает работать с in-memory fallback и явным статусом.
- [ ] При превышении quota запись не ломает UI и даёт понятную ошибку.
- [ ] Для upload соблюдается лимит: до 128KB на SVG и до 3MB суммарного payload; превышения отклоняются с явным статусом.
- [ ] Добавлен контрол `minimum gap`, и его значение влияет на поведение сетки в реальном времени.
- [ ] `spacing` остаётся базовым отступом в состоянии покоя.
- [ ] При увеличении иконок фактический отступ увеличивается пропорционально масштабу.
- [ ] Иконки не наезжают друг на друга на всём диапазоне контролов.
- [ ] Сцена не начинает скроллиться из-за эффекта; выход иконок за её границы допустим.
- [ ] Existing export/import настроек продолжает работать корректно для текущей версии и fallback-пути.

## Validation Strategy
- Ручная проверка всех сценариев из Flow Permutations Matrix.
- Прогоны на экстремальных значениях `radius`, `strength`, `minSize`, `maxSize`, `spacing`, `minimum gap`.
- Проверка устойчивости к невалидным/пустым SVG файлам.
- Проверка восстановления после reload и fallback при повреждённом `localStorage` payload.
- Визуальная проверка отсутствия пересечений и стабильности анимации при резком движении курсора.
- Негативные проверки хранения: simulated `QuotaExceededError`, unavailable storage context, corrupted serialized pack.
- Sanitation checks: SVG с `<script>`, `onload=...`, `foreignObject` не приводит к выполнению активного кода.
- Производительность: подтверждение отсутствия заметных фризов при pointermove на полном наборе 64 иконок.
- Автоматизируемые инварианты (unit-level): выбор «первые 64 валидных», корректность `effectiveStep`, backward-compatible import v1->v2.

### Auto-Routing Decision Trace
- triggerMatched: false
- triggerClass: non-runtime
- ruleId: default-no-route
- autoInvoked: false
- modeSelected: core
- fallbackUsed: false
- killSwitchState: enabled (`EVERY_AUTO_ROUTING_ENABLED` unset)

## Success Metrics
- Пользователь может загрузить собственный набор иконок без правки кода и получить его повторно после reload.
- На максимальных параметрах эффекта не наблюдается наложения иконок.
- Поведение зазора воспринимается как предсказуемое: в покое действует база, при увеличении зазор растёт.

## Dependencies & Risks
- **Risk: localStorage quota** — слишком крупные SVG могут не сохраниться.
- **Risk: malformed SVG** — требуется безопасный fallback и частичное применение.
- **Risk: visual jitter** — частый перерасчёт координат может ухудшить плавность.
- **Dependency**: корректная миграция версии настроек, чтобы не сломать существующий import/export.

## Implementation Scope (File-Oriented)
- `index.html`: новые элементы управления для Upload и `minimum gap`.
- `app.js`: модель icon pack, валидация/парсинг SVG, `localStorage` persistence, адаптивный расчёт шага сетки, обновлённый import/export settings flow.
- `styles.css`: стили для новых контролов и статусов ошибок/частичного успеха.
- `README.md`: обновление раздела "Replace icon set" и описание новых пользовательских действий.

## References & Research
### Internal References
- `docs/brainstorms/2026-02-17-select-icons-svg-upload-adaptive-spacing-brainstorm.md`
- `app.js` (источник текущих `ICON_VARIANTS`, `layoutGrid()`, `updateScales()`, import/export)
- `index.html` (структура controls/actions)
- `styles.css` (визуальная модель иконок и сцены)

### Local Research Notes
- `CLAUDE.md` в репозитории не найден.
- `.github/ISSUE_TEMPLATE/` не найден.
- `docs/solutions/` не найден.

### External References (Deepen Pass)
- [HTML attribute: accept (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/accept)
- [HTML attribute: multiple (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/multiple)
- [Blob.text() (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Blob/text)
- [DOMParser.parseFromString() (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser/parseFromString)
- [Window.localStorage (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- [Storage quotas and eviction criteria (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria)
- [Storage for the web (web.dev)](https://web.dev/articles/storage-for-the-web)
- [Window.requestAnimationFrame() (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame)

## Next Step Options
1. Run `/prompts:deepen-plan` for deeper risk analysis.
2. Run `/prompts:technical_review` for plan critique.
3. Run `/prompts:workflows-work` to start implementation.
