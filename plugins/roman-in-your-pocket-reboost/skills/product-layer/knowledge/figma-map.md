<!-- COPY of docs/design-handbook/01-figma-map.md in gorelikroman/beluga-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Figma map — which files, what lives where, how to name things

> Read from the live files through the Figma MCP on **2026-12-08** (read-only; account Roman
> Gorelik, organization Sky Marketing Ltd, Full seat). It replaces the capture of 2026-09-07;
> what changed since then is listed in §15. Counts are those of 2026-12-08: a node id stays
> valid when a count moves, so trust the id and re-count when the number matters.
>
> Every screen of the funnel with its node id: [01a-funnel-screens.md](funnel-screens.md).
> Every frame of the other handoff pages (My Account, home and category pages, emails, PDF):
> [01b-screens-registry.md](screens-registry.md), generated from Figma.
> Storybook, code and Code Connect: [21-storybook-map.md](storybook-map.md).
>
> Nineteen files are known: the eight this handbook already named and eleven the owner pointed
> to on 2026-12-08. The Figma project folders cannot be listed by the tools used here, so a file
> that nobody named is not in this map.

## 1. Files

| File | Key | What it is | Where the handoff is |
|---|---|---|---|
| **🇺🇸 UI KIT - reboost** | `BvhK4O1XjvVipAAS7yZ1h3` | The design system: variables, styles, 258 components. Published as a library; every other file uses it | page `🧩 UI Kit` (`167:972`) — §2 |
| **🇺🇸 Choose Treatment \| Shipping \| Payment** (the funnel) | `42dzqhSYu8TNmywyhJJfOR` | Everything after the questionnaire, for seven categories: medical review and disqualify, choose treatment, plan, checkout in two steps, order confirmation; popups, error pages, state rules | page `✅ READY TO DEV` (`0:1`) — §3 |
| **Questionnaires** | `OscW6YOfVFHkhDVHUYR2Ro` | Every questionnaire by category, new patient and follow-up, with the flow drawn | page `✅ READY TO DEV` (`0:1`) — §4 |
| **My Account ALL** | `cG25dEPqZo1coNEABUAIAk` | The whole patient account, mobile and desktop pairs, and the Help Center | page `Ready for DEV` (`0:1`) — §5 |
| **🇺🇸 Home & category pages** | `VE2efeNtNTV6ajWSxXIo27` | The public site: homepage, menu, sign-in sheet, Self-care quick match, product cards, legal and static pages; category-page research and design | page `✅ READY TO DEV` (`0:1`) — §6 |
| **Email - Funnel** | `uRNCDrNIB5i9NO9SQsewmD` | Every system email as a desktop and a mobile frame, and the email components | page `All System Reboost Mails` (`0:1`) — §7 |
| **PDF** | `7H3DZsbjty2yTuemTCczUs` | Documents sent as PDF: receipts and the lab results report (A4) | pages `Invoice` (`0:1`), `Lab Resultes` (`71:45`) — §7 |
| Reboost - Marketing Assets | `hyTeYbin2F2RrKRq6MMjMj` | The brand board: logo, colours, typography, icons for profiles, social banners, backgrounds, photography, product imagery, line art | page `Marketing assets 2` (`77:387`) — §9 |
| Reboost - Social Content (IG + FB) | `MCJdiGpI2fGgcLGG08Kowd` | Social posts and stories, the profile grid, LinkedIn covers | marketing, not product — §9 |
| **Reboost Back Office (BO)** | `5Y8sBaelgd1h6LZyNHl7pt` | The internal back office: launching a category, a product and a plan, questionnaires, choose treatment, orders, customers, coupons, pharmacies, website, team. Its own components, `BO/*` | page `Reboost BO` (`0:1`) — §8 |
| **Reboost Marketing LP** | `fXtASbLKCsBMpVNIOJCMqj` | Five weight-loss landing pages for paid traffic and their components | page `LP Ready For Dev` (`0:1`) — §6 |
| **Markting Mails** | `9N4zmBscVaBrpvmw4EpVRL` | Marketing email flows by lifecycle stage, and the **Email Design System** | pages `Marketing Mails` (`0:1`), `Email Design System` (`200:11228`) — §7 |
| 🇺🇸 USA competitors mapping (FigJam), two boards | `5pNr3pSxfQKSEOMZWTN0fu` (six pages, changed 2026-11-23) · `ZO1j9ketDq1VAcZn55bBdf` (one page, changed 2026-11-09) | Competitor research: full funnels, product images, home and category pages, ads, emails, landing pages | research, not a source — §9 |
| Untitled | `pbbByMlbDGohPeLGjQiTjD` | "Competitor ads · Meta Ad Library · 18 Nov 2026": an overview and one board per competitor | research, not a source — §9 |
| 🔔 My Subscription | `v39wDgVX92yl64SGbrpQEa` | The subscription section by another designer; the owner's review pairs. Older than My Account ALL | nothing to hand off — §10 |
| Settings / My Account | `kdVxqJLPU5UaZoiAKIudlF` | The settings section by another designer. Older than My Account ALL | nothing to hand off — §10 |
| Review collection | `vdFkmYUE5h0ndTS9pfc2k8` | Screens collected for the design review of September 2026; the node ids in `09-decisions.md` point here unless another file is named | not a source — §11 |
| My Orders (example) | `dufeMtajHqPPzwcq4GgTv2` | A training run of `prd-to-figma` and a density scale | not a source — §11 |

**The page ladder.** The product files (funnel, questionnaires, home and category pages) share
one set of pages, and a screen climbs it:
`✏️ In proccess` → `👀 for Review` → `✅ READY TO DEV`, with `Inspiration`, `draft` and `arcive`
beside them. Only `✅ READY TO DEV` (in My Account ALL: `Ready for DEV`) is a reference.
Everything else is work in progress, a superseded version or raw material; never copy from it
without asking.

