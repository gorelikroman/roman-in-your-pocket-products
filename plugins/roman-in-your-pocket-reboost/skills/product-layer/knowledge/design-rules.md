<!-- COPY of docs/design-handbook/05-design-rules.md in gorelikroman/reboost-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Reboost design rules — doctrine, style, hard rules

> A consolidated document for whoever assembles mockups (a person or an agent). Three layers:
> **why** (how perception works — from the 23 design-school lectures, digested in
> `.claude/skills/prd-to-figma/doctrine/LECTURES-DIGEST.md`), **what Reboost 2026 looks like**
> (visual character, captured from reference screens on 2026-09-07), and **what's prohibited**
> (the validator's blocking rules). Numbers live in `02-tokens.md` and `03-typography.md`;
> this file is about decisions.

---

## 1. Mechanism: how the brain and eye read a screen (the root of every rule)

1. **Only foveal vision reads.** Peripheral vision doesn't read — it catches signals
   (contrast, motion, a patch of color) and decides where the eye jumps next. Attention can't be
   held, only **intercepted at predictable points and led**.
   The optimal viewing angle is ~15°, max ~35°; the faster the scroll, the narrower the focus zone.
2. **The brain predicts.** Perception = minimizing prediction error. Gestalt is a
   confirmed prediction; the "aha" effect is reinforced by dopamine. The course's formula:
   **beautiful = clear + interesting to the brain**. Consciousness processes ~120–200 bits/s; the subconscious
   handles orders of magnitude more — design works first and foremost with automatic processing.
3. **Whole first, details second** (reverse hierarchy). The first 50 ms decide "what kind
   of screen is this": a prototypical layout for its genre + moderate colorfulness + low
   *random* complexity (even alignment and grouping matter more than "fewer elements").
4. **Gestalt grouping**: proximity, similarity, closure, prägnanz (a pull toward the
   simplest form), common fate, figure/ground. This is where the spacing ladder and the "canvas law" come from.
5. **Optics beat geometry.** A circle must overshoot a square's edges to look equal in size;
   alignment is optical, not mathematical.
6. **Difference of potential.** Elements relate to each other through contrast. The most contrasty
   element = **the dominant = the entry point**. The compositional center ≠ the geometric center of the format. The spectrum
   contrast — nuance — identity: contrast **between** modules, nuance **within** a module,
   repeating modules — identity (rhythm).
7. **Composition vs. construction.** Composition is the wholeness of a single "now" screen;
   construction is wholeness over time (scroll, transitions, flow). For flow screens,
   construction matters more: a supporting line, rhythm, predictable interception points.
8. **Mobile**: peripheral vision barely functions — all content sits in focus;
   elements can shrink 10–30% versus desktop without losing their optical size.

All the rules below follow from this. If a rule is unclear, come back here.

## 2. Six laws (D1–D6) — checked by the critic on every screen

- **D1. Reading mode** (choose this first): `analytical` — forms, step flows, questionnaires,
  checkout: one supporting vertical axis, dominants appear predictably along it, tempo
  alternates (after a dense block comes air/an image). `exploratory` — catalogs, dashboards,
  plan selection: modules **rhyme** (same structure, nuanced differences in
  content), a simple grid, never merge more than 2 modules into one special one.
- **D2. A single dominant.** Exactly one entry point: **one solid-primary button and
  one H1 per screen**. The squint test: squinting should reveal exactly one zone.
- **D3. Contrast between, nuance within.** Things receding into depth get lighter and thinner.
- **D4. Outer spacing > inner spacing.** The gap between modules is noticeably larger than the gaps
  inside them (letter → word → line → paragraph). A card never has an internal gap
  larger than the gap to its neighbors.
- **D5. Line length** 40–70 characters (40–50 in narrow columns); never stretch text to the full width.
- **D6. Mobile** — see §1.8; tap targets no smaller than `tap/min`.

## 3. Spacing — the canvas law and the ladder

**The canvas law.** The proximity rule applies within a single canvas. **A card is its
own canvas**: its border/fill already divides the content, and the ladder restarts inside it.
That's why the gap between cards is small (8–16 relative to the card's scale),
a set of cards reads as a single organism, and generous air (32) only lives between screen sections.

