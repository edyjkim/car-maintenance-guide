# Decisions Log

Decisions made while building the car maintenance study materials. Each entry records what was decided, the alternatives considered, and why. Add new entries at the bottom; if a decision is reversed, add a new entry that supersedes the old one instead of editing it.

Format: **D-NNN · date · status** (Accepted / Superseded by D-NNN / Proposed)

---

## D-001 · 2026-12-13 · Superseded by D-020
### Scope: gasoline passenger vehicles

The materials cover conventional gasoline (spark-ignition) cars. Diesel, hybrid and electric drivetrains are out of scope for now.

**Why:** the user set this scope. It keeps the powertrain chapter focused on spark ignition, fuel injection and gasoline emissions systems (catalytic converter, EVAP).

---

## D-002 · 2026-12-13 · Accepted
### Top-level organization: by system, following the flow of power

Chapters:
1. Foundations
2. Powertrain (making power)
3. Drivetrain (delivering power)
4. Chassis (controlling motion)
5. Electrical & Electronics
6. Body & Comfort

**Alternatives considered:**
- **By type of maintenance task** (fluids, filters, wear items, inspections, diagnosis). Practical for owners, but it scatters knowledge about a single system: brakes would appear in fluids, wear items and inspections.
- **By location on the car** (under the hood, under the car, at the wheels, cabin, exterior). Good for hands-on walk-arounds, but systems such as brakes span several zones and the approach teaches little about how parts interact.

**Why:** the system-based approach builds real understanding, has a natural order (each chapter depends only on earlier ones), and matches how service manuals and technician training are organized.

**Note:** the user's first list mixed physical systems (engine, transmission, suspension) with a cross-cutting layer (electronics). Electronics got its own chapter for shared concepts; system-specific sensors and modules stay in their system's chapter (see D-008).

---

## D-003 · 2026-12-13 · Accepted
### The rejected organizations return as appendices

- Appendix B: Master maintenance schedule (the "by task type" view)
- Appendix C: Symptom index (a diagnostic view)

**Why:** this keeps the practical strengths of the alternatives in D-002 without giving up the system-based backbone. Each appendix entry links back to its home chapter.

---

## D-004 · 2026-12-13 · Accepted (refined by D-023)
### A standard template for every section

1. What it does
2. Key components
3. How it fails (wear patterns, failure modes, symptoms)
4. Maintenance & intervals
5. DIY vs. shop (difficulty, tools, safety)

**Why:** consistency makes the material easier to study and compare across systems. Fields 3 and 4 also supply the content for Appendices B and C.

---

## D-005 · 2026-12-13 · Accepted
### Drill-down method: start at an anchor, then follow the flow outward

Each chapter starts from one **anchor** part. Coverage moves outward to the systems that serve the anchor, and each system is traced from where it meets the anchor to its far end.

**Origin:** the user proposed working from the core part outward through the parts that attach to it (for example, the engine block first, then everything attached to it).

**Refinement:** following only physical attachment breaks down in two ways:
1. Systems spread out from the core. The fuel system touches the engine only at the injectors (the pump and tank are at the rear), and the radiator is at the front. Following bolts alone splits these systems apart.
2. Some parts mount on one system but belong to another. The alternator, A/C compressor and power steering pump bolt to the engine but are electrical, HVAC and steering parts.

Problem 1 is solved by moving from the anchor to the systems that serve it. Problem 2 is solved by D-006.

---

## D-006 · 2026-12-13 · Accepted
### Home-chapter rule

Every part has exactly one home chapter, where it is covered in depth. Anywhere else, it gets a one-line mention and a cross-reference written as `→ N.N`. Contested placements are recorded in Appendix A (Home-chapter register).

**Why:** this prevents duplicated or contradictory coverage, and gives each part one place to look it up.

---

## D-007 · 2026-12-13 · Accepted
### Anchor for each chapter