Two more libraries are attached to the UI Kit file — **"UX/UI Redesign"** and "Dr.ABC Reorder —
Screens" (another project). Tokens from "UX/UI Redesign" (collections `mapped`, `Output`,
`output`, `mesures`, `brand`, `responsive`) are **prohibited** by client decision, 2026-08-22.

## 2. The UI Kit file (`BvhK…`)

Two pages: **`🧩 UI Kit`** (`167:972`), the library, and `Archive` (`590:42161`), drafts and
demos that are **not a source**.

### What is on the `🧩 UI Kit` page

258 components (a set of variants counts as one). The clickable list by folder is the frame
`Component index` (`3917:1131`) in the section `Index`.

| Where on the canvas | Node | Components | What |
|---|---|---|---|
| `Foundations` (section) | `3902:1163` | — | reference boards: `Foundations` `168:1280`, `Colors` `3368:5225`, `Elevation` `3276:967`, `◆ Navigation` `167:1033` |
| `group:Actions` (frame) | `172:1528` | 3 | `Core/Button` (18 variants), `Core/IconButton` (12), `Forms/ButtonQuestion` (6) |
| loose, next to Actions | `3321:1102` | 1 | `Core/StickyButton` |
| `group:Feedback` (frame) | `172:1755` | 7 | `Core/HelperText`, `Core/Badge`, `Core/Tooltip`, `Core/Spinner`, `Core/Separator`, `Core/Sonner`, `Core/Skeleton` |
| loose, next to Feedback | `1815:398` · `1817:412` · `4498:3293` | 3 | `Core/IconBadge`, `Core/Alert`, `Feedback/NotificationStrip` |
| `group:Media/Layout` (frame) | `2207:605` | 3 | `Core/Card`, `Core/Empty`, `Core/Avatar` |
| `group:Dashboard` (frame) | `2223:611` | 2 | `Navigation/Pagination`, `Core/Table` |
| `Forms` (section) | `3922:1133` | 20 | `group:Inputs` `172:1656`: Input, TextArea, FormField, InputOTP, Label, Select, List, DatePicker, Stepper, Slider (+ Thumb, Track), Progress, InputGroup · `group:Selection` `172:1718`: Checkbox, RadioGroup, Switch, ToggleGroup · loose: `Forms/Combobox`, `Forms/FileUpload` (18 variants) |
| `Navigation` (section) | `3922:1136` | 9 | `group:Navigation` `172:1790`: ProgressBar, Header, StepIndicator, ListItem, Tabs · loose: Accordion, TabBar, PageHeader (7 variants), Footer |
| `Overlays` (section) | `3902:1168` | 9 | Dialog, Popover, DropdownMenu, Command, AlertDialog, **Popup**, Sheet, "Drawer BUILDING BLOCKES", and the legacy `Button-question` |
| `Commerce` (section) | `3902:1171` | 45 | checkout, plan, order and account composites: CardBase, KeyValue, IconFeatureRow, PlanOptionCard, PlanMarketingCard, FlowHeader, PaymentMethodRow, AddressSummaryCard, AddressFormBlock, OrderSummaryCard, ProductSummaryRow, ProductCard, CheckoutTotalCard, CouponRow, SpecStrip, ActionListItem, EditableRow, SelectRow, StepRow, ImageCTACard, ScoreMeter, WeightProjectionChart, ProviderCard, ShipmentProgress, ShipmentsCard, EventDatesCard, and about fifteen older ones without the `Commerce/` prefix (`Order Tracker`, `shipment-card`, `Order Notification Card`, `Step Indicator`, `Status indicator` …) |
| `Questionnaire` (section) | `3922:1139` | 14 | Screen/Base, Screen/HairLoss, Content/Empty, Menu, QuestionTag, UploadBlock, TimelineStep, TimelineMedia (Texture, Delivered), CrosssellCard, SectionCrosssell, SectionTimeline; in its `Section 1` `4268:2986` the legacy `Coupon` and `Skip / Sign in` |
| `Icons` (section) | `3902:1172` | 139 | `group:Icons` `172:1907`: 136 `icon/<name>` sets (`Size` 24 / 16), plus `Core/Logo`, `paypal`, `arrow-right 45 rotation` |
| `Content — article blocks (NEW 2026-09-20)` (frame) | `4356:2631` | 3 | `Content/ListItem`, `Content/Quote`, `Content/Figure` |
| `Отступы — ступени 2026-09-22` (frame) | `4375:2634` | — | the spacing ladder drawn as examples, one board per relation (see `16-spacing.md`) |
| `candidates` (frame) | `4179:2410` | — | two icon candidates, not in the library |

The catalogue with properties and "when to use": [04-components.md](components.md) (written
for 224 components; the 34 added since are in §15).

### Variables and styles

| Collection | Variables | Modes |
|---|---|---|
| `01 Primitives` | 219 | `Mode 1`, `Reboost 2026` |
| `02 Semantic` | 102 | `Reboost 2026`, `Mode 1` |
| `03 Sizing` | 82 | `Mobile`, `Desktop` |
| `04 Category` | 18 | `Reboost`, `weight-loss`, `ed`, `menopause`, `testosterone`, `birth-control`, `peptides`, `compounded-glp`, `hair-loss`, `anti-aging`, `lab-analysis`, `metabolic-support`, `anti-nausea` |

