---
date: 2026-02-17
topic: select-icons-svg-upload-adaptive-spacing
---

# Select Icons SVG Upload and Adaptive Spacing

## What We're Building
We are extending the existing Select Icons playground with two user-facing capabilities.

First, users can upload their own SVG icon pack via multi-select file upload. Selected files are used as the icon source for the 8x8 grid in selection order; if fewer than 64 icons are provided, the list repeats to fill all cells. Uploaded icon data should be automatically persisted in browser localStorage so the same pack is restored after page reload without manual import/export.

Second, spacing behavior becomes adaptive during magnification. The current spacing slider remains the base spacing in the resting state. A new user-configurable minimum visual gap is added as a separate control. During hover/magnification, spacing between enlarged icons and neighbors should increase proportionally with scale, not only when overlap risk appears. Effective spacing must never drop below the configured minimum gap, and icons must not overlap each other.

Scene constraints remain unchanged: scene size is fixed, no internal scroll, and icons may go beyond visible scene bounds if needed.

## Why This Approach
We selected a control-first adaptive spacing model (base spacing + proportional dynamic increase + configurable minimum gap). This aligns with existing playground behavior, where users tune effects live, and avoids a rigid worst-case layout that would make the grid feel unnecessarily sparse.

Compared with a collision solver that repositions icons dynamically, this approach is simpler, easier to reason about, and more predictable during experimentation. It also directly satisfies the requirement that enlarged icons never overlap while keeping user control over baseline density and perceived breathing room.

YAGNI rationale: localStorage persistence is enough for the current need (fast personal iteration), so we avoid introducing file-based icon-pack management in this phase.

## Key Decisions
- SVG source input: multi-select file upload of user SVG files.
- Icon pack mapping: preserve selection order; repeat entries when pack size is less than 64.
- Persistence: auto-save and auto-restore uploaded icon pack via localStorage.
- Scene behavior: fixed-size scene, no scrolling; out-of-bounds rendering is allowed.
- Spacing model: keep existing spacing as base value.
- Non-overlap rule: add a user-configurable minimum gap control.
- Resting behavior: base spacing value defines the default gap before interaction.
- Magnification spacing behavior: effective spacing increases proportionally with icon growth and respects the configured minimum gap.

## Open Questions
- Should uploaded SVG packs be included in the existing JSON export/import format, or remain localStorage-only in this iteration?
- What practical limits should be enforced for upload safety and UX (max file count, max total payload, invalid SVG handling)?
- Should icon upload state be global for this browser or tied to a named preset/profile concept in a later iteration?
- Should adaptive spacing be applied globally to the full grid during interaction, or limited to the hovered icon's local neighborhood?

## Next Steps
→ `/prompts:workflows-plan` for implementation details.
