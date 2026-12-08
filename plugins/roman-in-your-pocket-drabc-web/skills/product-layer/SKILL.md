---
name: product-layer
description: DoktorABC Web product layer for Roman in your Pocket (design system, tokens, components, patterns, voice, hard rules, decisions log, flows, screens, markets). Names - DoktorABC Web, DoktorABC website, DoktorABC funnel, Dr.ABC web, doktorabc.com, order funnel, My Account web, doktorabc-web-ds, drabc-web, Figma files acBPwzARlQjfBAWNSjEoM7 and qZpbkYHxqKXrXhAxiXDBkz. Load only when a Roman in your Pocket request names the DoktorABC website, its funnel or its My Account, or works in the doktorabc-web-ds repository. Not for the Dr.ABC mobile application and not for Reboost.
---

# DoktorABC Web — product layer for Roman in your Pocket

Data, not a procedure. Roman in your Pocket reads the files in this folder as the DoktorABC Web
layer (Roman in your Pocket `SKILL.md` · Product layers):

- `product.md` — design system sources, colour and type roles, components, patterns, voice, hard rules
- `design-decisions.md` — the decisions log
- `knowledge/README.md` — the product: journey, pages, scenarios, where things are
- `knowledge/flows.md` — 20 scenarios step by step, each step linked to its Figma screen
- `knowledge/screens.md` and `knowledge/screens.json` — every screen and state with its Figma link
- `knowledge/markets.md` — how FR, CH and UK differ from Germany
- `knowledge/glossary.md` — product terms
- `knowledge/design-rules.md` — archetypes, anatomy of a step, states, working in Figma
- `knowledge/tokens.json` — every token value
- `knowledge/components.md` — the component list with props
- `knowledge/component-map.md` — every component: code ↔ Figma node in the kit ↔ Storybook
- `knowledge/figma-map.md` — the two Figma files: which page holds what, where new work starts
- `knowledge/figma-registry.md` — every page and section of both Figma files with its node id (read from live Figma)
- `knowledge/storybook-map.md` — every Storybook entry: its stories, story file, component source and kit node; how to open Storybook
- `knowledge/system-decisions.md` — every decision with its reason, counts and contrast figures
- `knowledge/prompt-guide.md` — how to phrase a request (for product managers)

`knowledge/` is copied from the `gorelikroman/doktorabc-web-ds` repository by Roman in your Pocket
`scripts/sync_pack.py` (`npm run sync-pack` there); `source.json` records the commit. Read only the file the task needs: `screens.md` and
`flows.md` are long, search them for the screen code, the route or a word.
