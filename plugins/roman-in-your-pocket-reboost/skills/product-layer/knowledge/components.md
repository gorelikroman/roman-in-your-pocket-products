<!-- COPY of docs/design-handbook/04-components.md in gorelikroman/reboost-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Reboost UI Kit component catalog

> Captured from the live file `BvhK4O1XjvVipAAS7yZ1h3`, page **🧩 UI Kit** (`167:972`),
> **2026-09-07**: 224 top-level components (sets count as one) across 8 sections +
> 4 frame groups. The canvas index is the `Index` section (`3917:1130`): a clickable
> list by Assets folder. The "when" descriptions come from the components' `description` field in Figma.
>
> Property format: `Name:T` — text, `:B` — boolean, `:I` — instance swap, `:S` — slot,
> `[a|b]` — variant. The parenthesized id after the name is the **set's** node id — that's
> the one you need when inserting an instance.

## 0. How to read the canvas

| Section (id) | What's there | Assets folder |
|---|---|---|
| `Index` (3917:1130) | clickable index | — |
| `Foundations` (3902:1163) | frames `Colors`, `Elevation`, `Foundations`, `◆ Navigation` — token documentation | — |
| `Forms` (3922:1133) | 20 input controls | `Forms/` |
| `Navigation` (3922:1136) | 9 navigation components | `Navigation/` |
| `Overlays` (3902:1168) | 7 overlays + 2 drafts | `Overlays/` |
| `Commerce` (4575:15589 → id 3902:1171) | 28 checkout/subscription/account composites | `Commerce/` |
| `Questionnaire` (3922:1139) | 12 questionnaire blocks | `Questionnaire/` |
| `Icons` (3902:1172) | 129 `icon/*` icon sets (Size 24/16) + `Core/Logo` | `icon/` |
| frames `group:Actions`, `group:Feedback`, `group:Media/Layout`, `group:Dashboard` | 18 `Core/*` components outside sections (Button, Badge, Card…) | `Core/` |

Insertion rule: look up the component via `search_design_system` by the name in this
file; if the search doesn't find it (not published), take the instance directly from the canvas by node id.
The library is published as **"🇺🇸 UI KIT - reboost"**.

## 1. Core — buttons, feedback, surfaces (18)

| Component (id) | Variants / properties | When to use |
|---|---|---|
| **`Core/Button`** (62:387) · 18 var. | `variant:[default\|black\|destructive\|ghost\|info\|outline]` × `State:[Idle\|Focus\|Disabled]` · `Label:T` · `Icon:B` · `Icon source:I` | Any button. `default` = primary CTA (brand-colored, tinted by category) — **one per screen**, full-width on mobile, pill-shaped. `black` — CTA in account/dashboard. Secondary — `outline`/`ghost`. `destructive` — delete/cancel. `info` — rare |
| **`Core/IconButton`** (63:375) · 12 | `variant:[secondary\|ghost]` × `size:[lg(44)\|sm(32)]` × `State:[Idle\|Focus\|Disabled]` · `Icon source:I` | An icon-only button (back, close, menu). Don't emulate with Button |
| **`Core/StickyButton`** (3321:1102) | `Slot:S` | A button pinned to the bottom of the screen, with a backing and safe-area. Put a `Core/Button` in the slot. Use on every questionnaire/flow screen with a bottom CTA |
| `Core/Badge` (61:347) · 5 | `variant:[default\|destructive\|info\|success\|warning]` · `dot:B` | Status pill (order status). `dot=true` — a dot indicator instead of a new entity |
| `Core/IconBadge` (1815:398) · 4 | `type:[success\|warning\|error\|default]` | A filled circular badge with an icon — an atom inside Alert. Dark-green filled ones → in the new style, light `surface/brand` with a dark icon |
| `Core/Alert` (1817:412) · 5 | `type:[info\|success\|warning\|error\|default]` | A notification card (formerly NotificationCard). bg→`surface/*`, border→`border/*`, same semantic |
| `Core/Sonner` (2191:618) · 5 | `Type:[info\|success\|warning\|error\|default]` | Toast |
| `Core/HelperText` (59:338) · 3 | `Type:[Default\|Error\|Success]` | Helper/error text below a field. Usually comes bundled inside `Forms/FormField` |
| `Core/Tooltip` (61:351) | — | Tooltip. Single-line text; the arrow is at x=20 of the instance — centre it on the trigger (an information-circle 16). Used for the locked Email row: «Order emails can’t be turned off» |
| `Core/Spinner` (61:349) | — | 24px loader |
| `Core/Skeleton` (2192:603) | — | Loading placeholder panels |
| `Core/Separator` (61:348) | — | 1px divider |
| `Core/Card` (2208:605) | — | Base shadcn card (padding 20). ⚠ For composite layouts, use `Commerce/CardBase` (padding 16/12) |
| `Core/Empty` (2211:608) | — | Empty state (icon + title + description) |
| `Core/Avatar` (2216:611) | — | 40px avatar with initials |
| `Core/Table` (2226:615) | — | Table (dashboard) |
| `Navigation/Pagination` (2224:611) | — | Pagination (dashboard) |
| `Core/Logo` (in Icons) | — | Reboost logo |

