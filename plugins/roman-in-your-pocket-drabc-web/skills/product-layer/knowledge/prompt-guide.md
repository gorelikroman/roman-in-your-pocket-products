<!-- COPY of docs/design-handbook/12-pm-prompt-guide.md in gorelikroman/doktorabc-web-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Asking Claude for a DoktorABC design — guide for PMs

You do not need to know the design system. Claude does, once the two plugins are installed
(see the repository README). Say what the customer needs to do; Claude finds the place in the
product, the components and the rules.

## A request that works

Name four things:

1. **Where** — the step or the page: "on shipping", "in My orders", "after payment".
2. **Who and which market** — "returning customer, Germany", "UK weight-loss customer".
3. **What the customer must be able to do** — one sentence, no solution.
4. **What you want back** — Figma frames, a clickable Storybook screen, or a written spec.

> Design for DoktorABC: on the shipping step, a returning German customer should be able to
> switch from home delivery to pharmacy pickup without retyping the address. Figma, mobile and
> desktop, with the error states.

Claude answers with the nearest existing screen (with its Figma link), a short brief, the
states it will draw, and the market differences, then builds.

## Questions about the product

- "Where is the payment refused screen?" → the screen code and Figma link.
- "What happens after the customer taps 'Bestätigen & bezahlen'?" → the next steps of the flow
  with their branches.
- "How does the UK flow differ from Germany on checkout?" → the market table.
- "Which states does choose treatment have?" → the list from the screen registry.

## Useful phrases

| You want | Say |
|---|---|
| a variant for another market | "the same for the UK / France / Switzerland" |
| all states | "with loading, empty and error states" |
| a check before you show it to anyone | "review it against the DoktorABC rules" |
| acceptance criteria for developers | "write the UX spec with states and copy" |
| test cases for QA | "write UX test cases for this flow" |
| less | "only the brief, no design yet" |

## What Claude will refuse or flag

- Countdown timers, "only 2 left", pre-ticked paid options or consents: not in a medical product.
- A second primary button, grey text that cannot be read, green text that fails contrast.
- An ID check inside the UK or Swiss funnel, a price breakdown in Switzerland, "doctor" in UK copy.
- Real customer data in a mock-up.

If you disagree with a rule, say so: Claude records it as a proposal for the design system
owner instead of silently breaking it.

## What you get

- **Figma**: frames in the UI kit file's `Playground` page, named
  `<screen> · <state> · <market> · <375|1440>`, built from kit components.
- **Storybook**: a story under `Screens/` you can click through on a phone-sized viewport.
- **Spec**: goal, primary action, content order, state matrix, copy, market table.
- Always: what was reused, what is new and needs the owner's decision, open questions.
