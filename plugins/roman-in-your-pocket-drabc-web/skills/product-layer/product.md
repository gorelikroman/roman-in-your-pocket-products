# Product layer — DoktorABC Web

> Loaded on top of the universal rules whenever work concerns this product. A row here without
> a source or a reference screen does not exist. Only the product owner edits this file; builds
> and reviews propose changes.
>
> **Names:** DoktorABC Web · DoktorABC website · DoktorABC funnel · Dr.ABC web · doktorabc.com ·
> order funnel · My Account (web) · `doktorabc-web-ds` · `drabc-web` · Figma files
> `acBPwzARlQjfBAWNSjEoM7` (mirror) and `qZpbkYHxqKXrXhAxiXDBkz` (UI kit)
> **Not this product:** the Dr.ABC mobile application (`roman-in-your-pocket-drabc-app`) and
> Reboost (`roman-in-your-pocket-reboost`) — a request naming them loads their own layer.
>
> Product owner and design system owner: Roman Gorelik · Last updated: 2026-12-08 ·
> Decisions log: `design-decisions.md` (this folder)
>
> Reading order — **build:** §5 → §4 → §2 → §9 → §6 · **review:** §6 → §5 →
> `design-decisions.md` → §10 · **spec:** §5 → §3 → `design-decisions.md` · **test:** §6 → §3 →
> §10. Product knowledge (flows, screens, markets) is in `knowledge/` next to this file: read
> `knowledge/README.md` before any build or spec.

## 0. Source of truth

- Canonical source: repository `gorelikroman/doktorabc-web-ds` — `docs/design-handbook/`
  (rules and decisions), `docs/product/` (flows, screens, markets), `packages/ui/tokens/tokens.json`
  (values), `packages/ui` and `apps/storybook` (components). `source.json` in this folder
  records the commit this layer was taken from.
- When the repository is available, read it and trust it over this summary; a disagreement is
  drift, and this layer gets refreshed (`npm run sync-pack` in the repository, which runs
  Roman in your Pocket `scripts/sync_pack.py` on this pack).
- When it is not, work from this file, `design-decisions.md` and `knowledge/`, and say
  "summary layer".

## 1. The product

- **What it is:** an online doctor service with pharmacy delivery. The customer picks a health
  topic, answers a medical questionnaire, chooses a treatment, registers, chooses delivery and
  pays; a doctor reviews and prescribes; a pharmacy ships or the customer collects. My Account
  holds orders, subscriptions, Care+ (weight-loss programme), chat with the doctor, tasks and
  settings.
- **Platforms:** mobile web first (about 90 % of customers), desktop web second. Design frames
  375 and 1440.
- **Primary tasks:** answer the questionnaire, choose a treatment, give an address and pay,
  follow an order, reorder, finish a task (photo, ID).
- **Users' typical state:** anxious or embarrassed about the condition, on a phone, wanting it
  done quickly and discreetly. Trust and clarity outrank persuasion.
- **Markets and formats:** DE (German, EUR), FR (French, EUR), CH (German and French, CHF),
  UK (English, GBP). `49,90 €` · `CHF 49.90` · `£49.90`. Dates `15.06.1985` (DE, CH),
  `15/06/1985` (FR, UK). Differences by market: `knowledge/markets.md`.

## 2. Design system sources

