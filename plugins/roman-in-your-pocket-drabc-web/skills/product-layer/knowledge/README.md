<!-- COPY of docs/product/README.md in gorelikroman/doktorabc-web-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# DoktorABC website — product knowledge base

What the product is, how a customer moves through it, where every screen lives, and how the
markets differ. Written for a PM, a designer or an agent who has never seen the product.

| Question | Page |
|---|---|
| What happens step by step in a scenario? | [flows.md](flows.md) — 20 scenarios, 236 steps, each step linked to its screen |
| Where is screen X, and which states does it have? | [screens.md](screens.md) — every screen and state with its Figma link ([data/screens.json](screens.json) for scripts) |
| How does the UK flow differ from Germany or France? | [markets.md](markets.md) |
| What does this word mean? | [glossary.md](glossary.md) |
| How do I design a new screen for it? | [../design-handbook/05-design-rules.md](design-rules.md) |

## The product in one paragraph

DoktorABC is an online doctor service with pharmacy delivery. A customer picks a health topic
(erectile dysfunction, hair loss, weight loss, medical cannabis and about forty more), answers a
medical questionnaire, chooses a treatment, registers, chooses delivery, and pays. A doctor
reviews the answers and issues a prescription; a partner pharmacy ships the medicine, or the
customer collects it. Afterwards the customer follows the order, talks to the doctor, uploads
documents and reorders in **My Account**. About 90 % of customers use a phone.

Two parts, one design system:

- **Funnel** — the order path from the questionnaire to the thank-you page. The customer is a
  guest until registration.
- **My Account** — orders, subscriptions, Care+ (the weight-loss programme), chat with the
  doctor, tasks (photo, ID), settings, test-lab kits.

Markets: Germany (base), France, Switzerland (German and French), United Kingdom.

## The journey

```
1 Consultation      2 Choose treatment    3 Account     4 Checkout              5 After the order
start consultation → questionnaire  →  choose treatment → sign up / log in → shipping → payment → thank you → My Account
(text or video)      (classic or       (Rx, cannabis,     (+ ID check        (delivery,            (+ tasks)
                      Variant B)        Care+ plan)        when required)     pharmacy pickup,
                                                                              prescription only)
```

| Stage | Step | Route (DE) | Figma page (mirror file) |
|---|---|---|---|
| 1 | Start consultation, video doctor | `/start-consultation/de/de/<category>`, `/choose-doctor/de/de` | [03 · Start consultation & video doctor](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-5) |
| 1 | Questionnaire | `/questionnaire/de/de/<category>` | [02 · Questionnaire](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-4) |
| 2 | Choose treatment, prescription medicine | `/select_treatment/de/de/<category>` | [04 · Choose treatment · Rx](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-6) |
| 2 | Choose treatment, cannabis | same route, category `medical_cannabis` | [05 · Choose treatment · Cannabis](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-7) |
| 2 | Care+ weight loss: treatment and plan | same route, weight-loss categories | [06 · Care+ · Weight loss](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-8) |
| 3 | Sign-up, login, evaluation, ID verification, contact | `/sign_up/de/de`, `/customer-verification/de/de` | [07 · Sign-up, auth & contact](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-9) |
| 4 | Delivery options | `/shipping/de/de` | [08 · Delivery options](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-10) |
| 4 | Self pickup, pharmacy, Packstation | `/shipping/de/de` | [09 · Self pickup & pharmacy](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-11) |
| 4 | Payment | `/payment/de/de/<hash>` | [10 · Payment](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-13) |
| 5 | Thank-you and tasks after the order | `/thank-you/de/de/<hash>` | [11 · Thank-you & post-order tasks](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-14) |
| 5 | Reorder, repay | `/repay/de/de/<token>` | [12 · Reorder & repay](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-15) |
| — | Health scan | | [13 · Health scan](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-16) |
| — | My Account (25 sections) | `/de/account/…` | [14 · My Account](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-18) |
| — | Markets FR, CH, UK | `/…/fr/fr/…`, `/…/ch/de/…`, `/…/gb/en/…` | [15 · Markets FR / CH / UK](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-28) |
| — | Loader, 404, 500, cookie banner, headers | | [16 · System screens](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-29) |

Start in Figma from [00 · Roadmap](https://www.figma.com/design/acBPwzARlQjfBAWNSjEoM7/?node-id=376-2):
a mind map of the whole file, every label is a link.

URL pattern: `/<step>/<country>/<language>/<category>`. Country `de`, `fr`, `ch`, `gb`; language
`de`, `fr`, `en`.

## The twenty scenarios

| Group | Scenarios |
|---|---|
| Prescription medicine, delivery | F01 new guest · F02 returning customer · F03 express · F04 Packstation · F07 with OTC add-ons |
| Prescription medicine, other ways to get it | F05 pickup in a pharmacy · F06 prescription only ("Nur Rezept") |
| Medical cannabis | F08 delivery · F09 express · F10 pharmacy pickup · F11 prescription only · F12 Cannaleo |
| Weight loss, Care+ | F13 order · F14 plan in the account · F20 UK order and verification tasks |
| Video consultation | F15 |
| Account | F16 test-lab kit · F17 reorder · F18 repay after a failed payment · F19 photo and ID tasks |

## Two Figma files

| File | Key | What it is | Rule |
|---|---|---|---|
| Mirror of production | `acBPwzARlQjfBAWNSjEoM7` | every production screen 1:1, organised by topic page and scenario | read only: frames are never edited |
| UI kit (`UI-kit-funnel`) | `qZpbkYHxqKXrXhAxiXDBkz` | variables, text styles, components, example screens | new work starts here |

## How far to trust this

- Flows and screens come from the production code and from captures of the live site and a
  local mock (November 2026). Seven of 236 steps have no frame (listed in
  ../design-handbook/06-flows.md (`../design-handbook/06-flows.md` in the doktorabc-web-ds repository), Summary).
- Third-party widgets (payment provider, ID check, pharmacy map) are grey stubs or screenshots.
- Market differences are read from code; only the entry screens of FR, CH and UK were captured.
  See the status line in [markets.md](markets.md).
- Account screens show placeholder data (Max Mustermann), never a real customer.
