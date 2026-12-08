<!-- COPY of docs/figma-map.md in gorelikroman/drabc-app-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Figma map — which file, page and section holds what

> Read from the live files through the Figma MCP on **2026-12-08** (read-only). Counts are
> those of that day: a node id stays valid when a count moves, so trust the id and re-count
> when the number matters. Link to a node:
> `https://www.figma.com/design/<file key>/?node-id=<id with - for :>`.
>
> Component ↔ kit node ↔ code: [COMPONENT-MAP.md](component-map.md). Storybook:
> [storybook-map.md](storybook-map.md).

## 1. Two files

| File | Key | What it is |
|---|---|---|
| **Ui-kit-Application-drABC** (the kit) | `cu7GVLBrTiJUVxo4F9AhSL` | The published library: variables, text styles, components, templates. The only source of components; Code Connect lives here |
| **Dr.ABC Reorder — Screens** (the screens) | `3GnJD8QN587Y912O3F15Cx` | Every screen of the app by phase, the handoff to developers, explorations, marketing assets. Uses the kit as a library |

## 2. The kit (`cu7G…`)

| Page | Node | What is on it |
|---|---|---|
| 🎨 Foundations | `0:1` | two boards: `Tokens — reference` `9:710` (every token drawn), `Decision · Button shape (A / B / C) — B chosen` `9:2509` |
| 🧩 UI KIT | `7:2` | 24 frames, one per component, plus `Icons` `9:2625`. 160 components: 129 `Icon/<name>` and 31 others (26 named components and 5 helpers whose name starts with a dot: `.Progress/Segment`, `.Menu/Item`, `.Calendar/Day`, `.Segment`, `.Tabs/Item`) |
| 🧬 Molecules | `7:3` | 22 components: SectionHeader, KeyValueRow, PriceBlock, ProductMeta, QuantityStepper, OrderLineItem, AccordionItem, TrustBar, Snackbar, OrderProgress, InlineActionField, CategoryTile, StatCard, AdvisorCard, TestimonialCard, DatesCard, SearchSuggestions, Skeleton, EffectIcon, EffectTile, CardAction, HowItWorksStep |
| 🏗 Organisms | `7:4` | 24 components: AppHeader, NavBar, StickyBottomBar, ListGroup, BottomSheet, Dialog, EmptyState, NotificationCard, ProductCard, OrderCard, OrderSummaryCard, ActivePlanCard, ActiveOrderCard, StepList (+ `.StepList/Step`), SearchFilterBar, PromoBanner, LegalFooter, TabBar (+ `.TabBar/Item`), NavMenu, ComparisonCard, HowItWorks, `Logo/DoktorABC` |
| 📐 Templates | `7:5` | ten whole screens built from the components: QuestionScreen single `9:12525` and multi + consent `9:12532`, ProductDetail `9:12547`, Checkout `9:12575`, OrderDetail `9:12592`, SuccessScreen `9:12613`, Settings list `9:12620`, AuthForm `9:12627`, Home `9:12643`, Home · Menu open `9:12668` |

On each kit page a component sits in a frame of its own name (`Button` `9:3164` holds the set
`Button` `9:3168`). The node of every component: [COMPONENT-MAP.md](component-map.md).

**Variables**

| Collection | Variables | Modes |
|---|---|---|
| `primitives` | 144 | `value` |
| `category` | 28 | `Dr.ABC (base)`, `ED`, `Weight loss`, `Testosterone`, `Hair loss`, `Contraception`, `Diabetes`, `Asthma`, `Cannabis` |
| `semantic` | 81 | `light` |
| `dimensions` | 105 | `value` |
| `copy` | 17 | `de`, `en` |

**Text styles: 29** — `Heading/` Display, H1–H5, Title 22 · Medium, Title 20 · Medium ·
`Subtitle/` XL·Medium, L·Medium, L·SemiBold, M·Medium, M·SemiBold · `Body/` L, M, M · Medium,
S, S · Medium · `UI/` Button L, Button S, Input, Label, Label-chips, Link, Link L · `Caption/`
Caption M, Caption, Caption · Strike, Overline. **No effect styles and no paint styles** exist
in the kit: shadows are code-only (`src/utils/shadow.ts`).

## 3. The screens file (`3GnJ…`): pages

