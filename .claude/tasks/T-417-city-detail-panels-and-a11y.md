---
id: T-417
title: "Detail panels in HTML over the canvas, accessible"
repo: cv-public-vanilla
status: todo
owner:
branch: feat/city-panels
pr:
depends_on: [T-416]
risk: normal
security_review: true
---

## Why

Item text is never drawn in 3D. A building opens an HTML panel that reuses the escaped renderers (`sections.js`, `cvCard.js`), so `escapeHtml` stays the XSS defense.

## Scope

- Panel opens on selection, shows the full item, closes with Escape, and returns focus to the building.
- The canvas gets a text alternative and a live-region announcement of the current district.
- Contrast and touch-target sizes checked.
- Contact links (if T-412 provides them) open safely: `rel=noopener`, only `https:` and `mailto:` schemes.

## Acceptance criteria

- [ ] The renderer test trio holds for every panel (happy path, optional omission, `<script>` escaped).
- [ ] No `innerHTML` is fed an unescaped value. A screen-reader pass is noted in the PR.
