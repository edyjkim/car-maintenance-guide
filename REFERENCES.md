# References: Toyota Camry (XV70, US 2018–2024)

Reference data for the x-ray car in `car-xray.html` (D-020, D-021). It records proportions and layout only: no Toyota logos, grille design or other styling are copied, and the page says the car is "modeled on" the Camry. The earlier Volvo V90 Cross Country data is in `deprecated/REFERENCES-v90cc.md`.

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

## Official dimensions

| Item | Value | Model | Source |
|---|---|---|---|
| Length | 4,879 mm (LE, XLE); 4,895 mm (SE, XSE); 4,885 mm (UK) | 4.88 m | US21, UK |
| Width (without mirrors) | 1,839–1,840 mm | 1.84 m | US21, UK |
| Height | 1,445 mm (FWD); 1,450 mm (AWD) | roof peak 1.445 m | US21 |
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
| Fuel filler | Left rear quarter: **estimate** (long-running Camry practice; not confirmed for the XV70) | — |
| Exhaust outlets | LE single; SE single with dual tips; XSE dual with quad tips. The model shows a transverse muffler with two outlets | US21 |

## Body profile (estimates)

No public side-elevation drawing was available (carsized.com sits behind a bot check and was skipped). The profile is built from the official length, height and overhangs plus these estimated points (±75–100 mm), in model coordinates:

| Point | x (m) | y (m) | Model |
|---|---|---|---|
| Front bumper face | 2.44 | 0.27–0.60 | nose station |
| Hood leading edge | ~2.25 | ~0.76–0.79 | `HOOD`, `LOWER` |
| Windshield base (cowl), ~0.70 m behind the front axle | 0.80 | ~1.00 | `XG0` |
| Windshield header | ~−0.10 | ~1.41 | `GREEN` |
| Roof peak | −0.25 to −0.70 | 1.445 | `GREEN` |
| Rear window base | −1.58 | ~1.08 | `XR0` |
| Trunk lid rear edge | −2.36 to −2.44 | 1.05–1.07 | `TRUNK` |
| Beltline | 0.80 → −1.58 | 0.975 → 1.055 (rising toward the rear) | `LOWER` |
| Sill bottom | — | 0.19–0.20 | `LOWER` |

Official qualitative points (LAUNCH, UK): hood about 40 mm and roof about 25 mm lower than the previous generation; lowered cowl and beltline; short front overhang; all glass within the wheelbase.