## 2. Forms — input (20)

| Component (id) | Variants / properties | When |
|---|---|---|
| **`Forms/ButtonQuestion`** (63:404) · 6 | `State:[Default\|Selected\|Disabled]` × `Size:[regular\|small]` · `Title:T` · `Caption:T` · `Show caption:B` · `Checkbox:B` · `Icon:B` · `Icon source:I` | **The answer option in a questionnaire** — always this, never RadioGroup. Single-choice: `Checkbox=false`; multi: `Checkbox=true`. Title left-aligned |
| **`Forms/Input`** (66:402) · 10 | `State:[Default\|Focus\|Filled\|Error\|Disabled]` × `Label:[None\|Floating]` · `Value:T` · `Label text:T` · `Required:B` · `Leading:B` + `Leading source:I` · `Trailing:B` + `Trailing source:I` | Single-line field. In checkout forms, use `Label=Floating` (floating label inside the field, see the Delivery & Payment screenshot) |
| `Forms/TextArea` (66:413) · 10 | same `State` × `Label` · `Value:T` · `Label text:T` | Multi-line input, "describe" screens |
| **`Forms/FormField`** (67:451) · 5 | `type:[text\|date\|number]` × `Label:[None\|Floating]` · `label:B` · `Description:B` | A labeled field = Label + control + Helper. Any labeled field goes through this |
| `Forms/Select` (72:509) · 4 | `State:[Closed\|Open]` × `Label:[None\|Floating]` | A short known list (State in an address) |
| `Forms/Combobox` (1836:400) · 4 | `State:[Default\|Open]` × `Label:[None\|Floating]` · `Leading:B` · `Description:B` | Search-in-list, autocomplete (including multi). **Reuse as-is** |
| `Forms/Checkbox` (58:332) · 6 | `State:[Default\|Checked\|Indeterminate\|Error\|Disabled\|Focus]` | Checkbox atom (consents, "use this address for billing") |
| `Forms/RadioGroup` (58:340) · 5 | `State:[Default\|Checked\|Error\|Disabled\|Focus]` | Only for genuine radio UI (payment method, tier). Not for questionnaire answers |
| `Forms/Switch` (58:347) · 3 | `State:[Off\|On\|Disabled]` | Toggle switch |
| `Forms/ToggleGroup` (2193:609) · 3 | `State:[Default\|Selected\|Disabled]` | Segmented switch with one active state |
| `Forms/Label` (59:318) | `Text:T` · `Required:B` · `Info:B` | Field label (asterisk, info icon) |
| `Forms/InputOTP` (2215:610) | — | 6-digit code |
| `Forms/InputGroup` (2194:603) | — | A group of fields with shared borders |
| `Forms/DatePicker` (70:398) | — | Calendar |
| `Forms/Stepper` (61:324) | — | Numeric − / + |
| `Forms/Slider` (72:510), `Slider/Track` (61:334), `Slider/Thumb` (61:336) | — | Slider and its parts |
| `Forms/List` (72:473) | — | Menu container (`shadow/md` shadow); contains `Navigation/ListItem` |
| `Forms/Progress` (2177:574) | — | A thin 0–100% progress bar |
| **`Forms/FileUpload`** (3750:2214) · 18 | `State:[Empty\|Success\|Uploading\|Error-Format\|Error-TooLarge\|Error-ServerFailed]` × `Subject:[Id\|Prescription\|BodyPhoto\|Document]` | Photo/document upload in a questionnaire (ID, prescription, body photo) **and** the My Account ID-verification popup (`Subject=Id`, Select photo / Take photo). Never draw a new dropzone. Spec: `docs/upload-component-spec.md` |