| Chapter | Anchor | Flow |
|---|---|---|
| 2 Powertrain | Engine block | Short block → long block → systems that feed it → systems that keep it alive → attachments |
| 3 Drivetrain | Transmission | Follow power from engine to wheels: input → transmission → output → differential → AWD → controls |
| 4 Chassis | Wheel corner (hub + knuckle) | Mounting base → corner → trace each system inward toward the cabin |
| 5 Electrical | Battery | Follow the electricity: storage → starting/charging → distribution → loads → control → diagnostics |
| 6 Body & Comfort | Body shell | Structure → closures → glass → HVAC → interior → finish |

**Why the wheel corner for Chassis:** the chassis has no single central part the way the powertrain has the engine block. The hub and knuckle are the one place where suspension, steering, brakes and tires all meet, so each of those systems can be traced inward from it (for example brakes: rotor and caliper → lines → master cylinder → booster → pedal).

---

## D-008 · 2026-12-13 · Accepted (section pointer corrected by D-025)
### Specific home-chapter placements

The full list is kept in Appendix A of `car-maintenance-outline.html`. The main rulings:

- **The part's job decides its home, not where it mounts.** Alternator → 5.4, starter → 5.3, A/C compressor → 6.4, power steering pump → 4.4, heater core → 6.4.
- **The flywheel/flexplate goes in Drivetrain (3.3)** because it works as a unit with the clutch or torque converter.
- **Sensors go with the system they measure.** MAF/MAP → 2.5, crank/cam position and knock → 2.7, O2 → 2.8, coolant temperature → 2.10, wheel speed → 4.5. General sensor, ECU and network theory goes in 5.7.
- **Engine control is split in two.** Module concepts go in 5.7, and engine control strategy (fuel trims, misfires) goes in 2.12.

---

## D-009 · 2026-12-13 · Accepted
### Powertrain supporting systems follow the four-stroke cycle

Sections 2.5–2.8 go in the order air intake → fuel → ignition → exhaust, followed by lubrication (2.9) and cooling (2.10).

**Why:** the order matches the intake, compression, power and exhaust strokes taught in 2.1. That reinforces the core concept and gives the sequence a clear reason.

---

## D-010 · 2026-12-13 · Accepted
### Output format: one minimally styled HTML file

The master outline is `car-maintenance-outline.html`. It is self-contained, with inline CSS, no JavaScript and no external assets. The styling is a system font, a column about 52rem wide, plain bordered tables and a contents list. When printed, each chapter starts on a new page.

**Why:** the user asked for minimally styled HTML.

---

## D-011 · 2026-12-13 · Accepted
### Maintenance intervals are typical ranges with a disclaimer

Appendix B gives typical ranges for modern gasoline cars (for example, oil every 5,000–10,000 mi or per the oil-life monitor). It tells readers to follow their vehicle's own schedule, and the "severe" schedule where it applies.

**Why:** real intervals vary by manufacturer, engine and driving conditions. Ranges help readers get oriented without pretending to be exact.

---

## D-012 · 2026-12-13 · Accepted
### The symptom index is organized by what the driver notices

Categories: noises, vibrations, smells, leaks (by color), exhaust smoke, warning lights, handling and drivability, starting problems.

**Why:** people start diagnosing from what they notice, not from which system is at fault.

---

## D-013 · 2026-12-13 · Accepted
### Interactive x-ray visualization: a simple 3D model projected to SVG with plain JavaScript

A new deliverable, `car-xray.html`, shows a generic car as an x-ray wireframe in a ¾ view from slightly above, next to a legend of the five system chapters (2–6). Hovering a legend item highlights that system in the car.

The car is modeled in real-world units (meters) from simple shapes (boxes, cylinders, paths, a body shell built from cross-sections). About 60 lines of plain JavaScript project the 3D points to 2D with a fixed perspective camera and draw the result as SVG paths.

**Alternatives considered:**
- **Hand-drawn SVG in a fixed view.** No code is needed to draw it, but drawing a believable ¾ car with correct perspective by hand is hard, and every tweak means redrawing.
- **A Three.js 3D scene.** Real 3D with rotation built in, but it adds an external library and is heavy for a line drawing.

