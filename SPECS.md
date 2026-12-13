# Specifications

What the car maintenance study materials must contain and how they must be formatted. The reasons behind these rules are in `DECISIONS.md` (referenced as D-NNN).

## 1. Deliverables

| File | Description | Status |
|---|---|---|
| `car-maintenance-outline.html` | Master outline: all chapters, sections and appendices | v1 complete |
| Section content | Full study text for each section, following the template in §3.3 | Not started |

## 2. Scope

- Gasoline (spark-ignition) passenger vehicles (D-001)
- Out of scope: diesel, hybrid, EV-specific systems; heavy trucks; motorcycles

## 3. Content structure

### 3.1 Chapters (D-002)

| # | Chapter | Anchor (D-007) | Sections |
|---|---|---|---|
| 1 | Foundations | — | 1.1–1.6 |
| 2 | Powertrain | Engine block | 2.1–2.12 |
| 3 | Drivetrain | Transmission | 3.1–3.7 |
| 4 | Chassis | Wheel corner | 4.1–4.6 |
| 5 | Electrical & Electronics | Battery | 5.1–5.9 |
| 6 | Body & Comfort | Body shell | 6.1–6.6 |
| A | Home-chapter register | — | Table |
| B | Master maintenance schedule | — | Table grouped by fluids / filters / wear items / inspections |
| C | Symptom index | — | Lists grouped by what the driver notices |

### 3.2 Chapter requirements

Every system chapter (2–6) must:
- Open with an anchor block naming the **anchor** and the **flow** (D-005)
- Order its sections outward from the anchor, following that flow
- Begin with a fundamentals section (N.1) where the chapter needs one

### 3.3 Section template (D-004)

When written out in full, each section covers:
1. What it does
2. Key components
3. How it fails
4. Maintenance & intervals
5. DIY vs. shop

In the outline, sections list only their components and topics.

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
- Print: the contents list is hidden, and each chapter (`h2`) starts on a new page

### 4.1 Markup conventions

| Element / class | Use |
|---|---|
| `h2 id="chN"` / `id="appX"` | Chapter and appendix headings (contents-list link targets) |
| `h3` | Numbered sections ("2.7 Ignition") |
| `p.anchor` | Anchor and flow block at the start of a chapter |
| `span.xref` | Cross-references (`→ N.N`) |
| `p.note` | Disclaimers and explanatory notes |
| `p.sub` | Subtitle under the `h1` |
| `td.group` | Group header rows in appendix tables |

## 5. Acceptance checklist

- [ ] Every system chapter has an anchor block
- [ ] Section numbers are sequential with no gaps
- [ ] Every `→ N.N` points to a section that exists
- [ ] Every part mentioned in two chapters is in Appendix A
- [ ] Every Appendix B and C entry links to at least one chapter
- [ ] The file opens offline with no console errors and prints cleanly
- [ ] The contents-list links all resolve

## 6. Build log

| Date | Change |
|---|---|
| 2026-12-13 | Chose the top-level organization (system-based, flow of power) |
| 2026-12-13 | Chose the drill-down method (anchor + flow outward) and the home-chapter rule |
| 2026-12-13 | Built `car-maintenance-outline.html` v1: 6 chapters, 46 sections, 3 appendices |
| 2026-12-13 | Initialized the git repo; added `AGENT.md`, `DECISIONS.md`, `SPECS.md` |
| 2026-12-13 | Renamed `AGENT.md` to `CLAUDE.md` so Claude Code loads it automatically; added commit guidance |
