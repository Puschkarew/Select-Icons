---
title: "feat: Grid View honeycomb pan-lens behavior parity"
type: feat
date: 2026-02-17
---

# feat: Grid View honeycomb pan-lens behavior parity

## Overview
Перевести текущую логику сцены на модель, визуально и поведенчески соответствующую Grid View Apple Watch:
- гексагональная “сота” как единое поле (не страницы);
- виртуально-бесконечное поле без wrap-around (в viewport виден только локальный фрагмент);
- перемещение поля через pan (иконки не меняют соседей/порядок);
- радиальная линза фокуса: крупнее в центре, мельче на периферии;
- одновременный `scale + warp`, чтобы иконки не пересекались;
- плавная остановка движения с `ease-out` без заметного bounce.

Текущий UX-контур (контролы, upload SVG, import/export, fixed scene) сохраняется, но ядро геометрии и движения обновляется.

## Problem Statement / Motivation
Текущая версия основана на “локальной перераскладке” кластера (`flow + repack + anchor lock`) и не дает требуемой модели “двигаем поле”:
- центр принудительно удерживается anchor-иконкой (`app.js:603`, `app.js:634`, `app.js:649`);
- collision repack динамически сдвигает позиции парными коррекциями (`app.js:654`, `app.js:697`);
- границы камеры имеют пружинный возврат (`app.js:556`), что может давать нежелательный bounce.

Нужна предсказуемая map-like навигация по сотам с геометрически аккуратной линзой и стабильной топологией соседства.

## Proposed Solution
Выбрать архитектуру `world lattice + camera pan + radial lens transform`:

1. **Каноническая сетка**  
   Ввести виртуально-бесконечную hex-решетку в world-координатах (без wrap-around), где viewport показывает подмножество поля.

2. **Pan как сдвиг поля**  
   Жесты обновляют только положение камеры/viewport; world-позиции иконок не перестраиваются.

3. **Непрерывный radial scale**  
   Размер каждой иконки задается плавной функцией `S(r)` от расстояния до центра экрана.

4. **Стабильная идентичность иконок**  
   Для каждой соты действует детерминированное соответствие `hex-cell -> icon-id`, чтобы при pan не возникало “перетасовки”.

5. **Radial warp для сохранения gap**  
   Экранная позиция рассчитывается как `W(p)`, где warp локально раздвигает центр области фокуса и уплотняет периферию без overlap.

6. **Edge behavior без fade**  
   На периферии иконки уменьшаются до “точек”, но не растворяются по opacity.

7. **Motion parity**  
   Остановка движения: smooth `ease-out`, без выраженного overshoot/возврата.

## Alternative Approaches Considered
### A. Оставить текущий `flow + repack` и подкрутить коэффициенты
**Pros:** минимальные изменения.  
**Cons:** нет гарантий стабильного соседства и чистого pan-поведения.  
**Verdict:** отклонено.

### B. Глобальный пересчет шага сетки без warp
**Pros:** проще формулы.  
**Cons:** хуже локальный “lens” эффект, слабая геометрическая правдоподобность в центре/на краю.  
**Verdict:** отклонено.

### C. Canonical lattice + radial warp (рекомендовано)
**Pros:** соответствует целевой модели, сохраняет топологию, предсказуемо для тестирования.  
**Cons:** выше математическая и tuning-сложность.  
**Verdict:** принято.

## Technical Considerations
- Перенести ответственность за финальную позицию в единый этап `projectWorldToScreen` (замена текущего `goal/desired/repack` пайплайна в `app.js:586`-`app.js:730`).
- Ввести координатную модель virtual infinite world (без wrap-around) и viewport culling/sampling для производительности.
- Зафиксировать deterministic mapping `hex-cell -> icon-id` как runtime-инвариант.
- Заменить принудительный anchor-lock на чистую модель camera-centered focus.
- Изменить правила инерции: сохранить затухание скорости, убрать “пружинный” характер края либо ослабить до незаметного уровня.
- Сохранить существующий UI-каркас (`index.html:53`-`index.html:177`) и стили отрисовки иконок (`styles.css:126`-`styles.css:157`), изменив только смысл динамических контролов.
- Обновить метрики/статусные сообщения и README под новую поведенческую модель.
- Пересмотреть версионирование настроек, если изменятся семантики текущих слайдеров (`SETTINGS_VERSION` в `app.js:2`).
- `Reduce Motion` режим не входит в scope этой задачи.

## Acceptance Criteria
- [x] Сетка воспринимается как единое honeycomb-поле без страничной логики.
- [x] Поле реализовано как виртуально-бесконечная сота без wrap-around.
- [x] Во время pan не происходит перестановки порядка иконок и смены соседства из-за runtime-repack.
- [x] `hex-cell -> icon-id` остается детерминированным на всем диапазоне pan.
- [x] Каждая иконка имеет непрерывный размер как функцию расстояния до центра (`S(r)` без ступеней).
- [x] Реализован позиционный warp, сохраняющий видимый зазор и исключающий пересечение иконок.
- [x] Центральная зона визуально “просторнее”, периферия “плотнее”, без хаотичных столкновений.
- [x] Иконки у края уменьшаются, но не исчезают через fade.
- [x] При входе иконок с края масштаб плавно нарастает по мере приближения к центру.
- [x] После отпускания drag движение затухает до покоя без заметного bounce.
- [x] SVG upload/import/export и fixed scene продолжают работать без регрессий.
- [x] Обязательный quality gate пройден через Browser Debug + `fix-app-bugs` (или fallback `terminal-probe` по правилам capability gate).