| Page | Node | What |
|---|---|---|
| Cover | `6045:30582` | the file cover |
| **Ready for Dev** | `0:1` | **the handoff**: what developers build from. §4 |
| **Ready For Review** | `2786:10507` | waiting for the owner, and the **working section** where new work is built. §5 |
| In Process | `33:5782` | older working canvases by phase (`Phase 2` `2347:8819`, `Phase 3` `2581:10147`), per-area drafts (Home page, Track order, search, Plans, Notification, ED - Q, Choose treatment, ED Category Page) and a third copy of the Phase 3 design-system section `4859:46797` |
| Phase 4 Weight Loss | `4568:29082` | the Weight Loss vertical and the Test Center. §6 |
| Phase 5 | `6338:270400` | Diabetes Type 2, Asthma, Contraception, plans, the AI agent. §7 |
| Marketing \| Creative asset for iOS 27 | `2956:15552` | store headers, search results, screenshots |
| Marketing \| Popup | `3680:17084` | app-launch popups, emails, the cannabis widget |
| Marketing \| Meta banners | `3564:15696` | banner sets 1–6 and their German translation |
| Marketing \| Install App banner | `4651:5427` | install banner, popup, QR code |
| Ui options | `2838:4380` | early option boards per area and banner variants |
| draft | `1127:6711` | loose drafts |
| legacy · UI KIT | `376:5501` | the old kit. **Not a source**: its components are replaced by the kit library |
| Base | `376:3343` | 22 "Dr.ABC Reorder (Dev)" frames of the first version |
| Questionnaire | `1097:148` | ED questionnaire and the "Choose treatment" variant boards A–D (German and English) |
| Banners | `2333:8573` | promo banners for the website and emails, QR for print |

Three sections carry the same name, **`Phase 3 · Neues Design-System (Kopie)`**. They are
different things:

| Node | Page | Role |
|---|---|---|
| `4292:24466` | Ready for Dev | **the Jira-linked handoff**: Jira tickets link to its frames. Never delete or recreate a frame here; a change arrives by replacing a frame's contents |
| `3168:4410` | Ready For Review | **the working section**: build and edit here |
| `4859:46797` | In Process | an older copy; not a source |

## 4. Page `Ready for Dev` (`0:1`)

43 sections on the page.

### The Jira-linked section `4292:24466`

43 sub-sections. Screens are 375 wide. The core screens, numbered 01–11:

| Sub-section | Node | Frames |
|---|---|---|
| 01 · Home | `4292:29537` | 8 |
| 02 · Search | `4292:27463` | 5 |
| 03 · Category | `4292:31166` | 2 |
| 04 · Product · Cannabis | `4292:32213` | 11 |
| 05 · Questionnaire · ED | `4292:24467` | 61 |
| 06 · Treatment → Plan → Checkout | `4292:28089` | 12 |
| 07 · Thank you · Add to calendar | `4292:33513` | 4 |
| 08 · Order detail | `4292:33697` | 12 |
| 09 · Plans | `4292:25844` | 27 |
| 10 · Notifications | `4292:25540` | 12 |
| 11 · Live Uber tracking · HL-12287 | `4587:30419` | 16 |

Features, each with its Jira ticket in the name. "Frames" counts the frames directly inside;
`*` means the section holds no direct frames, its content is in boards or nested containers —
open it.

| Sub-section | Node | Frames |
|---|---|---|
| 13 · Plan upsell popup · HL-11761 | `5120:231018` | 3 |
| 14 · Treatment plan · Pause flow · HL-11383 | `5100:52037` | 25 |
| 15 · Calendar · states · HL-13050 | `5125:231488` | 20 |
| 16 · Treatment plans · Plans gaps · HL-11383 | `5125:234749` | 29 |
| 17 · Onboarding · Intro carousel · HL-12299 | `5125:242144` | 1 |
| 18 · Welcome screen and welcome message · HL-12182 | `5125:243131` | * |
| 19 · Fast sign-in with passkey · HL-9959 | `5125:243145` | * |
| 20 · Notification permission screen · HL-12381 | `5125:243181` | 3 boards |
| 24 · ED learning centre and answers · HL-12172 | `5125:243259` | 12 |
| 25 · ED questionnaire · warnings and stop screen · HL-12171 | `5131:243331` | * |
| 27 · Treatment plans · shipping toggle and cancel reasons · HL-11383 | `5131:243355` | * |
| 30 · Coupons · free prescription · HL-12732 | `5131:243381` | * |
| 31 · Payment · Adyen fallback · HL-9765 | `5131:243391` | * |
| 32 · Order details · answer support's questions · HL-12374 | `5131:243401` | 9 boards |
| 33 · Invite a friend · HL-12327 | `5131:243439` | 2 boards |
| 34 · App-only coupon on the website · HL-12383 | `5131:243451` | * |
| 35 · In-app banner · HL-12733 | `5131:243457` | * |
| 36 · App-only flowers and app prices · HL-12734 | `5131:243475` | 2 |
| 37 · App update prompt · HL-12555 | `5131:243505` | * |
| 38 · Loyalty · Treuepunkte · HL-12166 - Depricated Illigal | `5131:243513` | * (deprecated, see its name) |
| 39 · Christmas stories · HL-13258 | `5131:243577` | * |
| 43 · App links in banners · store badges in the website footer · HL-12077 | `5131:243659` | * |
| 47 · Home · what the home screen shows per patient state · HL-11959 | `5131:243705` | * |
| 48 · Alternative offer · pharmacy rejected items · HL-11996 | `5131:243717` | * |
| 49 · Pickup pharmacy · change the pickup pharmacy · HL-11997 | `5131:243733` | * |
| MOB-44 · Learning centre · 29 Nov · Roman's kit | `6298:120932` | 18 |
| MOB-48 · 29 Nov · as the website | `6259:94013` | 10 |
| MOB-703 · What's new · 30 Nov · Roman's look, animated | `6407:243493` | 13 (390 wide) |
| MOB-705 DHL map card fallbacks · states (30 Nov) | `6426:354591` | 2 |
| MOB-706 Pickup card (MOB-708, MOB-770) · states (30 Nov) | `6426:344909` | 4 |
| MOB-719 Order status Self Pickup · states (30 Nov) | `6426:347586` | 6 |
| Store screenshots · Phase 3 · 30 Nov | `6413:258983` | 37 |

