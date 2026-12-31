---
id: T-416
title: "Navigation: click-to-fly along roads, minimap, district menu, keyboard"
repo: cv-public-vanilla
status: todo
owner:
branch: feat/city-navigation
pr:
depends_on: [T-415]
risk: normal
security_review: false
---

## Why

"Easy" is the requirement: a visitor must reach any district in two actions, with no game skills.

## Scope

- An isometric camera that flies along the roads to the chosen district or building (click or tap). A district menu and a minimap give the same targets.
- Keyboard: Tab through districts and buildings, Enter to open, Escape to go back. Visible focus.
- `prefers-reduced-motion`: jump instead of flying.
- Free orbit is optional and off by default.

## Acceptance criteria

- [ ] From the centre, any district is reachable by menu, minimap, click and keyboard alone.
- [ ] Reduced motion removes the flights. The camera logic is tested without WebGL.

## Update after the T-411 spike (2026-12-31)

The final implementation also needs zoom (mouse wheel toward the pointer, two-finger pinch), pan (left-button drag, two fingers moving together) and rotation (right button or Shift + left drag, one-finger drag on touch), with zoom limits and a click-versus-drag threshold. Keyboard `+` and `-` zoom. The table and the open conflict are in [docs/city-design.md](../../docs/city-design.md). Add acceptance tests for each gesture's camera maths without WebGL.
