<!-- COPY of docs/design-handbook/15-pattern-library.md in gorelikroman/reboost-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Pattern library — how a Reboost screen is assembled

> **Purpose.** When a screen is generated from a PRD, this is what it must be assembled from.
> A pattern is a named block with a fixed anatomy: which slots exist, in what order, which type
> role each slot takes, and which kit component renders it. Patterns are composed; they are not
> redesigned per screen.
>
> Machine-readable mirror: `15-patterns.json` (`15-patterns.json` in the reboost-ds repository). Type roles and styles:
> [`13-typography-roles-and-patterns.md`](typography.md). Spacing, colour
> and layout laws: [`05-design-rules.md`](design-rules.md). Component catalogue:
> [`04-components.md`](components.md).

## How to use this

1. Read the PRD and decide which **surface** you are building: an account page, a funnel step,
   a questionnaire step, a popup, or a state screen.
2. Pick the **shell** pattern for that surface. Every screen has exactly one shell.
3. Fill the shell with **block** patterns. Do not invent a block when one below fits.
4. Inside a block, use the **atom** patterns for label and value pairs, sum rows and bullets.
5. Run the checklist in §5 before handing the screen over.

Every pattern names its type roles by style. Bind those styles, never a size.

## 1. Shells — one per screen

### S1. Account page
Breadcrumb, then title, then lead, then content stack.

| Slot | Style | Notes |
|---|---|---|
| Breadcrumb | `UI/Button` | Section root has none; one level deep is a breadcrumb; deeper uses "‹ Parent" |
| Title | `Heading/Title` | Exactly one per screen, left aligned |
| Lead | `Heading/Lead` | Grey, two or three lines at most, optional |
| Content | block patterns | Cards, sections, lists |

Components: `Navigation/PageHeader`. No primary button on a dashboard; actions live inside the
card that owns them.

### S2. Funnel step
Soft hero gradient header, then a centred title, then a lead, then content, then the CTA, then
the legal footer.

| Slot | Style |
|---|---|
| Title | `Heading/Title` |
| Lead | `Heading/Lead` |
| CTA | `UI/Button` inside `Core/Button` |
| Legal footer | `Body/Legal` |

### S3. Questionnaire step
| Slot | Style | Notes |
|---|---|---|
| Follow-up tag | component | `Questionnaire/QuestionTag`, the only amber on the screen |
| Question | `Heading/Heading` | 22, including questions that used to be H4 |
| Helper | `Body/Body` | |
| Answers | `UI/Option` | Never restyled, even when the words match values elsewhere |
| Sticky CTA | `UI/Button` | |

### S4. Popup, modal or drawer
| Slot | Style |
|---|---|
| Title | `Heading/Heading` 22, no exceptions in any file |
| Lead | `Body/Body` |
| Blocks inside | `Heading/Subheading S` |
| Caps kicker | `Heading/Overline` |

The page behind keeps its own Title. A popup never carries a second Title.

### S5. State screen inside a page
Empty, success and error states: `Heading/Heading` 22 centred, then `Body/Caption`.

### S6. Full-page error or 404
The one exception to S5: `Heading/Title` plus `Body/Body`, mobile and desktop alike.

## 2. Blocks

### B1. Order summary card
Kicker, product row, money rows, dashed divider, total.

| Slot | Style |
|---|---|
| "Order summary" | `Label/Kicker` |
| Product name | `Label/Product name` |
| Product meta | `Body/Caption`, never caps |
| Row price | `Label/Amount` |
| Sum row label | `Label/Label` grey |
| Sum row value | `Label/Label` dark |
| Total, both sides | `Label/Amount` |
| Price suffix | `Body/Caption` |

Component: `Commerce/OrderSummaryCard`, `Commerce/ProductSummaryRow`, `Commerce/KeyValue`.

### B2. Plan choice
| Slot | Style |
|---|---|
| Section heading | `Heading/Heading` |
| Plan card name | `Heading/Subheading` |
| Option row | `Heading/Subheading S` |
| Price | `Label/Amount` or `Display/Stat` for the hero price |
| "/month", "from" | `Body/Caption` |
| "Most popular" | `Heading/Overline S` |
| Benefit bullets | `Label/List item` |

### B3. Checkout block
Block heading at `Heading/Subheading S` 16, fields below, consent at the end.

| Slot | Style |
|---|---|
| "Delivery information", "Choose a payment method", "Delivery address" | `Heading/Subheading S` |
| Field label | `Label/Label` |
| Field value | `UI/Input` |
| Hint or floating label | `Body/Caption` |
| Consent next to a checkbox | `Body/Body`, never Legal |

