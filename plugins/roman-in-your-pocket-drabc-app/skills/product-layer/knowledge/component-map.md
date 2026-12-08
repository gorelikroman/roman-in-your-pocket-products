<!-- COPY of COMPONENT-MAP.md in gorelikroman/drabc-app-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Component map — Figma kit ↔ code

Figma kit file `cu7GVLBrTiJUVxo4F9AhSL` ("Ui-kit-Application-drABC", the published library), pages 🎨 Foundations `0:1`,
🧩 UI KIT `7:2`, 🧬 Molecules `7:3`, 🏗 Organisms `7:4`, 📐 Templates `7:5`. Node ids read from the live file on 2026-11-17.
The screens stay in `3GnJD8QN587Y912O3F15Cx` ("Dr.ABC Reorder — Screens"); ids of screen boards below point there.

72 components in `src/components`: 24 from the UI kit, 21 molecules, 22 organisms,
5 code-only primitives. Every one is exported from `src/index.ts`; the Storybook entry is
`Components/<Code name>`.

**Precedence when they disagree:** decision (rules pack `roman-in-your-pocket-drabc-app`) > Figma kit > code.
Known gaps are in the Notes column and in docs/figma-drift-audit-2026-11-17.md (`docs/figma-drift-audit-2026-11-17.md` in the drabc-app-ds repository).

"Variants" is the number of variants in the Figma component set (1 = a single component).

## 🧩 UI kit — atoms and inputs

| Code | Figma | Node | Variants | What it is | Notes |
|---|---|---|---|---|---|
| `Button` | Button | [`9:3168`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3168) | 88 | One component for every text button. |  |
| `IconButton` | IconButton | [`9:3525`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3525) | 30 | Circular icon-only action. |  |
| `Checkbox` | Checkbox | [`9:3590`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3590) | 7 | 20x20 visual, 44x44 touch target. |  |
| `Radio` | Radio | [`9:3606`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3606) | 5 | 20x20 visual, 44x44 touch target. |  |
| `Switch` | Switch | [`9:3618`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3618) | 4 | Instant on/off setting (44x26, thumb 22). |  |
| `Badge` | Badge | [`9:3631`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3631) | 6 | Small, non-interactive status tag. |  |
| `FilterChip` | FilterChip | [`9:3654`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3654) | 6 | Tappable filter / category chip. |  |
| `Progress` | Progress/Steps · Progress/Linear | [`9:3702`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3702) · [`9:3748`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3748) | 9 | ProgressSteps: step position in flows. | code exports `ProgressSteps` and `ProgressLinear`; kit helper `.Progress/Segment` `9:3689` |
| `TextField` | TextField | [`9:3754`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3754) | 6 | Single-line input with floating label (height 56, radius 12). |  |
| `Menu` | Menu · .Menu/Item | [`9:3884`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3884) · [`9:3837`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3837) | 6 | Menu panel + MenuItem (height 48). | code exports `Menu` and `MenuItem` |
| `Dropdown` | Dropdown | [`9:3890`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3890) | 5 | Select from a short list (up to ~7). |  |
| `Combobox` | Combobox | [`9:3906`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3906) | 7 | Type-to-filter select on TextField + Menu. |  |
| `DatePicker` | DatePicker · Calendar | [`9:4008`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4008) · [`9:3940`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-3940) | 6 | Date field + Calendar popover. | the calendar is part of `DatePicker`; kit helper `.Calendar/Day` `9:3928` |
| `TextArea` | TextArea | [`9:4024`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4024) | 6 | Multiline TextField (floating label, min height 120). |  |
| `SearchField` | SearchField | [`9:4077`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4077) | 4 | Pill search input (height 56, M = 52, fill interactive/input, padding left 16 / right 8, gap 12), leading search icon, clear button while it has text. |  |
| `SegmentedControl` | SegmentedControl | [`9:4116`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4116) | 14 | Two to three mutually exclusive options (up to 5 short ones are fine). | kit helper `.Segment` `9:4107` |
| `SelectionRow` | SelectionRow | [`9:4171`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4171) | 30 | Labelled choice row (Versandart, Dosierung, Abo-Plan, Einwilligung). |  |
| `Callout` | Callout | [`9:4506`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4506) | 25 | Inline message block (radius 16, padding 14/16). |  |
| `ListItem` | ListItem | [`9:4679`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4679) | 7 | Row (padding 16, gap 12) with optional leading icon/avatar (36), title, subtitle and trailing chevron / text / switch / badge. |  |
| `ProductImage` | ProductImage | [`9:4784`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4784) | 5 | Product photo tile (40 / 48 / 60 / 80 / 100). |  |
| `LogoTile` | LogoTile | [`9:4799`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4799) | 2 | White tile with 1px border for payment / pharmacy / brand logos (leading slot of payment rows). |  |
| `Avatar` | Avatar | [`9:4808`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4808) | 6 | User avatar: photo, initials on brand tint (recolours per vertical), or the user glyph as empty fallback. |  |
| `IconTile` | IconTile | [`9:4825`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4825) | 30 | Icon in a tinted circle (36 / 48 / 64) or rounded square (36 / 48). |  |
| `Tabs` | Tabs | [`9:4907`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-4907) | 6 | Content tabs (switch sibling views on one screen). | kit helper `.Tabs/Item` `9:4890` |