**Why:** in an x-ray drawing every line is visible, so there is no need to work out which parts hide others, and that is the difficult part a 3D library normally handles. A small projection function is enough, and it keeps the file self-contained. SVG makes hover and highlighting simple, and because the model is 3D, rotation can be added cheaply later.

**Exception to D-010:** this file may contain inline JavaScript. D-010's "no JavaScript" rule still applies to the outline.

---

## D-014 · 2026-12-13 · Superseded by D-018
### The generic car uses a front-engine, rear-wheel-drive layout

The engine is mounted lengthwise, with the transmission behind it, a driveshaft down the middle, and a rear differential and axle shafts.

**Alternative considered:** front-wheel drive with a sideways-mounted engine (a transaxle), which matches most real cars.

**Why:** with RWD the Drivetrain chapter's flow (engine → transmission → driveshaft → differential → wheels) can be seen as one continuous path. With a transaxle, the whole drivetrain is packed into the engine bay and hard to tell apart. Section 3.1 already teaches both layouts.

---

## D-015 · 2026-12-13 · Accepted
### The visualization is a standalone page with a dark blueprint style

- A separate file (`car-xray.html`), not embedded in the outline
- Dark navy background, thin pale x-ray lines, one accent color per system, and a soft glow on the highlighted system

**Why:** the dark style gives the classic x-ray/blueprint look and makes the highlighted system stand out. Keeping the page separate means the outline stays free of JavaScript and minimally styled (D-010).

---

## D-016 · 2026-12-13 · Accepted
### Drag to rotate the x-ray car

The camera orbits the car. Dragging sideways changes the viewing angle around the car, and dragging up or down changes the height. Arrow keys do the same when the drawing has keyboard focus. Double-click, the Home key or a "Reset view" button returns to the default ¾ view.

- **Grab-the-car direction:** the part of the car under the pointer moves with the drag, which matches common 3D viewers.
- **Height is limited to 3°–75°.** Below 3° the camera would look from under the ground. At 90° (straight down), "up" on screen has no defined direction.
- **The viewBox is fixed and fitted to every reachable angle** (sampled every 10° around the car at four heights), so the car never jumps in size or gets clipped while rotating. The cost is that the default view is drawn a little smaller than before.
- **A press becomes a drag only after it moves 4 px.** Ordinary clicks still pin systems, and the click that ends a drag is ignored, so rotating never changes the pin.
- **`touch-action: none` on the drawing,** so a finger drag rotates the car instead of scrolling the page. On phones the page still scrolls by dragging the legend area.

**Why:** D-013 chose a real 3D model partly so rotation could be added cheaply. Re-projecting all 3,604 points takes under 1 ms per frame, so no rendering library is needed.

---

## D-017 · 2026-12-13 · Accepted
### Smooth body surface, with body-mounted parts placed on it

The body shell is a smooth surface instead of six-point cross-sections joined by straight lines:
- **Along the length:** 15 stations (heights, half-widths, roof crown) are interpolated with monotone cubic curves (PCHIP). These are smooth but never overshoot the station values, so the roofline and nose don't develop bumps. Narrow end stations round the nose and tail when seen from above.
- **Across:** each cross-section is a smooth curve (Catmull-Rom) through six control points: sill, widest point, beltline, roof/hood edge, crown and centerline. The far side is mirrored so the crown is smooth.
- **Addressing:** any point on the shell is `(x, v)`: v = 1 at the sill, 0.6 at the beltline, 0.4 at the roof/hood edge, 0 at the centerline, and negative on the far side. `onBody(x, height, side)` finds the point at a given height on the side.
- **Same line budget:** six cross-section rings plus five lengthwise lines and two lower edges, about what the boxy shell had. The extra points go into smoothness, not more lines, to keep the x-ray readable.

