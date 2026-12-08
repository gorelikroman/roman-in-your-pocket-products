<!-- COPY of docs/design-handbook/01-figma-map.md in gorelikroman/doktorabc-web-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Two Figma files

> Checked against the live files on **2026-12-08** (pages, sections, components, variables,
> styles). Every page and section with its node id: [01b-figma-registry.md](figma-registry.md),
> generated from Figma. Every screen and state: [../product/screens.md](screens.md).
> Every kit component: [COMPONENT-MAP.md](component-map.md). Storybook:
> [21-storybook-map.md](storybook-map.md).
>
> Only these two files are known to this repository. A Figma project folder cannot be listed
> by the tools used here, so a file nobody named is not in this map.

| File | Name in Figma | Key | Role |
|---|---|---|---|
| Mirror of production | `Funnel from Production` | `acBPwzARlQjfBAWNSjEoM7` | every production screen 1:1, by topic page and scenario. Read only. Structure: below. |
| UI kit | `UI kit funnel` | `qZpbkYHxqKXrXhAxiXDBkz` | the design system: variables, styles, components, example screens. New work starts here. |

## UI kit file (built 2026-12-01 by script from `packages/ui/tokens/figma-variables.json`)

| Page | Node | What is on it |
|---|---|---|
| `00 · Start here` | `0:1` | the frame `Start here` `8:2`: what the file is, ten rules, where the rest lives |
| `01 · Foundations` | `3:2` | three boards: `Colour` `8:32` (Semantic variables), `Typography` `8:249` (text styles), `Spacing, radius, shadow` `8:357` |
| `02 · Components` | `3:3` | seven shelves, one frame each: `Icons` `4:7` (37 components), `Actions` `4:121` (Button, 72 variants), `Forms` `5:3` (10), `Feedback` `5:214` (14), `Layout` `6:26` (8), `Commerce` `6:137` (19), `Account` `7:50` (11). 63 sets and single components besides the icons; the full list with node ids is [COMPONENT-MAP.md](component-map.md) |
| `03 · Screens` | `3:4` | example screens built only from kit components: Choose treatment `9:66`, Shipping DE `9:133` and UK `9:238`, Thank you `9:320`, My orders `9:358`, Order details `9:417` at 375; Shipping at 1440 `9:488` |
| `Playground` | `3:5` | empty; new work starts here |

Variables: `Primitives` (53 colours, hidden from pickers), `Semantic` (47 colour roles, aliases),
`Size` (32: space, radius, size). Text styles: 15 roles. Effect styles: `shadow/xs … sticky`.
Paint styles: `gradient/primary`, `primary-hover`, `careplus`, `careplus-text`.

Every visual component of `packages/ui` has a component in the kit (65 of 68 code components;
`FormField` and `PageShell` are helpers without a picture, `Icon` is 37 kit components). Fills,
gaps, radii and text are bound to variables and styles: a script found no unbound fill. Kit
components are linked to their source files through Code Connect; see
[COMPONENT-MAP.md](component-map.md) for the state of each. The variants of a kit component
are not yet mapped one to one to the props of the code component, and kit and Storybook were not
compared pixel by pixel.

# Mirror file

## Structure (since 2026-11-28, second rebuild)

Rebuilt on 2026-11-28 after user feedback: one page per topic, built like a design ticket, and **no copies**. The earlier layout of the same day (flow pages `F01`–`F20` made of clones + a 27-page state catalogue) is gone.

Rules:
- Every screen exists once. Inside a page everything sits in real Figma sections: state sections first (screen, parts, states), then one `Scenario · Fxx · …` section per flow from `06-flows.md` (title, row `Mobile 375`, row `Desktop 1440`, one column per step).
- A screen used by one scenario only lives inside that scenario section (the original frame, id unchanged).
- A screen used by several flow steps is a **component** on its topic page; scenarios hold **instances**. 72 frames were converted; old → new ids are in `inventory/figma-component-ids.json` (matrix and `06-flows.json` already use the new ids; older `figma-map-*.md` files still show the old ones).
- Red dashed cards `FLOW-xx · NN · NOT CAPTURED · …` mark steps without a frame (pharmacy map, Jumio).
- New captures: put the frame into the scenario section it belongs to, or into the matching state section. If a second scenario needs it, turn it into a component and place an instance. Never clone a frame. No per-batch pages.

