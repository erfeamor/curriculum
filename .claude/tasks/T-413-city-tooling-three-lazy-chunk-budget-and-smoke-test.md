---
id: T-413
title: "Tooling: add Three.js as a lazy chunk, a size budget gate and a headless WebGL smoke test"
repo: cv-public-vanilla
status: todo
owner:
branch: chore/city-tooling
pr:
depends_on: [T-411]
risk: normal
security_review: false
---

## Why

Three.js is the repo's first runtime dependency. CLAUDE.md says `dependencies` stays empty; that rule changes on purpose, and the first paint of the HTML CV must not get slower.

## Scope

- Add `three` to `dependencies` (the only one) and update CLAUDE.md's rule to say so and why.
- Load it with a dynamic `import()` so the HTML CV paints without it.
- CI gate: the lazy chunk's gzipped size must stay under the budget set in T-411; the main chunk must not grow.
- A headless-browser smoke test in CI (software WebGL) that opens the page, enters the city and sees a non-empty canvas. Vitest/jsdom stays for the pure code.
- Keep the CI rule that fails when `dist/` contains `localhost:3000`.

## Acceptance criteria

- [ ] `npm run build` yields a separate hashed chunk for the city; `index.html` stays `no-cache`, chunks long-cached.
- [ ] CI fails when either size budget is exceeded (shown by a red run on a deliberate bloat, then reverted).
- [ ] The smoke test is green in CI. CLAUDE.md is updated.