**Body-mounted parts use the surface helpers, never raw coordinates.** This covers glass, door and pillar lines, the hood and trunk seams, mirrors, headlights and taillights. They follow the shell automatically when stations are tuned.

**Hood clearance:** the new hood is slightly higher (about 0.98–1.03 m over the engine). The ignition coils and intake plenum were lowered so nothing pokes through. `findPokingParts()` in the page script re-checks this from the browser console.

**Why:** the user asked for a less boxy, slightly more realistic car. A real 3D model and rendering library were rejected again (see D-013); a stylized smooth wireframe is enough for study material.

---

## D-018 · 2026-12-13 · Superseded by D-020
### The x-ray car is modeled on a Volvo V90 Cross Country (AWD, transverse engine)

Supersedes D-014. The generic rear-wheel-drive sedan is replaced by a mid-size all-wheel-drive wagon with the proportions and mechanical layout of a Volvo V90 Cross Country (SPA platform). The measured data is in `REFERENCES.md`.

- **Body:** 17 stations taken from a side and plan profile traced off Volvo's own measurement drawing and calibrated to the official length (4.959 m) and wheelbase (2.941 m). It has the long hood, flat roof, steep tailgate, roof rails, black wheel-arch and sill cladding, and tail lamps that run down the rear pillars.
- **Layout:** a transverse inline-four with the transaxle on its left end, an angle gear (power take-off) on the transaxle, a two-piece propshaft, an electronically controlled coupling and a rear drive unit. The right front axle runs through the angle gear. Double-wishbone front (spring above the upper arm) and integral-link rear with a transverse composite leaf spring. Saddle fuel tank under the rear seat; 12V battery under the cargo floor.
- **Parts:** two new parts, `awd` (3.6) and `trim` (6.6, cladding, bumpers and roof rails). The axle shafts move from 3.5 to 3.4 (CV axles), and the clutch part becomes the flexplate and torque converter (3.3). 36 parts in all.
- **Shapes:** housings are rounded boxes, lofts or extruded profiles, and pipes, hoses and wires are smooth curves or tubes (helpers `tube`, `smooth`, `roundedBox`, `can`, `loftX`, `loftZ`, `extrudeX`, `extrudeZ`, `ring`). Tires have rounded sidewall profiles and the rims are dished.

**Alternatives considered:** keep the generic RWD sedan (D-014); or trace the real car's styling in detail.

**Why:** the user asked for the model to follow a real car, using real diagrams. AWD still shows the Drivetrain chapter's flow end to end, transmission → angle gear → propshaft → coupling → rear differential → wheels, and it covers both front-wheel-drive parts (transaxle, CV axles) and rear-wheel-drive parts (driveshaft, center bearing, differential). That's more of chapter 3 than D-014's layout showed. Proportions and layout are borrowed, but logos, the grille design and other styling details are not copied. The page describes the car as "modeled on" the V90 Cross Country.

**Source note:** Volvo's OEM parts-diagram site sits behind a bot check, so it wasn't used. The owner's-manual dimension drawing and Volvo's SPA chassis factsheet were enough.

---

## D-019 · 2026-12-13 · Accepted (extended to a sedan by D-021)
### The body is two volumes with a live outline, and draws only feature lines

Refines D-017 and D-018. The single smooth cross-section blended the hood into the roof, so the windshield base had no corner. Its construction lines (top centerline, mid-door rings, a continuous roof/hood edge) read as seams and extra pillars.