| Page | Id | State sections | Scenarios |
|---|---|---|---|
| `00 · Roadmap` | `376:2` | branching mind map `423:2`: journey stage → page → scenarios and state sections, every label is a link (the old text index `376:112` now sits on `zz · superseded frames`) | |
| `——— FUNNEL ———` | `376:110` | divider | |
| `01 · Main flow · Rx delivery (ED)` | `397:3` | | F01, F02 |
| `02 · Questionnaire` | `376:4` | Classic, Variant B | |
| `03 · Start consultation & video doctor` | `376:5` | Start consultation, Choose doctor | F15 |
| `04 · Choose treatment · Rx` | `376:6` | Screens, Blocks, Modals, Cards, Express & ZIP check, Forms | |
| `05 · Choose treatment · Cannabis` | `376:7` | Screens, Modals, Pharmacy & pickup, Blocks, Cards | F08, F09, F10, F11, F12 |
| `06 · Care+ · Weight loss` | `376:8` | Cards | F13, F14, F20 |
| `07 · Sign-up, auth & contact` | `376:9` | Sign-up, Evaluation, Verification, Register, Reset password, Contact | |
| `08 · Delivery options` | `376:10` | Screens, Blocks, Forms, Modals & errors, Cannabis upsell, Reschedule | F03, F04, F06, F07 |
| `09 · Self pickup & pharmacy` | `376:11` | Pickup & pharmacy, Packstation | F05 |
| `10 · Payment` | `376:13` | Screens, Modals | |
| `11 · Thank-you & post-order tasks` | `376:14` | Thank-you | F19 |
| `12 · Reorder & repay` | `376:15` | Repay | F17, F18 |
| `13 · Health scan` | `376:16` | Health scan | |
| `——— MY ACCOUNT ———` | `376:17` | divider | |
| `14 · My Account` | `376:18` | Shell, Orders, Order tasks, Subscriptions & Care+, Chat, Settings, Test lab, Care profile, E-mail link pages (25 sections) | F16 |
| `——— MARKETS & SYSTEM ———` | `376:27` | divider | |
| `15 · Markets FR / CH / UK` | `376:28` | Markets | |
| `16 · System screens` | `376:29` | Shared loader / 404 / 500, Common, Cookie banner & headers | |
| `R1 · Typography review · before / after` | `443:2` | six `TY-R1 · … · before \| after` pairs: Shipping, Thank-you, Choose treatment, My orders, Order details, Contact. Evidence for the type decisions, not production | |
| `R2 · Radius, borders, green text · before / after` | `454:2` | three `SYS-R2 · … · before \| after` pairs: Shipping, My Account personal data, My orders. Evidence for the system decisions, not production | |
| `——— SERVICE ———` | `376:30` | divider | |
| `Assets · icons` | `13:4` | icon vectors | |
| `zz · capture tool (do not edit)` | `13:2` | builder `13:3`, scripts `397:2` (flow page → scenario section), `398:32049` (tidy sections) | |
| `zz · superseded frames` | `80:2` | old / wrong frames | |

Counts after the rebuild: 20 scenario sections, 269 frames living inside scenarios, 197 instances of 72 components, 0 red cards (the pharmacy map and the two Jumio steps are raster screenshots since 2026-11-28, see `figma-map-flows4.md`), 0 copies.
Layout (tidied 2026-11-28 with the stored script, text node `402:2` on `zz · capture tool`; args `PAGE, START, LIMIT, WRAP`, safe to re-run after adding frames):
- State sections: frames grouped by ID code; each mobile frame is followed by its desktop twin (100 px apart, 400 px between pairs, rows wrap at ~11 500 px). Twins are matched by ID code and name similarity; frames without a twin stand alone.
- Scenario sections: step labels are 64 px Semi Bold, bottom-aligned 80 px above the frame; column pitch 880 px in the mobile row, 1800 px in the desktop row.

Known rough edges: twins with different ID codes and different wording stay unpaired (e.g. `PAY-V05` / `SH-F14`, `SH-M29` / `SH-M30`).

## Maps for newcomers (since 2026-11-29)

Owner feedback on 2026-11-29: the roadmap must be a branching mind map, and the pages need maps with arrows and conditions ("tapped here, this happens"), so a new colleague can find the way.

- **Roadmap** (`423:2`, page `00 · Roadmap`): left-to-right tree. Root → journey stage (Start here, 1 Consultation, 2 Choose treatment, 3 Account, 4 Checkout, 5 After the order, My Account, Markets & system, Service) → page card → scenario pills and one grey card with the state sections. Built by script from the live page and section names; rebuild it after adding a page, a section or a scenario.
- **Scenario flow maps** (approved by the owner and rolled out on 2026-11-29): every `Scenario · Fxx` section holds two overlay groups, `Flow map · arrows & conditions (Fxx · Mobile 375)` and `… (Fxx · Desktop 1440)`. They sit on top of the real screens; the screens themselves are untouched:
  - blue card in the gutter right of a screen = what the customer does; blue arrow = the next screen; blue ring = the tapped element (found by its exact label text; a step without a match gets a plain arrow);
  - dashed cards under the blue card = other outcomes of the same step: orange = another variant of the screen, violet = the customer leaves for another scenario or page, red = error or dead end; the underlined name links to the real frame, section or page;
  - yellow diamond + dashed lane above the step labels + yellow card = a conditional step and the path that skips it;
  - a legend card sits right of the scenario title (mobile group).
- **Builder**: stored script, text node `429:2` "script · flow map builder (SEC, STEPS, ROWS)" on `zz · capture tool`. Run it as `B = await new AsyncFunction('return ' + node.characters)(); await B(sectionId, steps, ['m','d'])`. It removes the old group of the same name first, so it is safe to re-run. It resolves `target.code` to the first frame whose name starts with that code (mobile frame for the mobile row), `target.flow` to the scenario section, `target.page` to the page.
- **Labels**: `docs/capture/tooling/flow-map-data.json`, 20 flows, 236 steps, written from `06-flows.json` (`action`, `branch`) with code references removed. Edit a label there, then re-run the builder for that section.
- Known gaps after the roll-out: 13 branch codes have no frame in the file, so their cards carry no link (Q-S08, PAY-M02, SH-S20, SH-V09, SH-M22, CT-B47, QB-S02, QB-S12, CT-S63, CD-S05, STATUS-17, RPY-M01, TY-V05); about 15 steps have no ring because the label in the capture differs from the one in the flow spec (mostly 'Weiter' on choose treatment). Only F01, F02 and F06 were checked by eye. State-section pages have no maps yet (which element opens which modal).
- The tidy script (`402:2`) does not know about the overlay group: after re-running it on a page, rebuild the flow map.
