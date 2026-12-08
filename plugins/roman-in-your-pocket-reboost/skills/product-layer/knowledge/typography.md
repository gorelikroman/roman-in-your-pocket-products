<!-- COPY of docs/design-handbook/13-typography-roles-and-patterns.md in gorelikroman/reboost-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Typography roles and patterns — the decided system

> **Status: decided by the DS owner (Roman), 2026-09-15.** Result of the Reboost Type Review:
> 266 screens (My Account 80, Checkout funnel ED / Weight Loss / TRT / Hair loss 166,
> Questionnaires 27 templates covering 112 screens), ~2 600 per-item verdicts, 60 decision cards.
> Review artifact: https://claude.ai/code/artifact/0e74d6a0-eb03-4e70-a566-208cc751554d
>
> **This file wins over `03-typography.md` and `prd-to-figma/references/typography-usage.md`
> for any new or edited screen.** 03 still describes the 45 styles that exist in the UI Kit
> library today; this file describes which role each text plays and which style it gets.
> Machine-readable version: `13-typography-rules.json` (`13-typography-rules.json` in the reboost-ds repository)
> (21 styles + 190 canonical "text → style" entries). Old style → new style map for the
> migration: `11-typography-migration.md` (`11-typography-migration.md` in the reboost-ds repository).

## 0. Style names today and after the kit release

**UI Kit status (2026-09-16, not published yet):** in the UI Kit (`BvhK4O1XjvVipAAS7yZ1h3`) the 19 new
styles exist under the final names below; `Heading/H2`, `Display/*`, `UI/Button`, `UI/Option`, `UI/Input`,
`UI/Badge*` are kept; 36 replaced styles are renamed to `_Deprecated/<old name>` with a "→ new style" note in
their description (they keep their keys, so existing files keep working); variables `font/line/heading`
(28 → 34) and `font/size/subheading` (18 → 22) are added to «03 Sizing»; 422 texts inside 67 components are
rebound; the Foundations type specimen shows the new scale. Until the owner publishes the library, rule 1
below is current; after publishing, bind the library styles (rule 2).

The 21 styles below already exist as **local styles named `Proposal/<name>`** in three files:
My Account (`cG25dEPqZo1coNEABUAIAk`), Checkout funnel (`42dzqhSYu8TNmywyhJJfOR`),
Questionnaires (`OscW6YOfVFHkhDVHUYR2Ro`). Step 2 of the migration publishes them in the UI Kit
under the names without `Proposal/` (old names are kept where the role did not change:
`Heading/H2`, `UI/Button`, `UI/Option`, `UI/Input`, `Display/*`, `UI/Badge*`).

When you build or edit a screen:

1. **The file has local `Proposal/*` styles** → bind them (`getLocalTextStylesAsync`, match by name).
2. **The UI Kit already publishes the new names** (check `search_design_system` / the library) → bind those.
3. **Neither** → stop and ask the owner once: create the 21 local `Proposal/*` styles with the
   exact metrics from §2 (this is how the Questionnaires file got them), or temporarily bind the
   nearest old kit style from `11-typography-migration.md` and list every such layer in the report.
   Never set font, size or line height by hand.

Desktop sizes come from variables, not from separate styles (§2, "Desktop").

## 1. Principles

1. **One role — one style.** The style is chosen by the role of the text on the screen, never by
   how big it "should look". Every role is in §2.
2. **One text in one role — one style on every screen.** The same string on twin screens
   (mobile/desktop, ED/WL/TRT/Hair copies, success variants) must carry the same style. This was
   the most frequent defect in the review: 175 pairs of near-identical screens disagreed.
3. **Adjacent levels differ by size**, not only by weight or colour. Do not skip a level: if a
   page has a Title and cards, card headings are Subheading, not Heading.
4. **One Title per screen.** A section inside the page is never larger than the page title.
   A popup title is one step below the screen title (Heading 22).
5. **Fonts split by job.** Host Grotesk — what the user reads as meaning (headings, names,
   values, prices, bullets, buttons, options). Roboto — prose and utility (paragraphs, captions,
   labels above values, legal). **Roboto is never larger than 14** — the only exception is text
   typed into a field (`UI/Input`, 16). Poppins, Inter, Manrope are prohibited.
6. **Headings are SemiBold.** The only Medium heading is Subheading S 16.
7. **Caps only for short labels** (Overline 12 / Overline S 10, ≤ ~20 characters). A sentence,
   a description or product meta is never caps.
