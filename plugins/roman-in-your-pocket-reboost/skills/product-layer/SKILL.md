---
name: product-layer
description: Reboost product layer for Roman in your Pocket (design system, components, patterns, voice, hard rules, decisions log). Names - Reboost, Reboost UI Kit, reboost-ds (formerly beluga-ds), reboost-ui, reboost-checkout, helfy-platform-storybook. Load only when a Roman in your Pocket request names Reboost or works in the reboost-ds repository.
---

# Reboost — product layer for Roman in your Pocket

Data, not a procedure. Roman in your Pocket reads the files in this folder as the Reboost layer
(Roman in your Pocket `SKILL.md` · Product layers):

- `product.md` — the passport: sources, tokens by role, components, patterns, voice, hard rules
- `design-decisions.md` — the decisions log (a snapshot of the handbook's log)
- `knowledge/figma-map.md` — the nineteen Figma files: which file, page and section holds what (UI Kit, funnel, questionnaires, My Account, home and category pages, landing pages, system and marketing emails, PDF, Back Office, brand and research files); naming; where new mockups go; what changed since September 2026
- `knowledge/funnel-screens.md` — every screen of the funnel's seven category lanes with its mobile and desktop node id
- `knowledge/screens-registry.md` — every frame of the other handoff pages (My Account, home and category pages, landing pages, Back Office, funnel sections, system emails, PDF) with its node id; long, search it for a screen name
- `knowledge/storybook-map.md` — every Storybook entry: its stories, story file, component source and the kit node it is connected to; how to open Storybook
- `knowledge/tokens.md` — every token: colours, spacing, radius, shadow, the category modes
- `knowledge/typography.md` — type roles and the pattern per screen type
- `knowledge/spacing.md` — which gap goes between which neighbours
- `knowledge/components.md` — the kit's component catalogue by section: what each is for, its variants, the icons
- `knowledge/patterns.md` — shell, blocks, atoms; the look-alike table
- `knowledge/design-rules.md` — archetypes, the blocking rules, the critic checklist

`knowledge/` and `design-decisions.md` are copies made by Roman in your Pocket
`scripts/sync_pack.py`; `source.json` records the commit. The canonical source is the design
handbook in `gorelikroman/reboost-ds` (`docs/design-handbook/`); on conflict the handbook wins.
Read only the file the task needs.
