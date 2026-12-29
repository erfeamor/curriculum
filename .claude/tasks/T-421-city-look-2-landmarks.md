---
id: T-421
title: "Look 2: a glTF landmark per district (conditional)"
repo: cv-public-vanilla
status: todo
owner:
branch: feat/city-look-2
pr:
depends_on: [T-419]
risk: normal
security_review: false
---

## Why

Human decision, 2026-12-29: start with Look 1 and keep the option to move to Look 2 later. **Not part of M4's definition of done.**

## Scope

- Choose or make low-poly models (check licences; prefer CC0 or your own), each under a size budget, loaded lazily per district through the style seam from T-415.
- Falls back to Look 1 when a model fails to load.

## Acceptance criteria

- [ ] Landmarks load lazily and the Look 1 fallback works. The bundle budget still holds.