## 3. Navigation (9)

| Component (id) | Variants / properties | When |
|---|---|---|
| **`Navigation/Header`** (3290:976) · 3 | `Property 1:[Default\|funnel]` × `platform:[mobile\|desktop]` | Screen header: back, logo, ⋯ menu; in `funnel` — with segmented progress. Placed on every questionnaire/flow screen |
| `Navigation/ProgressBar` (1473:84642) · 3 | `[active\|done\|to-do]` | A progress segment inside Header (not a standalone Progress) |
| `Navigation/PageHeader` (3614:1464) · 7 | `screent type\hirarchy:[main\|sub page]` · `description:[true\|false\|description3]` · `button:[false\|true]` | Account page header (title + description + button). ⚠ Per Roman's 2026-09-07 review, account sections actually use a "breadcrumb + H1 30" pattern, not this PageHeader with 20/16 — confirm before using |
| `Navigation/Tabs` (2178:576) · 3 | `State:[Default\|Active\|Disabled]` · `Show icon:B` | Tabs |
| `Navigation/TabBar` (1969:61618) | — | Brand tabs: white track, active segment filled with primary (in code, `Tabs variant="brand"`) |
| `Navigation/Accordion` (2199:76227) · 2 | `State:[Collapsed\|Expanded]` | FAQ, "What's included", consent details |
| `Navigation/ListItem` (59:349) · 4 | `State:[Default\|Hover\|Selected\|Disabled]` | List/menu row |
| `Navigation/StepIndicator` (40:320) | — | Step X/N indicator (replaced by the segmented Header in the questionnaire) |

## 4. Overlays (7 + 2 drafts)

| Component (id) | Variants / properties | When |
|---|---|---|
| **`Overlays/Popup`** (3571:1694) · 2 | `Breakpoint:[Mobile\|Desktop]` · `Title:T` · `Show close:B` · `Slot:S` | **Everything is a bottom sheet** (owner decision, 2026-09-27/29): docked to the bottom edge, top corners 24, bottom 0, slides up. Desktop: same sheet, **520 wide** (the My Account column), centred horizontally — not a centred modal. Code `Popup` follows (`md:max-w-[520px]`). Transitional states (verification failed, check inbox, loading, success) — a compact Popup, not a full-screen page. Content goes into the slot via instance swap |
| `Overlays/Sheet` (3595:1577) · 2 | `Side:[Right\|Left]` · `Title:T` · `Description:T` · `Show close:B` · `Content:I` | **Only** a full-height side drawer. Bottom panels are Popup |
| `Overlays/Dialog` (2180:580) | — | Modal: title, content, buttons |
| `Overlays/AlertDialog` (2190:590) | — | Confirmation for an irreversible action |
| `Overlays/Popover` (2182:584) · 2 | `State:[Closed\|Open]` | A panel anchored to a trigger |
| `Overlays/DropdownMenu` (2183:595) · 2 | `State:[Closed\|Open]` | Actions menu |
| `Overlays/Command` (2184:588) | — | Command palette with search |
| ⚠ `Drawer BUILDING BLOCKES` (4059:1489) · 8, `Button-question` (4059:1529) · 2 | `Property 1:[…]` with no descriptions | **Drafts** (empty descriptions, default property names). Do not use until the DS owner finishes them |

## 5. Commerce — checkout, subscription, and account composites (28)

All built clone-first from real Weight Loss screens. Build order for
checkout: an instance from here first, primitives only after.