## 🧬 Molecules

| Code | Figma | Node | Variants | What it is | Notes |
|---|---|---|---|---|---|
| `SectionHeader` | SectionHeader | [`9:6191`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6191) | 6 | Header above a group of content. | decided look (`Body S`, sentence case) is ahead of the kit |
| `KeyValueRow` | KeyValueRow | [`9:6212`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6212) | 3 | Label … value row for totals, plan details and payment details. |  |
| `PriceBlock` | PriceBlock | [`9:6226`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6226) | 6 | Price with optional "ab" prefix, struck-through old price, unit line and savings badge. |  |
| `ProductMeta` | ProductMeta | [`9:6284`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6284) | 3 | Attribute lines under a product name. |  |
| `QuantityStepper` | QuantityStepper | [`9:6305`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6305) | 2 | − value + with optional unit and delete. |  |
| `OrderLineItem` | OrderLineItem | [`9:6326`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6326) | 2 | One product line for order summaries, checkout, order detail and order cards: ProductImage 48 + name (2 lines max) + content line + optional tag, right column with "x1 unit price" and line total. |  |
| `AccordionItem` | AccordionItem | [`9:6353`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6353) | 2 | Expandable Q&A / details row: rows with a bottom divider only (owner decision E5). |  |
| `TrustBar` | TrustBar | [`9:6369`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6369) | 2 | Buyer-protection rating "Käuferschutz ★★★★★ 4,81 Sehr gut". |  |
| `Snackbar` | Snackbar | [`9:6396`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6396) | 4 | Transient feedback bar (position it 12 pt above the sticky CTA; the component renders the bar only). |  |
| `OrderProgress` | OrderProgress | [`9:6425`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6425) | 3 | Full-width segmented order progress built on ProgressSteps (done = brand, current = darker brand, todo = grey). |  |
| `InlineActionField` | InlineActionField | [`9:6446`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6446) | 4 | TextField with a small outlined button inside the right edge: voucher "Gutscheincode · Einlösen", postcode check "PLZ oder Adresse · Prüfen". |  |
| `CategoryTile` | CategoryTile | [`9:6463`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6463) | 3 | Category entry points. |  |
| `StatCard` | StatCard | [`9:6479`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6479) | 2 | Hero statistic: number, caption, source marker and footnote. | new 2026-11-17 |
| `AdvisorCard` | AdvisorCard | [`9:6496`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6496) | 1 | Doctor card for landing carousels: portrait, name, role. | new 2026-11-17 |
| `TestimonialCard` | TestimonialCard | [`9:6506`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6506) | 1 | Customer review: stars, date, quote, author, verified badge. | new 2026-11-17 |
| `DatesCard` | DatesCard | [`9:6523`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6523) | 3 | Delivery and next-order dates with "Zum Kalender hinzufügen". | new 2026-11-17 |
| `SearchSuggestions` | SearchSuggestions | [`9:6560`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6560) | 2 | Search typeahead dropdown: up to 5 suggestions or a hint row. | new 2026-11-17 |
| `Skeleton` | Skeleton | [`9:6572`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6572) | 4 | Loading placeholder shapes: line, circle, block, list card. | new 2026-11-17 |
| `EffectIcon` | EffectIcon · EffectTile | [`9:6586`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6586) · [`9:6651`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6651) | 12 | The 11 cannabis effects as the owner's glossy green bubbles with a white glyph (Figma set "EffectIcon" 3257:10085), shipped as raster assets exported at 3x (src/assets/effects/<key>@3x.png, plus @2x and @1x). | raster assets exported from the kit |
| `CardFooterAction` | CardAction | [`9:6660`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6660) | 2 | Full-width capsule button(s) at the bottom edge of a card (L = 56). | **cancelled by the rules** (in-card button radius 12); kept for `ActivePlanCard` and `ProductCard` until they are reworked |
| `HowItWorksStep` | HowItWorksStep | [`9:6692`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-6692) | 6 | One step of the "How it works" deck: collapsed glass card or expanded white card. | new 2026-11-17 |

