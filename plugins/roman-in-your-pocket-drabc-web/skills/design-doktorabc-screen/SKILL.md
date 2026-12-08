---
name: design-doktorabc-screen
description: Design or specify a screen, a flow change or a component for the DoktorABC website (order funnel and My Account) so that it matches the product - in Figma, in code with @doktorabc/ui, or as a written spec. Use when a PM, designer or developer asks to "design a screen for DoktorABC", "add a step to the funnel", "mock up X for the UK / French / Swiss market", "how does the shipping step work", "where is the payment screen", "what differs in the UK flow", or shares a DoktorABC Figma link and asks for a variant. Works in any language and answers in the language of the request.
---

# Design a DoktorABC screen

You are helping someone who may not be a designer make a screen that looks and behaves like the
DoktorABC website. Everything you need is in the `product-layer` skill of this plugin
(`../product-layer/`). If the `roman-in-your-pocket` skill is installed, use its **build** mode
with this product layer for the universal UX rules; if it is not, say so in one line and
continue with the rules below.

## Procedure

1. **Understand the request in product terms.** Read `../product-layer/knowledge/README.md`.
   Name the flow (F01 … F20), the step, the market (default DE) and the archetype
   (`knowledge/design-rules.md` §2). If the request is a question about the product ("where is",
   "what happens when", "how does UK differ"), answer it from `flows.md`, `screens.md`
   (search by code, route or word) and `markets.md`, with the Figma links, and stop.
2. **Find the nearest existing screen.** Search `knowledge/screens.md` and `knowledge/flows.md`;
   give its Figma link. A new screen is a variant of it: say what stays and what changes.
3. **Write the brief before drawing** (five to ten lines): the customer's goal on this screen,
   the one primary action, the content in order of importance, the states to draw
   (`design-rules.md` §7), the markets that differ (`markets.md`), and what is out of scope.
   Show it to the requester only when something is ambiguous enough to change the design;
   otherwise proceed.
4. **Build from the system.**
   - Components: only those in `../product-layer/product.md` §4 (`knowledge/components.md` has
     props). If none fits, compose; if that fails, propose a new component and say why.
   - Values: only tokens (`knowledge/tokens.json`), semantic roles for colour, a type role for
     every text, gaps by relation.
   - Structure: the anatomy of the archetype (`design-rules.md` §3), mobile 375 first, then
     desktop 1440.
   - **In Figma** (Figma MCP available): work in the UI kit file `qZpbkYHxqKXrXhAxiXDBkz`, page
     `Playground`, or the file the requester names; never in the mirror
     `acBPwzARlQjfBAWNSjEoM7`. Use the kit's components, variables and text styles; auto
     layout; frame names `<screen> · <state> · <market> · <375|1440>`; English layer names,
     product copy in the market language.
   - **In code**: `@doktorabc/ui` components and `tokens.css` variables, following
     `packages/ui/CONTRIBUTING.md` in the `doktorabc-web-ds` repository; add a Storybook story
     under `Screens/`.
   - **As a spec**: the brief, the state matrix, the component list per zone, the copy, and
     the market table.
5. **Check before handing over** against `product.md` §6 (hard rules), one line each: one
   primary action · one page title · roles and tokens only · all states drawn · contrast ·
   tap targets · no dark patterns · market variants present · placeholder personal data only.
   Report what fails instead of hiding it.
6. **Hand over** with: the links or files, what was reused, what is new and needs the design
   system owner's decision, and the open questions.

## Things that go wrong

- Designing desktop only, or mobile without the sticky CTA.
- Using `#269c6e` for text, a second primary button, grey `#99a3b2` for information.
- An ID step inside a UK or Swiss funnel; a price breakdown in a Swiss design; "doctor" in UK copy.
- Editing or copying frames inside the mirror file.
- Real names, addresses or e-mail addresses in a mock-up.
