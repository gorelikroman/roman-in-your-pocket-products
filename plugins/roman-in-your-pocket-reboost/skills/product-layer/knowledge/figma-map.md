<!-- COPY of docs/design-handbook/01-figma-map.md in gorelikroman/beluga-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Figma map — which files, what lives where, how to name things

> Verified against the live files via Figma MCP **2026-09-07** (account Roman Gorelik,
> organization Sky Marketing Ltd, Full seat).

## 1. Files

| File | Key | What it is | Pages |
|---|---|---|---|
| **🇺🇸 UI KIT - reboost** | `BvhK4O1XjvVipAAS7yZ1h3` | Design system: variables, styles, 224 components. Published as a library; every other file connects to it | `🧩 UI Kit` (167:972) — the library itself; `Archive` (590:42161) — drafts/demos, **not a source** |
| **🇺🇸 Choose Treatment \| Shipping \| Payment** | `42dzqhSYu8TNmywyhJJfOR` | The post-questionnaire funnel: medical review / disqualify, treatment and plan selection, checkout, order confirmation, error states, Pharmacy Partners | `✅ READY TO DEV` (0:1) · `👀 for Review` (2:7) · `✏️ In proccess` (2:2) · `draft` (2:4) |
| **Questionnaires** | `OscW6YOfVFHkhDVHUYR2Ro` | All questionnaires by category: ED, Hair Loss, Testosterone, Weight Loss (Unified / Branded / Compounded), Lab Analysis — new patient + follow-up, with flow, arrows and prototype | `✅ READY TO DEV` (0:1) — 12 category sections + `🧩 Unique Question Types — Review` (2544:27444) |
| 🔔 My Subscription | `v39wDgVX92yl64SGbrpQEa` | The My Account section by another designer; Roman's review (before/after pairs in Section 1 2471:15271) | |
| Settings / My Account | `kdVxqJLPU5UaZoiAKIudlF` | The Settings section by another designer; the reference edits are in the "Personal Information" section 4476:6120 | `👀 for Review` |
| My Orders (example) | `dufeMtajHqPPzwcq4GgTv2` | A training run of prd-to-figma + a density scale (expression-axes) | |

Two more libraries are attached to the UI Kit file — **"UX/UI Redesign"** and "Dr.ABC Reorder — Screens"
(from another project). Tokens from "UX/UI Redesign" (collections `mapped`, `Output`, `output`,
`mesures`, `brand`, `responsive`) are **prohibited** by client decision, 2026-08-22.

## 2. What's where in the funnel file (`42dz…`)

**`✅ READY TO DEV`** — the reference. Screens are laid out by category in horizontal
lanes with text headers (`Weight Loss`, `ED`, `TRT`, `Hair loss`) and green
`Top` banners (patient variant: FTB-A / FTB-B / RP). The `Weight Loss` section
(3113:17072, 76 screens) is the most complete set. Plus the sections `Our Pharmacy Partners Popup`
(4057:26139) and `Error states/Pages` (4057:31746).

Key reference screens:
- `Checkout / mobile / medication` 3360:86717 · `Checkout / desktop / medication` 3360:86887
- `Treatment / mobile|desktop / FTB-A / plan` (3867:9981 / 3867:18593) — marketing plan cards
- `Treatment / mobile|desktop / RP / plan` (+ `/ more-medications`)
- `Disq / mobile|desktop / FTB-A|FTB-B / medical-review|contact`
- `ED / mobile / Choose plan`, `ED / mobile / Quantity as-needed`
- `Treatment / mobile / why-recommendation` inside `Overlays/Popup` (4029:17669)

**`✏️ In proccess`** — working sections by flow (`FTB A`, `FTB B`, `RP`, `CT & CP`,
`ED CT Flow — STUDIO-3326` 2626:9240, `Competitors' CT` — competitor screenshots from hims / numan /
juniper), `Pharmacy Partners — 3 options` (4045:27650).

**`draft`** — working copy of Weight Loss (3117:17073) in prep for handoff, `Error states`
(4048:25199), local `Footer` (3270:11485), QA frames for backgrounds and highlights.

**`👀 for Review`** — items awaiting review.

