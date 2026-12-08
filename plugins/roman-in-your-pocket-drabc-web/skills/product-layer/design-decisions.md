# Design decisions log — DoktorABC Web

> The project's own yardstick. The `roman-in-your-pocket` skill carries the universal rules;
> everything specific to this product lives here. Reasons, counts and contrast figures for
> every row: `knowledge/system-decisions.md` (same IDs).
>
> Created: 2026-12-01 · Project owner: Roman Gorelik · Source:
> `docs/design-handbook/09a-system-decisions.md` in `gorelikroman/doktorabc-web-ds`

## Status legend

| Status | Meaning |
|---|---|
| `candidate` | seen in one cluster; the project owner has not objected |
| `confirmed` | seen on 3+ screens across 2+ clusters, or decided by the owner directly |
| `decision-needed` | the product does it two ways, or the decision touches the brand; the owner decides |

Rows keep a stable ID; hard rules, exceptions and answers cite it. A confirmed row outranks a
universal `warning` or `note`, never a universal `blocking`.

## Owner confirmations

- 2026-11-29 — typography round 1: the owner delegated the choice ("pick the options yourself
  by the lenses"); 14 rows decided, shown on six whole screens before and after.
- 2026-12-01 — the owner delegated every open "several variants → one" decision of the system
  ("decide all averages and rules yourself"). All rows below are
  `confirmed (owner-delegated, 2026-12-01)`. The owner has not yet reviewed them one by one:
  an objection supersedes the row.
- 2026-12-01 — before / after on three whole production screens (shipping, personal data, my
  orders): the owner confirmed RAD-1, COL-11, CMP-3, COL-2 and COL-4 as shown and declined the
  lighter field border. These five rows are `confirmed (owner, 2026-12-01 · before/after R2)`.

## Colour

| ID | Decision | Status |
|---|---|---|
| COL-1 | One brand and action green, `#269c6e`. Teal `#0a9281` has no role in new designs. | confirmed |
| COL-2 | Links and green text are `text-link` `#00734a`; `#269c6e` never for text under 24 px. | confirmed (owner, 2026-12-01 · before/after R2) |
| COL-3 | Error text `#cc0000`; error border and icon `#ef4444`; surface `#ffebeb`. Always icon plus message. | confirmed |
| COL-4 | Success text `#00734a`; icon and border `#61a333`; surface `#e2fcf2`. Neon `#19d845` removed. | confirmed (owner, 2026-12-01 · before/after R2) |
| COL-5 | Info `#257db0`, surface `#e8f1ff`. `#318aff` removed. | confirmed |
| COL-6 | Navy `#0d2c54` is `text-heading` (titles, subtitle under a page title). Body is `text-primary` `#08080a`. | confirmed |
| COL-7 | No pure black text; `#000` only in shadows and the scrim. | confirmed |
| COL-8 | One cool neutral ramp; warm greys removed. | confirmed |
| COL-9 | One grey for information, `text-secondary` `#616975`. `#99a3b2` is placeholder only. | confirmed |
| COL-10 | Care+ orange `#f59200`; Care+ text `#e88103` on large text only; warning text and small Care+ labels `#895505`. | confirmed |
| COL-11 | `border-subtle` dividers and resting cards; `border-control` `#7d8794` edge of fields, checkboxes, radios; focus ring `#269c6e` 2 px offset 2 px. | confirmed (owner, 2026-12-01 · before/after R2) |
| COL-12 | Selected = `surface-selected` fill + 1 px `border-primary` + the control filled. | confirmed |
| COL-13 | Grey page `#f5f6f7`, white cards. | confirmed |

## Typography

| ID | Decision | Status |
|---|---|---|
| TYP-1 | Poppins for meaning (titles, buttons, prices), Roboto for reading (body, captions, fields); weights 400–700. | confirmed |
| TYP-2 | Scale 12 / 14 / 16 / 18 / 24, plus 20 for overlay titles and 32 for the desktop page title. | confirmed |
| TYP-3 | Fifteen roles; a layer gets a role, never a size. | confirmed |
| TYP-4 | One `title-page` 24/32 Bold per screen; subtitle `body-lg` 8 px below; card title `title-card`; `emphasis` is not a heading level. | confirmed |
| TYP-5 | Line heights on the 4 px grid (18/26 excepted); no 100 % line height. | confirmed |
| TYP-6 | Field text 16 px. | confirmed |
| TYP-7 | Button label Poppins Bold 16/24 (56, 44) and 14/20 (36); sentence case, verb first. | confirmed |

## Spacing, radius, shadow, layout

| ID | Decision | Status |
|---|---|---|
| SPC-1 | 4 px grid: 0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80. | confirmed |
| SPC-2 | Gap by relation: 4 / 8 / 12 / 16 / 24 / 32 (parts · title–subtitle · list rows · fields and padding · cards · sections). | confirmed |
| SPC-3 | Gutter 16 mobile, 32 from 768; card padding 16 mobile, 24 from 768. | confirmed |
| RAD-1 | `xs` 4 checkbox · `sm` 6 tags, 36 px buttons · `md` 12 buttons, fields, option rows, cards · `lg` 16 modals · `xl` 24 sheet top · `full` pills, avatars, radios. | confirmed (owner, 2026-12-01 · before/after R2) |
| RAD-2 | No fixed 30 px or 20 px corners on tall blocks; `full` only for real pills and circles. | confirmed |
| SHD-1 | Six shadows by meaning; cards on the grey page carry none. | confirmed |
| LAY-1 | Breakpoints 640, 768, 1024, 1200; frames 375 and 1440; container 1140; columns 540 / 730 / 1140. | confirmed |
| LAY-2 | Mobile first; the main action of a funnel step sits in a sticky bottom bar. | confirmed |

## Components and motion

| ID | Decision | Status |
|---|---|---|
| CMP-1 | Button heights 56 / 44 / 36, radius 12 (6 at 36); one primary per screen. | confirmed |
| CMP-2 | Button variants: primary, secondary, neutral, text, careplus, danger. | confirmed |
| CMP-3 | Fields 56 high, floating label, 1 px `border-control`, radius 12, text 16; error with icon and message below. | confirmed (owner, 2026-12-01 · before/after R2) |
| CMP-4 | Radio 20 circle, checkbox 20 box radius 4, 2 px `border-control` at rest, hit area 44. | confirmed |
| CMP-5 | Questionnaire answer = full-width option row, min 64, radius 12. | confirmed |
| CMP-6 | Bottom sheet on mobile, centred modal from 768; `title-overlay`; one primary; scrim 50 %. | confirmed |
| CMP-7 | Status is a badge with a word, one colour per meaning. | confirmed |
| MOT-1 | Restrained motion: 120 / 200 / 300 ms, standard easing, no overshoot or bounce. | confirmed |

## Tolerated exceptions

| Where | Deviates from | Why tolerated | Until |
|---|---|---|---|
| `Button` primary | lens 10 · text contrast (white on `#269c6e → #7aba47`, 2.35–3.47 : 1) | brand CTA of production; changing it is a brand decision | open question 1 |
| `Button` careplus | lens 10 · text contrast (white on orange gradient) | same | open question 2 |
| `title-card` 18/26 | TYP-5 (4 px grid) | two-line card titles need 26 | permanent |

These two contrast exceptions are **not** a product override of a universal blocking rule: the
critic keeps reporting them as `decision-needed` until the owner answers.

## Open questions

1. Primary button label contrast: keep the gradient with white (A), solid `#00734a` (B, 5.93 : 1,
   token `surface-primary-strong`), or a darker gradient `#00734a → #269c6e` (C)?
2. Care+ button: white label (A) or dark label `#08080a` on the same gradient (B)?
3. Keep two font families, or move body text to Poppins later?
4. Market screens (FR, CH, UK) are known from code; who provides test accounts for the
   logged-in parts?
5. The dev migration list (`11-dev-migration.md`) predates round 2: regenerate and hand to
   developers, in which order?

## Superseded decisions

- 2026-11-28 proposals in `docs/design-handbook/09-decisions.md` (round 1 table, all
  `proposed`) and the proposal tables in chapters 02 and 03: replaced by the rows above where
  they differ (spacing ladder without 6, 10, 28, 60; radius ladder without 8 and 20; type scale
  without 10 and 13; error, success and info text colours).