| Source | Link / path | Notes |
|---|---|---|
| Component library (design) | Figma `UI kit funnel`, key `qZpbkYHxqKXrXhAxiXDBkz` — pages `00 · Start here` `0:1`, `01 · Foundations` `3:2`, `02 · Components` `3:3` (seven shelves), `03 · Screens` `3:4`, `Playground` `3:5` | variables (Primitives 53, Semantic 47, Size 32), 15 text styles, 63 components and 37 icons, example screens; page by page: `knowledge/figma-map.md`; node ids: `knowledge/figma-registry.md`; each component's node: `knowledge/component-map.md` |
| Product design files | Figma mirror of production `Funnel from Production`, key `acBPwzARlQjfBAWNSjEoM7` — 26 pages: topic pages `01`–`16` (funnel, My Account, markets, system), two review pages `R1`, `R2`, service pages | every production screen 1:1, read only; which page and section: `knowledge/figma-registry.md` (103 sections, 20 of them scenarios); each screen and state with its link: `knowledge/screens.md`; by flow: `knowledge/flows.md` |
| Design tokens | `packages/ui/tokens/tokens.json` → `packages/ui/src/tokens.css` | copy in `knowledge/tokens.json` |
| Component code | `packages/ui` (`@doktorabc/ui`, React) | rules for writing one: `packages/ui/CONTRIBUTING.md` |
| Component docs / Storybook | https://doktorabc-web-ds.vercel.app (locally `npm run storybook`, port 6006) | source `apps/storybook`; 87 entries, 443 stories: Start here, Product, Rules, Foundations, Components (Actions, Forms, Feedback, Layout, Commerce, Account), Screens (Funnel, Account); entry ↔ story file ↔ component ↔ kit node: `knowledge/storybook-map.md`; the list with props: `knowledge/components.md` |
| Icon set | `Icon` component (kit and Storybook); production icons on the mirror page `Assets · icons` | |
| Rules | `docs/design-handbook/05-design-rules.md` | copy in `knowledge/design-rules.md` |

### Colour roles

Use semantic roles; never a primitive, never a raw hex.

| Role | Token | Value | Use for |
|---|---|---|---|
| primary action | `gradient-primary`, `surface-primary` | `#269c6e → #7aba47`, `#269c6e` | the one main button, selected radios and checks |
| link, green text | `text-link` | `#00734a` | links, green text; never `#269c6e` for text under 24 px |
| heading | `text-heading` | `#0d2c54` | page and card titles, subtitle under a page title |
| text primary / secondary | `text-primary` / `text-secondary` | `#08080a` / `#616975` | body / the only grey that carries information |
| placeholder, disabled | `text-placeholder` / `text-disabled` | `#99a3b2` / `#a6b0bf` | never information |
| page / card | `surface-page` / `surface-card` | `#f5f6f7` / `#ffffff` | grey page, white cards |
| selected | `surface-selected` + `border-primary` | `#f7faef` + `#269c6e` | chosen option, card or row |
| danger | `text-error`, `border-error`, `surface-error` | `#cc0000`, `#ef4444`, `#ffebeb` | errors, destructive confirmation |
| success | `text-success`, `icon-success`, `surface-success` | `#00734a`, `#61a333`, `#e2fcf2` | |
| warning | `text-warning`, `icon-warning`, `surface-warning` | `#895505`, `#f59200`, `#fff3e6` | also small Care+ labels |
| info | `text-info`, `surface-info` | `#257db0`, `#e8f1ff` | |
| Care+ | `gradient-careplus`, `text-careplus`, `surface-careplus` | `#f59200 → #ffb909`, `#e88103`, `#faf4ef` | the Care+ programme only |
| control edge | `border-control` | `#7d8794` | resting border of fields, checkboxes, radios |
| divider, resting card | `border-subtle` | `#dee3ed` | |
| focus | `border-focus` | `#269c6e`, 2 px, offset 2 px | every focusable element |

### Type

Poppins carries meaning (titles, buttons, prices); Roboto carries reading (body, captions,
fields). Weights 400, 500, 600, 700. A layer gets a role, never a size.

