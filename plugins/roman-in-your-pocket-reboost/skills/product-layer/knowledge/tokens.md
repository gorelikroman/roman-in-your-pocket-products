<!-- COPY of docs/design-handbook/02-tokens.md in gorelikroman/reboost-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Reboost UI Kit tokens — Figma variables

> Captured from the live file `BvhK4O1XjvVipAAS7yZ1h3` via Figma MCP **2026-09-07**.
> The source of truth is Figma itself; this file is a snapshot as of that date. On
> divergence, trust Figma and regenerate the document (see `README.md` → "How to update").
>
> Read alongside `03-typography.md` (text styles) and `05-design-rules.md`
> (how to use these tokens).

## 0. Four collections

| Collection | Modes | Count | What it holds | Who binds to it |
|---|---|---|---|---|
| `01 Primitives` | `Mode 1` (default), `Reboost 2026` | 219 | raw color ramps, `space/*`, font families and weights, shadow colors | **no one directly** — only aliases from `02`/`03`/`04` |
| `02 Semantic` | `Reboost 2026` (default), `Mode 1` | 102 | `surface/* text/* fill/* border/* icon/*` — semantic colors | all components and all screen layers |
| `03 Sizing` | `Mobile` (default), `Desktop` | 80 | `padding/* gap/* radius/* stroke/* font/size|line|tracking/* icon/size/* tap/min` | auto-layout padding/gaps, radii, text styles |
| `04 Category` | `Reboost` (default) + 12 treatment categories | 18 | `key/*` — category accent colors | `02 Semantic` via aliases; the screen switches the mode |

**Two switches the PM needs to know:**

1. **Treatment category** — the `04 Category` collection mode on the screen frame
   (`weight-loss`, `ed`, `menopause`, `testosterone`, `birth-control`, `peptides`,
   `compounded-glp`, `hair-loss`, `anti-aging`, `lab-analysis`, `metabolic-support`,
   `anti-nausea`). Recolors the accent, gradient, headings. **Default is `Reboost`
   = green brand** (forest-green / sage-green). Colors are never hand-picked per category.
2. **Breakpoint** — the `03 Sizing` collection mode: `Mobile` (375) or `Desktop`.
   Changes the padding/gaps of the upper steps and heading sizes; everything ≤18px stays constant.

Regarding the `Mode 1` ↔ `Reboost 2026` modes in `01`/`02`: `Reboost 2026` is the current
warm palette (cream/forest/sage), `Mode 1` is the old neutral-blue one. New
screens are always in `Reboost 2026` (the `02 Semantic` default). Do not switch it.

## 1. `02 Semantic` — what colors what

Values are given for the default `Reboost 2026` mode (in parentheses — what it aliases to).

### Surfaces (`surface/*`) — frame and card backgrounds

| Token | Value | Role |
|---|---|---|
| `surface/background` | cream/400 `#fbf8f1` | screen background |
| `surface/card` | cream/25 `#fffffe` | card |
| `surface/accent` | cream/50 | light accent background |
| `surface/muted` | warm-neutral/100 `#f3f1ed` | muted block, secondary panel |
| `surface/popover` | white | popups, menus, sheets |
| `surface/inverse` | forest-green/900 | inverse (dark) block |
| `surface/brand` | forest-green/50 `#e6edeb` | brand panel, light Icon Badge |
| `surface/brand-subtle` | `key/subtle` (12% accent) | barely-visible brand background |
| `surface/brand-strong` | forest-green/500 `#064c39` | strong brand background |
| `surface/success` · `warning` · `info` · `urgent` · `destructive` | green/50 · amber/50 · blue/50 · red/50 · red/50 | feedback backgrounds — only pair with the matching `text/*` and `fill/*` |
| `surface/avatar` | white | avatar backing |
| `surface/white-10 … white-80` | white with alpha | panels over photos/gradients |

### Text (`text/*`)