- **Two volumes:** a *lower body* from nose to tail (sill → widest point → shoulder crease → top edge), whose top edge is the hood edge at the front and the beltline further back; and a *greenhouse* that sits on the beltline from the windshield base (`XG0`) to the tail. In front of `XG0` a hood deck spans the two edges. At `XG0` the greenhouse section equals the hood section, so they meet with a crisp corner. Stations: `LOWER`, `DECK`, `GREEN`. The shoulder crease and the beltline are section corners; everything else is smooth.
- **Addressing keeps `(x, v)`:** v = 1 sill, 0.7 shoulder crease, 0.6 hood edge / beltline, 0.4 roof edge (greenhouse only), 0 centerline. Existing helpers (`bodyPoint`, `onBody`, `bodyArc`, `bodyLine`, `bodyPanel`, `bodyPathXY`, `bodyPathXV`) keep working.
- **Feature lines only:** nose and tail faces, sill and wheel arches, shoulder crease, hood edge/beltline, A-pillar/roof rail/D-pillar, windshield base. The top centerline, the mid-door rings and the separate hood side seams are gone.
- **Live outline:** the surface is sampled once (points and normals, in patches split at the corners and the windshield base). On every redraw, marching squares find where the surface turns away from the camera, and that outline is drawn as part of the body. A part can now carry a `dynamic(eye)` function whose lines are added at draw time. Redraw stays about 5 ms.

**Alternative considered:** fix the lines on the old surface (remove the construction lines, merge belt and crease, add pillars). It's quicker, but it keeps the soft windshield corner and has no outline.

**Why:** the user found the body shape strange. In technical illustration, the outline and a few character lines carry the shape, not construction lines.

---

## D-020 · 2026-12-13 · Accepted (dimensions corrected by D-025)
### Scope adds 48V mild hybrids; US readers; the x-ray car becomes a 2018–2024 Toyota Camry

Supersedes D-001 (scope) and D-018 (base car). Partly answers the target-audience question (region only).

- **Scope:** gasoline passenger cars, including 48V mild hybrids. A mild hybrid is still a gasoline car with a belt starter-generator, a small 48V battery and a DC-DC converter. Its maintenance is nearly the same, so it fits without restructuring. Full hybrids, plug-in hybrids, EVs and diesel stay out: they change the drivetrain, cooling and safety content throughout.
- **Outline:** new section 5.5 *Mild-hybrid (48V) system*, placed after charging because it does both starting and charging. Old 5.5–5.9 become 5.6–5.10, with every reference and the x-ray `sec` values updated. One-line mentions were added in 1.2, 2.11, 5.2, 5.3 and 5.4; Appendix A has rows for the starter-generator and the 48V battery and DC-DC converter; Appendix C has a stop-start restart symptom.
- **Readers:** US market. Intervals stay in miles (Appendix B already uses them). Most US mild hybrids are premium models, so 5.5 stays generic rather than tied to one car.
- **Base car for the x-ray:** Toyota Camry, 8th generation (XV70, US model years 2018–2024, GA-K platform), gasoline 2.5 L four-cylinder (A25A-FKS) with the 8-speed UB80E automatic. Front-wheel drive, with AWD offered from the 2020 model year. Wheelbase 2,820 mm, length 4,880–4,910 mm, width 1,840 mm, height 1,445 mm. A sedan with the most common layout, a conventional automatic, and very wide parts and repair coverage. The 2025 Camry is hybrid-only, so the year range is pinned.
- **Still to confirm before the rebuild:** rear suspension type (described as multi-link or double wishbone in different sources), injection type (port plus direct), track widths, 12V battery location, and an official dimension drawing.
- **The V90 model is kept, not deleted:** `deprecated/car-xray-v90cc.html` and `deprecated/REFERENCES-v90cc.md`, copied at commit 1423527. The archived page keeps the old section numbers.

**Alternatives considered:** full hybrids included, with a gasoline/hybrid toggle on the Camry (more relevant to US buyers, but a different drivetrain and safety content throughout); a European base car (VW Golf 8 with a 48V option), which doesn't fit US readers; keeping the V90 Cross Country (now mostly a mild hybrid, but atypical suspension and battery placement, and hard to research).

**Why:** the user widened the scope to mild hybrids for relevance, chose US readers, and picked the recommended car: popular enough for diagrams and parts information, and generic enough to have all the common features.

---

## D-021 · 2026-12-13 · Accepted (profile refined by D-022; rear springs qualified by D-025)
### The x-ray car is rebuilt as a 2018–2024 Camry sedan (AWD version)