| Role | Style | Use for |
|---|---|---|
| `display` | Poppins Bold 32/40 | desktop page title only |
| `title-page` | Poppins Bold 24/32 | the one page title of a screen |
| `title-overlay` | Poppins SemiBold 20/28 | title of a sheet or modal |
| `title-card` | Poppins SemiBold 18/26 | card or section heading |
| `title-careplus` | Poppins Medium 24/32, gradient | Care+ page title |
| `emphasis` | Poppins SemiBold 16/24 | product name, row title; not a heading level |
| `price` / `price-lg` | Poppins SemiBold 18/26 / 24/32 | price on a card / total |
| `button-lg` / `button-sm` | Poppins Bold 16/24 / 14/20 | button labels |
| `body-lg` | Roboto Regular 16/24 | subtitle, lead, field value |
| `body` / `body-strong` | Roboto Regular / Medium 14/20 | running text / labels |
| `caption` / `caption-strong` | Roboto Regular / Medium 12/16 | hints, legal / badges, field errors |

### Spacing, radius, elevation, motion

- **Spacing ladder (4 px grid):** 0, 2, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80. By relation:
  4 parts of one thing · 8 title and subtitle · 12 rows of a list · 16 fields, card padding,
  page gutter · 24 between cards · 32 between sections.
- **Radius:** `xs` 4 checkbox · `sm` 6 tags, 36 px buttons · `md` 12 buttons, fields, option
  rows, cards · `lg` 16 modals, large promo cards · `xl` 24 bottom-sheet top · `full` pills,
  avatars, radios.
- **Shadow:** `xs` resting card on white · `sm` dropdown · `md` popover · `lg` Care+ card ·
  `xl` modal, sheet · `sticky` bar above the sticky CTA. Cards on the grey page carry none.
- **Sizes:** controls 56 / 44 / 36; hit area at least 44; icons 16 / 20 / 24; mobile gutter 16;
  container 1140; breakpoints 640, 768, 1024, 1200.
- **Motion:** 120 / 200 / 300 ms, `cubic-bezier(0.2, 0, 0, 1)`.

## 3. Voice and terms

- **Voice:** calm, plain, respectful. Formal address: `Sie` in German, `vous` in French.
  Buttons are verb first. Errors say what happened and what to do, without blame.
- **Terms:** Behandlung (treatment) — not "Produkt" in customer copy · Rezept (prescription) ·
  Arzt / Ärztin (DE), médecin (FR), **prescriber** (UK, never "doctor") · Mein Konto (My
  Account) · Bestellung (order) · Care+ (never "Care Plus" in UI) · "Nur Rezept"
  (prescription only) · Packstation.
- **Standard button labels (DE):** "Weiter" · "Zur Medikamentenauswahl" · "Bestätigen &
  bezahlen" · "Bestellung abschließen" (free order) · "Speichern" · "Ändern".
- **Never:** urgency or scarcity wording, exclamation marks in errors, medical promises, jokes,
  real personal data (always Max Mustermann placeholders).

## 4. Components — when to use which

Every component exists in Storybook (`Components/<Group>/<Name>`) and in the Figma kit.