## 3. What's where in the questionnaires file (`OscW…`)

One page, each category is a section:

| Section | id | screens |
|---|---|---|
| ED · New patient — DESIGNER REBUILD (new DS) | 2001:8117 | 126 |
| ED · Follow-up | 2001:17123 | 65 |
| Hair Loss · New patient | 2001:14221 | 94 |
| Hair Loss · Follow-up | 2001:12496 | 119 |
| testosterone · New patient / Follow-up | 2001:12772 / 2001:13793 | 165 / 74 |
| Weight Loss · Unified (v2 — premium) | 2001:15630 | 143 |
| Weight Loss (Branded) · Follow-up / (Compounded) · Follow-up | 2001:17328 / 2001:17949 | 95 / 93 |
| Lab Analysis | 2166:51923 | 57 |
| 🧩 Unique Question Types — Review | 2544:27444 | 20 |

Anatomy of a questionnaire screen (verified against `height_weight`, `allergies_gate`): a 390×650–800 frame =
`Header` (chevron-left, `Logo-reboost`, `progress`, `icon/more`) + on follow-up, `QuestionTag`
+ content (`Button-question` × N / `Input` / `TextArea`) + `Skip / Sign in` + `Coupon`.
Flow layout: a horizontal "spine" for the main path, follow-ups drop below the source question,
red ✕ disqualification marks with arrows, an `Overlay · Review` popup, terminal `@submit`.
The source of content and branching is the JSON in `docs/questionnaires/*.json` (generator in
`/Users/user/question`, see `README.md` → "Related repositories").

## 4. Naming (from `docs/figma-handoff/conventions.md`)

**Screen frame:** `{StepCode} / {platform} / {variant}` — `OC / mobile / FTB-A / monthly`,
`Checkout / desktop / medication`, `Disq / mobile / FTB-B / contact`.

- `StepCode`: `Disq` (medical review, contact, loader) · `Treatment` (treatment/dose/format selection) ·
  `Checkout` (shipping + payment in one step) · `Auth` · `OC` (order confirmation) · `Dash`.
- `platform`: strictly `mobile` (375) or `desktop` (920 / 924 / 1440).
- Patient variant: `FTB-A` (first-time, has not taken GLP-1) · `FTB-B` (switching from another
  provider) · `RP` (returning patient, refill). Width is not written into the name.
- **Pairing rule:** the mobile and desktop frame differ by exactly the `platform` segment.

**Layers within a screen:** only rename what a developer will actually reference.
Component/candidate → `PascalCase` (`AddressSummaryCard`); screen section → `Section / {Name}`;
semantic role → `Title Case` (`Product name`, `Selected border`). Layer names in older
screens **cannot be trusted** (a block named `payment-address-summary` turned out to be a payment selector).

**Stable screen key** (for the registry, not written in Figma): `{step}.{screen}[.{variant}]`
— `checkout.shipping.default`, `oc.summary.ftb-a.monthly`. Registry:
`docs/figma-handoff/screen-registry.md`.

## 5. Where to put new mockups

- The PM creates **their own page** in the relevant file (funnel → `42dz…`, questionnaire → `OscW…`)
  and sends a link with the page's `node-id`. The agent builds there; only the DS owner
  moves work into `✅ READY TO DEV`, after review.
- Every screen is **two frames**: `… / mobile / …` (375) and `… / desktop / …` (920 for
  checkout, 1440 for pages with a sidebar/marketing content).
- On the frame, set mode `04 Category` = the category (or leave `Reboost`) and
  `03 Sizing` = `Mobile` / `Desktop`.
- All components are instances from the "🇺🇸 UI KIT - reboost" library. A new component
  is not created without the DS owner's approval; anything missing is flagged in the report.

## 6. What's not in Figma (don't look for it)

- A separate "design rules" file — the rules live in the repository (`05-design-rules.md`).
- Published Code Connect for Figma-only components (`CrosssellCard`, `SectionTimeline`,
  `TimelineStep`, `Menu`, `Sticky button` partially) — doesn't affect mockups.
- The "Reboost DS" MCP connector referenced by `figma-agent-skills/reboost-ds.md` —
  built in `apps/ds-mcp/`, but not deployed.