| Token | Value | Role |
|---|---|---|
| `text/main` | forest-green/700 `#043529` | primary text (note: not black, but dark green) |
| `text/heading` | `key/heading` | headings — recolored by category |
| `text/secondary` | warm-neutral/600 `#6d665c` | secondary text, captions |
| `text/tertiary` | warm-neutral/400 | tertiary, placeholders |
| `text/disabled` | warm-neutral/400 | disabled |
| `text/on-fill` | white | text on a filled button |
| `text/on-surface` | warm-neutral/900 | text on a light panel |
| `text/brand` | forest-green/600 | brand accent text, links |
| `text/success` · `warning` · `info` · `urgent` | sage-green/600 · gold/700 · lavender/700 · red/600 | feedback |
| `text/highlight` | lavender/700 | highlight (rarely used; lavender is being phased out of new screens) |
| `text/accent` | gold/600 | gold accent (e.g. "Dose increases…" on a plan card) |
| `text/sage`, `text/sage-light` | sage-green/500 · /300 | soft green text |
| `text/white-10 … white-80` | white with alpha | on dark/photo backgrounds |
| `text/status` | **broken** — aliases to a variable that doesn't exist (`→?`) | do not use; a candidate for removal |

### Interactive element fills (`fill/*`)

| Token | Value | Role |
|---|---|---|
| `fill/primary` | forest-green/500 `#064c39` | primary CTA (in `Reboost 2026`); in categories → `key/primary-1` |
| `fill/primary-hover` | sage-green/800 | primary hover |
| `fill/secondary` | warm-neutral/100 | secondary button / panel |
| `fill/disabled` | warm-neutral/150 | disabled |
| `fill/destructive` · `error` | red/500 | dangerous action / error |
| `fill/success` · `warning` · `info` | sage-green/600 · amber/500 · lavender/700 | filled feedback badges/icons |

### Borders (`border/*`)

| Token | Value | Role |
|---|---|---|
| `border/main` | warm-neutral/200 `#e7e3dd` | default card border |
| `border/secondary` · `tertiary` | warm-neutral/150 · /100 | quieter |
| `border/strong` | warm-neutral/400 | strong |
| `border/input` | warm-neutral/200 | input field |
| `border/selected` | `border/brand` → forest-green/500 | selected card/option |
| `border/brand` | forest-green/500 (in categories, `key/stroke`) | brand |
| `border/focus` | `key/primary-2` | focus ring |
| `border/disabled` | warm-neutral/200 | disabled |
| `border/success` · `warning` · `info` · `urgent` · `destructive` | feedback | |
| `border/highlight` · `accent` · `sage` · `sage-light` | lavender/500 · gold/600 · sage-green/500 · /300 | rare accents |
| `border/width` · `border/width-focus` | → `stroke/default` (1) · `stroke/thick` (2) | thicknesses |
| `border/white-10 … white-80` | white with alpha | |

### Icons (`icon/*`)

`icon/main` (→ `key/primary-1`, i.e. brand-colored), `icon/primary`, `icon/secondary`
(warm-neutral/600), `icon/tertiary`, `icon/disabled`, `icon/on-fill` (white),
`icon/success` · `warning` · `info` · `urgent` · `destructive`, `icon/highlight`,
`icon/accent`, `icon/sage`, `icon/sage-light`, `icon/white-10 … 80`.

### Gradient and effects

| Token | Value |
|---|---|
| `gradient/from` · `gradient/to` | → `key/primary-1` · `key/primary-2` (in the default mode, forest-green/700 → sage-green/500) |
| `effect/brand-glow` | → `key/glow` (32% accent) |
| `effect/brand-subtle` | → `key/subtle` (12% accent) |
| `Easing` | type EXPRESSION — an animation curve, not relevant to screen design |

The paint style `gradient/hero-fade` is the canonical 2026 hero gradient:
forest-green/500 → sage-green/700 → sage-green alpha 85/47/22/7/2 → 0. All
stops are bound to primitives. This is the soft green "glow" in the checkout-screen
header and in `Navigation/Header` (see `05-design-rules.md` §4).

## 2. `04 Category` — 18 keys × 13 modes

