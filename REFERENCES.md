# REFERENCES.md: Volvo V90 Cross Country reference data

Measured reference data for modeling the x-ray car (`car-xray.html`) on a Volvo V90 Cross Country (2017 onward, SPA platform). The model borrows proportions, layout and part shapes. It does not trace Volvo's styling details or branding.

## Sources

| Source | What it gave |
|---|---|
| Volvo Cars support, V90 Cross Country owner's manual, article "Dimensions" (volvocars.com/mt/support/car/v90-cross-country/article/766ee075f0e03896c0a8015109ee0749) | Official dimension table A–M, plus a true-scale side and top drawing ("P5-1717-V90CC-Overview with measurements", 4267×1608 px) |
| Volvo Cars, "Vehicle Dynamics: a factsheet on Volvo Cars' Scalable Product Architecture chassis technology" (volvoclub.org.uk/pdf/spa/205103_SPA_chassis_factsheet.pdf) | Photos and text: double-wishbone front, integral-link rear with transverse composite leaf spring, full-platform AWD layout |
| Volvo Cars support, V90 "Start battery" | 12V starter battery sits in the cargo area |
| usparts.volvocars.com (OEM parts diagrams) | Not used: behind a Cloudflare bot check, skipped on 2026-12-13 |

## Official dimensions (owner's manual table)

| Key | Dimension | mm |
|---|---|---|
| A | Ground clearance | 204 |
| B | Wheelbase | 2941 |
| C | Length | 4959 |
| D | Load length, floor, rear seat folded | 1988 |
| E | Load length, floor | 1153 |
| F | Height | 1543 |
| G | Load height | 704 |
| H | Front track | 1652–1655 |
| I | Rear track | 1643–1645 |
| J | Load width, floor | 1130 |
| K | Width (body) | 1903 |
| L | Width including door mirrors | 2052 |
| M | Width including folded door mirrors | 1929 |

## Traced from the side and top drawing

Calibration: the drawing's length extension lines are 1810 px apart (= 4959 mm, so 2.74 mm/px). Its wheel-center lines give 2951 mm, within 0.3% of the official wheelbase. The top view has its own scale (2.87 mm/px). Values below are in **model coordinates**: meters, x forward with **x = 0 at the middle of the car's length**, y up from the ground.

**Axles and wheels:** front axle x = +1.600, rear axle x = −1.351, wheel center y = 0.38, tire radius ≈ 0.36, wheel-arch (black cladding) radius ≈ 0.49. Nose at x = +2.48, tail at x = −2.48 (front overhang 0.88, rear overhang 1.13).

**Top silhouette** (x, y), with dimension-arrow spikes removed (roof rails included):

```
 2.474,0.795   2.392,0.904   2.310,0.942   2.227,0.967   2.145,0.989   2.063,1.008
 1.981,1.022   1.899,1.036   1.816,1.047   1.734,1.058   1.652,1.069   1.570,1.077
 1.488,1.082   1.406,1.088   1.323,1.093   1.241,1.101   1.159,1.099   1.077,1.129
 0.995,1.175   0.912,1.219   0.830,1.263   0.748,1.304   0.666,1.348   0.584,1.386
 0.501,1.425   0.419,1.458   0.337,1.485   0.255,1.504   0.173,1.521   0.090,1.532
 0.008,1.540  -0.074,1.548  -0.156,1.553  -0.238,1.559  -0.403,1.562  -0.732,1.564
-0.978,1.559  -1.142,1.556  -1.307,1.548  -1.553,1.534  -1.718,1.523  -1.882,1.507
-1.964,1.406  -2.047,1.356  -2.211,1.252  -2.293,1.192  -2.375,1.192
```

Read as: the hood rises gently from 0.90 at the nose to the cowl at x ≈ 1.16 (y 1.10). The windshield rises to the roof at x ≈ 0.0. The roof is nearly flat (1.54–1.56) back to x ≈ −1.9, then there's a short, steep tailgate drop to the rear bumper.

**Bottom silhouette:** the sill bottom is at y ≈ 0.27–0.29 between the wheels; the official underbody clearance is 0.204. The rear bumper's lower edge rises from 0.33 at x −1.72 to 0.41 at x −2.38 (departure angle).

**Feature points** (x, y):

| Feature | x | y |
|---|---|---|
| Grille front | 2.47 | 0.65 |
| Headlamp top / shoulder crease, front | 2.32 / 2.18 | 0.87 / 0.91 |
| Beltline at mirror, B-pillar, D-pillar (rises rearward) | 0.65 / −0.27 / −1.76 | 1.05 / 1.07 / 1.14 |
| Side-window top: front, middle, rear | 0.31 / −0.81 / −1.76 | 1.45 / 1.47 / 1.37 |
| B-pillar, C-pillar | −0.28 / −1.12 | — |
| Sill (black cladding) top / bottom | — | 0.42 / 0.28 |
| Shoulder crease, rear | −2.17 | 0.99 |
| Tail lamp: top / bottom (runs down the D-pillar) | −1.86 / −2.41 | 1.40 / 0.93 |
| Rear bumper: top / bottom | −2.47 | 0.65 / 0.40 |

**Plan-view full width** (x, width), from the top view (wheel-arch cladding included; mirrors removed):

```
 2.36,1.19   2.23,1.57   2.11,1.76   1.98,1.87   1.86,1.91   1.73–1.36,1.92
 1.12–0.74,1.86   0.37–-0.50,1.89   -0.75–-0.87,1.87   -1.12–-1.61,1.92
-1.74,1.89  -1.86,1.84  -1.98,1.78  -2.11,1.73  -2.23,1.64  -2.36,1.42
```

The roof panel is about 1.23 m wide; the greenhouse tumbles in about 0.33 m each side from the body side.

## Mechanical layout (SPA factsheet photos and text)

- **Engine:** four-cylinder, mounted **transversely** at the front.
- **All-wheel drive** (standard on Cross Country): front drive axles from the transaxle, plus a propshaft running back to a compact rear drive unit between the rear wheels.
- **Front suspension:** double wishbone. A cast lower A-arm, a tall curved ("goose-neck") knuckle reaching up to a short upper wishbone, and the coil-over damper with its spring sitting **above** the upper arm.
- **Rear suspension:** integral link with aluminum links and a **transverse composite leaf spring** spanning between the rear wheels under the rear subframe (no rear coil springs). Rear air suspension is optional.
- **Battery:** the 12V starter battery is in the cargo area at the rear; some versions add a small support battery in the engine bay.
