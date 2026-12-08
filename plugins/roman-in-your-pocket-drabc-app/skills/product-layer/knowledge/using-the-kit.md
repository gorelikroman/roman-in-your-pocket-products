<!-- COPY of README.md in gorelikroman/drabc-app-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Dr.ABC Application — design system

React Native component library and Storybook for the DoktorABC mobile app. It mirrors the Figma kit library
`cu7GVLBrTiJUVxo4F9AhSL` ("Ui-kit-Application-drABC"): the same tokens, the same component names, the same
variants. Screens are designed in `3GnJD8QN587Y912O3F15Cx` ("Dr.ABC Reorder — Screens").

- **72 components** — atoms, molecules, organisms. The list with Figma node ids is in
  [COMPONENT-MAP.md](component-map.md).
- **Tokens** generated from the Figma variables: 88 semantic colours, 9 verticals, 30 text styles, spacing,
  radius, border width.
- **Storybook** on the web (React Native Web + Vite) and on a device (Expo).
- **One motion set** for the whole product: src/utils/motion.ts (`src/utils/motion.ts` in the drabc-app-ds repository).

## Requirements

- Node 22 (tested on 22.22)
- npm

## Quick start

```bash
git clone https://github.com/gorelikroman/drabc-app-ds.git
cd drabc-app-ds
npm install
npm run storybook
```

Storybook opens on http://localhost:6106. The deployed one: https://drabc-app-ds-storybook.vercel.app.

Other tasks:

```bash
npm run typecheck          # tsc --noEmit
npm run build-storybook    # static Storybook into storybook-static/
npm run storybook:ondevice # Storybook inside the Expo app, on a phone or simulator
npm run tokens             # regenerate src/tokens/generated.ts from the Figma export
```

## Layout

```
.
├── README.md
├── AGENTS.md                 # rules for AI agents and for people: the source of truth for code
├── COMPONENT-MAP.md          # every component ↔ its Figma node
├── docs/
│   ├── figma-map.md          # which Figma file, page and section holds what (read from live Figma)
│   ├── storybook-map.md      # every Storybook entry ↔ story file ↔ component ↔ kit node (generated)
│   ├── CONVENTIONS.md        # how a component and its stories are written
│   ├── figma-drift-audit-2026-11-17.md   # code vs Figma kit vs decided rules
│   ├── interaction-audit-2026-11-17.md   # motion and interaction audit
│   └── build-brief-2026-11-17.md         # exact Figma values of the ten newest components
├── scripts/
│   ├── build-tokens.mjs      # Figma export → src/tokens/generated.ts
│   ├── build-storybook-map.py # story files + COMPONENT-MAP.md → docs/storybook-map.md
│   └── figma-tokens-export.json
├── .storybook/               # web Storybook (Vite)
├── .rnstorybook/             # on-device Storybook
└── src/
    ├── index.ts              # tokens + theme + every component
    ├── tokens/               # generated.ts — never edit by hand
    ├── theme/                # ThemeProvider, useTheme (colours per vertical)
    ├── components/           # one folder per component: Name.tsx, Name.stories.tsx, index.ts
    ├── templates/            # whole screens assembled from the components
    ├── stories/              # foundations stories (colours, type, spacing, icons) and helpers
    └── utils/                # motion, shadow, shape, overlay, haptics, accessibility helpers
```

## Using a component

```tsx
import { ThemeProvider, Button, NavBar, useTheme } from 'dr-abc-ui';

export function Screen() {
  return (
    <ThemeProvider vertical="ED">
      <NavBar title="Behandlung wählen" steps={3} currentStep={1} leading={{ accessibilityLabel: 'Zurück' }} />
      <Button label="Weiter" onPress={() => {}} />
    </ThemeProvider>
  );
}
```

- Colours come from the theme: `const { color } = useTheme()` and `color['interactive/primary']`. The key is the
  Figma variable path. `ThemeProvider` recolours everything per vertical (ED, Weight loss, Hair loss, …).
- Text goes through `<Text variant="Body/Body S" color="text/secondary">`. The variant is the Figma text style name.
- Spacing, radius and border width come from `padding`, `gap`, `radius`, `radiusSurface`, `borderWidth`.

The package is private and not published to a registry yet.

## Where the rules live

| What | Where |
|---|---|
| How to write a component and its stories | [docs/CONVENTIONS.md](code-conventions.md) |
| Rules for agents: precedence, tokens, motion, accessibility, checks | AGENTS.md (`AGENTS.md` in the drabc-app-ds repository) |
| Product rules and the owner's decisions log | plugin `roman-in-your-pocket-drabc-app` in `gorelikroman/roman-in-your-pocket-products` |
| The kit (library) | Figma file `cu7GVLBrTiJUVxo4F9AhSL`, pages 🎨 Foundations, 🧩 UI KIT, 🧬 Molecules, 🏗 Organisms, 📐 Templates |
| The screens | Figma file `3GnJD8QN587Y912O3F15Cx` |
| Which page and section of either file holds what | [docs/figma-map.md](figma-map.md) |
| Which Storybook entry shows which component | [docs/storybook-map.md](storybook-map.md) |

When they disagree: **decision (rules pack) > Figma kit > code**.

The rules pack is installed once per machine, next to the critic itself
([Roman in your Pocket](https://github.com/gorelikroman/roman-in-your-pocket)):

```bash
claude plugin marketplace add gorelikroman/roman-in-your-pocket
claude plugin install roman-in-your-pocket@roman-in-your-pocket
claude plugin marketplace add gorelikroman/roman-in-your-pocket-products
claude plugin install roman-in-your-pocket-drabc-app@roman-in-your-pocket-products
```

The pack carries copies of `COMPONENT-MAP.md`, `docs/figma-map.md`, `docs/storybook-map.md`,
`docs/CONVENTIONS.md`, this README and the token export (its `knowledge/` folder), so they can be read where this repository is not available.
After changing one of them, refresh the pack: in `roman-in-your-pocket-products`, run
`python3 ../roman-in-your-pocket/scripts/sync_pack.py plugins/roman-in-your-pocket-drabc-app --source ../drabc-app-ds`.

## Status

- In sync with the Figma kit as of 2026-11-17, except the gaps listed in
  [COMPONENT-MAP.md](component-map.md) (Notes column).
- Motion values (overshoot, press depth, durations) follow the owner's description and have not been judged
  on a device yet.
- Code Connect: set up in the kit file for all 71 kit components (see [COMPONENT-MAP.md](component-map.md)).
