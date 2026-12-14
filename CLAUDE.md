# CLAUDE.md

Guidance for AI agents (and people) working in this repository.

## Project

Study materials on car maintenance for gasoline vehicles, including 48V mild hybrids, written for US readers (D-020). Right now the repo holds a master outline and an interactive x-ray visualization of the car's systems. Full section content will be written against it later.

## Files

| File | Purpose |
|---|---|
| `car-maintenance-outline.html` | The master outline, and the source of truth for structure and numbering |
| `index.html` | The front page: chapters and sections on the left, the interactive x-ray car on the right; every section links into the outline (SPECS §6, D-026) |
| `car-xray.html` | Redirect to `index.html`, so old links keep working |
| `SPECS.md` | What the materials must contain and how they're formatted, plus the acceptance checklist and build log |
| `DECISIONS.md` | Log of structural decisions (D-NNN) with alternatives and reasons, plus open questions |
| `REFERENCES.md` | Toyota Camry (2018–2024) reference data for the x-ray model: official dimensions, layout, estimated profile, sources (D-021) |
| `deprecated/` | Retired versions kept for reference, not maintained: the V90 Cross Country x-ray and its reference data (D-020) |
| `CLAUDE.md` | This file (loaded automatically by Claude Code) |

## Core rules (do not break without a new decision entry)

1. **Top level is by system, following the flow of power:** Foundations → Powertrain → Drivetrain → Chassis → Electrical → Body & Comfort. (D-002)
2. **Each chapter starts at an anchor and follows the flow outward.** Anchors: engine block, transmission, wheel corner, battery, body shell. (D-005, D-007)
3. **Every part has one home chapter.** Elsewhere it gets a single line plus `→ N.N`. The part's job decides its home, not where it mounts. (D-006, D-008)
4. **Sensors live with the system they measure.** General ECU, sensor and network theory goes in 5.8. (D-008)
5. **Every section uses the same template:** What it does → Key components → Common implementations → Key metrics → How it fails → Maintenance & intervals → DIY vs. shop. In the outline, sections in Chapters 2–6 end with "Implementations:" and "Metrics:" lines; Foundations skips them. (D-004, D-023)
6. **Maintenance intervals are typical ranges, never exact figures,** and always come with the "follow your vehicle's schedule" disclaimer. (D-011)

## Format rules

- Every deliverable is one self-contained HTML file with inline CSS. No frameworks or external assets.
- The outline has no JavaScript. `index.html` (the x-ray front page) is the only exception: it may use inline JavaScript (D-013, D-026).
- When the outline's sections or Appendix A placements change, update the `sec` values on the matching parts in `index.html`, and the chapter and section titles in its `OUTLINE` list. Every numbered outline section has an anchor `id="sN-M"` (for example `s2-7`) that the front page links to; keep it when renumbering.
- In `index.html`, place anything that sits on the body with the surface helpers (`bodyPoint`, `onBody`, `bodyPanel` and similar), not raw coordinates. After changing the body stations (`LOWER`, `HOOD`, `TRUNK`, `GREEN`) or moving parts, run `findPokingParts()` and `findClashes()` in the browser console; both must return `{}`. Draw bulky parts (housings, boxes, tanks, seats, thick pipes) through `solid(part, helper, ...args)` so the clash check can see them, and add a pair to `CLASH_OK` only when the parts really are bolted together or nested. (D-017, D-019, D-024)
- In `index.html`, place cabin parts (seats, dash, steering wheel, console, firewall and kick-panel parts) from the `PKG` reference points, not from raw numbers. Body station values come from the measured profile in `REFERENCES.md`. (D-022)
- In the outline, keep the styling minimal and reuse the existing classes (`.anchor`, `.xref`, `.note`, `.sub`, `td.group`) instead of adding new ones (SPECS §4.1). The x-ray page follows its own spec (SPECS §6).
- Every page shares one look (D-027): the model's navy `#0a1420` and blue `#9cc4e4`, with mixes of the two for muted text, rules and washes; one system font stack; corners 2px at most. Add no other colors, except the muted system colors on the front page. Print stays black on white.

## When you change things

- **Adding, removing or moving a section:** renumber within the chapter, then update every `→ N.N` that points into it, the Appendix A/B/C references, and the section count in the SPECS build log. Search the file for `→ N.` to find them.
- **Moving a part between chapters:** update Appendix A and add a decision entry.
- **Making a structural or scope decision:** append a new `D-NNN` entry to `DECISIONS.md`. Don't rewrite old entries; supersede them.
- **Anything noteworthy:** add a row to the build log in `SPECS.md` §7.
- **Before you finish:** run through the acceptance checklist in `SPECS.md` §5.

## Open questions

These are tracked at the bottom of `DECISIONS.md`. Ask the user rather than guessing, especially about the **target audience**, which sets how deep each section goes.

## Commits

- Commit at reasonable intervals: after each coherent unit of work (a finished chapter or appendix, a renumbering pass, a new decision entry plus the edits it requires), not one big commit at the end.
- Don't let unrelated changes pile up in one commit. Write messages that say what changed and why.
- The repo is published at https://github.com/edyjkim/car-maintenance-guide, served by GitHub Pages at https://edyjkim.github.io/car-maintenance-guide/. Push to `origin main` only when the user asks; a push updates the live site.
- Commits use the author `edyjkim <35820313+edyjkim@users.noreply.github.com>` (set in this repo's git config) so no personal email goes public.
