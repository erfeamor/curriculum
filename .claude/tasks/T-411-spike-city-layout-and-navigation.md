---
id: T-411
title: "Spike: the city's layout rules and navigation feel, with fake data"
repo: cv-public-vanilla
status: done
owner: tech-product-owner
branch: spike/city-prototype
pr: https://github.com/erfeamor/curriculum/pull/150
depends_on: []
risk: normal
security_review: false
---

## Why

The idea (human, 2026-12-29): render the CV as a 3D city. Before any production code, prove the two things that decide whether it works: how data becomes geometry, and whether navigation is easy.

## Scope

- A throwaway prototype on a branch with Three.js and hand-made data (no BFF): Look 1 (low-poly, procedural, instanced), isometric camera, click-to-fly along roads, a minimap.
- Write `docs/city-design.md` in the meta repo with the **mapping** (below), the camera and navigation choice, and **measured** numbers: bundle size (gzipped), frames per second and memory on a mid-range phone and a laptop, with 5 and with 40 items per district.
- The mapping must answer: what a building is in each district; what size, height and position mean (dates, proficiency); how a district grows with more items (roads, blocks); what an empty district does (the repo rule is render nothing: the district does not exist); how long text is cut; how the layout stays stable between loads (the same data gives the same city).
- Districts (human decision, 2026-12-29): **centre** = person (name, headline, location, summary) and contact; **financial district** = experience; **university campus** = education; **leisure district** = skills; **industrial district** = projects; **a new district** for "others" (data question: T-412).
- Navigation must work with a mouse, touch and the keyboard alone, and offer a district menu. Free orbit is optional.

## Acceptance criteria

- [x] `docs/city-design.md` exists with the mapping, the camera choice and the measured numbers.
- [x] The spike's budget proposal is explicit: max gzipped bundle for the lazy 3D chunk, minimum fps on the phone you tested.
- [x] Human approves the design (H1) or says what to change. The prototype branch is not merged.

## Progress (2026-12-29)

Design doc: [docs/city-design.md](../../docs/city-design.md), updated 2026-12-31 after three prototype rounds. Prototype: `cv-public-vanilla` branch `spike/city-prototype` (throwaway). Waiting for the human: review of the PR (H1) and a phone test. Closed 2026-12-31 when the design PR merged.
