# The CV as a 3D city: design (T-411 spike)

Status: **proposed, for the human's review** (H1). Prototype: branch `spike/city-prototype` in `cv-public-vanilla` (throwaway, never merged), three rounds, last commit `2d45a46`. Try it: `git checkout spike/city-prototype && npm run dev -- --host`, then open `/spike.html?n=6` (a realistic CV) or `?n=40` (stress). Add `&touch=1` to see the touch labels on a laptop.

## Decisions taken (2026-12-29 to 2026-12-31)

- Same repo (`cv-public-vanilla`), Three.js as a lazy-loaded chunk. Look 1 (low-poly, procedural) first, Look 2 (landmarks) later.
- The HTML CV stays the default and the fallback, with a visible 3D on/off switch.
- Compact city, global view first, every section visible.
- **Data decisions (T-412, 2026-12-31):** email and phone stay private. The centre gets a "Contact me" house with a form, which mails the owner from the server, with abuse guards (T-214). No "others" district: languages stay in skills, and certifications and awards join the education district as `education.kind` (`DEGREE | CERTIFICATION | AWARD`). The address house is labelled "Location".

## The city

```
                 financial (experience)
                        |
   industrial ---- [ centre ] ---- campus
   (projects)    (about me)      (education)
                        |
                 leisure (skills)
```

The **centre** is a square with a cross of streets and four blocks of 2 x 2 lots. **Each district is a strip that touches one side of the centre square.** Its main street continues the centre's street, and the buildings stand on both sides of it. When a district has many items it gets more parallel streets, capped so it is never wider than the centre's side (otherwise neighbouring districts overlap). Beyond that it grows longer. A base street connects the parallel streets at the centre.

An empty section produces no district (the repo rule: render nothing). The city is deterministic: the same payload gives the same city, and colours come from a hash of the label.

### What each district shows

| Zone | Data | Building | Distance from the centre | Size |
|---|---|---|---|---|
| Centre | person | **houses with a triangle roof**, one per field: name, headline, location, summary, plus a **Contact me** house (form; email and phone are never shown). Unused lots stay bare ground | fixed order, in reading order | fixed |
| Financial | experience | **tall towers** | closer to now = closer to the centre; a current job comes first and is more saturated | height = months worked (capped) |
| Campus | education, certifications, awards | **small, wide, low buildings**, a smaller variant per `kind` | same rule | footprint = duration |
| Leisure | skills | **small square buildings with a flat roof slab** | the higher the level, the closer to the centre | footprint and height = level (4 steps) |
| Industrial | projects | **factories with three triangle roofs in a line** | same time rule | length and height = duration |

**Text is never in 3D.** A building opens an HTML panel with the existing escaped renderers.

## Navigation

### In the prototype
Overview first (the camera fits the whole city to the window). Hover shows a tooltip on a district with a mouse; touch devices show a label over every district all the time. A still click or tap on a district flies there. Inside a district a click on a building opens its panel, and a click on empty ground returns to the overview. A district menu, a minimap and the arrow keys (Escape = overview) give the same targets.

### Required in the final implementation (human, 2026-12-31)
| Gesture | Mouse | Touch |
|---|---|---|
| Zoom | wheel (zooms toward the pointer) | pinch with two fingers |
| Move (pan) | left button drag | two fingers dragging together at the same distance |
| Rotate around the centre | **right button drag, or Shift + left drag** (proposed) | **one-finger drag** |
| Travel to a district | click | tap |
| Back to overview | Escape, the Overview button, or a click on empty ground | the Overview button, or a tap on empty ground |

Also: keyboard `+` and `-` zoom, arrow keys cycle through districts, zoom limits (not closer than a single building, not farther than the whole city), `prefers-reduced-motion` jumps instead of flying, and a pointer that moves less than a few pixels is a click, never a drag.