- **Text styles: 59**, of which 30 are `_Deprecated/…` and must not be used. The 29 live ones:
  `Display/` Hero, Stat Large, Stat, Stat Small · `Heading/` Title, Heading, Subheading,
  Subheading S, Small heading, Overline, Overline S, Lead (and the old `Heading/H2`, still
  unprefixed) · `Label/` Label, Kicker, Value label, Amount, Product name, List item · `Body/`
  Body, Body Medium, Body SemiBold, Caption, Legal · `UI/` Button, Option, Input, Badge, Badge
  Small. Which one where: [13-typography-roles-and-patterns.md](typography.md).
- **Effect styles: 7** — `shadow/xs`, `sm`, `md`, `lg`, `xl`, `shadow/brand-subtle`, `shadow/brand-glow`.
- **Paint styles: 2** — `gradient/hero-fade`, `Linear`.
- Values: [02-tokens.md](tokens.md).

## 3. The funnel file (`42dz…`)

| Page | Node | What |
|---|---|---|
| `✅ READY TO DEV` | `0:1` | **the reference**: seven category lanes and twelve sections, below |
| `👀 for Review` | `2:7` | waiting for the owner: product images for the developers (`5624:44572`), product images in context (`5636:40972`), image variants of 02.11, not approved (`5774:111169`), A/B "Choose Treatment · single product (FTB-A) · Weight Loss" (`6092:32692`) |
| `✏️ In proccess` | `2:2` | empty on 2026-12-08 |
| `🧩 Product images · dev check` | `5841:37333` | 62 rows, one per product (`ROW · <slug> · <name>`): the product image in every place it appears |
| `insparation` | `2:3` | loose references |
| `arcive` | `2:5` | 21 sections of superseded work: the old flows by patient variant (`FTB A`, `FTB B`, `RP`, `CT & CP`), `Competitors' CT`, `ED CT Flow — STUDIO-3326`, `Pharmacy Partners — 3 options`, and the old one-screen checkout (`6452:52064`, replaced by two steps on 1 Dec 2026) |
| `Typography review …` (four pages) | `4288:19744`, `4396:19707`, `4396:19708`, `4397:23020` | the type review of 14–15 Sep 2026, by category; evidence for chapter 13, not a source |

### `✅ READY TO DEV`: seven lanes

The page is a wall of loose frames, not sections. Each category is a horizontal **lane** under
a very large text header (1240 px); inside a lane the screens run left to right in funnel
order, mobile next to desktop, with small 40 px captions above groups ("Loading", "Popups",
"State", "RP states", "Plan (2 options)", "Checkout states"). Green `Top` banners mark the
patient variant. Grey `Note · …` frames state a rule that holds for the screens beside them
(for example "Note · SMS · all states except California", "Note · RP one screen rule").

| Lane | Header node | Screens | What is drawn |
|---|---|---|---|
| **Weight Loss** | `2514:1902` | 80 | the fullest set and the reference for the others: Disq → Treatment (FTB-A, FTB-B, RP, doctor-choice, out-of-stock, more-medications) → plan-format (2 and 3 options, duration, info popups) → Checkout · 1 Delivery / 2 Payment (register, login, medication, saved address, doctor-selected, California) → RP one-screen checkout → OC (monthly and 3-month by variant, no-idv, csat) → Auth password reset; coupon states |
| **ED** | `2644:21408` | 34 | Disq, Treatment (FTB-A, RP, more-medications), "Quantity as-needed", RP "working well / not working", checkout in two steps, RP one screen |
| **TRT** | `2886:30800` | 34 | the same set as ED |
| **Hair loss** | `3905:66854` | 33 | the same set as ED |
| **Self-Care** | `5180:29565` | 53 | three sub-lanes with their own 400 px headers: **Anti-Aging** `5299:64213` (40: state gate, CT with 3 options, expanded CT, FTB-B continuation, RP renewal, optional blood test, plan, checkout), **Test Lab** `5299:64215` (6: lab panels, one-time test checkout, "lab near you" states), **Metabolic Support** `5299:64217` (7: video first visit, 6-month blood test, product not shipped to the state) |
| **Menopause** | `5218:58338` | 61 | the Self-Care set plus menopause rules: patch type, progesterone, testosterone add-on, blood test under 40, state rules, nine "CT · persona" screens |
| **Peptides** | `6180:35709` | 37 | the Self-Care set; states where peptides are not available; video first visit (states to confirm) |

Every screen with its node id, mobile and desktop: [01a-funnel-screens.md](funnel-screens.md).

### `✅ READY TO DEV`: twelve sections

To the right of the lanes; each is one feature or one rule, with its states.

| Section | Node | What |
|---|---|---|
| Our Pharmacy Partners Popup | `4057:26139` | the footer link and the popup, mobile and desktop |
| Error states/Pages | `4057:31746` | `Feedback/ErrorToast`, toast examples in the questionnaire and checkout, the error page, 404 |
| 06 · Report a Bug/ copy review | `4616:19834` | the report-a-bug popup, five states |
| Video visit · SP-R11 · TY-R5 · on Delivery details (step 1) | `4934:90685` | state notices: Kansas video visit, North Dakota "ED not available" |
| Confirmation page · email link landing (generic) | `5087:53806` | the confirmation landing and reset password (three steps) |
| Address check · Smarty · SP-R13 · INT-R3 · on Delivery details (step 1) | `5387:63764` | six address-check outcomes, mobile and desktop |
| Legal documents popup · Delivery details (step 1) · Terms + Privacy | `5580:36471` | the legal popup with each document |
| 🎂 Delivery details (step 1) · Your details (DOB + sex) · fallback states | `6122:32594` | the "Your details" card and calendar as components, six mobile and two desktop states |
| REB-424 · Dosage summary · form icons (Choose Plan) | `6149:34388` | one handoff board |
| 🔴 Checkout 2 steps · Continue / Pay tapped with missing details | `6400:38811` | `Checkout/Sticky Pay bar` and the six "missing details" states |
| 🛒 Thank-you · Cross-sell category cards · all 9 questionnaire categories | `6414:40557` | the cross-sell card spec |
| 🧩 Checkout in 2 steps · Delivery → Payment · components + spec | `6446:40898` | `Checkout/Delivery summary`, the "Continue to payment" button states, the written spec `6466:38971` |

