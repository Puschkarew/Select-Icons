---
date: 2026-02-16
topic: select-icons-interactive-playground
---

# Select Icons Interactive Playground

## What We're Building
A desktop-first interactive playground for experimenting with an 8x8 icon grid (64 icons) that reacts to cursor proximity. The core behavior is a magnification effect inspired by Apple Watch icon interactions: icons become larger as the cursor gets closer and return to smaller size as distance increases.

The key requirement is that each icon scales as a whole object (no shape distortion). The working visual range is from a minimum size of 64x64 to a maximum size of 120x120. The user can tune the experience live and immediately see the result on the grid.

This is primarily a personal experimentation tool, not a public showcase page. The first version should prioritize control and parameter flexibility over marketing polish.

## Why This Approach
We selected a Control-First Playground as the primary format. Compared with a Preset-First layout or a side-by-side lab comparison, this approach best matches the goal: fast, deep visual experimentation with maximum direct control.

YAGNI reasoning: we keep scope centered on one interactive scene and one powerful control panel instead of adding additional exploration modes in v1. This reduces cognitive and product complexity while still covering all required creative knobs.

## Key Decisions
- Build a desktop-first experience.
- Optimize for personal experimentation speed, not public presentation.
- Use a fixed 8x8 grid as the default exploration canvas.
- Preserve icon proportions during scaling; no deformation allowed.
- Expose full controls in v1: background, icon color, radius, strength, min/max size, spacing, presets, randomize, reset, export/import.
- Primary success criterion for v1: maximum controllability of the visual behavior.

## Open Questions
- Are all 64 icons unique assets, or can some repeat in early experiments?
- Should icon color control support single-color tint only, or multiple color modes?
- Should settings persist automatically between sessions, or remain session-only by default?
- What is the expected output format for export/import (human-editable vs app-specific)?

## Next Steps
→ `/prompts:workflows-plan` for implementation details
