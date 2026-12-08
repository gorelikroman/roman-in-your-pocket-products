<!-- COPY of docs/design-handbook/09a-system-decisions.md in gorelikroman/doktorabc-web-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# System decisions — round 2, delegated (2026-12-01)

On 2026-12-01 the owner delegated every open "several variants → one" decision: *"decide all
averages and rules yourself, on the knowledge in my GitHub project"* (roman-in-your-pocket).
This file is the result. Each row was decided by the lenses of roman-in-your-pocket and by
counts from production code and the Figma mirror, and each row names its reason.

Status of every row: `approved (delegated, 2026-12-01)`. The owner can overturn any row; an
overturned row moves to "Superseded" at the bottom with the date. Round 1 (typography, 14
rows) lives in ../audits/typography-2026-11/decisions/round-1.md (`../audits/typography-2026-11/decisions/round-1.md` in the doktorabc-web-ds repository)
and is summarised under TYP below. The older proposal tables stay in
09-decisions.md (`09-decisions.md` in the doktorabc-web-ds repository) as history.

Values live in one place: [`packages/ui/tokens/tokens.json`](tokens.json).
This file says **why**; the token file says **what**.

Evidence used: code counts from chapters 02 and 03 (snapshot 2026-11-24), the typography scan
of 546 mobile screens (2026-11-28), and a geometry scan of 56 mobile mirror frames on the main
flow, choose treatment, delivery and My Account pages (2026-12-01). Contrast ratios are
computed against white (WCAG 2 formula).

## Owner confirmations

- 2026-12-01 — after seeing three whole production screens before and after
  ([audits/system-2026-12](README.md)), the owner confirmed the three
  most visible changes as shown: radius 12 for cards and fields (RAD-1), field border `#7d8794`
  (COL-11, CMP-3) and green text `#00734a` (COL-2, COL-4). His words: "everything in the after is
  great, keep it". The lighter border `#99a3b2` was offered as a fallback and declined.

## Colour

| ID | Question | Decision | Reason |
|---|---|---|---|
| COL-1 | Which green is the brand green: `#269c6e`, teal `#0a9281`, `#1f9976`, `#15967c`? | `#269c6e` (`green-dark-500`) is the one action and brand green. Teal stays a primitive for migration only: no semantic role points at it, new designs never use it. | One accent, one meaning (lens 03). In the mirror teal appears only in header icons and the avatar (62 + 16 + 8 vectors) and one login button; every CTA, link and selected radio is `#269c6e`. Two greens of the same lightness cannot carry two meanings. |
| COL-2 | Link and green text colour | `text-link` = `green-dark-600` `#00734a`. `#269c6e` is not used for text below 24 px. | `#269c6e` on white is 3.47 : 1, under the 4.5 : 1 needed for text (lens 10). `#00734a` is 5.93 : 1 and is already `mapped-text-link` in the CMS tokens. |
| COL-3 | Error colour: `#ef4444` (funnel) or `#cc0000` (CMS) | Text: `red-500` `#cc0000`. Field border and icon: `red-450` `#ef4444`. Surface: `red-50`. | `#ef4444` is 3.76 : 1 on white: enough for a border or icon (3 : 1), not for text. `#cc0000` is 5.9 : 1. An error is never colour alone: icon plus text. |
| COL-4 | Success colour, neon `#19d845` | Text: `green-dark-600`. Icon and border: `green-light-500` `#61a333`. Surface: `green-dark-100`. `#19d845` is removed. | `#61a333` is 3.09 : 1 on white: fine for a check icon, not for text. The neon green has 9 uses and no role. |
| COL-5 | Info colour: `#318aff` or `#257db0` | `blue-500` `#257db0` for text and icons, `blue-50` surface. `#318aff` is removed. | `#257db0` is 4.53 : 1 (passes), `#318aff` is 3.38 : 1 (fails), and the CMS already uses `#257db0`. |
| COL-6 | Navy `#0d2c54`: brand or legacy? | Kept as `text-heading`: page titles, card titles, the subtitle under a page title. Body text is `text-primary` `#08080a`. Care+ titles are `#08080a` or the Care+ gradient. | 185 uses in code, 330 strokes and 166 title layers in the mirror: it is the funnel's identity. Two near-blacks get two fixed roles instead of being mixed freely. |
| COL-7 | Pure black text (`#000`, 333 places) | `#08080a`. Pure black only inside shadows and the scrim. | One near-black; the difference is invisible, the token count halves. |
| COL-8 | Warm greys (`#757575`, `#616161`, `#666666`, `#4b5b4b`) | Fold into the cool neutral ramp. | One grey family; mixed warm and cool greys read as dirt (lens 03). |
| COL-9 | Grey text | One grey for information: `text-secondary` `#616975` (5.55 : 1). `#99a3b2` (2.55 : 1) is `text-placeholder` only and never carries information; disabled text is `neutral-700`. | Round 1, TY-P04.2. Every lighter grey fails contrast. |
| COL-10 | Care+ orange: `#f59200` or `#f08e00` | `orange-500` `#f59200`. Care+ text and links: `orange-550` `#e88103` on large text only; body text inside Care+ stays `text-primary`. Warning text and small Care+ labels: `orange-800` `#895505` (6.2 : 1; `#b77208` is 3.9 : 1 and fails). | ΔE 1.3 between the two candidates: indistinguishable, the funnel value has more uses. Orange is a low-contrast hue on white, so it is kept for fills, large titles and icons. |
| COL-11 | Borders | `border-subtle` `neutral-300` for dividers and resting cards; `border-control` `neutral-1000` for the edge of fields, checkboxes and radios; `border-default` `neutral-400`; selected `border-primary`; focus ring `green-dark-500`, 2 px, offset 2 px. | `#dee3ed` and its neighbours are 396 + 974 strokes in the mirror. The ring needs 3 : 1 against white: `#269c6e` has 3.47. |
| COL-12 | Selected state | Fill `surface-selected` `#f7faef` plus 1 px `border-primary`, plus the filled radio or check. | Already the production pattern (13 + 14 cards in the scan). Selection is never shown by colour alone: the control changes too. |
| COL-13 | Page background | Page `surface-page` `#f5f6f7`, cards white. | Production: `--primary-gray` page, white cards (172 of 290 scanned cards are white without a border). |