8. **Text inside controls is never restyled.** Anything inside `Core/Button`, `IconButton`,
   breadcrumbs, day chips stays `UI/Button`; answer options, filter tabs and chips stay
   `UI/Option` — even when the same words appear as values elsewhere ("As needed", "Weekly").
9. **Text inside an illustration stays as is** (timeline "Delivered", "10:34", "Dr. Erick" in a
   notification mock-up, decorative paragraphs in an illustration). Better: make it an image.
10. **Every other text layer is bound to a style.** Bare text is blocking. A layer with two
    styles inside (bold run in a paragraph) is allowed only for Body + Body SemiBold/Medium.

## 2. The scale

HG = Host Grotesk. Tracking in %. Desktop column = value in the `Desktop` mode of the type
variables (collection «Proposal type» in the three files today, «03 Sizing» after step 2);
set the mode on desktop frames (width ≥ 900) with `setExplicitVariableModeForCollection`.

| Style | Font · size/line · tracking | Desktop | Role — use for |
|---|---|---|---|
| `Heading/Title` | HG SemiBold 30/33 · −3 | 44/48 | Screen title, exactly one per screen: section pages, checkout, error / 404, "Welcome back, John", questionnaire auth "Welcome back!" |
| `Heading/H2` | HG SemiBold 26/32 · −3 | 34/40 | The main object right under the Title — the medication name on a plan screen ("Sildenafil" under "Welcome back, John"). Nowhere else |
| `Heading/Heading` | HG SemiBold 22/28 · −2 | 28/34 | Section inside a page (FAQ, Need help?, How it works, Due today:, Explore other treatment options); **every popup / modal / drawer title in every file**; empty / success state title; questionnaire step question; "Verify your identity" card on success screens |
| `Heading/Subheading` | HG SemiBold 18/24 · −1 | 22/28 | Card / block heading on a page (Instructions, Monthly delivery card, doctor name, 10–15 min tiles); "Let's proceed to check your eligibility" |
| `Heading/Subheading S` | HG Medium 16/20 | — | Heading inside a popup; accordion and FAQ question rows; option rows (Credit Card, Apple Pay, One-time order, 3-month subscription); checkout block headings (Delivery information, Choose a payment method, Delivery address); "We're here to help…" lead in Need help; decorative card titles |
| `Heading/Small heading` | HG SemiBold 14/20 | — | Heading of a list item / step that has a description under it ("1. Get reviewed by a doctor"); settings row with a description; help-article step |
| `Heading/Overline` | HG Medium 12/16 · +6 · CAPS | — | Short caps label at page level or inside a popup: BASED ON YOUR LATEST CHECK-IN, BASED ON YOUR ANSWERS, WHAT TO EXPECT, NOTIFY ME VIA, TOTAL UPCOMING. Never above a page section |
| `Heading/Overline S` | HG Medium 10/14 · +6 · CAPS | — | Short caps kicker inside a card on a page: YOUR DOCTOR, SHIPMENT OVERVIEW, YOUR PHARMACY; "Most popular" plan tag |
| `Heading/Lead` | HG Regular 14 / 130 % | — | Subtitle under the screen Title in every file (funnel lead, My Account subtitle, "Sildenafil 50 mg · 8 doses per shipment"), grey. Max 2–3 lines |
| `Label/Label` | HG Medium 14/20 | — | Grey: tab, form section label, sum-row label (Delivery Fee, Due after doctor approval:). Dark: value under a Value label, sum-row value (Free, $547), single-line value, "See more" text link |
| `Label/Kicker` | HG Medium 12 / 130 % | — | Normal-case label above an order-summary card: Order summary. (A label above a recommendation card is Body, decision C-3) |
| `Label/Value label` | Roboto Regular 13/16 | — | Label above or before a value: Plan type, Frequency, Dose, Usage type, Your goal, Last dose, Feedback. Always Roboto |
| `Label/Amount` | HG SemiBold 16/24 | — | Money and the emphasised value: Total row value, price in an order-summary row, "~45 lbs" on the BMI screen |
| `Label/Product name` | HG SemiBold 16 / 125 % | — | Product name in a row with an icon (ProductSummaryRow, order-summary item), notification card title |
| `Label/List item` | HG Regular 14/20 | — | List item with an icon or checkmark, benefit bullet ("One injection per week"), status checklist row ("No new medical concerns") |
| `Body/Body` | Roboto Regular 14/20 | — | Any paragraph; popup lead; consent sentence next to a checkbox; error-page description; questionnaire helper text; the label above a recommendation card (Recommended continuation plan, Recommended starting path, Your current medication — decision C-3) |
| `Body/Body Medium` | Roboto Medium 14/20 | — | Emphasis inside a paragraph (spare, kept per decision F-2) |
| `Body/Body SemiBold` | Roboto SemiBold 14/20 | — | Strong emphasis inside a paragraph, never a heading |
| `Body/Caption` | Roboto Regular 12/16 | — | Hint under a control, floating field label, meta under a product name ("12 weekly doses · One shipment"), words next to a price (from, /month, Total for your first month), empty-state description, error text, chart labels, "Success probability" |
| `Body/Legal` | Roboto Regular 10/13 | — | Legal footer ("Your information is never shared…"), "1M+ users…". Never a consent sentence or a description |
| `Display/Stat` | HG Medium 30 / 107 % · −3.3 | — | Hero number / hero price on mobile ($129 on a recommendation card, $45) |