Three loose mood boards sit in the section: `01 — After hours / Dark tech` `4863:14738`,
`02 — A quieter kind of care / Editorial` `4863:60338`, `03 — Good energy / Playful`
`4863:60555`.

### The other sections of the page

| Section | Node | What |
|---|---|---|
| Home · active orders and plan · main flow + all states (2026-11-15) | `5284:64754` | 144 frames: the Home cards (plan card, order card, carousel, notices). Decided here, not in the kit yet |
| Phase 2 handoffs | `1219:1168`, `1392:1317`, `1414:1346`, `1418:1375`, `1426:1371` | HL-10536 Settings: Notifications & Payment · HL-10194 In-App Support via WebView · HL-10847 Error surfaces — templates · HL-10845 Home-screen widgets (iOS + Android) · HL-10537 Treatment Upsell: Premium Prompt |
| Section 1 | `1161:6155` | 46 frames of the first Phase 2 handoff |
| 50 · Christmas car raffle · simple version · HL-13258 | `5361:59960` | 10 |
| 51 · Orders · empty states · HL-11488 | `5696:80282` | 2 |
| 52 · Uber live tracking · updates · HL-12287 | `5702:80093` | 2 |
| 53 · Home · Weight Loss holiday tip · HL-13602 | `5702:193802` | 9 |
| 54 · Measurement consent · HL-13536 | `5702:198039` | 5 |
| 55 · Lock-screen delivery card · updates · HL-13049 | `5838:136445` | 9 |
| 56 · Notification permission · green card and example mark · HL-12381 | `5838:192904` | 4 |
| 57 · Home · Weight Loss tip stack · HL-13602 | `5838:193513` | 6 |
| 58 · Support before sign-in · HL-13601 | `5843:194867` | 10 |
| 59 · Flower list · Sort by · HL-13600 | `5848:197140` | 10 |
| 60 · Thank you · Rate the app · HL-13690 | `6466:197134` | 5 |
| MOB-41 · Search · corrected copies of S05 and S04 · 3 Dec 2026 | `6758:187684` | 2 |
| MOB-838 · Search · load more and end of list · 3 Dec | `6807:362478` | 6 |
| MOB-839 · Search · corrected term · 3 Dec | `6807:363247` | 4 |
| MOB-113 Greeting on the new Home · welcome and time of day · states (7 Dec) | `7016:365262` | 10 |
| Section 3 | `6380:130023` | 4 |
| Pre-sync backup 2026-11-01 (hidden) | `4447:13215` | 117 frames; a backup, **not a source** |

"States (30 Nov)" sections, one per ticket, each a row of states for one screen:

| Ticket and screen | Node | Frames |
|---|---|---|
| MOB-41 Search | `6426:326071` | 9 |
| MOB-51 Plan upsell sheet | `6426:333493` | 9 |
| MOB-63 Welcome | `6426:326072` | 5 |
| MOB-79 Continue questionnaire | `6426:336875` | 14 |
| MOB-113 Greeting | `6426:360641` | 3 |
| MOB-182 Push switches | `6426:331927` | 9 |
| MOB-226 Shipping and payment | `6426:362457` | 5 |
| MOB-306 Thank-you offline | `6426:356533` | 1 |
| MOB-339 Choose treatment | `6426:362607` | 2 |
| MOB-564 OTC category name | `6426:363434` | 1 |
| MOB-707 Home card Self Pickup | `6426:341720` | 6 |
| MOB-708 Navigation app list | `6426:355171` | 1 |
| MOB-715 Sort chip | `6426:326073` | 4 |
| MOB-720 Prescription only no dates | `6426:355642` | 4 |
| MOB-726 Learning card on ED product page | `6426:326074` | 1 |
| MOB-727 Learning card on home | `6426:326075` | 2 |
| MOB-728 Article reader and learning centre offline | `6426:326076` | 4 |
| MOB-760 Support hours | `6426:363693` | 2 |

## 5. Page `Ready For Review` (`2786:10507`)

41 sections.

### The working section `3168:4410`

Build and edit here. Eleven sub-sections that mirror 01–11 of the handoff:

| Sub-section | Node | Frames |
|---|---|---|
| 01 · Home | `4251:17415` | 8 |
| 02 · Search | `3352:10841` | 5 |
| 03 · Category | `4251:17416` | 2 |
| 04 · Product · Cannabis | `4251:17417` | 11 |
| 05 · Questionnaire · ED | `3168:7772` | 58 |
| 06 · Treatment → Plan → Checkout | `4120:13979` | 12 |
| 07 · Thank you · Add to calendar | `4251:17418` | 4 |
| 08 · Order detail | `4251:17419` | 12 |
| 09 · Plans | `3168:11183` | 27 |
| 10 · Notifications | `3168:8261` | 12 |
| 11 · Live Uber tracking · HL-12287 | `4398:27561` | 16 |

### The rest of the page

- **Feature builds waiting for review**, numbered: 13 Plan upsell popup `5100:153062` · 14
  Pause flow `5006:39823` · 15 Calendar states `5100:155629` · 40 Christmas Giveaway
  `5448:62729` · 41 Review ask after delivery `5450:171106` · 42 Notification permission
  `5453:173985` · 43 Support questions in order details `5453:183508` · 44 Invite a friend
  `5455:199269` · 45 Pause flow HL-13367 `5482:201932` · 46 Live Uber tracking `5605:73310` ·
  47 Coupon centre `5605:191739` · 48 ED questionnaire doctor note `5605:192249` · 49 Treatment
  plans Home cards `5610:192418` · 50 Plan upsell popup `5621:205621` · 51 Christmas giveaway
  `5633:211868` · 52 Search states `5641:214742` · 53 Learning centre article reader
  `5642:215104` · 54 App-only coupon card `5645:216754` · 55 Best-value coupon message
  `5645:216822` · 56 Treuepunkte at checkout `5645:217140` · 60 Sharing · our own share sheet
  `6063:435193` · 62 What's new `6129:53429` · 63 What's new, first designs and components
  `6356:56582` · HL-11383 Plans gaps `4994:31302` · MOB-41 Search, corrected copies of
  section 52 `6758:182151`.
- **Option boards for the owner's decision** (2026-11-11 and 12): Home · 10 layout options
  `4973:30698` · Home notices in the green zone `5030:37524` · Home plan card with current
  delivery `5065:39897` · Plan card facts block `5070:39881` · Home plan card instead of the
  active order `5073:40097` · Home active delivery in the plan card, round 2 `5084:42208` ·
  Home active order card (DHL and Uber) `5091:44881` · Home active plan in the style of order
  card A `5122:51213` · Questionnaire exit options `5018:37061`.
- **Older**: `Phase 3` `2786:11003` (ED - Q, Notification, Choose treatment, search, Plans),
  `Choose treatment` `3168:8559`, unnamed `Section 1–4`.

## 6. Page `Phase 4 Weight Loss` (`4568:29082`)

51 sections.