## 🏗 Organisms

| Code | Figma | Node | Variants | What it is | Notes |
|---|---|---|---|---|---|
| `AppHeader` | AppHeader | [`9:8028`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8028) | 16 | Screen header (full width, no status bar). | layouts `hero` and surface `media` not built yet; `flow-center` is replaced by `NavBar` |
| `Logo` | Logo/DoktorABC | [`9:8176`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8176) | 1 |  | no story of its own |
| `StickyBottomBar` | StickyBottomBar | [`9:8184`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8184) | 6 | Pinned bottom action zone (fill/surface, upward shadow, 16 padding + safe-area inset). |  |
| `ListGroup` | ListGroup | [`9:8208`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8208) | 3 | Inset grouped list: optional overline SectionHeader, a white card (radius 16, 1px border/default, clipped) with border/subtle dividers between rows (ListItem, or SelectionRow variant "grouped" for choices) and an optional Caption footnote. |  |
| `BottomSheet` | BottomSheet | [`9:8234`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8234) | 5 | Modal sheet from the bottom (top radius 40 = radius/surface/sheet; bottom spacer = max(34, safeAreaBottom)). |  |
| `Dialog` | Dialog | [`9:8286`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8286) | 3 | Centered confirmation dialog over the fill/overlay scrim (343 wide, radius 24). |  |
| `EmptyState` | EmptyState | [`9:8317`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8317) | 10 | Empty / error / offline / success / loading placeholder (loading = neutral circle 64 with a spinner, „Wird geladen …“, no action, polite live region). |  |
| `NotificationCard` | NotificationCard | [`9:8380`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8380) | 8 | Notification inbox item (343 wide, owner F5 revised). |  |
| `ProductCard` | ProductCard | [`9:8459`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8459) | 11 | Product in catalog, search and carousels. |  |
| `OrderCard` | OrderCard | [`9:8565`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8565) | 4 | Order in "Meine Bestellungen" and on Home (343 wide). |  |
| `OrderSummaryCard` | OrderSummaryCard | [`9:8635`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8635) | 3 | Checkout / payment / order-detail summary (343 wide). |  |
| `ActivePlanCard` | ActivePlanCard | [`9:8687`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8687) | 6 | Subscription / treatment plan card (Home, Plan screen, 343 wide): overline "AKTIVER PLAN" + status Badge, product (ProductImage 48, name, price with struck old price, unit), state block (OrderProgress for in-review / shipped, Callout for skipped / action-needed / paused), plan facts (KeyValueRows) and one full-width L action as a `CardFooterAction` (concentric: card padding 12, button radius 12). |  |
| `StepList` | StepList | [`9:8823`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8823) | 2 | Vertical steps: icon column (IconTile) + connector + title / detail. | kit helper `.StepList/Step` `9:8788` |
| `SearchFilterBar` | SearchFilterBar | [`9:8839`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8839) | 3 | Search + filtering header for catalog, search results and order lists. |  |
| `PromoBanner` | PromoBanner | [`9:8861`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8861) | 4 | Promotional surfaces (343 wide). |  |
| `LegalFooter` | LegalFooter | [`9:8901`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-8901) | 2 | Bottom-of-page legal block (Home, landing, checkout, 375 wide). |  |
| `TabBar` | TabBar | [`9:9219`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-9219) | 4 | DEPRECATED: the app has no tab bar (decision E1); navigation = burger -> NavMenu. | **deprecated**: the app has no tab bar; navigation is the burger and `NavMenu` |
| `NavMenu` | NavMenu | [`9:9252`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-9252) | 1 | Navigation dropdown of the home header (owner decision E1: no tab bar). |  |
| `ComparisonCard` | ComparisonCard | [`9:9298`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-9298) | 3 | Side-by-side comparison of 2–4 medications. | new 2026-11-17 |
| `ActiveOrderCard` | ActiveOrderCard | [`9:9458`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-9458) | 5 | Active order, status first (owner redesign). |  |
| `NavBar` | NavBar | [`9:9530`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-9530) | 4 | Top navigation row (liquid glass): glass icon buttons left and right, free centre slot. The decided header for every screen with "back". | new 2026-11-17 |
| `HowItWorks` | HowItWorks | [`9:9565`](https://www.figma.com/design/cu7GVLBrTiJUVxo4F9AhSL/?node-id=9-9565) | 3 | Home block "So funktioniert's": heading plus a deck of three overlapping steps, one open. | new 2026-11-17 |

## Code only — no kit master

| Code | What it is |
|---|---|
| `Text` | Text primitive: every string goes through it, `variant` = a Figma text style name. |
| `Icon` | Icon primitive (Hugeicons Free, stroke-rounded). Figma: `Icon/<name>` components, 129 of them. |
| `Spinner` | Activity indicator used by `Button` and `EmptyState`. No kit master. |
| `BrandGlow` | Radial glow of the brand surfaces in `AppHeader`. No kit master. |
| `DestructiveConfirmSheet` | The "Plan beenden" confirmation pattern as a component (owner-approved frame `3340:10464`). No kit master. |

## Decided, built nowhere yet

| Thing | Where it is decided |
|---|---|
| `OrderTimeline` (Uber-tracking look, 6 steps) | rules pack, order-card rules 2026-11-15 |
| Home cards: plan card, order card W2, carousel, notices | boards on page "Ready for Dev" (section `5284:64754`), not in the kit |

## Templates (screens assembled from the components)

Storybook `Templates/…`, code in `src/templates`. Figma page 📐 Templates `7:5`:
QuestionSingle `9:12525`, QuestionMulti `9:12532`, ProductDetail `9:12547`, Checkout `9:12575`,
OrderDetail `9:12592`, SuccessScreen `9:12613`, Settings `9:12620`, AuthForm `9:12627`,
Home `9:12643`, HomeMenuOpen `9:12668`.

## Code Connect

Set up 2026-11-17 in the kit file `cu7GVLBrTiJUVxo4F9AhSL` (Dev Mode → component → "Code"): 71 simple mappings,
one per row above (label React, source = the component file on `main` of `gorelikroman/drabc-app-ds`).
`Progress/Steps` → `ProgressSteps`, `Progress/Linear` → `ProgressLinear`, `.Menu/Item` → `MenuItem`,
`Calendar` → `Calendar`, `EffectTile` → `EffectTile`. Made with the Figma MCP (`send_code_connect_mappings`), no CLI
token needed.

`ActiveOrderCard` (`9:9458`) was mapped on 2026-11-18 after its publish. Its text property `Status` was renamed
to `Status label` (it clashed with the `Status` variant and blocked the publish); in code it is `statusLabel`.
Next step, optional: property-level templates (`*.figma.tsx` or MCP templates) so Dev Mode shows real props, not
only the component name.