### B4. Step list with descriptions
"1. Get reviewed by a doctor" at `Heading/Small heading`, description at `Body/Body`.
Component: `Questionnaire/SectionTimeline`, `Commerce/TimelineStep`.

### B5. Status checklist
Each row is `Label/List item` with an icon or checkmark. Used for "No new medical concerns",
"Side effects reviewed".

### B6. FAQ or accordion
Section title `Heading/Heading`, question row `Heading/Subheading S`, answer `Body/Body`.

### B7. Instruction block
Heading `Heading/Subheading`, paragraph `Body/Body` with `Body/Body SemiBold` runs for emphasis.

### B8. Hero stat card
Caps kicker `Heading/Overline S`, then the figure at `Display/Stat` on mobile or
`Display/Stat Large` as the single desktop statistic, then one sentence at `Body/Caption`.

### B9. Doctor or pharmacy card
Kicker "YOUR DOCTOR" at `Heading/Overline S`, name at `Label/Product name`, role line at
`Body/Body`.

### B10. Notification card
Title at `Label/Product name`, meta at `Body/Caption`.

### B11. Settings list rows
Name at `Label/Label`, or `Heading/Small heading` when a description follows; description at
`Body/Caption`. Component: `Navigation/ActionListItem`. Pencil means edit in place, chevron
means navigate.

### B12. Landing treatment card
Product name `Heading/Heading`, bullets `Label/List item`, price `Display/Stat Small`, "from"
`Body/Caption`.

### B13. Questionnaire cover
Hero line `Display/Stat Large` 44, subtitle `Heading/Lead`, stat tiles `Heading/Subheading`,
big counter `Display/Stat Large`.

### B14. Help-centre article
Title `Heading/Title`, steps `Heading/Small heading`, text `Body/Body`.

## 3. Atoms

### A1. Label and value, stacked
`Label/Value label` Roboto 13 grey on top, `Label/Label` Host Grotesk dark below, gap 0.
Component: `Commerce/KeyValue` with `layout=stacked`. This pairing is fixed; never two rows of
the same style, and never Roboto for the value.

### A2. Sum row
`Label/Label` grey left, `Label/Label` dark right. The total row uses `Label/Amount` on both
sides. Component: `Commerce/KeyValue` with `layout=row`.

### A3. Money with qualifiers
The figure takes `Label/Amount`; "from", "/month" and "Total for your first month" take
`Body/Caption`.

### A4. Benefit bullet
Icon plus `Label/List item`. Not `UI/Button`, which shares the font and size but has a
different line height.

### A5. Caps kicker
`Heading/Overline` at page or popup level, `Heading/Overline S` inside a card. Around 20
characters maximum. Author in normal case; the style uppercases.

### A6. Form field
`Label/Label` above, `UI/Input` inside, `Body/Caption` below. Floating label is `Body/Caption`.

### A7. Legal footer
`Body/Legal` 10, with the HIPAA and LegitScript marks. Only genuine legal text goes here.

## 4. Choosing between look-alikes

| If you are about to use | And the text is | Use instead |
|---|---|---|
| `Heading/Subheading` | inside a popup, an FAQ row or an option row | `Heading/Subheading S` |
| `Heading/Subheading S` | a section of the page | `Heading/Heading` |
| `Label/List item` | inside a button or a link | `UI/Button` |
| `Label/Label` | the caption under a product name | `Body/Caption` |
| `Body/Legal` | a consent sentence or a hint | `Body/Body` or `Body/Caption` |
| `Heading/Overline S` | a description or product meta | `Body/Caption`, no caps |
| `Heading/Title` | a popup title | `Heading/Heading` |
| `Display/Stat` | a price inside a summary | `Label/Amount` |

## 5. Checklist before handing a screen over

Count these, do not eyeball them.

- Exactly one `Heading/Title`; `Heading/H2` at most once and only under the Title.
- Every popup, modal and drawer title is `Heading/Heading`.
- No text layer without a style, except layers inside an illustration named as such.
- No removed style, no Poppins, Inter or Manrope.
- No Roboto above 14 outside `UI/Input`.
- Caps only on Overline, Overline S and badges, around 20 characters maximum.
- Text inside buttons, options and tabs keeps its `UI/*` style.
- Desktop frames, width 900 or more, have the Desktop variable mode set.
- The same string on sibling frames carries the same style.
- Every label and value pair follows A1 identically across cards.
