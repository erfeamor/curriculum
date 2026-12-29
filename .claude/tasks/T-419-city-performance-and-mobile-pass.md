---
id: T-419
title: "Performance and mobile pass against the budget"
repo: cv-public-vanilla
status: todo
owner:
branch: chore/city-performance
pr:
depends_on: [T-416, T-417, T-418]
risk: normal
security_review: false
---

## Why

Checks the spike's numbers against the real build.

## Scope

- Measure the real build on the same devices as T-411: fps, memory, time to first paint of the HTML CV, time to an interactive city.
- Fix what misses the budget (instancing, pixel ratio, frame limiting when idle, pausing when the tab is hidden).

## Acceptance criteria

- [ ] Numbers are recorded in `docs/city-design.md` and meet the T-411 budget, or the budget change is approved.