| Component (id) | Properties | When |
|---|---|---|
| `Commerce/Slot` (3101:1301) | — | A placeholder utility for slots; replaced via instance swap with anything |
| **`Commerce/CardBase`** (3103:853) · 2 | `header:[eyebrow\|none]` · `eyebrow:T` · `footer:B` · `Slot:S` · `Slot2:S` | A slot-based card for assembling layouts. Canonical padding is 16, 12 at the top when there's an eyebrow |
| **`Commerce/KeyValue`** (3102:846) · 2 | `layout:[stacked\|row]` · `label:T` · `value:T` | A label+value pair. stacked: `Label/Small` above `Body/Medium`, gap 0; row: label on the left, value on the right |
| `Commerce/IconFeatureRow` (3102:1321) · 2 | `emphasis:[default\|strong]` · `text:T` · `icon:I` | Benefit line: 16px icon + text |
| **`Commerce/PlanOptionCard`** (3119:1450) · 2 | `State:[Default\|Selected]` · `planName` · `price` · `period` · `savings` · `benefit1–3` · `badgeLabel` · `showBadge/Savings/Benefit2/3:B` | A selectable (radio) plan card on plan-selection and checkout screens |
| **`Commerce/PlanMarketingCard`** (3571:1677) · 4 | `Price:[from\|calc]` × `Control:[button\|radio]` · `title` · `caption` · `benefit1–5` · `highlight` · `pricePrefix` · `period` · `linkLabel` · `show*:B` ×8 | A large marketing card for a plan format (title, benefit list, price, CTA). Not to be confused with PlanOptionCard |
| `Commerce/ProductCard` (3555:1524) · 2 | `Layout:[vertical\|horizontal]` · `name` · `price` · `buttonLabel` · `button:B` | Medication card: photo, name, benefits, price, "See more" |
| `Commerce/ProductSummaryRow` (3704:1743) | `Slot:S` | Item row: 44px photo + name + meta |
| **`Commerce/OrderSummaryCard`** (3139:1446) · 2 | `context:[default\|withDetails]` | Order summary (item + shipping/prescription rows + total + due today). `withDetails` = SubscriptionSummaryCard in code |
| `Commerce/CheckoutTotalCard` (3321:1105) · 2 | `Property 1:[Frame…\|Frame…]` ⚠ variant names not cleaned up | Checkout total card with an expandable breakdown and a button |
| `Commerce/CouponRow` (3428:1418) · 3 | `State:[Default\|Applied\|Error]` | Coupon field + Apply + result below |
| `Commerce/PaymentMethodRow` (3123:1400) · 2, `…/Header` (3467:1124) | `State:[Selected\|Default]` · `label:T` | Payment method row (Credit Card / Apple Pay / PayPal / Google Pay) |
| `Commerce/AddressFormBlock` (3131:1575) | — | Full shipping-address block (heading + text + first/last name + street/apt/city/state/ZIP/phone) |
| `Commerce/AddressSummaryCard` (3129:1379) | `title:T` | Read-only address/card with an edit button (padding 20 — the exception) |
| `Commerce/EditableRow` (3410:1138) · 2 | `layout:[stacked\|inline]` · `Label` · `Value` · `Editable:B` | An accepted decision with an "edit" pencil |
| `Commerce/SelectRow` (3410:1366) | `Label` · `Description` · `Value` | A decision on the left, a control on the right past a divider |
| `Commerce/SpecStrip` (3410:1386) · 2 | `cells:[3\|2]` · `Label/Value 1–3` | 2–3 facts in equal cells, read as one object |
| `Commerce/ActionListItem` (3355:3569) · 5 | `Property 1:[Default\|Variant2\|address\|Variant4\|Variant5]` ⚠ names not cleaned up | A list row with an action on the right (Pause subscription…) |
| `Commerce/FlowHeader` (3123:938) | `title:T` | Checkout header: gradient + back + logo + ⋯ + centered title |
| `Commerce` (4063:2128) · 2 | `Property 1:[AccountHeader\|after Sign In]` ⚠ the set is named "Commerce" | Account header (light, "My Account" pill) |
| `Commerce/StepRow` (3131:1568) | `text:T` | A step with an icon in a circle ("How your dosing plan works") |
| `Commerce/ImageCTACard` (3131:1569) | `title:T` | A card with a photo background and a white CTA |
| `Commerce/DoseCard` (3131:1571) | `name` · `doseValue` | A hero card for the current dose |
| `Commerce/ScoreMeter` (3131:1572) | `label` · `percentage` | A thin progress bar + a large percentage (Success Probability) |
| `Commerce/WeightProjectionChart` (3131:1573) | `startWeight` · `goalWeight` | A weight-projection curve |
| `Commerce/ProviderCard` (3138:1542) | — | Doctor card (eyebrow, name, role, Contact, pharmacy) |
| ⚠ `summary-first-name` (3969:1331) · 2 | `[Default\|with icon]` | A junk set with no description — do not use |