| Key | Role | `Reboost` (default) | `weight-loss` | `ed` | `menopause` | `hair-loss` |
|---|---|---|---|---|---|---|
| `key/primary-1` | accent, primary CTA, `icon/main` | forest-green/700 | `#f59200` | `#257daf` | `#db2777` | `#855838` |
| `key/primary-2` | second gradient stop, focus | sage-green/500 | `#ffbb29` | `#1a5a80` | `#f472b6` | `#d2a778` |
| `key/bg` | category background | cream/50 | `#fdf2e0` | `#e9f2f6` | `#f7e8ef` | `#f4efec` |
| `key/stroke` | brand border | sage-green/500 | `#f59200` | `#257daf` | `#db2777` | `#855838` |
| `key/heading` | heading color | forest-green/900 | `#583500` | `#0e3449` | `#4c0b28` | `#3e2819` |
| `key/subtle` | 12% background | forest-green α12 | α12 | α12 | α12 | α12 |
| `key/strong` | dark accent (done pills in progress bar) | gold/500 | `#7f4c00` | `#144561` | `#651136` | `#533723` |
| `key/glow` | 32% glow | forest-green α32 | … | … | … | … |
| `key/alpha/5|15|50|70` | accent with alpha | | | | | |
| `key/tint/2|5|8|15|50|70` | opaque accent tints on white | | | | | |

Remaining modes: `testosterone` (`#ff6b02`), `birth-control` (`#0e9aae`),
`peptides` (`#7c3aed`), `compounded-glp` (`#0d9488`), `anti-aging` (`#b07f1e`),
`lab-analysis` (`#0e7490`), `metabolic-support` (`#4338ca`), `anti-nausea` (`#0284c7`).

**Default is green `Reboost`** (owner decision, 2026-09-07). If the PM hasn't named a
category, build in `Reboost`, as the entire Weight Loss 2026 checkout was built. In the
`globals.css` code, the default `data-theme` is still `weight-loss` (orange) — an open code
fix, see `07-staleness-report.md` §D.

## 3. `03 Sizing` — sizes (Mobile → Desktop)

### Spacing: one naming ladder for padding and gap

| Step | `padding/*` | `gap/*` | Mobile | Desktop |
|---|---|---|---|---|
| 3xs | ✓ | ✓ | 2 | 2 |
| 2xs | ✓ | ✓ | 4 | 4 |
| xs | ✓ | ✓ | 6 | 6 |
| sm | ✓ | ✓ | 8 | 8 |
| md | ✓ | ✓ | 12 | 12 |
| lg | ✓ | ✓ | 16 | 16 |
| xl | ✓ | ✓ | 20 | 24 |
| 2xl | ✓ | ✓ | 24 | 32 |
| 3xl | ✓ | ✓ | 32 | 40 |
| 4xl | ✓ | ✓ | 40 | 48 |
| 5xl | ✓ | ✓ | 48 | 56 |
| 6xl | — | ✓ | 64 | 80 |

All steps alias to `space/*` in `01 Primitives`
(`space/2 4 6 8 12 16 20 24 32 40 48 56 64 80`). Step roles are in `05-design-rules.md` §3.
Page margin = `padding/xl` (20 on mobile, 24 on desktop).

### Radii

| Token | px | Where |
|---|---|---|
| `radius/3xs` | 2 | micro |
| `radius/2xs` | 4 | checkbox, small chips |
| `radius/xs` | 6 | |
| `radius/sm` | 8 | |
| `radius/md` | 12 | inputs, inner card blocks, brand tabs |
| `radius/lg` | 16 | cards, OptionButton |
| `radius/xl` | 20 | |
| `radius/2xl` | 24 | top of a bottom sheet |
| `radius/full` | 999 | pills, buttons |

### Strokes, sizes

