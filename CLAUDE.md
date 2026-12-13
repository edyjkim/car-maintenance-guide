# CLAUDE.md

Guidance for AI agents (and people) working in this repository.

## Project

Study materials on car maintenance for gasoline vehicles. Right now the repo holds a master outline. Full section content will be written against it later.

## Files

| File | Purpose |
|---|---|
| `car-maintenance-outline.html` | The master outline, and the source of truth for structure and numbering |
| `SPECS.md` | What the materials must contain and how they're formatted, plus the acceptance checklist and build log |
| `DECISIONS.md` | Log of structural decisions (D-NNN) with alternatives and reasons, plus open questions |
| `CLAUDE.md` | This file (loaded automatically by Claude Code) |

## Core rules (do not break without a new decision entry)

1. **Top level is by system, following the flow of power:** Foundations → Powertrain → Drivetrain → Chassis → Electrical → Body & Comfort. (D-002)
2. **Each chapter starts at an anchor and follows the flow outward.** Anchors: engine block, transmission, wheel corner, battery, body shell. (D-005, D-007)
3. **Every part has one home chapter.** Elsewhere it gets a single line plus `→ N.N`. The part's job decides its home, not where it mounts. (D-006, D-008)
4. **Sensors live with the system they measure.** General ECU, sensor and network theory goes in 5.7. (D-008)
5. **Every section uses the same template:** What it does → Key components → How it fails → Maintenance & intervals → DIY vs. shop. (D-004)
6. **Maintenance intervals are typical ranges, never exact figures,** and always come with the "follow your vehicle's schedule" disclaimer. (D-011)

## Format rules

- One self-contained HTML file with inline CSS. No JavaScript, frameworks or external assets.
- Keep the styling minimal. Reuse the existing classes (`.anchor`, `.xref`, `.note`, `.sub`, `td.group`) instead of adding new ones. See SPECS §4.1.

## When you change things

- **Adding, removing or moving a section:** renumber within the chapter, then update every `→ N.N` that points into it, the Appendix A/B/C references, and the section count in the SPECS build log. Search the file for `→ N.` to find them.
- **Moving a part between chapters:** update Appendix A and add a decision entry.
- **Making a structural or scope decision:** append a new `D-NNN` entry to `DECISIONS.md`. Don't rewrite old entries; supersede them.
- **Anything noteworthy:** add a row to the build log in `SPECS.md` §6.
- **Before you finish:** run through the acceptance checklist in `SPECS.md` §5.

## Open questions

These are tracked at the bottom of `DECISIONS.md`. Ask the user rather than guessing, especially about the **target audience**, which sets how deep each section goes.

## Commits

- Commit at reasonable intervals: after each coherent unit of work (a finished chapter or appendix, a renumbering pass, a new decision entry plus the edits it requires), not one big commit at the end.
- Don't let unrelated changes pile up in one commit. Write messages that say what changed and why.
- Commit only on the local repo. There is no remote, and nothing is pushed unless the user asks.