## Typography

| ID | Decision | Reason |
|---|---|---|
| TYP-1 | Two families. Poppins carries meaning: titles, buttons, prices. Roboto carries reading: body, captions, fields. Weights 400, 500, 600, 700 only. | Round 1, TY-P03.1. Production uses both about equally but without a split; a split by role makes the choice mechanical. |
| TYP-2 | Mobile scale 12 / 14 / 16 / 18 / 24, plus 20 for overlay titles and 32 for the desktop page title. 10, 11, 13, 15, 17, 22, 23, 26, 28 px are removed. | Round 1, TY-P01, P04, P05. Steps closer than about 1.15× are not seen as different levels (lens 02). |
| TYP-3 | Fifteen roles (`type` in the token file). A text layer gets a role, never a size. | Handbook rule 5. |
| TYP-4 | One page title per screen, `title-page` 24/32 Bold, `text-heading`; subtitle `body-lg`, 8 px below. Card title `title-card` 18/26 SemiBold. `emphasis` 16/24 SemiBold is not a heading level. | Round 1, TY-P01, P02. |
| TYP-5 | Line heights sit on the 4 px grid: 16, 20, 24, 26*, 28, 32, 40. (*18/26 is the one exception, kept for two-line card titles.) Line height 100 % is removed. | Round 1, TY-P04.3: 12/12 clipped descenders on 230 screens. |
| TYP-6 | Field text is 16 px. | Smaller text makes iOS zoom the page on focus (lens 12). |
| TYP-7 | Button label Poppins Bold 16/24 (56 and 44 px buttons), Bold 14/20 (36 px). Sentence case, verb first. | Production: 15 of 24 scanned primary buttons are Poppins Bold 16. |

## Spacing, radius, shadow, layout

| ID | Decision | Reason |
|---|---|---|
| SPC-1 | 4 px grid, thirteen steps: 0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80. The 5 px family (5, 10, 15, 25, 30) and 6, 14, 28, 60 are removed. | 78 % of production values already sit on this grid; two grids side by side produce the visible misalignment. Fewer steps, clearer jumps (handbook rule 7). |
| SPC-2 | A gap is chosen by relation: 4 parts of one thing (icon and its label) · 8 title and its subtitle, label and its value · 12 rows of one list, field and its hint · 16 between fields, card padding, page gutter · 24 between cards and blocks · 32 between sections · 40 to 80 page top and bottom on desktop. | Proximity is the grouping signal (lens 01): what belongs together sits closer than what does not. Handbook rule 5. |
| SPC-3 | Page gutter 16 px on mobile (was 15), 32 px from 768 (was 30). Card padding 16 on mobile, 24 from 768. | Same grid everywhere; the 1 px change is invisible. |
| RAD-1 | Radius by role: `xs` 4 checkbox · `sm` 6 tags and 36 px buttons · `md` 12 buttons, fields, option rows, cards · `lg` 16 modals and large promo cards · `xl` 24 top of a bottom sheet · `full` pills, avatars, radios. | Production: buttons 12, newer fields and Care+ / Shipping V2 cards 12 to 16, legacy cards and fields 6. One radius for everything a finger taps at 44 px and up, so a 12 px button no longer sits inside a 6 px card. Legacy 6 → 12 is the largest visible change of this round. |
| RAD-2 | 30 px "pill" corners on tall blocks, 20 px option rows | → `md` 12. `full` only when the element is a real pill (height ≤ 36) or a circle. | A fixed 30 px radius is a pill at 56 px and a blob at 120 px. |
| SHD-1 | Six shadows: `xs` resting card on white · `sm` dropdown, raised card · `md` popover · `lg` Care+ card · `xl` modal and sheet · `sticky` the bar above a sticky CTA. Cards on the grey page carry no shadow. | 116 different shadows in production for 183 uses. Elevation should say "this floats above that", nothing else (lens 03). |
| LAY-1 | Breakpoints (min-width) 640, 768, 1024, 1200. Design frames 375 and 1440; content container 1140; funnel column widths 540 / 730 / 1140. | Chapter 02: six competing mobile/desktop borders today, 768 is the dominant one. |
| LAY-2 | Mobile first: every screen is designed at 375 first; the main action sits in a sticky bar at the bottom on funnel steps. | About 90 % of users are on mobile. |

