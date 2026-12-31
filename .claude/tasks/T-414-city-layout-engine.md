---
id: T-414
title: "Pure layout engine: CV payload to a city plan, with tests"
repo: cv-public-vanilla
status: todo
owner:
branch: feat/city-layout
pr:
depends_on: [T-411, T-412]
risk: normal
security_review: false
---

## Why

The mapping from data to geometry is the part worth testing, and it needs no WebGL. Same pattern as `sections.js`: pure functions, no DOM.

## Scope

- `planCity(cv)` returns a plain object: districts, blocks, roads and buildings with positions, sizes and the item each building stands for. No Three.js import.
- Implements the mapping approved in T-411. Order of items is the order received (the domain service owns ordering; never sort).
- An empty or absent section yields no district. Optional fields arrive as `null`. Deterministic: the same payload yields the same plan.
- Tests: happy path, empty sections, null optionals, 0/1/many items, determinism, and very long names.

## Acceptance criteria

- [ ] Tests cover the cases above and pass; lint is clean.
- [ ] The module imports nothing from `three`.

## Update after the T-411 spike (2026-12-31)

The layout is the one in [docs/city-design.md](../../docs/city-design.md): a square centre of houses, one strip per district touching its side, time or level as distance from the centre. Use the contract's order (`startDate` descending), never a client sort; if the city looks wrong for long-running items, that is a contract change, not a client sort. Tests cover districts never wider than the centre's side and never overlapping.