Implements D-020. Measurements and sources are in `REFERENCES.md`.

- **Body:** the two-volume surface (D-019) gains a rear volume. The greenhouse now runs from the windshield base (`XG0` = 0.80) to the rear window base (`XR0` = −1.58), meeting the hood and the trunk lid with crisp corners. Stations: `LOWER`, `HOOD`, `TRUNK`, `GREEN`. The roof edge line becomes A-pillar, roof edge and C-pillar; the shell adds a rear-window base line, and the outline grid has a trunk patch.
- **Proportions:** official length, width, height, wheelbase, overhangs, track, ground clearance and tire size. The side profile (hood, cowl, windshield header, rear window base, beltline) is estimated, because no public side-elevation drawing could be opened. Estimates are marked in `REFERENCES.md`.
- **Mechanicals:** transverse 2.5 L four-cylinder without a turbo (intake at the front, exhaust manifold and close-coupled catalyst at the back), with port and direct fuel rails (D-4S); 8-speed automatic transaxle; MacPherson strut front; double-wishbone rear with separate coil springs and forward-set dampers; steering motor on the rack; battery under the hood at the left rear, behind the air box; AWD transfer unit, propeller shaft, electromagnetic coupling ahead of the rear differential; saddle fuel tank under the rear seat; transverse rear muffler with two outlets; trunk floor instead of a cargo floor.
- **Kept as the AWD version:** FWD is more common, but AWD keeps 3.5 and 3.6 visible in the x-ray. The page says "all-wheel-drive version".
- **Removed:** turbocharger and intercooler, roof rails and cladding, tailgate, panoramic roof, rear leaf spring, and the battery in the cargo area.

**Why:** D-020 chose the Camry as a popular, generic, well-documented base car for US readers.

---

## D-022 · 2026-12-13 · Accepted
### The x-ray body is fitted to a measured side photo, and the cabin is built from SAE package points

Refines D-021. The estimated side profile made the cabin look too short and the tail too upright, and the seats were placed by eye.

- **Body:** a CC0 side photo of an XV70, scaled by the official wheelbase, gave the profile (`REFERENCES.md`, "Body profile"). The windshield and A-pillar base move forward to `XG0` = 0.98 (from 0.80) and the rear window base back to `XR0` = −1.78 (from −1.58). The hood and front face are taller, the deck slopes gently to a spoiler lip, and the tail is raked. The wheel arches tighten to `ARCH_R` = 0.385 (from 0.43) and the sill drops to 0.175. Glass, doors, mirror, wipers, lights, grilles, bumper lines and the fuel door follow the photo. The trunk opening's bottom edge is now a surface arc (it used to dip to the centerline).
- **Cabin:** a `PKG` block holds the SAE J1100 points: floor, firewall, accelerator heel point, front and rear H-points, occupant centerlines and backrest angles. The front and rear H-points are solved from Toyota's published head room and leg room against the measured roof. Seats are built around the H-points from typical mid-size seat dimensions: cushion 0.50 m deep and wide, backrest 0.46 m wide and about 0.6 m tall, and a separate 0.26 m headrest on posts whose top sits 0.80 m above the H-point along the backrest (the FMVSS 202a minimum). The base sits on rails, not as a solid block. The steering wheel, dash, console, shifter, OBD port, kick-panel modules, HVAC box, brake booster and master cylinder are placed relative to these points. A parcel shelf is added under the rear window.
- **Fuel tank:** sits under the rear cushion with its top at 0.345. The propshaft drops slightly to pass under the tank's notch.

**Alternatives considered:** keep the estimates and move points by eye (rejected: that caused the problem); buy a dimensioned blueprint (rejected: not freely licensable).

**Why:** proportions and part positions should come from measurements or published figures, so that later changes stay anchored and checkable.

---

## D-023 · 2026-12-13 · Accepted
### The section template adds common implementations and key metrics

