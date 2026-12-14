# Specifications

What the car maintenance study materials must contain and how they must be formatted. The reasons behind these rules are in `DECISIONS.md` (referenced as D-NNN).

## 1. Deliverables

| File | Description | Status |
|---|---|---|
| `car-maintenance-outline.html` | Master outline: all chapters, sections and appendices | v1.1 (mild-hybrid section added, D-020) |
| `index.html` | Front page: chapter list linking into the outline, beside the interactive x-ray car (see §6) | v4 (front page, D-026; 2018–2024 Camry-style AWD sedan, D-021). `car-xray.html` redirects here; the V90 Cross Country v2 is archived in `deprecated/` |
| Section content | Full study text for each section, following the template in §3.3 | Not started |

## 2. Scope

- Gasoline (spark-ignition) passenger vehicles, including 48V mild hybrids (D-020, superseding D-001)
- Written for US readers: miles, US model years (D-020)
- Out of scope: diesel, full and plug-in hybrids, EVs; heavy trucks; motorcycles

## 3. Content structure

### 3.1 Chapters (D-002)

| # | Chapter | Anchor (D-007) | Sections |
|---|---|---|---|
| 1 | Foundations | — | 1.1–1.6 |
| 2 | Powertrain | Engine block | 2.1–2.12 |
| 3 | Drivetrain | Transmission | 3.1–3.7 |
| 4 | Chassis | Wheel corner | 4.1–4.6 |
| 5 | Electrical & Electronics | Battery | 5.1–5.10 |
| 6 | Body & Comfort | Body shell | 6.1–6.6 |
| A | Home-chapter register | — | Table |
| B | Master maintenance schedule | — | Table grouped by fluids / filters / wear items / inspections |
| C | Symptom index | — | Lists grouped by what the driver notices |

### 3.2 Chapter requirements

Every system chapter (2–6) must:
- Open with an anchor block naming the **anchor** and the **flow** (D-005)
- Order its sections outward from the anchor, following that flow
- Begin with a fundamentals section (N.1) where the chapter needs one

### 3.3 Section template (D-004, D-023)

When written out in full, each section covers:
1. What it does
2. Key components
3. Common implementations: the main designs in use, how they differ, which are most common on mainstream US cars
4. Key metrics: specs and measurements with units and typical ranges, and how to read or measure them
5. How it fails
6. Maintenance & intervals
7. DIY vs. shop

In the outline, sections list their components and topics. Each section in Chapters 2–6 then ends with two labeled lines, "Implementations:" and "Metrics:". Foundations (Chapter 1) sections are primers and skip both. Metric values are typical ranges, never a substitute for the vehicle's own specification (as with intervals, D-011).

### 3.4 Numbering and cross-references

- Sections are numbered `chapter.section` (for example 2.7). Appendices are lettered A–C.
- Cross-references use the format `→ N.N` (several: `→ 2.6, 2.7`; a range: `→ 2.5–2.7`).
- A part's home section covers it in depth. Anywhere else, it gets one line plus a cross-reference (D-006).
- Every cross-chapter placement must appear in Appendix A.

### 3.5 Appendix requirements

- **A:** columns for Part, Home, Also mentioned in, Reasoning
- **B:** columns for Item, Typical interval, Chapter, with the "follow your vehicle's schedule" disclaimer (D-011)
- **C:** each entry follows the pattern "symptom → likely causes → chapter refs" (D-012)

## 4. Format specification (D-010)

- One self-contained HTML5 file, starting with `<!DOCTYPE html>`
- Inline `<style>` only: no external CSS, fonts, images or JavaScript
- Minimal styling: system font stack, `max-width: 52rem`, plain bordered tables
- One look across every page (D-027): the x-ray model's two blues, navy `#0a1420` as the background and `#9cc4e4` for text and lines, plus mixes of the two for muted text (64%), rules (18%) and washes (7%); one font stack, weights 400 and 600, sizes 0.8125 / 0.9375 / 1 / 1.15 / 1.5 rem; corners 2px at most
- Print uses black on white
- Print: the contents list is hidden, and each chapter (`h2`) starts on a new page