## Components

| ID | Decision | Reason |
|---|---|---|
| CMP-1 | Button heights 56 (page and sheet CTA), 44 (inside cards), 36 (inline). Radius 12 (6 at 36 px). One primary button per screen. | Scan: h56 r12 gradient is the dominant CTA (15), h44 and h36 the secondary sizes. |
| CMP-2 | Button variants: `primary` (green gradient), `secondary` (white, 2 px green border), `neutral` (grey), `text`, `careplus` (orange gradient, Care+ only), `danger`. | Production has these six under about twenty different stylings. |
| CMP-3 | Fields: 56 px high, floating label, 1 px `border-control` `#7d8794`, radius 12, text 16. Error: `border-error`, icon, message below in `caption-strong` `text-error`. | Scan: 56 px is the dominant field height; the label already floats in production. The resting border is darker than production's `#dbe1eb` (1.3 : 1): the edge of a control needs 3 : 1, `#7d8794` has 3.6 : 1 (lens 10). |
| CMP-4 | Radio 20 px circle, checkbox 20 px box radius 4; unselected 2 px `border-control`, selected `surface-primary` fill. Hit area 44 px. | Scan: 140 radios at 20 px. The 3 px light ring `#eef1f6` on white is 1.1 : 1, invisible to many people, so the resting border is `border-control` (3.6 : 1). |
| CMP-5 | Questionnaire answer: full-width option row, 64 px min height, radius 12, selected state as COL-12. | Scan: h64 neutral option buttons. |
| CMP-6 | Overlays: bottom sheet on mobile, centred modal from 768. Title `title-overlay`, one primary action, close button top right, scrim `rgba(8,8,10,.5)`. | 154 overlay frames in the mirror with mixed sheet and modal shapes on the same width. |
| CMP-7 | Status is a badge with text, one colour per meaning: neutral, info, success, warning, error, Care+. | Lens 05: colour alone is not a status. |
| MOT-1 | Motion register: restrained. 120 / 200 / 300 ms, `cubic-bezier(0.2, 0, 0, 1)`; no overshoot, no bounce, no decorative motion; reduced motion respected. | Medical product: playful motion undermines trust (products HANDOFF: overshoot is blocking here). |

## Open, needs the owner (not decided by delegation)

These touch the brand or the business, so they were left as they are in production and flagged.

| # | Question | Measured | Options |
|---|---|---|---|
| 1 | **White label on the primary gradient.** The brand CTA is white Bold 16 on `#269c6e → #7aba47`. | White is 3.47 : 1 at the dark end, about 2.9 : 1 under the centred label, 2.35 : 1 at the light end. Text needs 4.5 : 1. This breaks a universal blocking rule (lens 10). | A: keep (current, default in the kit). B: solid `green-dark-600` `#00734a`, 5.93 : 1 (token `surface-primary-strong` exists). C: darker gradient `#00734a → #269c6e`. |
| 2 | Care+ gradient button: white on `#f59200 → #ffb909`. | About 2.2 : 1 to 1.7 : 1. Same blocking rule. | A: keep. B: dark label `#08080a` on the same gradient (about 9 : 1). |
| 3 | Two families cost one more font download on mobile. | Poppins 4 weights + Roboto 3. | Keep both (decided TYP-1) or move body to Poppins later. |
| 4 | Market screens are known from code only (FR, CH, UK). | 8 of about 60 differences spot-checked. | A guest walk per market confirms them; see `docs/product/markets.md`. |

## Superseded

Nothing yet.
