<!-- COPY of docs/design-handbook/05-design-rules.md in gorelikroman/doktorabc-web-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Design rules — how to make a DoktorABC screen

The rules a designer, a PM or an agent follows to make a new screen that looks and behaves
like the DoktorABC website. Values are in [`tokens.json`](tokens.json),
reasons in [09a-system-decisions.md](system-decisions.md), components in Storybook
(`apps/storybook`) and in the Figma UI kit (see [01-figma-map.md](figma-map.md)).

Universal UX rules (hierarchy, states, forms, accessibility) come from the
`roman-in-your-pocket` skill. This chapter adds only what is specific to this product.

## 1. Before drawing

1. **Find the screen's place in the product.** Open [../product/README.md](README.md):
   which flow, which step, which market. A new screen almost always is a variant of an existing
   one; start from that one ([../product/screens.md](screens.md) gives its Figma link).
2. **Name the archetype** (section 2). It fixes the shell, the title, where the main action sits.
3. **Write the state list** before the first frame: loading, empty, error, success, and the
   product's own states for that step (section 7).
4. **Check the markets** ([../product/markets.md](markets.md)): does the step differ in
   FR, CH or UK? If yes, the design shows each differing market as its own frame.
5. Mobile 375 first, desktop 1440 second. Never desktop only.

## 2. Screen archetypes

Every screen is one of these. The shell is not redesigned per screen.

| Id | Archetype | Shell | Title | Main action | Reference (mirror) |
|---|---|---|---|---|---|
| P1 | Questionnaire step | funnel header, grey page, one column 343 | question as `title-page`, hint `body-lg` | answer rows; sticky "Weiter" when the answer needs confirming | page `02 · Questionnaire`, `23:596` |
| P2 | Message / status screen | funnel header, centred column | `title-page` + one `body-lg` paragraph | one primary button, optional text button | evaluation, guards: `07 · Sign-up, auth & contact` |
| P3 | Selection / catalogue | funnel header, list of selectable cards, summary | `title-page` | sticky CTA with the price | choose treatment `103:3854` |
| P4 | Checkout step | funnel header with progress, stacked cards (address, delivery, summary) | `title-page`; each card `title-card` | sticky CTA "Bestätigen & bezahlen" | shipping `386:20`, payment `66:2139` |
| P5 | Auth / simple form | funnel header, one card with the form | `title-page` | primary at the end of the form | sign-up `122:2` |
| P6 | Confirmation with tasks | funnel header, success block, "what happens next" steps, task cards | `title-page` | primary to My Account | thank-you `46:2` |
| A1 | Account list / hub | account header, account navigation, list of cards | `title-page` | per-card actions | my orders `37:275` |
| A2 | Account detail | account header, back link, stacked info cards, tracker | `title-page` (order name), status badge next to it | contextual, at most one primary | order details `103:18852` |
| A3 | Account settings form | account header, one form card | `title-page` | "Speichern" at the end of the form | page `14 · My Account`, Settings |
| O1 | Sheet / modal | bottom sheet on mobile, centred modal from 768 | `title-overlay` | one primary, optional secondary | page `04`, Modals |
| O2 | Tooltip / popover | anchored, max 280 wide | none or `body-strong` | none | |
| O3 | Toast / notice | top of the viewport, auto-dismiss except errors | one line `body-strong` | optional text action | |

## 3. Anatomy of a funnel step (mobile 375)

```
┌ Header 64 ─ logo · (step progress) · help / cart ┐
│ page background  surface-page                    │
│  gutter 16                                       │
│  Title            title-page   text-heading      │
│  8                                               │
│  Subtitle         body-lg      text-heading      │
│  24                                              │
│  ┌ Card  radius md · padding 16 · white ───────┐ │
│  │ Card title     title-card                   │ │
│  │ 12                                          │ │
│  │ rows / fields, 16 between fields            │ │
│  └─────────────────────────────────────────────┘ │
│  24 between cards                                │
│  …                                               │
│  bottom padding = height of the sticky bar + 24  │
├ Sticky CTA ─ shadow-sticky · padding 16 ─────────┤
│  [ primary button 56, full width ]               │
│  optional one-line note, caption                 │
└──────────────────────────────────────────────────┘
```

Desktop 1440: the same blocks in a centred container (540 for forms and questions, 730 for
checkout with a 350 summary column beside it, 1140 for catalogues). The CTA leaves the sticky
bar and sits at the end of the content column, right-aligned or full column width.

## 4. Hard rules

Breaking one of these is a defect, not a style choice.

1. **Tokens only.** No colour, size, radius, shadow or font value outside
   [`tokens.json`](tokens.json). In designs use semantic roles
   (`text-*`, `surface-*`, `border-*`, `icon-*`), never primitives.
2. **Components first.** Take the component from the kit / Storybook. If none fits, compose
   from existing ones. A new component is proposed, with the reason, before it is drawn.
3. **Text style by role.** One role per text layer; a size is never picked by eye. One
   `title-page` per screen.
4. **One primary button per screen** (a sheet counts as its own screen). Everything else is
   secondary, neutral or text.
5. **Gap by relation**, from the ladder 4 / 8 / 12 / 16 / 24 / 32. Nothing off the 4 px grid.
6. **Every state is drawn**: loading, empty, error, success, disabled, plus the step's own
   states. A flow without its error screens is not finished.