### 4.1 Markup conventions

| Element / class | Use |
|---|---|
| `h2 id="chN"` / `id="appX"` | Chapter and appendix headings (contents-list link targets) |
| `h3 id="sN-M"` | Section anchors, linked from the front page (D-026) |
| `h3` | Numbered sections ("2.7 Ignition"); also the unnumbered subheadings in the contents box, the organizing principles and the Appendix C categories |
| `p.anchor` | Anchor and flow block at the start of a chapter |
| `span.xref` | Cross-references (`→ N.N`) |
| `p.note` | Disclaimers and explanatory notes |
| `p.sub` | Subtitle under the `h1` |
| `td.group` | Group header rows in appendix tables |
| `li` with a leading `<strong>Implementations:</strong>` or `<strong>Metrics:</strong>` | The last two lines of each section in Chapters 2–6 (D-023) |

## 5. Acceptance checklist

- [x] Every system chapter has an anchor block
- [x] Every section in Chapters 2–6 ends with an Implementations line and a Metrics line
- [x] Section numbers are sequential with no gaps
- [x] Every `→ N.N` points to a section that exists
- [x] Every part mentioned in two chapters is in Appendix A, and every "Also mentioned in" entry is actually mentioned there
- [x] Every Appendix B and C entry links to at least one chapter, and every Appendix C entry names its likely causes
- [x] The file opens offline with no console errors and prints cleanly
- [x] The contents-list links all resolve

## 6. Front page and interactive x-ray car (`index.html`)

The reasons for these requirements are in D-013, D-015 to D-017, D-019 and D-021 to D-024, and D-026 for the front page. D-014 and D-018 are superseded.

### 6.1 Format
- One self-contained HTML5 file with inline CSS and inline JavaScript. No libraries, fonts, images or network requests.
- Must open directly from disk (`file://`), with no server needed.

### 6.2 Layout
- System colors are muted so they sit beside the blues, and appear only as a 6px square beside each chapter number and in the car's highlight (D-027). Chapters are hairline-ruled rows, not boxes.
- Wide screens split about 40:60: a chapter panel on the left and the SVG drawing of the car on the right.
- The chapter panel lists all six chapters, numbered, each with its color (Chapter 1 in a neutral grey), name and a one-line description. A chapter opens to its sections; each section links to `car-maintenance-outline.html#sN-M` and lists, in the chapter's color, the parts of the car it covers. Below: links to the full outline and Appendices A–C, and the model's disclaimer.
- On narrow screens (under about 800px wide), the drawing sticks to the top of the screen and the chapter panel scrolls beneath it, so highlights stay visible while tapping.

### 6.3 Model
- Real-world units in meters: x points forward, y points up, z points sideways, with the origin at the car's center on the ground.
- A mid-size sedan (all-wheel-drive version) modeled on the 2018–2024 Toyota Camry (D-021, D-022): 4.88 m long, 1.84 m wide and 1.450 m tall (the AWD height), with a 2.825 m wheelbase, matching the official dimensions in `REFERENCES.md`. The origin is at the middle of the car's length; +z is the driver's (left) side.
- The camera starts in a ¾ front view from slightly above (azimuth 58°, elevation 24°) and orbits the car when the user drags (D-016). Elevation is limited to 3°–75°.
- The SVG viewBox is fixed and fitted to the drawing from every reachable angle, so the car never jumps in size or gets clipped while rotating.
- The body shell is two smooth volumes, a lower body and a greenhouse, meeting the hood and the trunk lid with crisp corners at the windshield base and the rear window base. It draws only feature lines plus a live outline recomputed for each view (D-017, D-019). Parts that sit on the body (glass, door lines, seams, mirrors, lights) are placed with the surface helpers `bodyPoint(x, v)`, `onBody(x, height, side)`, `bodyArc`, `bodyLine`, `bodyPanel`, `bodyPathXY` and `bodyPathXV`, never with raw coordinates.
- No part may poke out of the shell, and no part may run through another (D-024). Bulky parts are drawn through `solid()` so their volumes are recorded. `findPokingParts()` and `findClashes()` (run in the browser console) must both return `{}`.
- Cabin parts are placed from the `PKG` seating reference points (D-022).
- Every part is one data record: `{ id, sys, sec, label, lines }`, plus an optional `dynamic(eye)` that returns extra lines for the current view (the shell uses it for its live outline, D-019). `sys` is one of `powertrain | drivetrain | chassis | electrical | body`; `sec` is the part's home section in the outline (Appendix A placements apply); `lines` holds 3D polylines.