**Kit styles that stay:** `UI/Button` (see principle 8), `UI/Option`, `UI/Input` (Roboto 16),
`UI/Badge`, `UI/Badge Small`, `Display/Hero` (36 Bold — marketing only, not used on reviewed screens),
`Display/Stat Large` (44 — the single big stat: 94 %, the BMI number, **and the hero line on questionnaire
cover screens**, decision C-2), `Display/Stat Small`
(22 — price on a landing treatment card, compact numbers).

**Removed, never use:** `Heading/H3`, `H4`, `H5`, `H6`, `Heading/Subtitle`, `Heading/Subtitle Small`,
`UI/Label`, `UI/Tab`, `UI/Label Medium`, `UI/Label Large`, `UI/Label XL`, `UI/Value Large`,
`UI/Amount`, `UI/Feature`, `UI/Helper`, `UI/Tooltip`, `UI/Price Prefix`, `UI/Option Large`,
`UI/Table Header`, `Body/Medium` (16), `Body/Small`, `Body/Caption` (13), `Body/Footnote`,
`Eyebrow/*`, `Overline/*`, `Display/Price`, `Display/XL`, `price Prefix` (Inter).
Their replacements are in `11-typography-migration.md`.

## 3. Choosing a style by position

Walk the screen top to bottom:

1. First line that says where the user is → **Title**. Subtitle right under it → **Lead**.
   A second big line that names the product the screen is about → **H2**.
2. A block of the page with its own content (FAQ, Need help?, Due today:) → **Heading**.
   Inside a popup the popup title is Heading, blocks inside it → **Subheading S**.
3. A card on the page → **Subheading**. A caps label on top of that card → **Overline S**;
   a normal-case label above an order-summary card → **Kicker**; above a recommendation card → **Body**.
4. A row inside a card or list: has a description under it → **Small heading** + **Caption**;
   is an option / accordion / FAQ question → **Subheading S**; is a bullet with an icon →
   **List item**; is a product with an icon → **Product name** + **Caption**.
5. A label and its value → **Value label** (Roboto 13) + **Label** dark; if the value is money
   or the main number → **Amount**. A sum row → **Label** grey + **Label** dark, Total → **Amount**.
6. Prose → **Body**. Hint, meta, unit next to a price → **Caption**. Legal footer → **Legal**.
7. A big standalone number → **Display/Stat** (mobile hero) or **Display/Stat Large** (single stat).
8. Buttons, options, inputs, badges → kit `UI/*` styles, untouched.

## 4. Page recipes

| Recipe | Levels |
|---|---|
| Two levels: title and cards (subscription list, Payment & Billing, simple settings) | Title → Lead grey → Subheading / Product name → Caption |
| Three levels: title, sections, cards (subscription page, Help Center, checkout) | Title → Heading → Subheading → Body |
| Four levels: plus headings inside a card | Title → Heading → Subheading → Small heading → Body |
| Label over a small group | Overline (page / popup) or Overline S (card) → the number, name or value right after |
| Label + value, always one pair | Value label (Roboto 13, grey) → Label (HG Medium 14, dark) or Amount |
| Popup / bottom sheet (Confirm, Pause, Cancel, Discount, Review your answer) | Heading → Body lead → Subheading S blocks → Value label + Label; caps kicker Overline 12 |
| Empty / success / error state | Heading 22 centered → Caption. **Full-page** error / 404 → Title → Body |

## 5. Pattern catalog