Reference screens to start from:

- checkout: `Checkout · 1 Delivery / mobile / medication` `6125:38118` and `/ desktop /` `6125:38282`;
  `Checkout · 2 Payment / mobile / medication` `6459:42414` and `/ desktop /` `6459:42143`
- choose treatment: `Treatment / mobile / FTB-A / plan` `6125:34790`, `/ desktop /` `6125:35046`;
  returning patient `Treatment / mobile / RP / plan` `6125:35821`, `/ desktop /` `6125:36005`
- medical review: `Disq / mobile / FTB-A / medical-review` `6125:34560`, `/ desktop /` `6125:34690`
- order confirmation: `OC / mobile / FTB-A / monthly` `6125:36304`, `OC / desktop / confirmation` `6125:37432`
- a newer category, whole lane: Menopause, from `Menopause / mobile / FTB-A / medical-review + state` `5218:58448`

## 4. The questionnaires file (`OscW…`)

| Page | Node | What |
|---|---|---|
| `✅ READY TO DEV` | `0:1` | **the reference**: 28 sections, below |
| `👀 for Review` | `2:7` | empty on 2026-12-08 |
| `✏️ In proccess` | `2:2` | 29 sections of older builds per category (`Hair Loss`, `ED`, `testosterone`, `Weight Loss · Standard / Unified / Compounded`, `Lab Analysis`) and screen collections |
| `draft` | `2:4` | 23 sections: "v2 — premium" drafts for every category, including ones not launched (Birth Control, Anti-Nausea, Enclomiphene) |
| `arcive` | `2:5` | replaced questionnaires: the old testosterone intake (`2001:12772`, `2001:13793`, replaced by v2 on 2026-11-17), `Lab Analysis` `3966:68134` |
| `Typography review — ED + unique types — Claude 2026-09-15` | `3273:28072` | evidence for chapter 13 |

### `✅ READY TO DEV`: questionnaires by category

One section per questionnaire. A screen is a 390-wide instance of `Questionnaire/Screen/…`
(or a frame); 375 and 370 frames are popups and flow notes. "Screens" below counts instances
and frames in the section.

| Category | New patient | Screens | Follow-up | Screens |
|---|---|---|---|---|
| ED | `2001:8117` "ED · New patient — DESIGNER REBUILD (new DS)" | 87 | `2001:17123` | 22 |
| Hair Loss | `2001:14221` | 79 | `2001:12496` | 24 |
| Weight Loss | `2001:15630` | 101 | `2001:17328` | 47 |
| Testosterone | `5451:55219` "v2 (Beluga Comprehensive)" | 135 | `5451:55220` | 66 |
| Menopause | `4097:34020` "v2 (optimized)" | 95 | `4112:37980` | 41 |
| Self-care · antiAging | `4219:32921` | 92 | `4222:35766` | 29 |
| Self-care · metabolicSupport | `4223:37124` | 70 | `4224:39665` | 36 |
| Self-care · Lab Analysis (Longevity panels) | `4225:41245` | 58 | — | |
| Peptides | `5427:52411` | 66 | — | |

Shared by every questionnaire:

| Section | Node | What |
|---|---|---|
| 🧩 Unique Question Types: Review | `2544:27444` | one example of each question type; start here for a new type |
| ⚠️ Typed questions: error state (empty answer) · R8 | `3938:27982` | the empty-answer error |
| 🔐 Save your answers · Sign-up popup (all New flows) | `4311:52870` | the sign-up popup |
| 🪪 ID verification v2 · optional step (7 Dec 2026) | `5711:56082` | the optional ID step |

Breakdown screens (the "your plan" breakdown after the answers), `🚧 Breakdown new · …`,
each as mobile 370 and desktop 1270 pairs: Welcome `3841:27629`, ED `3841:27447`, Hair loss
`3841:27310`, Weight loss `3841:27180`, Testosterone `3841:26940`, Self-care `4274:44272`
(46 pairs), Menopause `4890:45953`, Peptides `5465:54848`.

Anatomy of a questionnaire screen: a 390 × 650–800 frame = `Header` (chevron-left,
`Logo-reboost`, `progress`, `icon/more`) + on follow-up `QuestionTag` + content
(`Button-question` × N / `Input` / `TextArea`) + `Skip / Sign in` + `Coupon`. Flow layout: a
horizontal spine for the main path, follow-ups drop below the source question, red ✕
disqualification marks with arrows, an `Overlay · Review` popup, terminal `@submit`. The source
of content and branching is the JSON in `docs/questionnaires/*.json`.

## 5. The My Account ALL file (`cG25…`)

| Page | Node | What |
|---|---|---|
| `Ready for DEV` | `0:1` | **the reference**: 20 sections, below |
| `Help Center · Mobile · All content` | `2704:44095` | the Help Center as a content system: 31 sections, below |
| `fo Review PM` | `1:4` | the review copy of 12 of the sections, with the PM board. Chapters `17`, `18` and `19` cite node ids on this page |
| `In process` | `1:5` | `desktop kit — template, rail, unsaved-changes` `2373:52616`, `Home — all states, mobile + desktop (2026-09-29)` `2373:53283`, `Important notifications — variants` `2373:54511` |
| `Page 8` | `391:28206` | an early copy-review pass of eight sections; superseded |
| `fo Review GILAD`, `archive` | `1:3`, `1:6` | empty / a cover |

