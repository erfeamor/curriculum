---
id: T-415
title: "Scene: render the plan as a low-poly city (Look 1)"
repo: cv-public-vanilla
status: todo
owner:
branch: feat/city-scene
pr:
depends_on: [T-413, T-414]
risk: normal
security_review: false
---

## Why

Turns the plan into a Three.js scene: ground, roads, buildings, lights.

## Scope

- Instanced meshes for repeated buildings, flat-shaded materials, no external textures or models, no third-party hosts.
- A **style seam**: buildings are made by a per-district factory that takes the plan item and returns an object, so Look 2 (glTF landmarks per district) can replace a factory later without touching the layout or the camera.
- Dispose of geometry, materials and the renderer on leave; handle context loss.
- Pixel ratio capped for phones.

## Acceptance criteria

- [ ] The scene renders every district from fake and real payloads. Scene-graph tests check counts and that disposal frees everything.
- [ ] A second style factory can be registered in a test without edits elsewhere.

## Update after the T-411 spike (2026-12-31)

Shapes: towers (financial), small wide low buildings (campus), houses with a triangle roof (centre), small square buildings with a flat roof slab (skills), factories with three triangle roofs in a line (projects). Bodies and roofs are separate instanced meshes. Picking maps an instance id back to its building.
