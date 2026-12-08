---
name: product-layer
description: Dr.ABC Application product layer for Roman in your Pocket (design system, components, patterns, voice, hard rules, decisions log). Names - Dr.ABC Application, Dr.ABC app, DoktorABC app, DoktorABC mobile, doktorabc-mobile, dr-abc-ui, drabc-app-ds, Figma files cu7GVLBrTiJUVxo4F9AhSL (kit) and 3GnJD8QN587Y912O3F15Cx (screens). Load only when a Roman in your Pocket request names the Dr.ABC mobile app or works in the drabc-app-ds or doktorabc-mobile repositories. Not for the DoktorABC website and not for Reboost.
---

# Dr.ABC Application — product layer for Roman in your Pocket

Data, not a procedure. Roman in your Pocket reads the files in this folder as the Dr.ABC
Application layer (Roman in your Pocket `SKILL.md` · Product layers):

- `product.md` — the passport and the handbook: sources, every token with its value, components,
  patterns, voice, hard rules
- `design-decisions.md` — the decisions log, grown by reviews
- `knowledge/figma-map.md` — which Figma file, page and section holds what: the kit pages, the handoff and working sections, Phase 4 and 5, what is not a source
- `knowledge/component-map.md` — every component: code name ↔ Figma node in the kit, variants, what it is, known gaps
- `knowledge/storybook-map.md` — every Storybook entry: its stories, story file, component file and kit node; how to open Storybook
- `knowledge/tokens.json` — the token export from the Figma variables (colours per vertical, text styles, spacing, radius)
- `knowledge/using-the-kit.md` — the code kit: install, Storybook, how a component is used, repository layout
- `knowledge/code-conventions.md` — how a component and its stories are written

`knowledge/` is copied from the `gorelikroman/drabc-app-ds` repository by Roman in your Pocket
`scripts/sync_pack.py`; `source.json` records the commit. `product.md` and `design-decisions.md`
are written here: this layer is the handbook, and a decision in it wins over the Figma kit and
the code. Read only the file the task needs.