### `Ready for DEV`: the account, section by section

Every screen is a pair: mobile 375 and desktop 1240. Mobile frames are named
`<Area> / <NN State>`, desktop ones `My Account / desktop / <Area> / <NN State>`.

| Section | Node | Frames | What |
|---|---|---|---|
| 00 · Site menu · same as Home | `3239:67733` | 4 | the ☰ menu, signed in and signed out |
| Home ("Section 1") | `2419:88978` | 31 | Home in every state: empty, updates collapsed and expanded, blockers × 3 |
| 01- My Subscription | `2419:75332` | 71 | the subscription page by category, pause, dose change, refund states |
| 02 · Settings | `2419:72974` | — | seven sub-sections: 2.1 Settings home `2419:75265` (2) · 2.2 Personal information `2419:75032` (10) · 2.3 Delivery addresses `2419:74534` (14) · 2.5 Notifications `2419:74181` (6) · Privacy and legal documents `2419:73514` (16, the section has no name) · 2.7 Security `2419:73212` (10) · 2.8 Delete account `2419:72975` (11) |
| 03 - My Orders | `2419:81614` | 42 | the orders list and order details; inside it `My Account · logged out · Log in, create account, reset password` `3105:53898` (16) |
| 03b - My Orders - Paid, order not created yet (MYO-R6) | `2881:44132` | 5 | the "paid, waiting for Stripe" state |
| 03c - My Orders - Lab results screen | `2972:52156` | 4 | lab results, and the `Lab/ResultRow` component |
| 04 · Customer support | `2419:72413` | 18 | choose topic, new request, upload states |
| 04c · Doctor chat | `3343:55012` | 29 | chat v2: its components board `3343:55013` and the conversation states |
| 06 · Med Alerts | `2419:70847` | 12 | medication reminders |
| 06 · Report a Bug | `2419:70649` | 11 | the five report states |
| 07 · Medication Guides | eight sections | 118 | one guide per product, mobile and desktop: ED `2419:83677` (18) · Hair loss `2419:85185` (14) · TRT `2419:86455` (10) · Weight loss `2419:87255` (20) · Self-care · Anti-Aging `2905:44825` (24) · Self-care · Metabolic Support `2909:48301` (10) · Menopause `2910:49649` (16) · Peptides `3294:55997` (6) |
| 08 · Review submitted - 5-face rating landing (EM-G26) | `2985:53561` | 2 | the landing after a rating |

### `Help Center · Mobile · All content`

Built as a content system, each frame named `<route> | <template> | <content id>`.
Start with `00 · README for developers and AI (start here)` `2719:86106`.

| Sections | Node of the first | What |
|---|---|---|
| 01 · Components (HC = Help Center, mobile) | `2708:44095` | 54 components and 10 sets, prefix `HC/` |
| 02 · /help · Help home and search | `2717:47803` | 4 screens |
| 03 – 12 · /help/<topic> | `2717:48471` … `2717:75457` | ten FAQ topics, 217 answers: getting started, doctor visits, orders and delivery, plans and subscriptions, payments and billing, cancellations and refunds, medication and treatment, medical care and safety, account settings, privacy and security |
| 13 – 16 · /help/<category> | `2717:77389` … `2717:83364` | category help: weight loss, erectile dysfunction, hair loss, testosterone |
| 17 – 20 · /treatments/<category> | `2717:135844` … `2717:143876` | treatment hubs and medication hubs |
| 21 – 25 · /health/<category> | `2717:145592` … `2717:153378` | learn articles |
| 26 · /about, 27 · policy pages, 28 · /account/help | `2717:153923`, `2717:154735`, `2717:155820` | trust pages, policies, signed-in help |
| 08 · Help Center v2 · Knowledge Layer (Oct 2026) | `2731:87687` | 33 frames, the v2 proposal on desktop |
| 99 · Assets | `2707:44095` | 28 asset frames |

## 6. The home and category pages file (`VE2e…`)

| Page | Node | What |
|---|---|---|
| `✅ READY TO DEV` | `0:1` | **the reference**: 15 sections, below |
| `👀 for Review` | `2:7` | category pages in design: `Weight Loss · design · iteration 1 · 19.11.2026` `5827:18764`, `ED · design · iteration 1 · 19.11.2026` `5827:22216` |
| `✏️ In proccess` | `2:2` | homepage directions and their component sets (Nolla look, Hims look, Hybrid, Signature direction of 12 Oct 2026), the jars wheel animation |
| `Category constructor` | `5513:8136` | 26 sections: a constructor per category (Menopause, TRT, Hair Loss, Metabolic Support and Peptides, Anti-Aging, Lab Analysis), wireframes, "pages by checklist", the Weight Loss hero variants (desktop, Full HD and 4K, mobile), and "mockup, research, competitors" per category (30.11 and 07.12.2026) |
| `Category research · 07–16` | `5513:8032` | the research report on category pages (17.11.2026), English and the archived Russian version |
| `Product pages` | `6048:9108` | Weight Loss competitor product pages and grey wireframes (07.12.2026) |
| `Homepage versions (6 Nov)` | `4712:1668` | five homepage versions V1–V5 and a product and brand review |
| `draft`, `Inspiration`, `arcive` | `2:4`, `2:3`, `2:5` | benchmarks of ten DTC brands, category tile studies; `arcive` holds what was moved out of READY TO DEV on 8 Nov |

### `✅ READY TO DEV`: the public site

Mobile 390 and desktop 1440 (not 375 and 920 as in the funnel).

