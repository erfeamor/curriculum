# The CV as a 3D city: design (T-411 spike)

Status: **proposed**, waiting for the human's approval (H1). Prototype: branch `spike/city-prototype` in `cv-public-vanilla` (throwaway, never merged). Try it with `npm run dev` there and open `/spike.html?n=6` (a realistic CV) or `?n=40` (stress).

## Decisions already taken (2026-12-29)

Same repo (`cv-public-vanilla`), Three.js as a lazy-loaded chunk. Look 1 (low-poly, procedural) first, Look 2 (landmarks) later. The HTML CV stays the default and the fallback, with a visible 3D on/off switch. Districts: centre (person and contact), financial (experience), university campus (education), leisure (skills), industrial (projects), plus one for "others". Contact and "others" have no public data today (T-412).

## The mapping: data to geometry

One footprint cell per item. Items keep the order received (the domain service owns ordering). Same payload gives the same city: no randomness, colour comes from a hash of the item's label.

| District | Item | Building | What the data controls |
|---|---|---|---|
| Centre | person | one tower on a round plaza | fixed. Contact will be a kiosk on the plaza if T-412 provides it |
| Financial | experience | tower | height = months worked (3 plus months/6, capped at 24); a current job (`endDate` null) is more saturated |
| Campus | education | wide, low building | height = duration (capped at 6); current is more saturated |
| Leisure | skill | small block | footprint and height = proficiency (4 levels); skills of one category sit together |
| Industrial | project | warehouse | height = duration (capped at 10); current is more saturated |
| Others | unknown | not built | decided in T-412 |

**Growth.** Each district is a grid of about √n columns, so it grows in both directions with the data. Its avenue from the plaza lengthens with it. **An empty section produces no district** and no road (the repo rule: render nothing).

**Text is never in 3D.** A building opens an HTML panel with the escaped renderers that exist today.

## Navigation (what the prototype does)

Isometric orthographic camera. Three ways to reach any district, each one action: the district menu, a click or tap on the ground or a building, and the arrow keys (Escape returns to the centre). A minimap shows where the camera is. The camera flies via the plaza along the avenue, and jumps when `prefers-reduced-motion` is on. Buttons are 44 px tall. Free orbit is not built (optional, off by default).

## Measurements

| What | Result |
|---|---|
| Lazy chunk, with the prototype | 478 kB raw, **122 kB gzip, 100 kB brotli** (Three.js tree-shaken by Vite) |
| Today's HTML CV bundle | 3.5 kB raw, unchanged because the city loads on demand |
| Draw calls | 15 (one instanced mesh per district), 10 on the phone-size view |
| Triangles | 650 (6 items) and 2,900 (40 items) |
| JS heap | 10 MB |
| Frame cost, CPU side | about 0.45 ms |
| Frame rate | 43 to 56 fps **on software rendering** (headless Chromium, SwiftShader), idle scene |

**Honest limit:** these were measured on a laptop with no GPU, in a headless browser. Draw calls, triangles and bundle size are exact. The frame rate says only that the scene is cheap; it is **not** a phone result. A real phone measurement is still missing and only the human can take it.

## Findings from the prototype

1. **Districts overlapped at 40 items.** A district's distance depended only on its own size, so perpendicular districts collided. Fixed in the prototype: the near edge of every district clears the largest district's half-size. Cost: one big district pushes the others away and the city gets sparse. Alternative if that looks bad: cap a district's footprint and add rows.
2. **The minimap must scale to the plan.** It used a fixed scale and lost districts at 40 items. Compute the scale from the plan's bounds.
3. **Category blocks in the leisure district are invisible.** Skills are grouped, but nothing separates the groups. Add a street gap between categories.
4. **Whole-district views get small at 40 items.** Zoom to the block or the building being looked at, not the district.
5. **Colour.** Hashed hues alone looked muddy. One base hue per district with a small hash variation reads better. Check contrast for the panels, not the buildings.
6. **The "others" diagonal is not tested.** There is no data for it. A district on a diagonal needs its own clearance rule; decide when T-412 says what it holds.
7. The picking and fly code works with instanced meshes, so a click maps to an item through `instanceId`. No extra libraries were needed.

## Proposed budgets (for T-413's CI gate and T-419)

- Lazy city chunk: **at most 160 kB gzip** (122 kB measured; the headroom is for picking, panels glue and Look 1 polish).
- The main chunk must not grow beyond a few hundred bytes.
- Draw calls at most 40; triangles at most 50,000; JS heap at most 100 MB.
- At least **30 fps on a mid-range phone**, to be confirmed on the human's phone before T-419 closes.

## Open for the human

1. Approve the mapping, navigation and budgets, or say what to change.
2. Try the prototype on a phone (`npm run dev -- --host`, then open `/spike.html?n=6` on the phone's browser) and report whether it feels easy and smooth.
3. T-412: what goes in "others", and which contact links are public.
