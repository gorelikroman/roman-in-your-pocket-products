<!-- COPY of docs/product/glossary.md in gorelikroman/doktorabc-web-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Glossary

| Term | Meaning |
|---|---|
| Funnel | The order path: start consultation → questionnaire → choose treatment → sign-up → shipping → payment → thank-you |
| Category | A health topic the customer orders for (`erectile_dysfunction`, `hair_loss`, `weight_loss_3`, `medical_cannabis` …); part of the URL |
| Rx | Prescription medicine: a doctor has to approve the order |
| OTC | Over-the-counter product, sold without a prescription; offered as an add-on on shipping (F07) |
| Questionnaire, classic | The medical form on one long page with sub-questions |
| Questionnaire, Variant B | The newer one-question-per-screen questionnaire (weight loss) |
| Start consultation | The screen where the customer picks a text or a video consultation |
| Text consultation | The doctor decides from the questionnaire; no call |
| Video consultation | A booked video call with a doctor (choose doctor → time slot), scenario F15 |
| Evaluation | The dead-end screen after a blocking answer: the treatment cannot be offered |
| Choose treatment | Catalogue step: product, dosage, pack size, one-time or subscription |
| Layout A / returning-customers layout | The standard choose-treatment layout for prescription medicine |
| Free dosage | Choose-treatment layout where the customer builds the order from many products (cannabis) |
| Nur Rezept / prescription only | The customer buys only the prescription and gets the medicine at a pharmacy of their choice (F06, F11); not offered in the UK |
| Packstation | DHL parcel locker as a delivery address (Germany only), F04 |
| Self pickup | The customer collects the medicine in a partner pharmacy, F05, F10 |
| Express | Same-day or next-day courier delivery in eligible postal codes, F03, F09 |
| Cannaleo | An external cannabis pharmacy marketplace; its customers arrive with a pharmacy pre-selected, F12 |
| Care+ | The weight-loss programme: medicine plus a subscription plan with coaching; orange branding, own cards in My Account |
| Plan | Care+ subscription tier and billing interval |
| Subscription | Repeating delivery of a treatment at a discount |
| Service fee | The fee for the doctor's consultation, part of the German price breakdown |
| Price breakdown | The list of medicine price, service fee, delivery and discounts under the total |
| ID verification | Identity check by a third-party widget; in the funnel for DE and FR when required, as an account task for CH and UK |
| Task / pending action | Something the customer still has to do after ordering: upload a photo, verify identity, choose a pharmacy |
| Repay | Paying again after a failed or refused payment, from an e-mail link or the account, F18 |
| Reorder | Ordering the same treatment again from My orders, F17 |
| Test lab | Home test kits sold in My Account, F16 |
| Health scan | A separate self-assessment feature with its own screens |
| My Account | The logged-in area: orders, subscriptions, Care+, chat, tasks, settings |
| Mirror | The Figma file with every production screen 1:1 (`acBPwzARlQjfBAWNSjEoM7`) |
| Screen code | Family + kind + number, e.g. `SH-V27` = shipping, view 27. Families: Q questionnaire, SC start consultation, CT choose treatment, REG sign-up, VER verification, SH shipping, PAY payment, TY thank-you, MA My Account, MKT markets, SYS / COM system |
| Scenario / flow | One of the twenty end-to-end walks, `FLOW-01` … `FLOW-20` (`F01` … `F20` in Figma) |