| Need | Use | Not | Reference |
|---|---|---|---|
| main action of a screen | `Button` primary, 56, full width on mobile, inside `StickyCta` on funnel steps | two primaries; a primary inside a card next to the page primary | shipping `386:20` |
| alternative next to the main action | `Button` secondary or text | a second gradient button | |
| equal choices (Ja / Nein) | `Button` neutral pair or `OptionGroup` | primary + secondary when neither is preferred | questionnaire `22:30` |
| Care+ main action | `Button` careplus | the green primary inside Care+; the orange one outside | Care+ `246:58` |
| destructive confirmation | `BottomSheet` / `Modal` + `Button` danger + neutral cancel | a red button on the page itself | |
| text input | `TextField` (floating label, 56) | placeholder as label; native unstyled input | sign-up `122:2` |
| date of birth | `DateField` (day, month, year) | a calendar popup | |
| one of several answers | `OptionGroup` single (`OptionCard` rows, 64) | a native select for fewer than six options | questionnaire `23:596` |
| several answers | `OptionGroup` multiple | toggle switches | |
| one of many (country, title) | `Select` | radio list longer than six | |
| consent | `Checkbox`, never pre-ticked | a switch | sign-up |
| text or video consultation | `ConsultationTypeCard` / `SegmentedToggle` | tabs | start consultation `394:86` |
| product choice | `ProductRow` in a list, `DosageSelector`, `PackSelector`, `PlanCard` | free-form cards | choose treatment `103:3854` |
| price | `PriceTag`; totals in `CartSummary` | bare text; a price without currency | |
| delivery method | `DeliveryOptionCard` in a radio group | buttons | shipping `386:20` |
| pharmacy | `PharmacyCard` | | page `09` |
| coupon | `CouponField` | an always-open input | shipping |
| accepted payment methods | `PaymentMethodsBanner` with `market` | hard-coded logos | payment `66:2139` |
| status of an order | `OrderStatusBadge` (word + colour) | a coloured dot | my orders `37:275` |
| progress of an order | `OrderTracker` | a progress bar without labels | order details `103:18852` |
| order facts | `KeyValueList` | a two-column table | order details |
| thing the customer must do | `TaskCard` | a banner | page `11` |
| message about the whole step | `Alert` (info, success, warning, error) | a toast for something that must be read | |
| short confirmation | `Toast` | a modal | |
| overlay | `BottomSheet` on mobile, `Modal` from 768 | a centred modal on mobile | page `04`, Modals |
| FAQ | `Accordion` | long open text | |
| loading | `PageLoader` (page), `Skeleton` (lists), `Button` loading (action) | a blank screen | |
| nothing to show | `EmptyState` with one action | an empty list | |
| page failed | `ErrorState` with retry | a raw error text | page `16` |
| funnel header | `Header` with `ProgressSteps` | a custom header per step | |
| account navigation | `AccountNav` | | page `14`, Shell |
| language switch (CH) | `LanguageToggle` in the header | a footer link | page `15` |

## 5. Patterns

Archetypes, the anatomy of a funnel step, and the states of every step are in
`knowledge/design-rules.md` (§2, §3, §7). The short form:

### Funnel step (P1 questionnaire, P3 selection, P4 checkout)
- **Use when:** any step between start consultation and payment.
- **Structure:** `Header` 64 → grey page, gutter 16 → `title-page` → 8 → `body-lg` subtitle →
  24 → white cards (radius md, padding 16, `title-card` inside) with 24 between → sticky bar
  with one 56 px primary. Desktop: centred container 540 / 730 (+350 summary) / 1140, CTA at
  the end of the column.
- **Reference:** questionnaire `23:596`, choose treatment `103:3854`, shipping `386:20`,
  payment `66:2139`.
- **Decisions log rows:** TYP-4, SPC-2, SPC-3, RAD-1, CMP-1, LAY-2.

### Confirmation with tasks (P6)
- **Structure:** success block → `StepsList` "what happens next" → `TaskCard`s when the market
  needs verification → primary to My Account.
- **Reference:** thank-you `46:2`.

### Account list and detail (A1, A2)
- **Structure:** account header + `AccountNav` → `title-page` → list of `OrderCard` /
  `SubscriptionCard`; detail: back link, title with `OrderStatusBadge`, `OrderTracker`,
  `KeyValueList` cards.
- **Reference:** my orders `37:275`, order details `103:18852`.

### Overlay (O1)
- **Structure:** bottom sheet on mobile (top radius xl, handle, `title-overlay`, one primary),
  centred modal from 768 (radius lg). One purpose per overlay.

### Care+
- **Structure:** same shells; orange gradient for the main action and the title
  (`title-careplus`), `shadow-lg` cards, `surface-careplus` blocks. Nothing orange outside Care+
  except warnings.

### States every flow draws
- Loading `PageLoader` / `Skeleton` · empty `EmptyState` · page error `ErrorState` · field
  error in the field · step-level problem `Alert` · success `Toast` or the next screen. Per-step
  state list: `knowledge/design-rules.md` §7.