### 6.4 Interaction
| Input | Result |
|---|---|
| Hover or keyboard focus on a chapter | That system is drawn in its muted color with slightly thicker lines; everything else fades |
| Click or tap a chapter | Opens its sections and pins its system (click again to close and unpin) |
| Hover a section, or Tab to it | Emphasizes that section's parts in the drawing |
| Click a section | Opens that section in the outline |
| Hover a part in the drawing | Highlights the part's system and chapter, emphasizes the part, marks its section, and shows a tooltip with the part name and section |
| Click a part | Pins the part's system, opens its chapter and scrolls its section into view |
| `Esc` or a click on empty space | Clears the pin |
| Drag on the drawing (mouse, pen or touch) | Rotates the car; it doesn't change the pin or highlight |
| Arrow keys while the drawing has focus | Rotate (left/right 10°, up/down 5°) |
| Double-click, `Home` or "Reset view" | Returns to the default view |

- When the user has turned on reduced motion, transitions are switched off.
- Chapters are `<button>`s with `aria-expanded` and `aria-controls`; sections are ordinary links, so the keyboard order is chapter, its open sections, next chapter. A visually hidden live region announces only pin changes, so hovering stays silent. Screen readers hear "Chapter 2, Powertrain: making power" and "2.7 Ignition. In the car: Ignition coils & spark plugs".
- Only keyboard focus (`:focus-visible`) highlights, so a mouse click doesn't leave a highlight stuck on through focus.
- Known limitation: touch screens have no hover, so part tooltips don't appear there. Tapping a part pins its system and opens its chapter with the section marked.

### 6.5 Acceptance checklist
- [x] The drawing reads clearly as a car in a ¾ view from slightly above
- [x] Every chapter highlights the right parts, and only those parts; every section links to its anchor in the outline; clicking a part opens and marks its section
- [x] Every part's `sec` matches its home section in the outline and Appendix A
- [x] Hover, focus, pin, part hover and `Esc` all work
- [x] No console errors; works offline from `file://`
- [x] Usable at narrow widths
- [x] Dragging rotates smoothly; clicks still pin; the car stays inside the drawing at every angle
- [x] Arrow keys, `Home`, double-click and "Reset view" work; hovering parts still works after rotating
- [x] The body reads as a sedan from the side, front, rear and top; `findPokingParts()` and `findClashes()` return `{}`
- [x] The body shows no construction lines (no centerline, no mid-door rings); the outline follows the car from every angle; redraw stays under about 10 ms
- [x] Proportions match `REFERENCES.md` (length, wheelbase, height, track, wheel size), and the drivetrain shows the AWD layout: transaxle, transfer unit, propeller shaft, coupling, rear differential

## 7. Build log