Each pattern was confirmed by the owner on the listed review screens (numbers are review screen
numbers in the artifact). Build new screens of the same kind the same way.

### My Account

| Pattern | Rule |
|---|---|
| **Section screen** (breadcrumb, title, subtitle) — 10–12, 14, 17–20, 24, 27–31, 33–35, 44, 61–67 | Breadcrumb `UI/Button`; title Title 30; subtitle Lead (Regular, grey) |
| **Popup over a screen** — 3, 6, 7, 13, 25, 26, 38, 45–56, 70, 71, 82 | Popup title Heading 22; lead Body 14 (never `UI/Option`); caps kicker Overline 12; the blurred page behind keeps its own Title |
| **Empty / success / error state** — 16, 21–23, 32, 37, 40, 50, 68, 76, 77 | Heading 22 centered + Caption. Never Title or H2 (owner fix 40.1, 68.2) |
| **Subscription detail** — 1, 41, 43, 44, 58 | Title 30; medication name in a card Product name 16; kickers over cards Overline S; value pairs Value label + Label |
| **FAQ on a page** — 1, 41, 43, 84 | "FAQ", "Need help?" Heading 22; questions Subheading S 16; answer Body |
| **Instruction block** — 1, 41, 43 | "Instructions" Subheading 18; paragraph Body 14 with Body SemiBold runs ("Keep refrigerated…" Body, not Roboto 15) |
| **Settings accordion** — 24 | Header Subheading S 16; description Caption 12; toggles Email / SMS / Push Label 14 |
| **Help-center article** — 4, 65–67 | Title 30; steps Small heading 14 SemiBold; text Body |
| **Doctor / pharmacy card** — 1, 41, 43 | Kicker YOUR DOCTOR Overline S; name Product name 16; role line Body 14 |
| **ProductSummaryRow** — 2, 20, 44–46, 54 | Product name 16; meta Caption 12 |
| **Settings list rows (ActionListItem)** — 10, 24, 29, 33, 34, 61 | Name Label 14, or Small heading 14 when a description follows; description Caption 12 (Roboto 11 does not exist) |
| **Choice tiles** "All treatments / One treatment", "Technical Issue / Medical Question" — 18, 61 | Small heading 14 SemiBold |
| **Floating field labels** — 18, 19 | Caption 12 |
| **Notification card** — 42 | Title Product name 16; meta Caption |
| **Secondary sums** ("Refund: $149.00") — 20 | Caption, no new style |
| **Reminder day chips** S M T W T F S — 70, 71 | Stay `UI/Button` (a small button variant is a kit task) |

### Checkout funnel