## Validation Strategy
### Functional validation
- Проверка pan в разных направлениях: поле двигается целиком, без “пересборки” локальных соседств.
- Проверка центра, средних радиусов и периферии на непрерывность `scale` и отсутствие дискретных скачков.
- Проверка edge behavior: no-fade, корректный LOD до маленьких “точек”.
- Проверка завершения инерции: монотонное снижение скорости до нуля, без выраженного перелета.

### Quantitative invariants
- Минимальная дистанция между окружностями на кадре `>= configured_gap`.
- Отсутствие пересечений на экстремумах контролов и при резких drag-траекториях.
- Стабильность adjacency-графа относительно канонической сетки (без runtime-перепривязки соседей).
- Стабильность mapping-инварианта `hex-cell -> icon-id` при длинных pan-траекториях.

### Mandatory Quality Gate (Browser Debug + fix-app-bugs)
- Gate обязательный: план считается выполненным только при подтвержденной runtime-валидации.
- Режим по контракту: `Core` по умолчанию; финальный evidence-run обязателен в `Enhanced` (strict reproducibility).
- Артефакты прогона сохранять в `logs/browser-debug/<run-id>/...` (summary/runtime/metrics).
- Если browser instrumentation недоступен, обязателен fallback в `terminal-probe`; gate считается пройденным только при наличии эквивалентных проверок и артефактов fallback.
- Выполненный прогон: `logs/browser-debug/043a60cb-6862-4411-9f0f-b81b500ebe5c/terminal-probe/20260217T150335Z` (pass=true).

## Success Metrics
- Визуальная и поведенческая близость к описанной модели Grid View подтверждена runtime-проверками.
- Нет overlap в центре/переходных радиусах/на периферии при полном диапазоне контролов.
- Пользователь может панорамировать “карту иконок” без ощущения page-snap или хаотичной перестройки.

## Dependencies & Risks
- **Risk:** неверно подобранный warp может нарушить читаемость или дать локальные артефакты плотности.
- **Risk:** удаление repack-логики может оголить пограничные кейсы при экстремальных параметрах.
- **Risk:** изменение семантики контролов может поломать обратную совместимость импортируемых настроек.
- **Dependency:** согласовать целевой “look-and-feel” для коэффициентов линзы и торможения.

## Implementation Scope (File-Oriented)
- `app.js`  
  Перестройка ядра геометрии/анимации: pan-модель, radial scale, warp, inertia/ease-out.
- `index.html`  
  Актуализация подписей/групп контролов под новую семантику динамики (без добавления лишних режимов).
- `styles.css`  
  Точечная корректировка визуальных состояний, если потребуется для читаемости периферийного LOD.
- `README.md`  
  Обновление описания модели поведения и валидационного процесса quality gate.
- `docs/plans/2026-02-17-feat-grid-view-honeycomb-pan-lens-parity-plan.md`  
  Этот план как source of truth для реализации.

## Research Consolidation
### Brainstorm relevance check
- Найдены brainstorm-документы:
  - `docs/brainstorms/2026-02-16-select-icons-interactive-playground-brainstorm.md`
  - `docs/brainstorms/2026-02-17-select-icons-svg-upload-adaptive-spacing-brainstorm.md`
- Для текущей задачи parity-перехода к honeycomb pan-lens прямого matching brainstorm не найдено; использовано текущее подробное feature-описание как основной вход.

### Local repository findings
- Текущая архитектура динамики сосредоточена в `app.js`:
  - hex cluster layout: `app.js:347`
  - camera/inertia/bounds: `app.js:532`, `app.js:556`
  - scale/goal/anchor: `app.js:586`
  - collision repack: `app.js:649`
- Контролы динамики определены в `index.html:53`-`index.html:177`.
- Базовая модель рендера иконок в `styles.css:126`-`styles.css:157`.

### Institutional learnings
- `docs/solutions/` отсутствует (дополнительных institutional constraints не найдено).
- `CLAUDE.md` в корне проекта не обнаружен.

### External research decision
- Пропущено: требования подробно заданы, локального контекста достаточно для планирования.

## Auto-Routing Decision Trace
- triggerMatched: true
- triggerClass: repro-required
- ruleId: explicit-user-request-browser-debug
- autoInvoked: false
- modeSelected: terminal-probe (capability fallback for runtime validation)
- fallbackUsed: true
- killSwitchState: enabled (`EVERY_AUTO_ROUTING_ENABLED` unset)

## Next Step Options
1. Запустить `/prompts:deepen-plan` для усиления рисков/метрик.
2. Запустить `/prompts:technical_review` для критики плана.
3. Запустить `/prompts:workflows-work` для начала реализации.