### Markets
- A design names its market; a step that differs gets one frame per differing market.
  `knowledge/markets.md` has the step-by-step comparison.

## 6. Hard rules

1. Tokens only: no colour, size, radius, shadow or font value outside the token file; semantic
   roles, never primitives.
2. Components first; a new component is proposed with its reason before it is drawn.
3. Text style by role; one `title-page` per screen.
4. One primary button per screen (a sheet counts as a screen).
5. Gaps from the ladder, chosen by relation; nothing off the 4 px grid.
6. Every state drawn (loading, empty, error, success, disabled, the step's own states).
7. Text contrast 4.5 : 1, control edges and icons 3 : 1; grey information text is
   `text-secondary` only; green text is `text-link`.
8. Never colour alone for error, selection or status.
9. Tap targets at least 44 × 44, 8 apart. Field text 16 px, label always visible.
10. Medical tone: no countdowns, no scarcity, no pre-ticked paid options or consents, all
    costs visible before the paying step.
11. Mobile 375 first; desktop 1440 second; never desktop only.
12. No real personal data; Max Mustermann placeholders.
13. Product copy in the market language; file, layer and note text in English.
14. The mirror file is never edited.
15. UK and CH: no ID step inside the funnel; UK: "prescriber", no prescription-only option.
    CH: no price breakdown.

## 7. Motion register

- **Register:** restrained. It is a medical product: overshoot, bounce and decorative motion
  are blocking here.
- **Durations and easing:** `duration-fast` 120 ms (hover, press), `duration-base` 200 ms
  (expand, select), `duration-slow` 300 ms (sheet, modal); `easing-standard`
  `cubic-bezier(0.2, 0, 0, 1)`, `easing-exit` for leaving. Reduced motion switches transitions
  off.

## 8. Tolerated exceptions (summary)

- Primary button: white label on the brand gradient, below 4.5 : 1 — kept as production until
  the owner decides (open question 1 in `design-decisions.md`).
- Care+ button: white label on the orange gradient — same (open question 2).
- `title-card` 18/26: the one line height off the 4 px grid.

## 9. Working in the design file

1. Work in the UI kit file (`qZpbkYHxqKXrXhAxiXDBkz`), page `Playground`, or in a feature file
   that uses the kit as a library. Never in the mirror file (`acBPwzARlQjfBAWNSjEoM7`).
2. Find the nearest production screen first (`knowledge/screens.md`, `knowledge/flows.md`) and
   open its Figma link: it is the reference for content and structure, not for values.
3. Start from the kit's example screen of the same archetype; build only from kit components.
4. Bind colours to `Semantic` variables, gaps and radii to `Size` variables, text to text
   styles. Auto layout everywhere.
5. Frame names: `<screen> · <state> · <market> · <375|1440>`. No small captions above frames;
   large headings only for groups.
6. English only for names and notes.
7. In code: `@doktorabc/ui` components and `tokens.css` variables; follow
   `packages/ui/CONTRIBUTING.md`.

## 10. Known drift and open questions

**Decided, not yet built** (state on 2026-12-01):
- Production itself: none of the decisions is live. Production still has 6 px cards, 15 px
  gutters, 1 053 text stylings and several greens. The "was → becomes" list for developers is
  `docs/design-handbook/11-dev-migration.md` (status `proposed`, to be regenerated from round 2).
- The mirror shows production, so mirror screens will fail these rules by design: report that
  as known drift once per review, not per screen.
- Market screens after the entry step are known from code only.
- Desktop archetypes are derived from mobile, not audited separately.

**Conflicts with a universal `blocking` rule:**
- White label on `gradient-primary` (2.35 – 3.47 : 1) and on `gradient-careplus` (1.7 – 2.2 : 1)
  — against lens 10 · text contrast. The critic keeps reporting them until the owner decides.

**Open questions for the owner:** numbered in `design-decisions.md` · Open questions.