| Pattern | Rule |
|---|---|
| **Landing treatment card** — 84 | Product name Heading 22; bullets List item 14; price Display/Stat Small; "from" Caption |
| **Plan choice** (Choose how you'd like to get your medication) — 92, 93, 175, 187, 213, 218 | Title; subtitle "Sildenafil 50 mg · 8 doses…" Lead; section "How your dosing plan works" Heading; "Monthly delivery" card Subheading (Heading when it is a popup title); options One-time order / 3-month subscription Subheading S; option price Subheading; "/mo", "/month" Caption; "Most popular" Overline S; Order summary Kicker; row price and Total value Amount; Free Label |
| **Checkout** (Delivery & Payment) — 8, 78, 79, 87, 90, 91, 137–149, 158–170, 177, 186, 215, 217 | Title; Lead; block headings Delivery information / Choose a payment method / Delivery address **Subheading S 16** (owner fix 177.7); paragraphs Body; payment options Subheading S; sum rows Label grey + Label dark; "Due today:" Heading 22; Total Amount; meta under the product "12 weekly doses · One shipment", "Your doctor will select your medication…" Caption, not caps (fix 142.11, 144.6); consent next to a checkbox Body 14, not Legal (fix 113.3); FAQ rows Subheading S; legal footer Legal 10 |
| **Returning-patient plan** (Welcome back, John) — 9, 88, 89, 96–98, 101, 102, 124–127, 184–190, 197, 201, 216, 219, 225–228, 233 | Greeting Title; medication H2; "Based on your latest check-in:" Overline; checklist rows List item; "Recommended continuation plan" Body 14 (decision C-3); price Display/Stat; "Total for your first month" Caption; "From 100 mg / 20 pills to:" + dose Label |
| **Medical review** (Your Medical Review, 94 %) — 94, 100, 112, 114, 116, 117, 178, 179, 191, 196, 221, 222, 229, 232 | Title; 94 % Display/Stat Large on desktop, Display/Stat on mobile; "Success probability" Caption; "Let's proceed to check your eligibility" Subheading 18 (fix 229.6); decorative cards in the illustration Subheading S (fix 178.4); card labels Your goal / Last dose Value label + Label |
| **Contact step** (Alexander, how can you be reached…) — 95, 99, 113, 115, 118, 180, 181, 192, 193, 223, 224, 230, 231 | Title; consent Body 14 |
| **Success screen** (We've received your order) — 128–136 | Title; "Verify your identity" Heading 22 (fix 128.8); "What happens next?" Heading; steps "1. Get reviewed by a doctor" Small heading + Body; "Need help?" Heading; its lead Subheading S 16 (fix 129); "Contact support" in buttons `UI/Button`; timeline illustration unstyled |
| **Recommendation / treatment page** (Semaglutide injections) — 103–105, 119–123, 182, 183, 199, 200, 204–212, 220 | Title; "Based on your answers" Overline; "How it works", "Explore other treatment options" Heading; "What's included in your plan", "Dose schedule", "Expected results" Subheading S; spec pairs Goal / Starting dose / Frequency Value label + values Label; benefit bullets List item; other medication cards: name Subheading, price Display/Stat, "from" Caption; filter tabs All / Pills / Injections `UI/Option` |
| **Error / 404 page** — 171–174 | Full-page: Title 30 (fix 171.1) + Body 14 (fix 171.2), mobile and desktop alike |
| **Dosage popup** — 110 | Title Heading; group labels List item; dose rows List item; helper Body |
| **Pharmacy partners popup** — 165, 166 | Title Heading 22 |
| **Accordions from the old component** (Poppins / Inter 16) | Section Heading 22, question Subheading S 16 |
| **Desktop** — 85–91 and every desktop copy | The same styles as mobile; bigger sizes only through the Desktop variable mode |

### Questionnaires

| Pattern | Rule |
|---|---|
| **Step question** (single choice, multi-select, text input, search + chips, upload ID) — 240–253 | Question Heading 22 — including questions that used to be `Heading/H4` (fix 243.3, 250.2); helper text Body 14; answer options `UI/Option` / `UI/Button`; tooltip / hint Caption 12; progress caps Overline 12 |
| **Review-your-answer / disqualify popup** — 242, 253 | Heading 22 (same as every popup, fix 242.2) |
| **Cover / hero screen** ("You're all set", "Fast when you need it") — 254, 257 | Hero line `Display/Stat Large` 44 (decision C-2); subtitle Lead; stat tiles "10–15 min" Subheading; big counter "30 000 000+" Display/Stat Large |
| **BMI / weight projection** — 264 | Number Display/Stat Large 44 (fix 264.3); delta "~45 lbs" Amount 16 (fix 264.4) |
| **Auth** ("Welcome back!", password reset) — 255, 261 | Title (fix 261.3); popup lead Body; fields `UI/Input` |
| **Help / privacy list** — 262, 263 | Row titles Small heading 14; paragraphs Body |

## 6. Recurring copy → style

The strings that appear on many screens and must look the same everywhere. Full list (190
entries, with popup / screen conditions) in `13-typography-rules.json` → `canonicalTexts`.

| Text | Style |
|---|---|
| Delivery & Payment · Your Medical Review · Welcome back, John · Choose how you'd like to get your medication | Title |
| Explore other treatment options · How it works · How your dosing plan works · Due today: · Need help? · FAQ | Heading |
| Monthly delivery (card on a page) · Let's proceed to check your eligibility · 10–15 min | Subheading |
| Delivery information · Choose a payment method · Delivery address · Credit Card · Apple Pay · PayPal · Google Pay · One-time order · 3-month subscription · When will I be charged? · Dose schedule · Expected results | Subheading S |
| 1. Get reviewed by a doctor · 2. Receive your prescription · 3. Delivery | Small heading |
| Based on your latest check-in: · Based on your answers | Overline |
| Most popular | Overline S |
| Order summary | Kicker |
| Recommended continuation plan · Recommended starting path · Your current medication | Body |
| Free · Due after doctor approval: · $547 · See more | Label |
| Total · $179.00 | Amount |
| No new medical concerns · Side effects reviewed · One injection per week | List item |
| Your goal · Last dose · Goal · Starting dose · Frequency · Dose | Value label |
| I understand that my information is never shared… (consent) | Body |
| from · /month · Total for your first month · Success probability · 12 weekly doses · One shipment | Caption |
| Your information is never shared and is protected by HIPAA. · Our Pharmacy Partners link text | Legal · Caption |

## 7. Owner corrections — mistakes not to repeat

| Mistake an agent made | Owner's correction |
|---|---|
| Rebound the text of a button to a heading style ("Pause subscription") | Text inside a button is never restyled (46.9) |
| Put an empty-state title on Title / H2 | All states are Heading 22 (40.1, 68.2) |
| Made a consent sentence Legal 10 | 10 is too small for a confirmation — Body 14 (113.3) |
| Put a product description / meta in caps (Overline S) | No caps for descriptions — Caption, as under product names in My Account (142.11, 144.6) |
| Used Small heading for a two-line description | Pick a style with a tighter line height — Caption 12/16 (143.10) |
| Styled decorative text inside an illustration | Leave it (121.1, pt6f) |
| Gave the same layer different styles on twin screens | One text — one style everywhere; check siblings before reporting |
| Wrote a comment once and expected it to apply to identical screens | Propagate every correction to all identical screens yourself (147–149, 172–174) |
| Made the error-page title Heading and description Caption 12 | Full-page error: the biggest title and Body 14 (171.1, 171.2) |
| Made a hero line only Title 30 | Cover screens need a truly big line — Display/Stat Large 44 (254.1, 257.4, C-2) |
| Styled a twin screen by majority vote when the owner pointed at one screen as the reference | Rules win over a single reference screen; the reference is brought to the rules too (C-1) |
| Made popup titles different sizes across files | One popup title size in all files — Heading 22 (242.2) |
| Made card label + value two rows of Label | Label above a value is Roboto 13, the value is Host Grotesk (q1, P-2) |
| Proposed a caps breadcrumb / Value label breadcrumb | Breadcrumbs are `UI/Button` everywhere (pt4e) |
| Rebound answer chips and filter tabs because the words matched a value elsewhere | Options / tabs / chips stay `UI/Option` |
| Proposed Roboto 16 for a paragraph or question | Roboto ≤ 14; questionnaire question copy 16 → Body 14 |
| Used Regular 18 `Heading/Subtitle` as a lead | Lead is HG Regular 14 / 130 % (decision 9, K1) |

## 8. Decided after the review (2026-09-15, evening)

| # | Question | Decision |
|---|---|---|
| C-1 | Plan-choice screen 218 had four layers that contradicted the rules (ORDER SUMMARY caps, Total on Subheading S, Free on Body, title H2) | Rules win; 218 and its twins 92, 93, 175, 187, 213 all follow §5 "Plan choice" |
| C-2 | Hero line on questionnaire covers | `Display/Stat Large` 44 |
| C-3 | Label above a recommendation card | `Body/Body` 14 |

Kit tasks that follow from the decisions (step 2): small `Core/Button` variant for day chips;
PageHeader keeps its 108 px height after text binding; Forms/Input floating label Caption 12;
Accordion component without Poppins / Inter; `Body/Body Medium` kept as a spare style.

## 9. Checklists

**While building (prd-to-figma stage 5, reboost-mockup step 3):** tag every text node in the
UI Schema with a role from §2 (`title`, `lead`, `section`, `card`, `option`, `step`, `overline`,
`kicker`, `value-label`, `value`, `amount`, `product`, `bullet`, `body`, `caption`, `legal`,
`stat`, `control`), then bind the style of that role.

**Scripted self-check on every frame (count, don't eyeball):**

- TEXT without a text style = 0 (except layers inside an illustration, named as such).
- `Heading/Title` = 1 per screen frame; `Heading/H2` ≤ 1 and only under a Title.
- Any removed style from §2 = 0; Poppins / Inter / Manrope = 0.
- Roboto larger than 14 outside `UI/Input` = 0.
- Every popup / modal / drawer title = `Heading/Heading`.
- Caps (`textCase = UPPER`) only on Overline / Overline S / badges, length ≤ ~20 characters.
- Text inside `Core/Button` / options / tabs keeps its `UI/*` style.
- Desktop frame (≥ 900) has the Desktop mode of the type variables set.
- Same string on sibling frames (mobile ↔ desktop, variants) = same style.

**Critic (screenshot):** heading levels step down by size, no skipped level, section never
bigger than the page title, one caps label per group at most, label/value pairs identical across
cards.
