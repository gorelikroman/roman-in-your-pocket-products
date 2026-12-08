<!-- COPY of docs/product/markets.md in gorelikroman/doktorabc-web-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Markets — how FR, CH and UK differ from Germany

Germany is the base. This page lists what a customer in France, Switzerland or the United
Kingdom sees differently, step by step.

**Status (2026-12-01): read from the front-end code, not yet walked on the live market sites.**
Eight differences were checked against the source by hand (marked ✓). Only the first question
and the top of choose treatment were captured for FR, CH and UK
([Figma page 15](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-28)).
Prices, payment providers, delivery times and product range come from the server and cannot be
read from code. Evidence with file references:
../audits/markets-2026-11/market-differences-from-code.md (`../audits/markets-2026-11/market-differences-from-code.md` in the doktorabc-web-ds repository).

## Basics

| | Germany | France | Switzerland | United Kingdom |
|---|---|---|---|---|
| URL | `/de/de/` | `/fr/fr/` | `/ch/de/`, `/ch/fr/` | `/gb/en/` (code also knows `/uk/`) |
| Language | German | French | German and French, toggle in the header | English |
| Currency | EUR `49,90 €` | EUR `49,90 €` | CHF `CHF 49.90` | GBP `£49.90` |
| Who prescribes (wording) | Arzt | médecin | Arzt / médecin | prescriber |
| Trust badge | Trusted Shops | Trusted Shops | none | Trustpilot |
| ID verification | in the funnel, when required | in the funnel, when required | after the order, in My Account ✓ (cannabis: before treatment) | after the order, in My Account ✓ |
| Sweden | not a market: no funnel, only unlisted content pages with ordering off | | | |

## The order path, side by side

| Step | Germany | France | Switzerland | United Kingdom |
|---|---|---|---|---|
| Start consultation | text or video | same | cannabis: text consultation switched off | same |
| Questionnaire | classic or Variant B | prescription-only path allowed | cannabis: consultation type fixed, ID check right after | no question hero; weight loss uses the V3 questionnaire; own consent text |
| Choose treatment | sticky note "Preis inkl. MwSt. und Servicegebühr"; service-fee and OTC popup tests run here only | subtitle under the title; prices hidden in the product panels; custom quantity; a product preselected; no subscription plans in the order window | cannabis: no free-dosage block, only products in stock | same as Germany |
| Price breakdown | always shown ✓ | only with a subsidised product ✓ | never shown ✓ | — |
| Care+ plan (weight loss) | plan with separate fees | not offered (no French copy) | as Germany | one-time fees as one sum; prescription only never offered ✓ |
| Sign-up | standard form | extra "agree to terms" checkbox ✓; own default form | standard | standard |
| ID verification step | in the funnel when the cart requires it | same | skipped in the funnel ✓ | skipped in the funnel ✓ |
| Shipping | DHL home, Packstation, pharmacy pickup, prescription only, express | no Packstation ✓; billing country field | no prescription only on a personal address; 72 h service text instead of 48 h; CHF plans; no cash on delivery | prescription only never offered |
| Postal code | 5 digits | French rules | Swiss rules | UK postcode rules |
| Payment marks | Klarna, SEPA and cards ✓ | Cartes Bancaires and cards ✓ | wire transfer and cards ✓ | own set ✓, own Stripe type, Care+ charged in GBP |
| Thank you | three steps | own copy for the video consultation step | "waiting for verification" state; `_ch` delivery copy | Care+ variant with a documents list; "waiting for verification" state |
| Reorder | upsell only for single-product orders | prices shown | as Germany | as Germany |
| Health scan | available | falls back to German | own variant | falls back to German |

## My Account

| Area | Germany | France | Switzerland | United Kingdom |
|---|---|---|---|---|
| Navigation | test-lab link | questionnaire defaults hidden | language toggle | weight-loss entry changed; "ask a prescriber" |
| Tasks | photo or ID on request | — | pending ID and photo tasks | pending ID, photo and proof of previous use (scenario F20) |
| Subscriptions, Care+ | Klarna on the cards | no Packstation in the subscription address; newsletter disclaimer | — | Care+ cards with weight progress and next renewal date; cancellation sheet with milestones |
| Units | kg | kg | kg | stones and pounds, or kg |
| Address form | country fixed to Germany | France | Switzerland | United Kingdom |
| Support | WhatsApp card, medical disclaimer, 40+ categories | own FAQ link and hours | own hours | own FAQ link and hours; no Care+ shipping FAQ |

## What this means for a design

1. Name the market in the frame name. Default is Germany.
2. A screen that differs gets one frame per differing market, not a note on the German frame.
3. Never design a UK or Swiss checkout with the ID step inside the funnel; draw the account
   task instead (scenarios F19 and F20 in [flows.md](flows.md)).
4. Never show a price breakdown in a Swiss design; in France only for a subsidised product.
5. UK copy says "prescriber", weights offer stones and pounds, the trust badge is Trustpilot.
6. Swiss screens need both languages and the header toggle.
7. Components that depend on the market take a `market` prop in Storybook (`MARKETS` in
   `packages/ui/src/market.ts`).

## Open

- Walk each market as a guest (mobile first) and capture the differing screens: FR, then UK,
  then CH. Screens after login need a test account per market.
- Which URL segment the UK funnel uses in practice, `/gb/` or `/uk/`.
- FR "Premium / Regular" tags on choose treatment: mentioned in the flow notes, not found in code.