| Step | Role |
|---|---|
| 2 | number ↔ unit; value ↔ micro-caption ("190 lbs") |
| 4 | inside a molecule: label ↔ value, "$189 · /month" |
| 6 | a legitimate step between 4 and 8 (role not fixed — check against a real screen) |
| 8 | between molecules in a group; a dense set of small cards; benefit lines |
| 12 | between groups within a card; icon ↔ step text; a stack of medium cards (plans) |
| 16 | card padding; a stack of large standalone cards |
| 20 / 24 | page margin (`padding/xl`: 20 mobile, 24 desktop); large blocks within a section |
| 24–32 | between screen sections (`gap/2xl` / `gap/3xl`) |
| 40, 48 | large structural breaks on desktop |
| 64 / 80 | hero pauses in landing sections |

**Card (canon):** 16 padding on all sides; 12 at the top if the card starts
with a kicker (`Label/Kicker`). Exception — `AddressSummaryCard`: 20. Card radius is 16
(`radius/lg`), inner elements 12 (`radius/md`). A card carries no outer
margins — spacing is set by the parent stack.

**Screen rhythm:** a single column, page margin 20; the root stack can be tight (4–8) if
the screen is a set of cards. Pinning a CTA to the bottom uses `space-between` or a FILL spacer, not
a 100+ gap. Values 5, 9, 10, 14, 18, 28, 30, 36, 60 don't exist — use the nearest step.

## 4. Reboost 2026 visual character (what makes a screen feel "ours")

First captured from five reference screens on 2026-09-07, then **verified against 85 screens**
in the design review of 2026-09-07…08 (account, funnel, checkout, order confirmation,
questionnaire). The per-archetype rules that review confirmed are in §4b below; the full
log with reasoning and reference nodes is `09-decisions.md`.

- **A warm base, not white.** Screen background is cream (`surface/background` = cream/400
  `#fbf8f1`), cards are near-white (`surface/card`), borders are warm
  (`border/main` `#e7e3dd`), grays are always warm (`warm-neutral`). Body text is
  **dark green** (`text/main` forest-green/700), not black.
- **The brand is forest green + sage.** The primary CTA is a dark-green pill `#064c39`
  with white text (`Core/Button variant=default`). No purple (`lavender`),
  3D art, or photo collages — these are being cleaned up. Gold (`gold`) is used for accent captions
  ("Dose increases each month…") and `key/strong`.
- **A soft hero gradient at the top.** Flow screens open with a header using
  `gradient/hero-fade` (`#9bb7b0` → transparent, ~375×295); below it, a centered `Heading/Title`
  and a `Heading/Lead` lead-in. Not a solid dark-green 320px block.
- **Cards are thin hairline containers.** 1px `border/main`, radius 16, minimal
  shadow (`shadow/sm`) or none; selected uses `border/selected` + `surface/brand-subtle`.
  Hierarchy within a card is by nuance (weight, tone), not color.
- **Icons are thin and linear** (`icon/*`, stroke 1.5–2), 16 in rows, 24 standalone,
  64–80 as illustration in popups instead of images. Filled Icon Badges are light
  `surface/brand` with a dark icon, no colored shadows.
- **Typography — Host Grotesk for meaning, Roboto for utility.** Headings are large and
  tight (−2…−3% tracking), body prose at 14/20. One H1; flow-screen titles use centered H3.
- **Forms use floating labels** (`Forms/Input Label=Floating`), fields on `surface/card`
  with `border/input`, required marked with an asterisk, a consent checkbox below the group.
- **Payment method is a list of rows with a radio on the right**, the primary CTA "Pay – $509" right below it,
  FAQ accordions and legal `Body/Legal` + HIPAA/LegitScript badges further down.
- **Transitional states are a popup, not a page.** Verification failed, check inbox,
  loading, success — `Overlays/Popup` with an icon, a 22px title (`Heading/Heading`), a subtitle, buttons.
- **Account page header** (Roman's pattern): a breadcrumb (16px chevron + HG Regular 14
  `text/main`) → H1 30 → HG Medium 14 subtitle. The heading never repeats the breadcrumb.
- **Trust/welcome screens** (`Screen/HairLoss`): a full-screen dark-green or
  gold background, an all-caps "WELCOME TO" kicker, logo, stars, laurels, large
  numbers (Display), a light CTA. The only place a "loud" screen is allowed.