| Section | Node | Frames | What |
|---|---|---|---|
| 01 · Homepage · Mobile (390) | `5243:7579` | 2 | the homepage, mobile |
| 02 · Homepage · Desktop (1440) | `5050:6089` | 1 | the homepage, desktop |
| 02c · Desktop states · Energy quick match + Sign in drawer | `5243:7578` | 1 | desktop states kept from the old board |
| 03 · Signed in (My account instead of Sign in) | `4836:30495` | 4 | the header when signed in |
| 03b · Menu · second level · variants A / B / C (10 Nov) | `5159:42458` | 17 | the second menu level, three variants |
| 04 · Sign in + Create account sheet · v2 (kit, social first) | `5068:6315` | 8 | the sign-in and create-account sheet |
| 05 · Self-care quick match flow | `5159:44536` | 28 | the quick match flow, mobile |
| 05e · Self-care quick match · Desktop · other paths · equal halves (10 Nov) | `5178:6807` | 18 | the same on desktop |
| 07b · Member review · final style · every state (copy 10 Nov) | `5119:6289` | 2 | member reviews, every state |
| 08 · Product cards · every card per category | `5061:24436` | — | five sub-sections: Self-care (14 cards + "Help me choose") `5061:24437` · Weight loss (10) `5061:24565` · Sexual health (8) `5061:24681` · Hair loss (7) `5061:24774` · Low testosterone (4) `5061:24859` |
| 09 · Legal pages (Terms · Privacy · Telehealth consent) | `4869:4307` | 10 | the three legal pages, mobile and desktop |
| 10 · Action required panel (Dean 9 Nov) | `4986:4883` | 8 | the action-required panel and its component set |
| 11 · Cookie card (US, Dean 9 Nov) | `4993:5428` | 4 | the cookie card |
| 12 · About us · Mobile + Desktop + scroll story (Dean 12 Nov) | `5361:7894` | 8 | the About page |
| 13 · Error states · 404 + errors (homepage + static pages, CMS) | `5843:9032` | 4 | 404 and error states |

### Marketing landing pages (`fXtA…`)

File **Reboost Marketing LP**, page `LP Ready For Dev` (`0:1`). Start with `00 · Overview · read
me first` `151:2`. Each landing page is a section named with its route; frames are mobile 390,
desktop 1440 and notes.