Refines D-004. The template now has seven parts:

1. What it does
2. Key components
3. **Common implementations:** the main designs in use (for example MacPherson strut, double wishbone, multi-link), how they differ, and which are most common on mainstream US cars
4. **Key metrics:** the specs and measurements that describe the components, with units and typical ranges, and how to read or measure them
5. How it fails
6. Maintenance & intervals
7. DIY vs. shop

- **In the outline:** every section in Chapters 2–6 ends with two labeled lines, "Implementations:" and "Metrics:". Variant lists that used to sit among the topics (suspension designs, battery types, differential types, headlight types and similar) moved into the Implementations line, so nothing is listed twice.
- **Foundations** (Chapter 1) sections are primers and skip both parts.
- **Metric values** are typical ranges and always come with a pointer to the vehicle's own specification, the same principle D-011 applies to intervals.

**Alternatives considered:** fold variants into Key components (rejected: readers compare designs across cars, so variants deserve their own slot); a separate specs appendix (rejected: metrics make most sense next to the parts they describe).

**Why:** knowing which design a car uses, and what numbers describe it, is what lets a reader match generic material to their own vehicle and read a spec sheet or service manual.

---

## D-024 · 2026-12-13 · Accepted
### The x-ray checks parts against each other, not only against the body

The review found a dozen places where parts ran through each other: the transmission mount inside the battery, the right CV axle and the transfer unit inside the engine, the fuel line through the block, the alternator in the intake plenum, the front sway bar through the catalytic converter, the propshaft through the steering rack, A/C lines through the radiator and the expansion tank, the filler neck through the rear seatback and a wheel, and others. `findPokingParts()` couldn't see any of them: it only checked the top of the body and skipped every Body-system part.

- **Solid volumes:** bulky parts are drawn through `solid(part, helper, ...args)`, which draws exactly what the helper draws and records the volume it encloses (box, cylinder, pipe, can, loft or extruded profile). The wheels record their whole volume.
- **`findClashes()`** samples every part's lines at least every 2 cm and lists each pair of parts where a line of one runs more than 1 cm inside a solid of the other. Pairs that really are bolted together or nested (the axle shaft through the transfer unit, a hub inside its wheel, the HVAC unit inside the dash) are listed in `CLASH_OK`, each with a reason.
- **`findPokingParts()`** now also checks the sides, the ends and a 12 cm ground clearance, and includes the seats and the HVAC unit.
- **Fixes:** the engine and transmission moved 5 cm forward (the transfer unit fits behind them), with the belt, pulleys, mounts, alternator and A/C compressor moved to match. The catalytic converter now drops ahead of the rack, and the front pipe and propshaft pass under the rack, sway bar and a lowered front cradle. The A/C lines go round the radiator's side tank and outboard of the expansion tank. The fuel line goes round the end of the engine to rails on the intake side. The brake line passes outboard of the tank. The filler neck goes outboard of the seatback and over the wheelhouse. The rear subframe moved behind the seatback. The junction box moved under the dash, and the exhaust moved inboard of the rear control arms. Both checks return `{}`.

**Alternative considered:** bounding boxes around whole parts. That's simpler, but a wiring harness or brake line spans half the car, so its box would clash with everything.

**Why:** the drawing teaches where parts live; a part drawn inside another teaches the wrong layout, and only a check catches these as the model changes.

---

## D-025 · 2026-12-13 · Accepted
### Corrections to earlier entries

Old entries aren't rewritten, so these corrections are recorded here and flagged in each entry's status line.