## 6. Questionnaire — questionnaire (12)

| Component (id) | Properties | When |
|---|---|---|
| **`Questionnaire/Screen/Base`** (388:7280) | `Slot:S` | The 390×660 questionnaire-screen frame: a `Navigation/Header` with progress + a content area (slot) + a sticky button. **Every questionnaire screen = an instance of Screen/Base plus content in the slot** |
| `Questionnaire/Content/Empty` (388:6464) | — | An empty content slot for Screen/Base |
| `Questionnaire/QuestionTag` (93:799) | `Text:T` | A "Follow up question" pill above a follow-up question's heading |
| `Questionnaire/Menu` (93:1062) | — | The ⋯ menu from the header: Restart / Quit |
| `Questionnaire/UploadBlock` (2511:14691) · 2 | `[id\|docs]` | A photo/document upload block (preview, formats, Select/Take photo). New canonical component: `Forms/FileUpload` |
| `Questionnaire/Screen/HairLoss` (3452:3146) · 2 | `[Default\|animation]` | The finished Hair Loss welcome screen (photo, title, offer) — an example of a "trust" screen: dark green/gold background, laurels, stats |
| `Questionnaire/TimelineStep` (3513:1194) | `Title` · `Description` · `Media:I` | A numbered step in a vertical timeline ("How it works") |
| `Questionnaire/TimelineMedia/Texture` · `/Delivered` (3518:1304 · 3518:1305) | — | Media treatment for a step: "in progress" / "delivered" |
| `Questionnaire/SectionTimeline` (3556:2153) · 4 | `Steps:[3\|4]` × `Platform:[Desktop\|Mobile]` · `Title:T` | A "how treatment works" section |
| `Questionnaire/CrosssellCard` (3519:1553) | `Category` · `Treatment count` · `CTA text` | A teaser for another category |
| `Questionnaire/SectionCrosssell` (3519:1571) | `Title` · `Subtitle` | The "Explore more ways to feel your best" section |

## 7. Icons — 129 `icon/<name>` sets (`Size:[24|16]`)

Linear, stroke bound to `text/primary`; recolor by overriding the instance's stroke.
Size 16 is used inside buttons/rows, 24 stands alone.

**Navigation/actions:** chevron-left · chevron-right · chevron-down · chevron-up ·
arrow-right · close · check · plus · minus · more · search · filter · filter-horizontal ·
filter-mail · edit · trash · copy-01 · undo · undo-02 · reload · share-05 · sent-02 ·
download-01 · upload · login-01 · logout-01 · burger · view · eye-closed · eye-off ·
square-x · task-edit · list-todo · setting-07

**Status/feedback:** info · info-fill · information-circle · warning · warning-fill ·
alert-01 · alert-circle · emergency · success-check · circle-check · checkmark-badge-01 ·
badge-question-mark · circle-question-mark · bell · star-rating · star-circle · star-badge ·
favourite · favourite-circle · energy · bulb-charging

**Medical:** pill · medicine-01 · medicine-02 · prescription · injection · vaccine ·
stethoscope-02 · microscope · labs · flask-round · flask-conical · ai-chemistry-02 ·
brain-02 · weight · weight-loss · body-weight · body · smile

**Shipping/payment:** package · package-add · package-check · package-process ·
package-remove · shipping-center · address · credit-card · credit-card-add ·
badge-dollar-sign · paypal · google · apple · apple-white

**Documents/security:** document-attachment · document-validation · file-01 ·
certificate-01 · audit-02 · lock · circle-lock-02 · circle-lock-check-01 · user-lock-01 ·
shield-user · phone-lock · message-secure-01 · security-check · security-warning

**People/contact:** user · user-circle-02 · contact-round · message-user-01 · message-user-02 ·
bubble-chat-user · message-square-text · mail-02 · hold-phone · video-01 · camera ·
camera-01 · camera-add-01 · image · smartphone · tablet-smartphone · computer-phone-sync ·
smart-watch · online-learning-03

**Time:** calendar · calendar-03 · calendar-check · calendar-add-01 · clock

**Other:** guide · ai-template · bug-01 · Core/Logo

Adding a new icon: use the `.claude/skills/figma-add-icon/` skill.

### Feedback/NotificationStrip (UI Kit `4498:3293`, 2026-09-30)