`stroke/default` 1 · `stroke/thick` 2 · `stroke/icon` 1 (scope ALL — do not bind
icon strokes to it, they're drawn at 1.5–2 inside the component) ·
`icon/size/sm|md|lg` 16 / 20 / 24 · `tap/min` **44** (Mobile and Desktop).

Owner decision, 2026-09-07: minimum tap target is **44** everywhere. The Figma variable
was changed from 48 to 44 in both modes; the code (`--tap-min: 44px`, `Button size="icon"` 44×44)
already matches.

### Font sizes (Mobile → Desktop, px)

| Role | size | line | Role | size | line |
|---|---|---|---|---|---|
| `display` | 36 → 56 | 44 → 64 | `body-l` | 18 | 28 |
| `h1` | 30 → 44 | 33 → 48.4 | `body-m` | 16 | 24 |
| `h2` | 26 → 34 | 32 → 40 | `body-s` | 14 | 20 |
| `h3` | 22 → 28 | 26.4 → 33.6 | `label-l` | 16 | 20 |
| `h4` | 20 → 22 | 24 → 28 | `label-m` | 15 | 20 |
| `subtitle` | 18 | 24 | `label-s` | 13 | 16 |
| `subtitle-sm` | 16 | 17.6 | `caption` | 13 | 18.2 |
| `helper` | 12 | 16 | `overline` | 11 | 16 |
| `eyebrow` | 12 | 16 | `footnote` | 10 | 13 |

Tracking: `font/tracking/tight` −2 · `snug` −1 · `normal` 0 · `wide` 0.5 · `caps` 6 (percent).
Headings grow on desktop; everything ≤18px is constant.

## 4. `01 Primitives` — palette (do not bind directly)

**Color ramps** (steps 25 · 50 · 100 … 900, neutrals also have 150):

| Ramp | 500 | Character | Role in the system |
|---|---|---|---|
| `color/forest-green` | `#064c39` | dark forest green | Reboost 2026 brand: primary, text/main (700), inverse (900) |
| `color/sage-green` | `#70a388` | sage | second gradient stop, success, hover |
| `color/cream` | `#faf6ed` | cream | screen and card backgrounds (400 / 25) |
| `color/warm-neutral` | `#8f8779` | warm gray | secondary text, borders, disabled |
| `color/gold` | `#f5c145` | gold | `key/strong`, `text/accent`, warning text |
| `color/lavender` | `#b0b0fa` (700 `#7b47ee`) | lavender | info / highlight — **being phased out to green in new screens** |
| `color/neutral` | `#778091` | cool gray | old `Mode 1` palette |
| `color/blue` | `#2f6bff` | blue | old palette; `surface/info` |
| `color/green` | `#1fa971` | | `surface/success` |
| `color/amber` | `#e0a106` | | warning |
| `color/red` | `#e5484d` | | error / destructive / urgent |

Plus alpha ramps `color/<ramp>/alpha/5…90` for forest-green, sage-green, lavender,
gold, cream; `color/shadow/xs…xl` (neutral/900 with 6–20% alpha) for shadows; `color/white`.

**Fonts:** `font/family/primary` = **Host Grotesk**, `font/family/secondary` =
**Roboto**; `font/weight/regular|medium|semibold|bold`. Poppins and Inter are legacy,
prohibited in new mockups (one style, `price Prefix`, on Inter is still alive in the file — cruft).

## 5. Effect styles (shadows)

| Style | Layers | Role |
|---|---|---|
| `shadow/xs` | 0 1 3 | focus rings, slider thumb |
| `shadow/sm` | 0 2 3 + 0 1 2 | cards at rest, rows |
| `shadow/md` | 0 4 8 −2 + 0 2 4 −1 | popovers, dropdowns, `Forms/List` |
| `shadow/lg` | 0 10 20 −4 + 0 4 8 −2 | dialogs, sheets, popups |
| `shadow/xl` | 0 14 32 −6 + 0 8 16 −4 | toasts, the topmost layer |
| `shadow/brand-subtle` | 0 4 10 −2 | soft brand shadow |
| `shadow/brand-glow` | 0 6 16 −2 + 0 0 24 | brand glow |

Shadow color is bound to `color/neutral/900` (neutral, not black).

## 6. What's prohibited (brief; full list in `05-design-rules.md`)

- A bare hex / bare number instead of a variable — blocking.
- Binding directly to `01 Primitives` from a screen.
- Variables from the "UX/UI Redesign" library (collections `mapped`, `Output`,
  `output`, `mesures`, `brand`, `responsive`) — prohibited by client decision,
  2026-08-22; same-named tokens there have different values.
- Manual recoloring for a category instead of using the `04 Category` mode.