- **Duplicates get collapsed**: repeated screens, fields, identical icons in adjacent
  rows — remove them. Placeholders ("Answer option", "Monthly Plan" in a date field) and
  copy typos get fixed immediately ("Save 37$" → "Save $37").

## 4b. Screen archetypes — confirmed by the review of 85 screens

Each rule below was observed on at least three screens across at least two sections of the
product. Node ids and the "why" for every line are in `09-decisions.md`. Where the product
still does something two ways (`decision-needed` there), follow the neighbouring screens of
the same section and say so in the report — never invent a third variant.

> **Assembling rather than judging?** This section says what an archetype looks like and why.
> [`15-pattern-library.md`](patterns.md) says what to build it out of: one shell per
> screen, then blocks, then atoms, with the type role and the kit component named for every
> slot. Use 15 when you generate a screen, and this section when you check one.

### Account page (list, detail)

- **Anatomy:** hero gradient 233–295 px → floating white pill header (logo, "My Account",
  ☰) → breadcrumb or back link → `Heading/Title` 30 → subtitle **`Heading/Lead`**
  (Host Grotesk Regular 14 / 130 %, ≤ 2 lines; a paragraph becomes `Body/Body`) → content.
  *(Updated 2026-09-15 by the type review, decisions 9 and K1: was `Heading/H1` + `UI/Label Small`.
  All type roles and patterns: `13-typography-roles-and-patterns.md`.)*
- **Navigation depth:** the root of a section (Settings) has no breadcrumb and no back link;
  the first level under "My account" uses a breadcrumb in `UI/Button`; anything deeper uses
  "‹ Parent" as `UI/Button` 14 in `fill/primary`.
- **No primary button on a dashboard.** Every action is outline or ghost; primary appears only
  where money or creation happens (Refill, Browse, Add) — and lives inside the card that owns
  the action, not pinned to the bottom, when there are several cards.
- **Detail-page card order:** result → logistics → doctor → pharmacy → instructions → money
  and management → help. Value first, cancellation last.
- **Status escalates:** dot + word (background or binary state) → `Core/Badge` pill (three or
  more states, or "action required") → red card border only for Failed.
- **Money summary:** `Heading/Overline` kicker → `Display/Stat Large` → one sentence, centered;
  breakdown cards below.
- **History** is grouped by month with a `Heading/Overline` header; a dashed divider separates
  "what" from "details" inside a card; "Download receipt" is an underlined link on the right.
- **Pencil means edit in place, chevron means navigate.** "Default" is a caption word
  (`Body/Caption`), not a pill.

### Card (organism)

- eyebrow (`Eyebrow/Card`) → heading (`H4` or a hero number) → body → at most one outline or
  ghost action. Padding 12/16/16/16 when the card opens with an eyebrow, r = 16; 12–16 between
  cards. A critical note inside a card is a callout on `surface/muted`, not an Alert.

### Action with a parameter (pause, dose change, reschedule)

- A `Overlays/Popup` over the dimmed page: context card on `surface/accent` (what exactly is
  affected) → one sentence on consequence and reversibility → options whose captions state the
  consequence ("Resumes Oct 15, 2026") → primary + ghost.
- A reversible action gets the green primary; destructive red is reserved for the irreversible.
  An optional step says "(optional)" in its title and offers a ghost "Skip".

### Forms in the account

- The form lives in one card, r = 16. Editable fields are `Forms/Input` with a floating label;
  locked values are KeyValue rows without a border, marked with 🔒 and ⓘ.
- Success validation is a green helper with ✓ under the field. "(Optional)" goes in the label;
  required fields carry no asterisk. A helper explains why the field is needed.
- A change of scope (one subscription or all) is chosen with tiles; the warning `Alert` about
  the consequence sits above the choice in the same card.
- A sensitive change (email, password) goes through a verification link and the button names
  the procedure ("Send verification link"), not "Save".

### Funnel step (medical review, treatment, checkout, confirmation) — 35 screens

- **Anatomy:** dark hero gradient (320 mobile, 459 desktop) → white `Navigation/Header`
  (‹ logo ⋯) → title centered → `Heading/Subtitle` 18 → content → primary → "Skip" as an
  underlined text link → trust footer (`Body/Footnote` HIPAA line + HIPAA/LegitScript badges +
  "Our Pharmacy Partners").