| Section | Node |
|---|---|
| 01 · LP 1 · Wegovy® · Hers journey · /wl/wegovy | `150:1917` |
| 02 · LP 2 · GLP-1 range · Hers Facebook journey · /wl/glp1 | `150:1921` |
| 03 · LP 3 · GLP-1 from $99 · Medvi journey · /wl/99 | `150:1925` |
| 04 · LP 4 · See if you qualify · Noom Med journey · /wl/qualify | `150:1929` |
| 05 · LP 5 · GLP-1 catalog, compounded · Mochi short-form journey · /wl/compounded | `150:1933` |
| 06 · Components (LP v2/*) | `151:29` |
| 07 · Image library · do not ship | `151:30` |

The page `For review` (`58:2`) is empty.

## 7. Emails and PDF documents

**Email - Funnel** (`uRNC…`), page `All System Reboost Mails` (`0:1`):

| Section | Node | What |
|---|---|---|
| Emails · Production (43 from inventory) | `146:3209` | 130 frames: every email twice, `Desktop` 600 and `Mobile` 375. A frame is named `<TEMPLATE_ID> · <subject> · <Desktop / Mobile>` — `REBOOST_ACCOUNT_EMAIL_CHANGED · Your email address was changed · Desktop` |
| Email components | `111:1523` | 20 components and sets, prefix `Email · `: Header, CTA, Hero (Product, Text, Date), Code, Fact list, Help, Order summary, Order details, Money block, Tracking, Subscription card, Progress tracker, Change block, Tone tag, Delivery rating, Survey option, Attribution survey |
| Footer variants | `89:1666` | the footer set |
| tmp export lab | `242:11279` | export experiments, not a source |

The page `Archive` (`31:53`) holds 41 earlier email examples.

**Markting Mails** (`9N4z…`), the marketing emails.

- Page `Email Design System` (`200:11228`) is the rulebook for any new email; read `00 · How to
  build an email (read first)` `200:11316` first. Then `01 · Foundations` `200:11317`, `02 ·
  Components` `200:11318` (62 sets and 12 components), `03 · Images` `200:11319`, `04 ·
  Templates` `200:11320` (Lead, Abandon, Care, Plan, Win-back, Newsletter, each desktop and
  mobile, and SMS), `05 · Legacy and reference` `200:11321` (mirrors of the system-email
  components; not for new emails).
- Page `Marketing Mails` (`0:1`): 31 sections, one per flow, named `FL-<stage>-<nn> · <name>`,
  each email as 1015 (annotated), 600 and 375 frames. The stages, with their index frames:
  Leads `FL-LEAD` (`52:1784`) · Abandon `FL-ABN` (`52:1787`) · First 90 days `FL-ONB` and side
  effects by category `FL-SFX-WL / ED / HL / TRT / MEN / SC / PEP` (`52:2275`) · Plans `FL-PLN`
  and `FL-SAV` (`52:2767`) · Help `FL-HLP` (`52:2852`) · Win-back `FL-WIN` (`52:2879`) · Growth
  `FL-GRW` (`52:3017`); `DSC · Discreet versions` `237:10486`; the whole map: `Flow map · index`
  `62:2141`.

**PDF** (`7H3D…`). Each document is an A4 frame (794 wide) with a `Scenario / <id>` note
(480 wide) beside it that says when the document is sent.

- page `Invoice` (`0:1`): thirteen receipts `Receipt / A4 / INV-01 … INV-13` — single product,
  multiple products, plan first payment, plan renewal, plan + order coupon, free shipping,
  treatment fee discount, plan intro first month, $0 order, Reboost credit applied, and three
  partial refunds.
- page `Lab Resultes` (`71:45`): `Lab results / A4 / LAB-01 results report`.

The email components live in the email file, not in the UI Kit.

## 8. The Back Office file (`5Y8s…`)

File **Reboost Back Office (BO)**, one page `Reboost BO` (`0:1`), 15 sections. An internal tool
for the team, desktop 1440, with **its own component set** `BO/*` (54 components in the section
`Components` `50:259`: Button, Badge, Tag, Toggle, Input, Sidebar, Page header, Table, Modal,
Drawer, Wizard step, Timeline event, Filter bar, Empty state, Phone preview …). The handbook's
archetypes and rules describe the patient product; no chapter covers this tool yet.

| Section | Node |
|---|---|
| 0 · Read me | `52:468` |
| 1 · Launch center | `52:618` |
| 2 · Launch a category | `55:44555` |
| 3 · Launch a product | `56:13905` |
| 4 · Launch a plan | `58:17443` |
| 5 · Choose Treatment | `55:7735` |
| 6 · Questionnaires | `55:41544` |
| 7 · Orders (support) | `53:876` |
| 8 · Customers & subscriptions | `54:4276` |
| 9 · Coupons | `54:37804` |
| 10 · Pharmacies & stock | `54:38770` |
| 11 · Website | `54:39371` |
| 12 · Team & integrations | `54:40271` |
| 13 · Notes for dev | `90:36197` |
| Components | `50:259` |

## 9. Brand, marketing and research files

Not product screens. Use them for a logo, a photo, a brand colour reference or a competitor
example; never as a source of UI components or tokens.

- **Reboost - Marketing Assets** (`hyTe…`): `Marketing assets 2` (`77:387`) is the fuller of two
  copies of the brand board — sections `00 · Cover`, `01 · Logo`, `02 · Colors`, `03 ·
  Typography`, `04 · Favicon, app icon, social profile`, `05` and `06 · Social banners`, `07 ·
  Brand backgrounds`, `08 · Photography`, `09 · Product imagery`, `10 · Line art`, `11 ·
  Mockups · Coaster boxes` `215:780`, and `🖼 Product images · dev handoff (Claude, 01.11)`
  `77:2159`. `Marketing assets` (`0:1`) is the copy without section 11.
- **Reboost - Social Content (IG + FB)** (`MCJd…`): page `For Social` (`0:1`) — post series
  (`02 · P1 Who we are` … `05 · P4 What we help with`, the `v2` and `v3` sets), the profile
  grid, `LinkedIn` `362:3711`, and `v3 · 00 · Free photo library (Unsplash License)` `46:148`;
  page `Instagram Launch Lika` (`57:188`) — launch posts and stories. Frames are 1080 wide.
- **🇺🇸 USA competitors mapping**, two FigJam boards with the same name. `5pNr…` has six pages:
  `Full Funnel Competitors` (`0:1`: `hims` `561:1943`, `ro.co` `627:2074`, categories of nine
  more brands, `Menopause · Evernow`), `Competitors Product Images` (`1219:2031`, by category),
  `Competitors Home & Category Pages` (`1191:2025`, twelve brands and the e-commerce
  benchmarks), `Competitors Ads` (`1201:10042`, 24 competitors and an overview), `Competitors
  Emails` (`1364:2038`), `Competitors LP` (`1373:2`, 26 landing pages and `LP overview ·
  patterns + Reboost LP blueprint` `1384:2042`). `ZO1j…` has one page with the `hims` and
  `ro.co` sections and the same six unnamed flow maps; it was changed last on 2026-11-09, two
  weeks before the other.
- **Untitled** (`pbbB…`): one page, "Competitor ads · Meta Ad Library · 18 Nov 2026" — `00 ·
  Overview · what competitors advertise and how they sell` `3:2` and one board per competitor.

## 10. The two older My Account files

Kept for history; the screens that shipped are in My Account ALL.

- **🔔 My Subscription** (`v39w…`): `👀 for Review` `2:18` holds `UI updated pending review`
  `2611:10222` (62); `✏️ In proccess` `2:19` holds the working canvas (148 loose frames);
  `✅ READY TO DEV` `2214:3881` holds two frames only. The section of the owner's before /
  after review pairs that the September map cited (`2471:15271`) no longer exists.
- **Settings / My Account** (`kdVx…`): `👀 for Review` `2:18` has one section per settings
  area (Personal Information `4001:10629`, Payment & Billing `4001:10631`, Notifications
  `4001:10632`, Privacy & Consent `4001:10633`, Security `4001:10634`, cancellation
  `4001:11182`, Delivery Addresses `4001:11183`); `UI For Review` `2002:5212` holds Personal
  Information `4070:7715` and Delivery Addresses `4070:7969`; `✏️ In proccess` and `Draft`
  repeat the areas as working copies.

## 11. Files that are not a source

- **Review collection** (`vdFk…`): one page, 69 loose frames and three sections (`ED ·
  Follow-up` `1:14843`, `Section 1` `1:16520`, `Section 4` `1:18215`). Node ids such as `1:877`
  in `09-decisions.md` and `08-design-review/` point here.
- **My Orders (example)** (`dufe…`): one page, 31 frames.

## 12. Naming

**Screen frame:** `{StepCode} / {platform} / {variant}` — `OC / mobile / FTB-A / monthly`,
`Checkout · 1 Delivery / desktop / medication`, `Disq / mobile / FTB-B / contact`.

- `StepCode`: `Disq` (medical review, contact, loader) · `Treatment` (treatment, dose and
  format selection) · `Checkout · 1 Delivery` and `Checkout · 2 Payment` (two steps since
  1 Dec 2026) · `Checkout · RP one screen` (returning patient) · `Auth` · `OC` (order
  confirmation).
- In the lanes added after Weight Loss the category comes first:
  `{Category} / {platform} / {variant} / {screen}` — `Menopause / mobile / FTB-A / CT · 3
  options + all`, `Self-care / desktop / RP / plan · renewal`. `CT` is choose treatment. A
  state is written after `state ·`, a popup after `popup ·`.
- `platform`: strictly `mobile` (375) or `desktop` (920 / 924 in the funnel, 1440 for pages
  with a sidebar or marketing content, 1870 for the plan-format boards; 1240 in My Account).
- Patient variant: `FTB-A` (first time, has not taken the medication) · `FTB-B` (switching
  from another provider) · `RP` (returning patient, refill). Width is not written into the name.
- **Pairing rule:** the mobile and the desktop frame differ only in the `platform` segment.
- Older frames in the ED, TRT and Hair loss lanes still carry auto names (`Desktop - 59`,
  `Frame 2085662810`, `FTB-A - New to ED treatment`); they are listed as such in the registry.

**Layers within a screen:** rename only what a developer will reference. Component or
candidate → `PascalCase` (`AddressSummaryCard`); screen section → `Section / {Name}`;
semantic role → `Title Case` (`Product name`, `Selected border`). Layer names in older
screens **cannot be trusted**.

**Stable screen key** (for the registry, not written in Figma): `{step}.{screen}[.{variant}]`
— `checkout.shipping.default`, `oc.summary.ftb-a.monthly`. Registry:
`docs/figma-handoff/screen-registry.md`.

## 13. Where to put new mockups

- The PM creates **their own page** in the file the work belongs to (funnel → `42dz…`,
  questionnaire → `OscW…`, account → `cG25…`) and sends a link with the page's `node-id`. The
  agent builds there; only the design-system owner moves work into `✅ READY TO DEV`, after
  review.
- Every screen is **two frames**: `… / mobile / …` (375) and `… / desktop / …` (920 for
  checkout, 1440 for pages with a sidebar or marketing content, 1240 in My Account).
- On the frame, set mode `04 Category` = the category (or leave `Reboost`) and `03 Sizing` =
  `Mobile` / `Desktop`.
- All components are instances from the "🇺🇸 UI KIT - reboost" library. A new component is not
  created without the design-system owner's approval; anything missing is flagged in the report.
- Start from the nearest reference screen: the same step in the Weight Loss lane, or the same
  step in the lane of the category.

## 14. What is not in Figma (do not look for it)

- A separate "design rules" file — the rules live in the repository (`05-design-rules.md`).
- Published Code Connect for Figma-only components (`CrosssellCard`, `SectionTimeline`,
  `TimelineStep`, `Menu`, `Sticky button` partially) — does not affect mockups.
- The "Reboost DS" MCP connector referenced by `figma-agent-skills/reboost-ds.md` — built in
  `apps/ds-mcp/`, not deployed.
- A deployed Storybook address — see [21-storybook-map.md](storybook-map.md).

## 15. What changed between 2026-09-07 and 2026-12-08

The other chapters were written against the September state. Until they are refreshed, this
is where they are behind:

- **UI Kit: 258 components, was 224.** `Commerce` 45, was 28 (`04-components.md` has no
  `Commerce/ShipmentProgress`, `ShipmentsCard`, `EventDatesCard` or `Order Tracker`);
  `Questionnaire` 14, was 12; the three `Content/*` article blocks are new; icons 136 sets,
  was 129. `04-components.md` lists 224.
- **Text styles: 59 with 30 deprecated.** `03-typography.md` describes the old 45; chapter 13
  is the current system.
- **Funnel: seven lanes, was four.** Self-Care (Anti-Aging, Test Lab, Metabolic Support),
  Menopause and Peptides were added. The `Weight Loss` section `3113:17072` no longer exists:
  the Weight Loss lane is loose frames with new ids (`6125:…`).
- **Checkout is two steps since 1 Dec 2026** (`Checkout · 1 Delivery`, `Checkout · 2 Payment`);
  the one-screen checkout is in `arcive` (`6452:52064`). These ids from the September map no
  longer exist: `3360:86717`, `3360:86887` (checkout references), `4029:17669`
  (why-recommendation popup), `2626:9240`, `4045:27650`, `3117:17073`, `4048:25199`. Use the
  ones in §3.
- **Funnel sections: twelve, was two.** Address check, legal popup, "Your details", missing
  details, cross-sell, the two-step spec, video visit, confirmation landing, report a bug.
- **`✏️ In proccess` of the funnel is empty**; its former sections are in `arcive`.
- **Questionnaires: 28 sections.** New: Menopause, Self-care (three), Peptides, testosterone
  v2, the `🚧 Breakdown new` sets, ID verification v2, the sign-up popup. `Weight Loss ·
  Unified (v2 — premium)` `2001:15630` is now named `Weight Loss · New patient`; `Lab Analysis`
  `2166:51923` and the old testosterone sections moved to `arcive`.
- **My Account ALL has a `Ready for DEV` page** (`0:1`, 20 sections, ids `2419:…`), and a Help
  Center page. Chapters 17–19 still cite `fo Review PM` (`1:4`).
- **New surfaces with no chapter yet:** Doctor chat, Medication Guides, the Help Center, Med
  Alerts, Report a Bug, lab results, the logged-out account screens.
- **Eleven files this handbook did not name before** (§6–§9): home and category pages, the
  marketing landing pages, system emails, marketing emails with the Email Design System, PDF
  documents, the Back Office, marketing assets, social content, two competitor boards and the
  competitor-ads file. The home and category
  pages use 390 and 1440 frames; chapters 05, 15 and 17 describe 375, 920 and 1240 only.