**Conflict to decide:** you asked for a left-button drag to *move*, and earlier for a drag to *rotate*. The table gives the left button to moving and puts rotation on the right button (or Shift + left) on a mouse. Touch keeps the one-finger drag for rotation. Say if you prefer it the other way round.

## Data in the model that the map does not use yet

| Data | Today | Suggestion |
|---|---|---|
| Item order | The contract sorts experience, education and projects by `startDate` descending and forbids re-sorting in a frontend. The spike sorts by *end* date, because "closer to now" means the end. | Production uses the contract's order. If the city then looks wrong for long-running items, change the contract (a domain service task) instead of sorting in the client. |
| Email and phone | In the database; the public payload strips them (contract rule 5). The spike's houses use fake values. | **Decided: both stay private.** A "Contact me" form replaces them (T-214, T-423). `phone` is used by no service and stays unused. |
| Street address | Not in the model, only `location` (a city text). | **Decided:** label the house "Location". |
| Links (LinkedIn, GitHub), photo | Not in the model. | Not planned. Free centre lots stay available if wanted later. |
| Languages | A skill with a category such as Languages | **Decided:** stay in the skills district. |
| Certifications, awards | Not in the model | **Decided:** the education district, as `education.kind` (T-509, T-160, T-161). |
| Experience `location` and `description` | In the model | In the building's panel. |
| Education `fieldOfStudy` | In the model | Second line in the panel. |
| Project `description` and `repoUrl` | In the model | In the panel, the repo as a button; a small flag on the factory if a repo exists. |
| Skill `category` | Today only a sort key | Roof colour with a legend. Not a street, because that would break the level ordering. |
| Project `startDate` | Optional; undated projects sort last | They sit at the far end of the street. |
| Education `endDate` | Optional; null = still studying | The same "current" marker as work experience. |
| `createdAt`, `updatedAt` | In the database, not in the payload | An "updated on" sign in the centre, if wanted. |
| `id`, `version` | Internal | Never shown. |

## Measurements

| What | Result |
|---|---|
| Lazy chunk, round 3 prototype | 509 kB raw, **132 kB gzip** (122 kB in round 1) |
| Today's HTML CV bundle | 3.5 kB, unchanged because the city loads on demand |
| Draw calls | one body mesh per district plus one per roof type: under 25 |
| JS heap | about 10 MB |
| Frame cost, CPU side | under 1 ms |
| Frame rate | 43 to 56 fps **on software rendering** (headless Chromium, no GPU) |

**Honest limit:** this ran on a laptop with no GPU, in a headless browser. Weights and draw calls are exact. The frame rate only says the scene is cheap; it is **not** a phone result. A phone measurement is still missing, and only the human can take it.

## Findings from the prototype

1. A district's distance must clear its neighbours, and its width must not exceed the centre's side; otherwise perpendicular districts overlap.
2. With 40 items per section the skills street is very long (120 skills) and the overview gets small. A realistic CV looks right. Options if it matters: a cap with a "more" marker, or more parallel streets with smaller buildings.
3. The minimap must scale to the plan's bounds.
4. Touch labels crowd each other near the centre. Push them outward from the centre.
5. In a portrait phone the city is fitted to the width and leaves empty space above and below. A default rotation that makes the city taller helps.
6. Picking works with instanced meshes (instance id maps to a building). No extra libraries were needed.
7. There is no "others" district any more, so the centre's free corner is not needed.

## Proposed budgets (for T-413's CI gate and T-419)

- Lazy city chunk: **at most 180 kB gzip** (132 kB measured; the headroom is for panels, zoom and pan, and polish).
- The main chunk must not grow beyond a few hundred bytes.
- At most 40 draw calls, 50,000 triangles and 100 MB of JS heap.
- At least **30 fps on a mid-range phone**, to be confirmed on the human's phone before T-419 closes.

## Open for the human

1. Approve this design, or say what to change.
2. The rotate-versus-move conflict above.
3. A phone test of the prototype.
