---
id: T-418
title: "Entry, fallback and a 3D off switch"
repo: cv-public-vanilla
status: todo
owner:
branch: feat/city-entry-toggle
pr:
depends_on: [T-413]
risk: normal
security_review: false
---

## Why

The HTML CV must always be reachable (human decision, 2026-12-29), and the visitor must be able to turn 3D off.

## Scope

- The HTML CV renders first, as today, and stays the default.
- An "Enter the city" control loads the lazy chunk. A visible **3D on/off** switch is remembered (`localStorage`) and can be forced with a URL parameter (`?3d=0`).
- No WebGL, a failed chunk or a lost context shows the HTML CV with a short notice, never a blank page.
- Never auto-enter on slow connections or with data-saver on.

## Acceptance criteria

- [ ] Tests for the toggle, the stored choice, the URL parameter and the three failure paths.
- [ ] With 3D off or failed, the page is the current CV, unchanged.