| Group | Node | What |
|---|---|---|
| Phase 4 · Weight Loss · Drafts | `4810:1355` | 28 sub-sections: `00 · Read me`, `01 · Funnel flow · Get`, `02 · Care loop · Stay`, then one per ticket `T01 · Entry · HL-12787` … `T22 · Measurement · HL-12809`, `R · Brief for Roman · every screen to draw`, `K · Kompass · HL-13027 · first draft` |
| WL · Phase 3 redesign (in `Section 2`) | `6146:37005` | seven sub-sections A–G: A Funnel `5934:211124` (235 nodes) · B Home and plan page `5934:212651` · C Care loop `5934:214426` (343) · D Entry, product, guide, orders, settings, support `5934:215556` · E WL space map `5991:219716` · F Kompass, the agent `5991:219724` · G Live Activity and Dynamic Island `5991:219765` |
| WL funnel · main flow · 375 · MOB-75, MOB-71, MOB-84, MOB-86 | `6547:60887` | the main Weight Loss flow in one row |
| MOB-82 · Plan page · WL plan dashboard | `6491:58044` | the plan dashboard |
| MOB-78 · Home · WL dashboard card K | `6380:130055` | the Home dashboard card |
| WL · Local components (for Roman) | `6033:425044` | 5 components and 12 sets local to this page, not in the kit |
| "States (30 Nov)" sections, about thirty | `6426:372817` … `6426:426090` | one per ticket: MOB-132 Category page, MOB-134 BMI calculator, MOB-73 Questionnaire, MOB-75 Choose treatment, MOB-71 Choose plan, MOB-84 Shipping and pay, MOB-86 Thank you, MOB-72 Product page, MOB-205 My orders, MOB-203 Medication guide, MOB-214 Learning centre, MOB-216 Support, MOB-78 Home plan card, MOB-82 Plan page, MOB-91 Dose change entry, MOB-93 End plan, MOB-190 Weight tracking, MOB-194 Reminders, MOB-199 Notification centre, MOB-201 Settings, and the Test Center ones (MOB-77 Entry points, MOB-81 Shop, MOB-90 Product page and cart, MOB-92 Shipping and payment, MOB-88 My tests, MOB-89 Activate and send back, MOB-97 Notifications, MOB-100 Lab results) |
| Test Center · Phase 4 · Drafts (Test kit funnel) | `5933:209914` | nine sub-sections TC-1 … TC-9: entry points, shop, product page and cart, shipping and payment, my tests, activation, lab results, notifications, banner section |
| 12 · Testzentrum · Test kits | `5100:174873` | the earlier Test Center build |
| Newest | `7059:368388`, `7059:445121`, `7103:514496`, `7103:515223` | MOB-861 Notify me when back in stock (7 Dec) · Phase 4 missing states (7 Dec, 273 nodes) · Web learnings (8 Dec), two sections |
| 18 Nov builds | `5660:110321`, `5660:130670`, `5660:131290`, `6085:439454` | 57 Weight Loss mode status colours · 58 Cancellation flow states · 59 Kit activation · 61 Phase 4 as the website |
| WL · 28 Nov | `6171:71048` … `6171:73190` | five sections by ticket (MOB-205, MOB-194 + MOB-199, MOB-50, MOB-216, MOB-132) |

## 7. Page `Phase 5` (`6338:270400`)

27 sections, named `P5 · NN · …`.

| Section | Node |
|---|---|
| 00 · Phase 5 · MOB-731 | `6338:270401` |
| 01 · Category Entry | `6338:270404` |
| 02 · Category Look | `6338:272857` |
| 03 · Diabetes Type 2 · Questionnaire | `6338:273396` |
| 04 · Diabetes Type 2 · Choose Treatment | `6338:275437` |
| 05 · Diabetes Type 2 · Education | `6338:278531` |
| 06 · Asthma · Questionnaire | `6338:281226` |
| 07 · Asthma · Choose Treatment | `6338:283119` |
| 08 · Asthma · Education | `6338:285262` |
| 09 · Contraception · Questionnaire | `6367:151808` |
| 10 · Contraception · Choose Treatment | `6377:155043` |
| 11 · Plans | `6377:165739` |
| 12 · Contraception · Education | `6377:160984` |
| 13 · AI Agent · Cannabis and ED | `6377:233700` |
| 14 · AI Agent · Diabetes Type 2, Asthma and Contraception | `6377:235529` |
| 18 · Website check additions · 2 Dec | `6678:200207` |
| 19 · Missing states · 3 Dec | `6758:350200` |
| 20 · Home plan card states · 3 Dec | `6785:360945` |
| "situations · 3 Dec" for 01, 04, 05, 07, 10, 11 | `6767:354473`, `6767:354868`, `6767:357577`, `6767:355193`, `6767:355975`, `6767:358111` |
| "Choose treatment · Roman look + filters · 7 Dec" for 04, 07, 10 | `7059:407520`, `7059:415118`, `7059:423817` |

## 8. Where things are not

- **Components are not in the screens file.** The page `legacy · UI KIT` and local components
  on a working page are not a source; the kit library is.
- **Shadows are not in Figma**: the kit has no effect styles. The decided scale is in code.
- **Home cards** (plan card, order card W2, carousel, notices): `COMPONENT-MAP.md` records them
  as decided on the board `5284:64754` and not built in the kit.
- **A screen on `In Process`, `draft`, `Ui options`, `Base` or `Questionnaire`** is history or
  an exploration. Start from `Ready for Dev` or the working section.
