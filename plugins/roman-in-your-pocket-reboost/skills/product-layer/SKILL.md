---
name: product-layer
description: Reboost product layer for Roman in your Pocket (design system, components, patterns, voice, hard rules, decisions log). Names - Reboost, Reboost UI Kit, beluga-ds, reboost-ui, reboost-checkout, helfy-platform-storybook. Load only when a Roman in your Pocket request names Reboost or works in the beluga-ds repository.
---

# Reboost — product layer for Roman in your Pocket

Data, not a procedure. Roman in your Pocket reads the files in this folder as the Reboost layer
(Roman in your Pocket `SKILL.md` · Product layers):

- `product.md` — the passport: sources, tokens by role, components, patterns, voice, hard rules
- `design-decisions.md` — the decisions log (a snapshot of the handbook's log)
- `knowledge/figma-map.md` — which Figma file, page and section holds what; naming; where new mockups go
- `knowledge/tokens.md` — every token: colours, spacing, radius, shadow, the category modes
- `knowledge/typography.md` — type roles and the pattern per screen type
- `knowledge/spacing.md` — which gap goes between which neighbours
- `knowledge/components.md` — the kit's component catalogue by section: what each is for, its variants, the icons
- `knowledge/patterns.md` — shell, blocks, atoms; the look-alike table
- `knowledge/design-rules.md` — archetypes, the blocking rules, the critic checklist

`knowledge/` and `design-decisions.md` are copies made by Roman in your Pocket
`scripts/sync_pack.py`; `source.json` records the commit. The canonical source is the design
handbook in `gorelikroman/beluga-ds` (`docs/design-handbook/`); on conflict the handbook wins.
Read only the file the task needs.