| Date | Change |
|---|---|
| 2026-12-13 | Chose the top-level organization (system-based, flow of power) |
| 2026-12-13 | Chose the drill-down method (anchor + flow outward) and the home-chapter rule |
| 2026-12-13 | Built `car-maintenance-outline.html` v1: 6 chapters, 46 sections, 3 appendices |
| 2026-12-13 | Initialized the git repo; added `AGENT.md`, `DECISIONS.md`, `SPECS.md` |
| 2026-12-13 | Renamed `AGENT.md` to `CLAUDE.md` so Claude Code loads it automatically; added commit guidance |
| 2026-12-13 | Added decisions D-013 to D-015 and the spec for the interactive x-ray visualization (§6) |
| 2026-12-13 | Built `car-xray.html` v1: 34 parts across chapters 2–6, legend highlight, part hover tooltips, pinning, mobile layout; acceptance checklist §6.5 passed |
| 2026-12-13 | Added drag-to-rotate to `car-xray.html` (D-016): orbit camera, keyboard rotation, reset controls, fixed all-angle viewBox |
| 2026-12-13 | Rebuilt the x-ray body shell as a smooth surface (D-017); glass, doors, mirrors and lights now sit on it; lowered coils and intake under the new hood |
| 2026-12-13 | Smoothed the x-ray car's pipes, hoses and wiring with new shape helpers (tubes, curves, rounded boxes, cans, lofts) |
| 2026-12-13 | Collected Volvo V90 Cross Country reference data in `REFERENCES.md`: official dimensions, side/top profile traced from Volvo's measurement drawing, SPA chassis layout |
| 2026-12-13 | Rebuilt `car-xray.html` as a V90 Cross Country-style AWD wagon (D-018, supersedes D-014): traced body profile, transverse engine and AWD driveline, double-wishbone and integral-link suspension with the transverse leaf spring, rounded tires and housings; 36 parts |
| 2026-12-13 | Reworked the x-ray body as two volumes (lower body plus greenhouse) with a live view-dependent outline; feature lines only (D-019) |
| 2026-12-13 | Scope widened to 48V mild hybrids for US readers; added 5.5 Mild-hybrid (48V) system and renumbered 5.6–5.10 (outline now 47 sections); chose the 2018–2024 Toyota Camry as the next x-ray base car; archived the V90 model in `deprecated/` (D-020) |
| 2026-12-13 | Rebuilt `car-xray.html` as a 2018–2024 Camry-style AWD sedan (D-021): trunk volume added to the body, MacPherson front, double-wishbone rear, engine without a turbo with D-4S rails, battery under the hood; `REFERENCES.md` now holds Camry data; 36 parts |
| 2026-12-13 | Published to GitHub Pages as `edyjkim/car-maintenance-guide`; added `index.html` landing page; fixed the retired V90 page's outline link and reference-file comments |
| 2026-12-13 | Fitted the x-ray body to a measured side photo of the Camry (cowl and A-pillar base forward to 0.98, rear window base back to −1.78, raked tail, tighter arches) and rebuilt the cabin from SAE package points: H-points from published head and leg room; front seats sized from typical seat dimensions and the FMVSS 202a headrest height (D-022) |
| 2026-12-13 | Section template grows to seven parts with Common implementations and Key metrics; all 41 sections in Chapters 2–6 gain Implementations and Metrics lines, with variant lists folded into them (D-023) |
| 2026-12-13 | Added `findClashes()` and solid part volumes to the x-ray, widened `findPokingParts()`, and cleared every clash it found (engine 5 cm forward, rerouted exhaust, propshaft, A/C, fuel, brake and filler lines) (D-024); grilles placed via the surface; AWD roof height; keyboard-reachable parts list, quieter live region and screen-reader separators; removed unused helpers |
| 2026-12-13 | Outline fixes from the review: 1.2 links 48V safety to 5.5; Appendix A's "Also mentioned in" entries are now all real mentions; every Appendix C warning light names its causes. Docs: D-025 corrects D-008, D-019, D-020 and D-021; SPECS §6 cites the current decisions, documents `dynamic` and allows unnumbered `h3` subheadings; §5 checklist ticked; new open questions on the Camry rear suspension and an official side drawing |
| 2026-12-13 | The x-ray became the front page (`index.html`, D-026): chapters and linked sections on the left, the car on the right, about 40:60; outline sections got `id="sN-M"` anchors; `car-xray.html` now redirects |
| 2026-12-13 | One minimal look across the guide (D-027): both pages in the model's two blues, one font stack and type scale, 2px corners; muted system colors shown only as small squares and in the car's highlight; no glow; print stays black on white |