7. **Text contrast 4.5 : 1, control edges and icons 3 : 1.** Grey information text is
   `text-secondary` only. `text-placeholder` never carries information. Green text is
   `text-link`, never `green-dark-500`.
8. **Never colour alone**: errors have an icon and a message, selection changes the control,
   status is a badge with a word.
9. **Tap targets 44 × 44** or larger, 8 px apart.
10. **Field text 16 px**, label always visible (floating), error under the field saying what
    to do.
11. **Medical tone.** No urgency tricks: no countdowns, no "only 2 left", no pre-ticked paid
    options, no hidden costs. Price, delivery cost and fees are visible before the paying step.
    Consent checkboxes are never pre-ticked.
12. **Motion restrained**: 120 / 200 / 300 ms, standard easing, no bounce, no decoration.
13. **No real personal data** in any design: Max Mustermann, max.mustermann@example.com,
    Musterstraße 1, 10115 Berlin, +49 170 0000000, 15.06.1985, customer number C00X00X000.
14. **Product copy in the market language** (German for DE, French for FR, German and French
    for CH, English for UK). File names, layer names and notes in English.
15. **Mirror frames are never edited.** The mirror file shows production as it is; new work
    happens in the UI kit file or in a feature file.

## 5. Typography in use

| Where | Role |
|---|---|
| Page title | `title-page` (desktop may use `display`) |
| Text under the page title | `body-lg`, `text-heading` |
| Card or section heading | `title-card` |
| Title of a sheet or modal | `title-overlay` |
| Product name, row title, emphasised value | `emphasis` |
| Running text, descriptions | `body` |
| Label of a value ("Bestellnummer") | `body-strong`, or `body` in `text-secondary` when the value is the emphasis |
| Hint, legal note, timestamp | `caption`, `text-secondary` |
| Badge, field error | `caption-strong` |
| Price on a row or card | `price`; total in a summary `price-lg` |
| Button | `button-lg` (56, 44), `button-sm` (36) |
| Care+ page title | `title-careplus` with the Care+ gradient |

Numbers and prices: `49,90 €` (DE, FR), `CHF 49.90` (CH), `£49.90` (UK). Dates `15.06.1985`
(DE, CH), `15/06/1985` (FR, UK).

## 6. Colour in use

- Page `surface-page`, cards `surface-card`. A card on the grey page has no border and no
  shadow; a card on white gets `border-subtle` or `shadow-xs`.
- Green means "go" and "selected". Orange means Care+ (the weight-loss programme) and warnings;
  never use the Care+ gradient outside Care+.
- Red is for errors and destructive confirmation only.
- Navy `text-heading` is for titles; body text is `text-primary`.

## 7. States every step draws

| Step | States beyond the default |
|---|---|
| Any page | full-page loader, server error page, session expired |
| Questionnaire | blocking answer (dead end with explanation), red note under an answer, sub-question opened, login prompt for returning customers |
| Choose treatment | out of stock, nothing selected (CTA disabled with reason), subscription popup, risk warning, express toast |
| Shipping | empty address form, saved address, address suggestion modal, ZIP not eligible for express, coupon error / applied, pharmacy without stock, free order |
| Payment | provider widget loading, payment refused, 3-D Secure redirect, repay |
| Thank you | standard, waiting for verification (CH, UK), video consultation booked |
| Account lists | empty list, list loading (skeleton), pending task present |
| Order detail | each order status with its tracker position, cancelled, payment failed, action needed |

Component for each: loader `PageLoader`, skeletons `Skeleton`, empty `EmptyState`, page error
`ErrorState`, field error inside `TextField`, flow-level problem `Alert`, transient `Toast`.

## 8. Markets

A design names its market. Default is DE. A step that differs by market gets one frame per
differing market, named `<screen> · <market>` (`Shipping · UK`). What differs is listed in
[../product/markets.md](markets.md); the short version:

- **FR**: French copy; registration has an extra terms checkbox; no DHL Packstation; prices
  hidden in the product choice panels; price breakdown only with a subsidised product;
  Cartes Bancaires among payment marks.
- **CH**: German and French with a language toggle in the header; CHF; no price breakdown;
  ID verification moves to My Account after the order; 72 h service text; no cash on delivery.
- **UK**: English; GBP; "prescriber" instead of "doctor"; no prescription-only option;
  Trustpilot instead of Trusted Shops; weight in stones and pounds; ID and photos after
  checkout as account tasks; Care+ fees shown as one sum.

## 9. Voice

Calm, plain, respectful; the customer is often anxious or embarrassed about the condition.
Formal address in German (`Sie`) and French (`vous`). Buttons are verb first ("Weiter",
"Bestätigen & bezahlen", "Rezept anfordern"). Errors say what happened and what to do next,
without blame. No exclamation marks in errors, no medical promises, no jokes.

## 10. Working in Figma

1. New work happens in the UI kit file's `Playground` page or in a feature file that uses the
   kit as a library; never in the mirror file.
2. Start from the nearest screen of the same archetype (section 2), built from kit components.
3. Bind everything: colours to `Semantic` variables, gaps and radii to `Size` variables, text
   to text styles. A detached value is a defect.
4. Auto layout everywhere; frames named `<screen> · <state> · <market> · <375|1440>`.
5. No small captions above frames (Figma draws the frame name there); information goes into
   the frame name. Large headings only for groups of frames.
6. English only for names and notes; product copy in the market language.