| Component | Variants | Rule |
|---|---|---|
| **`Feedback/NotificationStrip`** · 4 | `Type:[Payment failed\|Verify identity\|Doctor needs info\|Refill questions]` | Important notification (blocker) across My Account, outside Home. White card (`surface/card`, `border/main`, radius 12, padding `padding/md` × `padding/lg`, gap `gap/md`), 36 px icon badge (`surface/<type>` + `icon/<type>`), `Body/Body` text, `icon/arrow-right` 16 in `icon/secondary`. Always ONE strip, by priority payment → identity → doctor → refill. First in the content column, wrapped with the page header: visible distance to the back link 20 px (`gap/2xs` mobile, `gap/xl` desktop). Whole strip tappable, not dismissible. Code: `NotificationStrip`, `NotificationStripSlot`, `pickBlocker()` |

### My Account blocks (2026-09-29) — kit sets and hand-built family

| Component | Node | Rule |
|---|---|---|
| `Shipping Information`, `Pharmacy Information` (sets, `Property 1=Default\|expand`) | 4250:1464, 4250:1495 | Section card: gap `gap/lg`, top padding `padding/md`, bottom `padding/xl`, header row 44 with the title centred; title `Heading/Subheading` (22 desktop / 18 mobile through the Sizing mode). Updated in the kit 2026-09-29 |
| `Payment Brakedown` (set) | 4250:1406 | Same family, but the title stays on ONE line (HUG) and the rows keep `gap/sm` + `padding/xl` |
| `Notification Accordion` (set) | 4268:2469 | A channel the user cannot switch off (Order & Plan → Email) = `Forms/Switch State=Disabled` + information-circle 16 after the label + `Core/Tooltip`. *Medication reminders* has no channel switches: one line + secondary button «Manage reminders». Marketing card = whole card disabled |
| Medication Instructions, **Lab results** (hand-built, not in the kit) | order pages in My Account ALL | Follow the section-card rule above; Lab results = one row (document icon, name, date · PDF · size, download `IconButton`), fill `surface/success`. Proposal: add a kit component when the flow is final |
| **ID verification card** (hand-built, not in the kit) | `68:7435`, `2136:38072` | Solid lavender `color/lavender/600` (primitive, no semantic token), identity illustration (plain vector), white text and button; opens two `Overlays/Popup` sheets (the second holds `Forms/FileUpload`). Proposal: kit component + a semantic token |

Decision log and node ids: `18-my-account-pm-board.md`. Storybook: `Patterns/My Account blocks`.

## 8. What lives outside the UI Kit (orphan components)

| Component | Where | Note |
|---|---|---|
| `Footer` (HIPAA + HIPAA/LegitScript badges, Our Pharmacy Partners link) | checkout file `42dz…`, page `draft`, 3270:11485 | local, not in the kit. **Kit component `Footer` 4215:1336 exists; on My Account it is the last child of the 520 column (gap 40) on every desktop page** |
| `Feedback/ErrorPage`, `Feedback/ErrorToast` | checkout file, page `draft`, section `Error states` 4048:25199 | spec `docs/error-states.md`; not moved into the kit |
| `Skip / Sign in` (376:3434), `Coupon` (1473:112447) | UI Kit, page `Archive` | legacy questionnaire components; still used in questionnaires' READY TO DEV |
| Pharmacy Partners (footer link + popup, variants A/B/C) | checkout file, `✏️ In proccess`, 4045:27650 | variant decision made: "Final — Footer B + Popup A" |

## 9. What in the catalog looks like DS debt (2026-09-07)

- Draft sets with default property names (`Property 1`, `Variant2`, `Frame 2085662692`):
  `Drawer BUILDING BLOCKES`, `Button-question` (4059:1529, a duplicate of `Forms/ButtonQuestion`),
  `summary-first-name`, `Commerce` (AccountHeader), `CheckoutTotalCard`, `ActionListItem`,
  `Navigation/ProgressBar`, `Navigation/Header`, `PageHeader` (`screent type\hirarchy`).
- `Core/Card` (padding 20) vs `Commerce/CardBase` (16/12) — two competing card standards.
- `Questionnaire/UploadBlock` vs `Forms/FileUpload` — the old and new upload components coexist.
- The canvas index says "Commerce · 27"; the canvas has 28 (the extra `summary-first-name`).