- **D-008:** ECU, sensor and network theory and module concepts go in **5.8 Control layer**. D-008 says 5.7, which was right until D-020 inserted 5.5 and renumbered Chapter 5; 5.7 is now Lighting.
- **D-019:** written for the wagon (greenhouse from the windshield base to the tail, `DECK` stations). D-021 extended it to the sedan: the greenhouse ends at the rear window base (`XR0`), the `TRUNK` stations add the lid, and the hood stations are named `HOOD`. The two-volume approach and the `(x, v)` addressing are unchanged.
- **D-020:** the Camry dimensions are wheelbase **2,825 mm** and length **4,879–4,895 mm** by trim, as in `REFERENCES.md` and the model. D-020's 2,820 mm and 4,880–4,910 mm were rounded or came from other markets.
- **D-021:** separate rear coil springs are likely but not confirmed by a source; the model draws them that way. Added to the open questions.

**Why:** the review found these entries no longer matched the outline, the references or the model.

---

## D-026 · 2026-12-13 · Accepted
### The x-ray car is the front page and the way into the text

The x-ray moves from its own page (`car-xray.html`) to `index.html`, replacing the plain landing page. On wide screens the page splits about 40:60: the guide's chapters on the left, the car on the right.

- **Left panel:** all six chapters as a numbered list (the numbers matter: chapters follow the flow of power), Foundations included even though nothing in it is drawn. A chapter opens to its sections, and every section links to its place in the outline (`car-maintenance-outline.html#sN-M`). Sections that have parts in the car list them in the chapter's color. Links to the full outline, the three appendices and the model's disclaimer sit below.
- **Linking both ways:** opening a chapter highlights its system in the car; pointing at or focusing a section emphasizes its parts; pointing at a part marks its section, and clicking a part opens its chapter and scrolls its section into view.
- **The old parts panel and legend are gone;** the chapter list does both jobs. `car-xray.html` stays as a redirect so old links work.
- **Section titles are copied** into the page's `OUTLINE` list, because a page opened from disk can't read the outline file. CLAUDE.md asks for both to be updated together.

**Alternatives considered:** keep the landing page and link to the x-ray (the car stays a side feature, and the text is two clicks away); embed the car in the outline (the outline must stay free of JavaScript, D-013).

**Why:** the user wants the 3D model to be the way into the text; seeing where a part lives and opening the section about it should be one step.

---

## D-027 · 2026-12-13 · Accepted
### One minimal look: the model's two blues, sharp corners, one typeface

Refines D-010 and D-015. The outline was black on white, and the front page used its own panel color, a whiter text color, rounded cards and bright filled chapter badges.

- **Palette:** the x-ray model's two blues everywhere: navy `#0a1420` as the background and `#9cc4e4` for text and lines. Muted text, rules and hover washes are mixes of the two (64%, 18%, 7%), not new colors. The outline uses the same palette on screen and black on white in print.
- **Corners:** 2px at most. The chapter list is hairline-ruled rows instead of rounded boxes.
- **Type:** one system font stack on every page, weights 400 and 600, and one short scale (0.8125, 0.9375, 1, 1.15 and 1.5 rem).
- **System colors** are muted to sit beside the blues and appear only as a small square beside each chapter number and in the car when a system is highlighted. The glow is gone.

**Alternative considered:** drop the system colors and highlight in plain blue. It's simpler, but colors still help tell one system's parts from another's in a busy wireframe; muting them keeps that without making them loud.

**Why:** the user asked for one consistent, minimal look that uses the model's two blues, sharper corners, one typeface and much quieter color keys.

---

## Open questions

- **Target audience:** new car owners, aspiring technicians or exam prep? This sets the depth of each section, and it is still undecided. (Region is settled: US readers, D-020.)
- **Glossary:** should there be a glossary appendix?
- **Full hybrids, plug-ins and EVs:** a possible later extension (48V mild hybrids are in scope, D-020).
- **Section content format:** does each section become its own HTML page, or stay in a single document?
- **Camry rear suspension details:** are the rear coil springs separate from the dampers (likely, unconfirmed), and how much of the AWD rear (adapted from the RAV4) differs from the FWD car? A Toyota service-manual diagram would settle it.
- **Official side-view drawing:** the body profile comes from a photo scaled by the wheelbase (D-022). An official dimensioned side drawing would confirm the roof, hood and deck heights.