- **Give, then ask.** The result (94 %, the reassuring sentence, the goal curve or the current
  dose) comes before any form. The CTA names the next step or the reward ("Check your
  eligibility", "Continue to see your treatment"). The title addresses the user by name when it
  is known.
- **Secondary action:** in the funnel an underlined text link; in the account a ghost button.
- **Hero number with a bar** (`ScoreMeter`): label on the left, `Display/Stat` on the right.
- **Desktop = one 520 px column, centered,** same order as mobile; headings and hero numbers
  grow to 44, fields and buttons fill the column. The only widenings: two comparison cards side
  by side (750) and a timeline laid out as a row (3 × 360).
- **Desktop popups are bottom sheets, 520 wide** (docked to the bottom edge, top corners 24, bottom 0), never centred modals; the kit `Overlays/Popup` Desktop variant and the code `Popup` follow this (2026-09-29).
- **Section cards on My Account** (Shipping, Pharmacy, Medication Instructions, Lab results): gap `gap/lg`, top `padding/md`, bottom `padding/xl`, header row 44 with the title centred, title `Heading/Subheading`; Payment breakdown keeps a one-line title and its own row spacing (`18-my-account-pm-board.md` §3).
- **A locked control is shown disabled, not hidden**: `Forms/Switch State=Disabled` + information icon + `Core/Tooltip` with the reason.
- **Logo:** the "Re" monogram on a dark ground, the "Reboost" wordmark on a light one — a
  property of `Header`, not a choice per screen.

### Recommendation page (treatment plan)

- A landing inside the funnel: recommendation (name + price) → "based on your answers"
  `SpecStrip` → benefits → dosage row → alternatives (tabs + `ProductCard`) → "How it works"
  (`SectionTimeline`) → before/after → education → FAQ → **sticky pair at the bottom: primary +
  outline alternative** on a white card with a shadow.
- **Price is the second hero:** `Display/Stat` to the right of the `Heading/H2` with "total for your
  first month" above it; in cards `Heading/Heading`/`Heading/Subheading` + `Body/Caption` "/month" with a "from" prefix.
- The content sheet (r = 24) rides over the dark hero with the product photo; the 256 → 190 lbs
  goal curve repeats as a motif carried over from medical review.
- Social proof is one `Body/Legal` line with ★ under the product name.
- Returning patient: "Welcome back, {name}" centered → product card → one decision in a
  `SelectRow` with a dropdown → `Eyebrow/Caps` "Based on your latest check-in" + a checklist
  with light ✓ circles → Continue + outline "More medications".
- Bad news (out of stock) is a calm white card at the top with no red and no icon; the
  alternative sits right below it.
- Duration choice: `PlanOptionCard` radios, the recommended one pre-selected with a dark
  "Most popular" badge, one CTA naming the step ("Shipping & payment").

### Checkout

- **One step:** H1 → reassurance paragraph (charged today, full refund) → Order summary →
  Delivery (info paragraph + address form or a read-only row with a pencil) → billing checkbox
  (on by default) → Coupon → Payment method rows → CTA → FAQ about charging and delivery →
  trust footer.
- **Order summary:** eyebrow → product + amount + "/month" footnote → dashed divider → fee rows
  → "You Save" in green → Total → **"Due today: $0" / "Due after doctor approval: $509"** as an
  H3 pair → savings line centered.
- Payment methods are rows with the brand icon and a radio on the right; Credit Card is
  pre-selected. The saved-address picker is a popup with radio rows, a "Show all" link and an
  "+ Add new address" row.
- **Auth inside the checkout card:** `H5` "Log in to complete your order" → switch link →
  Google outline + Apple black → "or" → form → primary; "Forgot your password?" as an
  underlined link. Sex is a `ToggleGroup` segment with one half filled.
- Coupon states: Apply inert while empty → Applied (outline "Remove" + green ✓ caption) →
  Error (red border + ⚠ caption, the value kept for correction).
- Desktop adds a sticky bar: Total + "from $ /month" + expand chevron + Continue.

### Order confirmation

- Outline check circle → "Congratulations, {name}!" (`H3` in the secondary color) + `H1`
  "We've received your order" → confirmation sentence with the email → **a mandatory next step
  as the single dark `surface/inverse` card on the page** → "What happens next?"
  (`SectionTimeline`) → cross-sell → trust footer.
- Cross-sell card: `H2` category + count + product photo bleeding out on the right + a dark
  square chevron button with a caption.

### Popups

- Sub-task: `H3` + ✕ → content → one primary. Explaining popup: `H3` + ✕ → paragraph → bold
  lead fact → icon-stack rows → "Got it". On desktop the same popup opens from the bottom too (400 wide, centered horizontally, docked to the bottom edge) — a popup is never a centered modal.
- Help menu: three `ActionListItem` rows, no button — ✕ is the only exit.
- Fork: primary + outline stacked with gap 8; ✕ aligns to the first line of the title.
- **Recovery is always primary** ("Go back", "Log in"); the exit is outline ("Quit", "Close").
- Waiting screen: a ring around the monogram + an `H3` that names the result ("Matching you
  with the right treatment"), not the process.

### Questionnaire

- **Step skeleton:** `Coupon` banner → `Header` (‹ + segmented progress + ⋯) → title on the
  **left** (the questionnaire asks; the funnel promises) → instruction → `Button-question`
  answers → `Skip / Sign in` → primary. No trust footer on mobile steps.
- **The control signals the question type:** a checkbox means multi-select and shows Continue;
  no checkbox means single choice and auto-advances on tap.
- A follow-up question wears `QuestionTag` — the only amber spot on the screen.
- A reference lookup (allergies, medications) is a pair: Yes/No gate → search screen with chips.
- A soft block (answer outside protocol) is a sheet with a grab handle: primary "Go back",
  outline "Quit".
- **Dark chapter screen** between blocks: kicker "<block> Done" → `H1` left → vertical
  three-step stepper (`Questionnaire / Step`: done ✓ / current larger / upcoming muted) → cream
  primary. The dark inversion of the light step marks a change of chapter.
- **Breakscreen fact:** photo dimmed to texture + "You're not alone" + hero number + statistic
  + source in `Body/Legal` + one primary. The number and the phrase read as one sentence —
  the one legitimate case of two dominants on a screen.
- **Wide intro / pause (desktop):** cream field → rounded image canvas 1244 × 753 (inset 12/13,
  r ≈ 36) → one 324 px column over the image, no card; the header is transparent, not the
  white pill; three levels of white (`text/on-fill` → `white-50` → `white-30`) encode depth.
- Desktop questionnaire = the same 520 column and the same `Content / RP *` component as mobile.

### Empty state

- Line illustration 160–180 px in sage + `Heading/Heading` + one sentence + primary at the bottom
  with the action's icon ("+ Add new address").

## 5. Components — selection rules (brief; full catalog in `04-components.md`)

- **Reuse before you draw**: (1) an instance from the library → (2) a duplicate of a
  real screen from `✅ READY TO DEV` with text edited → (3) only then, assembly from
  primitives. A new component only with the DS owner's approval.
- **A questionnaire answer is always `Forms/ButtonQuestion`**, never `RadioGroup`. Radio is for
  genuine settings (payment method, tier).
- **A labeled field is `Forms/FormField`**, not a bare Input with a label next to it.
  Every input/select has a label; a placeholder is not a label.
- **Checkout/subscription/account — start with `Commerce/*`** (OrderSummaryCard,
  PlanOptionCard, PaymentMethodRow, FlowHeader, AddressFormBlock…).
- **Every questionnaire screen is `Questionnaire/Screen/Base`** + content in the slot +
  `Core/StickyButton` with `Core/Button`.
- **Bottom panels are `Overlays/Popup`**, side panels are `Overlays/Sheet`, confirming
  an irreversible action uses `AlertDialog`.
- Empty list → `Core/Empty`; loading → `Spinner`/`Skeleton`; status → `Badge`
  (`dot=true` for a dot); feedback → `Alert`/`Sonner` pairing surface+fill+text of one semantic.
- `Combobox` is reused whole (including multi), never rebuilt.
- Icon button is `Core/IconButton`, not a Button with an icon.

## 6. Color

- Hierarchy comes from saturation/lightness of **one** hue, not a set of different ones.
- **Salience survives grayscale**: the primary CTA stays the most contrasty when
  desaturated — salience is built with lightness, not saturation.
- Balance ≈ 60-30-10; two large saturated fields side by side is an imbalance.
- Muted, toned colors read as premium; pure max-saturation colors read as
  cartoonish. Grays are always warm/cool, never mathematically neutral.
- Gradients only with a function (depth, a scrim under text, a section transition), never
  a "muddy" middle between distant hues.
- WCAG: text ≥ 4.5:1, large text and non-text elements (icons, borders, disabled)
  ≥ 3:1. Check by lightness.
- Color coding — ≤ 5–6 categories, one semantic set across all screens; status
  is always reinforced by an icon/text, never color alone.
- No color psychology ("green inspires trust"): color is justified by
  contrast, WCAG, semantic convention, consistency, and restraint.

## 7. UX and ethics

- Interactivity is visible without hover and not by color alone (shape, fill, border, underline).
- Conventional placement: checkout looks like checkout; novelty belongs in typography and
  rhythm, not in rearranging basic elements.
- Long lists get structure (groups, comparable attributes), not amputation.
- Symmetric friction: easy to enter = easy to leave (unsubscribe, cancel). Asymmetry
  only in the user's defense (confirming an irreversible deletion).
- Important content is never styled like a banner/ad (banner blindness).
- Reversible actions are undo-first; genuine confirmations name the object, the scope, and
  the consequence; focus falls on the safe action.
- Errors are always in text: what happened, where, what was saved, what's next. Empty /
  no-results / load-failure look different from each other.
- Onboarding and hints disappear for returning users (dismissible).
- Rejected folklore: "7±2", "8-second attention span", "10% of the brain", learning styles, "more
  options = worse", "pretty = faster". Cite only the real mechanism.

## 8. Hard rules (blocking — the mockup is not accepted)

1. Only components from the "🇺🇸 UI KIT - reboost" library (catalog `04-components.md`).
2. No bare hex/rgb — only `02 Semantic` variables (+ `key/*`); never bind `01`
   primitives directly.
3. Every gap/padding is a `03 Sizing` variable; a value off the ladder doesn't exist.
4. Every text layer uses a text style chosen by role from `13-typography-roles-and-patterns.md`;
   styles removed there and Poppins/Inter are prohibited; text inside buttons, options and tabs keeps its `UI/*` style.
5. Radii only from `radius/*`.
6. At most **one** solid-primary button and **one** H1 per screen — and no other competing
   dominant (owner decision 2026-09-26, design-critic K07: any competition of dominants is blocking).
7. Every input/dropdown has a label.
8. Mobile-first; tap targets ≥ `tap/min`; two frames per screen (mobile + desktop), paired names.
9. Variables from "UX/UI Redesign" (`mapped`, `Output`, `responsive`…) are prohibited.
10. Category theming is set via the `04 Category` mode on the frame, never by manual recoloring.

**Warnings (the critic lists them, a human accepts/rejects):** inner gap ≥ outer gap,
missing required states (loading/error/empty/success), weak desktop coverage, no alt on an
image, no name on an icon_button, line length outside 40–70, a centered element "hanging in
nothing" with no counter-form, >5 text styles on one screen, an element that's "not from
here" (a different shape/texture/color world).

## 9. Critic checklist (run against a screenshot; count, don't eyeball)

Run by the `design-critic` skill as bound in `20-design-critic-binding.md` (`20-design-critic-binding.md` in the reboost-ds repository);
the list below is its project layer and the fallback when the skill is not installed.

1. Squint test: exactly one dominant?
2. Are module boundaries obvious without reading the text?
3. Is paragraph line length counted — within range?
4. Is the reading mode held consistently (supporting line / rhyming modules)?
5. Button hierarchy: one primary, the rest outline/ghost?
6. Are all required states present?
7. For every centered/broken-out element, is the empty shape it stands against named?
8. Profile matches the task (`task_verb` → type-size range, single accent, number rail) —
   see `expression-axes.md`.
9. Grayscale test on the CTA; WCAG for text, icons, disabled.
10. No lavender, 3D, photo collages, dark-green filled badges, old 20/16 PageHeader.
11. Type ladder: heading levels step down by size with no skipped level, a section is never
    bigger than the page title, popup titles are Heading 22, the screen matches its pattern in
    `13-typography-roles-and-patterns.md` §5.
