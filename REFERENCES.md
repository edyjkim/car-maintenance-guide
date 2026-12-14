# References: Toyota Camry (XV70, US 2018–2024)

Reference data for the x-ray car in `index.html` (the x-ray front page) (D-020, D-021). It records proportions and layout only: no Toyota logos, grille design or other styling are copied, and the page says the car is "modeled on" the Camry. The earlier Volvo V90 Cross Country data is in `deprecated/REFERENCES-v90cc.md`.

Model coordinates: meters; x forward with x = 0 at the middle of the length (front bumper at +2.44, rear at −2.44); y up from the ground; z sideways, +z on the driver's (left) side.

## Sources

- **[US21]** Toyota, *2021 Camry Product Information* (US spec tables), via a mirror: https://www.autoevolution.com/pdf/news_attachements/2021-toyota-camry-upgraded-with-70-inch-touchscreen-more-safety-features-149496.pdf
- **[UK]** Toyota UK, Camry Hybrid full release, April 2021 (same body; the only official overhang figures): https://media.toyota.co.uk/wp-content/uploads/sites/5/pdf/210415M-Camry-Full-Release.pdf
- **[AWD]** Toyota pressroom, Camry and Avalon AWD launch, Nov 2019: https://pressroom.toyota.com/toyota-gains-more-traction-on-the-road-and-in-the-sedan-segment-with-the-launch-of-camry-and-avalon-all-wheel-drive-models/
- **[LAUNCH]** Toyota pressroom, 2018 Camry launch, Jan 2017: https://pressroom.toyota.com/2017-naias-detroit-toyota-camry/
- **[WIKI]** Toyota Camry (XV70): https://en.wikipedia.org/wiki/Toyota_Camry_(XV70)
- Battery location: a DIY guide (https://www.paulstravelpictures.com/2018-2022-Toyota-Camry-12V-Automotive-Battery-Replacement-Guide) and a repair-procedure site (https://openlaborproject.com/portal/toyota/camry/2021/2.5l-i4/fwd/repair/battery/), not Toyota documents.
- Exhaust manifold direction: Motor Fan on the A25A family (https://motor-fan.jp/?p=782090).
- Fuel tank position: NHTSA recall 20V-012 instructions (https://static.nhtsa.gov/odi/rcl/2020/RCRIT-20V012-5271.pdf).
- **[PHOTO]** Side photo of a 2021+ Camry (XV70) by "Retired electrician", CC0, Wikimedia Commons: https://commons.wikimedia.org/wiki/File:Moscow,_Toyota_Camry_(XV70)_black,_Oct_2025_01.jpg. Viewed in the browser for measurement only; not copied into the repo.
- **[FMVSS 202a]** US Federal Motor Vehicle Safety Standard 202a, head restraints (minimum height 800 mm above the H-point for front outboard seats).
- **[SAE]** SAE J1100, *Motor Vehicle Dimensions*: definitions of the H-point (seating reference point), accelerator heel point, effective head room (H61/H63) and leg room (L34/L51).

## Official dimensions

| Item | Value | Model | Source |
|---|---|---|---|
| Length | 4,879 mm (LE, XLE); 4,895 mm (SE, XSE); 4,885 mm (UK) | 4.88 m | US21, UK |
| Width (without mirrors) | 1,839–1,840 mm | 1.84 m | US21, UK |
| Height | 1,445 mm (FWD); 1,450 mm (AWD) | roof peak 1.450 m, the AWD figure (the photo, of a FWD car, measures 1.445 m) | US21 |
| Wheelbase | 2,825 mm | `AXLE_F` 1.47, `AXLE_R` −1.355 | US21, UK |
| Front / rear overhang | 975 / 1,085 mm | from the axles to ±2.44 | UK |
| Track, front / rear | 1,580–1,590 / 1,590–1,605 mm by grade and drive | `WHEEL_Z` 0.795 (one value for both axles) | US21 |
| Ground clearance | 145 mm, all 4-cylinder grades | sill bottom 0.19–0.20 m | US21, UK |
| Tires | 205/65R16, 215/55R17, 235/45R18, 235/40R19: all about 334–336 mm radius | `WHEEL_R` 0.334 (drawn as 235/45R18) | US21 |
| Fuel tank | 15.8 gal FWD (flat); 14.4 gal AWD (saddle) | AWD saddle tank | US21, AWD |
| Model years | 2018–2024 (US); facelift for 2021 | — | WIKI |

## Mechanical layout

| Item | Value | Source |
|---|---|---|
| Platform | TNGA GA-K | WIKI |
| Engine | 2.5 L inline-four A25A-FKS, transverse; D-4S port plus direct injection; 13.0:1 compression | US21, WIKI |
| Intake / exhaust sides | Exhaust manifold and close-coupled catalyst at the back (firewall side), intake at the front. The rear exhaust is strongly supported but inferred; the front intake is an estimate | Motor Fan |
| Transmission | 8-speed automatic (UB80E) | WIKI |
| AWD (from 2020 MY) | "Dynamic Torque Control AWD" from the RAV4: transfer unit at the transaxle, propeller shaft, electromagnetic coupling on the front of the rear differential that can disconnect the shaft; up to 50 % to the rear | AWD |
| Front suspension | MacPherson strut with stabilizer bar | US21 |
| Rear suspension | Double wishbone (LAUNCH, UK) / "multi-link" (US21); AWD adapts the RAV4's multi-link. Shocks moved forward for trunk space; separate coil springs are likely but unconfirmed | US21, UK, AWD |
| Steering | Rack-and-pinion with an electric motor mounted parallel to the rack | US21, UK |
| 12V battery | Under the hood, driver's (left) side, toward the rear of the bay, behind the air filter box | battery sources |
| Fuel tank | Under the rear seat (inferred from the fuel-pump recall procedure) | NHTSA |
| Fuel filler | Left rear quarter, seen in [PHOTO] | PHOTO |
| Exhaust outlets | LE single; SE single with dual tips; XSE dual with quad tips. The model shows a transverse muffler with two outlets | US21 |

## Body profile (measured from a photo)

The side profile comes from [PHOTO], a near-perpendicular side view. The image was scaled so the two hub centers sit 2,825 mm apart (the official wheelbase). The silhouette was traced from the pixels, and the other points were read against a grid in model coordinates. The traced roof peak came out at 1.445 m, matching the official height, which confirms the scale. Points on the side plane are good to about ±20 mm. The bumper ends look about 2–4% short in the photo because they sit farther from the camera, so the official length is kept.

| Point | x (m) | y (m) | Model |
|---|---|---|---|
| Front bumper face | 2.44 | 0.30–0.55 | nose station |
| Front face top / hood leading edge | 2.40 / 2.34 | 0.70 / 0.78 | `HOOD`, `LOWER` |
| Hood centerline | 2.0 → 1.1 | 0.885 → 0.995 | `HOOD` |
| A-pillar base and windshield base (`XG0`) | 0.98 | 0.96 (side), 1.005 (center) | `XG0`, `GREEN` |
| Side-glass top (A-pillar, roof edge) | 0.75 → 0.0 → −0.65 | 1.07 → 1.35 → 1.375 | `GREEN` yRoofEdge |
| Windshield and roof silhouette | 0.50 / 0.0 / −0.25 / −1.0 / −1.3 | 1.29 / 1.425 / 1.445 / 1.40 / 1.316 | `GREEN` yCenter |
| Rear window base (`XR0`) | −1.78 | 1.14 | `XR0`, `TRUNK` |
| Deck and spoiler lip | −2.0 / −2.25 | 1.12 / 1.09 | `TRUNK` |
| Tail: raked from the lip down to the bumper | −2.25 → −2.44 | 1.09 → 0.70 | `LOWER`, `TRUNK` |
| Beltline (bottom of side glass) | 0.98 → −1.78 | 0.96 → 1.08 | `LOWER` yEdge |
| Rear door window divider / quarter-glass tip | −0.90 / −1.21 | — / 1.11 | glass |
| B-pillar | −0.20 to −0.31 | — | closures, glass |
| Wheel-arch opening radius | — | ≈0.385 (≈50 mm above the tire) | `ARCH_R` |
| Sill bottom | — | 0.175 | `LOWER` |
| Headlight (rear tip → front tip) | 1.81 → 2.36 | 0.80 → 0.67 | lights |
| Taillight (front tip → rear corner) | −1.84 → −2.32 | 0.90–1.03 | lights |
| Fuel door (left side, confirmed) | −1.53 | 0.93 | `FILLER` |

The photo shows a Russian-market car; the body is the same worldwide.

Official qualitative points (LAUNCH, UK): hood about 40 mm and roof about 25 mm lower than the previous generation; lowered cowl and beltline; short front overhang; all glass within the wheelbase.

## Package (cabin reference points)

The cabin is built around SAE J1100 reference points, in the `PKG` block of `index.html` (the x-ray front page). The seat profiles, dash, steering wheel, console, shifter, firewall-mounted parts and kick-panel modules are placed from these points, not drawn freehand.

Toyota's published interior figures (US spec, without moonroof; US21, LAUNCH): front head room 38.3 in (973 mm), rear 38.0 in (965 mm); front leg room 42.1 in (1,069 mm), rear 38.0 in (965 mm); front shoulder room 57.7 in, rear 55.7 in.

How the points follow from them:

- **Head room** is the distance from the H-point to the headliner along a line 8° back from vertical, plus 102 mm. With the roof skin and headliner about 45 mm thick, the front H-point sits at y ≈ 0.53 and the rear at y ≈ 0.51 under the measured roof. The rear passengers sit slightly lower than the front ones because the roof falls toward the rear window.
- **Leg room** is the distance from the ankle to the H-point plus 254 mm. That puts the driver's heel point (AHP) about 0.80 m ahead of the front H-point, and gives the rear passengers about 0.70 m from ankle to H-point.
- **Fore-aft position** (an estimate, about ±0.10 m): the front H-point is at x = 0.08, so the B-pillar (seat-belt anchor) is just behind a seated driver's shoulder. The heel point is then at x = 0.88, about 0.6 m behind the front axle, and the firewall at x ≈ 1.12. The rear H-point is 0.88 m behind the front one, which leaves room for knees behind the front seatback.
- **Seats:** the H-point is about 90 mm above the cushion and 160 mm ahead of the backrest face. The backrest leans 25° (front) or 27° (rear). Front seat sizes are typical for a mid-size car: cushion 0.50 m deep and wide, backrest 0.46 m wide and about 0.6 m tall, headrest 0.26 m wide. The headrest top is 0.80 m above the H-point measured along the backrest, the FMVSS 202a minimum for front seats. The rear cushion sits on the floor's kick-up over the saddle tank.
- **Steering wheel center:** 0.42 m ahead of and 0.39 m above the front H-point.
- **Occupant centerlines:** ±0.37 m in front, which fits the 57.7 in front shoulder room.

| Point | x (m) | y (m) |
|---|---|---|
| Floor-pan top | — | 0.27 |
| Accelerator heel point | 0.88 | 0.27 |
| Firewall (dash panel at the cowl) | 1.12 | — |
| Front H-point | 0.08 | 0.53 |
| Rear outboard H-point | −0.80 | 0.51 |
| Steering wheel center | 0.50 | 0.92 |

