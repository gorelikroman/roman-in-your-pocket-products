<!-- COPY of docs/design-handbook/04-component-list.md in gorelikroman/doktorabc-web-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Component list

This is the list of components in `packages/ui`.

Storybook (`apps/storybook`) shows each one live, with a story per variant and state; whole screens built from them are under `Screens/`.

## Actions

| Component | What it is for | Main props (name: values) | States | Story path | Market-dependent |
|---|---|---|---|---|---|
| `Button` | Every action. One primary per screen; secondary, neutral, text, Care+ and danger for the rest. | `variant`: primary / secondary / neutral / text / careplus / danger; `size`: lg / md / sm; `fullWidth`: boolean; `loading`: boolean; `iconLeft`: node; `iconRight`: node | default, hover, focus, active, disabled, loading | `Components/Actions/Button` | no |

## Forms

| Component | What it is for | Main props (name: values) | States | Story path | Market-dependent |
|---|---|---|---|---|---|
| `Checkbox` | A yes/no choice or consent. Never pre-ticked for consent. | `label`: node; `description`: node; `error`: node; `indeterminate`: boolean; `stretch`: boolean | unchecked, checked, indeterminate, error, disabled, focus | `Components/Forms/Checkbox` | no |
| `DateField` | Birth date as three inputs (day, month, year) under one label. | `label`: string; `value`: { day, month, year } strings; `onChange`: fn; `hint`: node; `error`: node; `disabled`: boolean; `required`: boolean | empty, filled, hint, error, disabled, focus | `Components/Forms/DateField` | no |
| `FormField` | Label, hint and error wrapper for a custom control; also exports `useFieldId`, `FieldHint`, `FieldError`. | `label`: node; `htmlFor`: string; `hint`: node; `error`: node; `optional`: boolean | hint, error, optional | `Components/Forms/FormField` | no |
| `OptionCard` | Answer rows of a questionnaire: `OptionGroup` (fieldset) holding `OptionCard` rows, single or multiple choice. | `OptionGroup.legend`: node; `OptionGroup.mode`: single / multiple; `OptionGroup.value`: string / string[]; `OptionGroup.onChange`: fn; `OptionGroup.hint`: node; `OptionGroup.error`: node; `OptionGroup.disabled`: boolean; `OptionCard.value`: string; `OptionCard.label`: node; `OptionCard.description`: node; `OptionCard.trailing`: node | unselected, selected, error, disabled, focus | `Components/Forms/OptionCard` | no |
| `OtpField` | One-time code in separate boxes (confirmation by SMS or e-mail). | `label`: string; `length`: number; `value`: string; `onChange`: fn; `onComplete`: fn; `hint`: node; `error`: node; `disabled`: boolean | empty, partly filled, error, disabled, focus | `Components/Forms/OtpField` | no |
| `QuantityControl` | Minus and plus around a number, e.g. packs in the cart. | `value`: number; `min`: number; `max`: number; `label`: string; `onChange`: fn; `disabled`: boolean | default, at minimum, at maximum, disabled | `Components/Forms/QuantityControl` | no |
| `Radio` | Short list of exclusive answers (Ja / Nein): `RadioGroup` holding `Radio`. | `RadioGroup.legend`: node; `RadioGroup.name`: string; `RadioGroup.value`: string; `RadioGroup.onChange`: fn; `RadioGroup.orientation`: vertical / horizontal; `RadioGroup.hint`: node; `RadioGroup.error`: node; `RadioGroup.disabled`: boolean; `Radio.value`: string; `Radio.label`: node; `Radio.description`: node | unselected, selected, error, disabled, focus | `Components/Forms/Radio` | no |
| `SearchField` | Search input with magnifier and clear button. | `label`: string; `value`: string; `onChange`: fn; `onSearch`: fn; `clearLabel`: string | empty, with text, disabled, focus | `Components/Forms/SearchField` | no |
| `SegmentedToggle` | Switch between two or three views or kinds (text or video consultation). | `options`: SegmentedToggleOption[]; `value`: string; `onChange`: fn; `label`: string | selected, disabled option, focus | `Components/Forms/SegmentedToggle` | no |
| `Select` | Native drop-down with a floating label. | `label`: string; `options`: SelectOption[]; `placeholderOption`: boolean; `hint`: node; `error`: node | empty, chosen, hint, error, disabled, focus | `Components/Forms/Select` | no |
| `Switch` | On/off setting that applies at once (newsletter, notifications). | `label`: node; `description`: node; `onChange`: fn; `switchFirst`: boolean | off, on, disabled, focus | `Components/Forms/Switch` | no |
| `TextArea` | Multi-line text with floating label and optional character count. | `label`: string; `hint`: node; `error`: node; `showCount`: boolean | empty, filled, hint, error, disabled, read-only, focus | `Components/Forms/TextArea` | no |
| `TextField` | Single-line input, 56 px, floating label; password reveal built in. | `label`: string; `hint`: node; `error`: node; `leading`: node; `trailing`: node; `passwordToggle`: boolean | empty, filled, hint, error, disabled, read-only, focus | `Components/Forms/TextField` | no |

## Feedback

| Component | What it is for | Main props (name: values) | States | Story path | Market-dependent |
|---|---|---|---|---|---|
| `Accordion` | FAQ rows that open and close. | `items`: AccordionItem[]; `type`: single / multiple; `openIds`: string[]; `defaultOpenIds`: string[]; `onChange`: fn; `headingLevel`: 2 / 3 / 4 | closed, open, focus | `Components/Feedback/Accordion` | no |
| `Alert` | A flow-level message with an optional next step. | `variant`: info / success / warning / error; `title`: node; `children`: node; `action`: node; `onClose`: fn | info, success, warning, error, closable | `Components/Feedback/Alert` | no |
| `Badge` | Short status label; always a word, never colour alone. | `variant`: neutral / success / warning / error / info / careplus; `size`: sm / md; `icon`: node; `children`: node | neutral, success, warning, error, info, Care+ | `Components/Feedback/Badge` | no |
| `BottomSheet` | Overlay from the bottom on phones, centred like a Modal from 768 px. | `open`: boolean; `onClose`: fn; `title`: node; `footer`: node; `closeOnScrim`: boolean | closed, open, drag to close | `Components/Feedback/BottomSheet` | no |
| `EmptyState` | A list or page with nothing in it, and the next step. | `icon`: icon name; `title`: string; `children`: node; `action`: node; `headingLevel`: 2 / 3 | default, with action | `Components/Feedback/EmptyState` | no |
| `ErrorState` | A page that failed to load, with a retry. | `title`: string; `children`: node; `onRetry`: fn; `secondaryAction`: node; `reference`: string | default, with secondary action, with reference | `Components/Feedback/ErrorState` | no |
| `Link` | Text link, inline in a sentence or standalone on its own line. | `variant`: inline / standalone; `muted`: boolean; `external`: boolean | default, hover, focus, external, muted | `Components/Feedback/Link` | no |
| `Modal` | Centred dialog for a decision or short task. | `open`: boolean; `onClose`: fn; `title`: node; `footer`: node; `size`: md / lg; `closeOnScrim`: boolean | closed, open, scrolling body | `Components/Feedback/Modal` | no |
| `Notice` | A quiet inline note with an icon, lighter than an Alert. | `variant`: neutral / info / success / warning / error; `icon`: icon name; `children`: node | neutral, info, success, warning, error | `Components/Feedback/Notice` | no |
| `PageLoader` | Full-page wait of more than about a second. | `open`: boolean; `text`: string; `backdrop`: solid / dim; `logo`: node | solid, dim, with text | `Components/Feedback/PageLoader` | no |
| `Pagination` | Page numbers for long lists. | `page`: number; `pageCount`: number; `onChange`: fn; `siblings`: number; `label`: string | first, middle, last page | `Components/Feedback/Pagination` | no |
| `Skeleton` | Grey placeholder while a list or card loads. | `variant`: text / block / circle; `width`: number / string; `height`: number / string | text, block, circle | `Components/Feedback/Skeleton` | no |
| `Spinner` | Small loading indicator announced as a status. | `size`: sm / md / lg; `label`: string; `onDark`: boolean | small, medium, large, on dark | `Components/Feedback/Spinner` | no |
| `Tabs` | Switch between panels of one page. | `items`: TabItem[]; `value`: string; `onChange`: fn; `label`: string | selected, disabled tab, with badge, focus | `Components/Feedback/Tabs` | no |
| `Tag` | Small chip, static or removable. | `children`: node; `onRemove`: fn; `removeLabel`: string | static, removable | `Components/Feedback/Tag` | no |
| `Toast` | Short transient message at the top of the viewport; `ToastViewport` places it. | `children`: node; `variant`: neutral / success / error; `actionLabel`: string; `onAction`: fn; `onClose`: fn | neutral, success, error, with action | `Components/Feedback/Toast` | no |
| `Tooltip` | One-sentence help on hover or focus; never the only place for a fact. | `content`: string; `placement`: top / bottom | top, bottom | `Components/Feedback/Tooltip` | no |

## Layout

| Component | What it is for | Main props (name: values) | States | Story path | Market-dependent |
|---|---|---|---|---|---|
| `Card` | White surface on the grey page; interactive when the whole card is a link or button. | `variant`: plain / outlined / selected / interactive; `selected`: boolean; `href`: string; `onClick`: fn; `as`: div / section / article / li; `flush`: boolean | plain, outlined, selected, interactive (hover, focus) | `Components/Layout/Card` | no |
| `Divider` | Thin line, optionally with a word ("oder"). | `orientation`: horizontal / vertical; `children`: node | horizontal, with label, vertical | `Components/Layout/Divider` | no |
| `Header` | Funnel header: logo, back, step progress, menu, cart and account. | `logo`: node; `onBack`: fn; `step`: { current: number; total: number }; `stepText`: string; `actions`: HeaderAction[] | default, with back, with step, cart badge (0, 1 to 9, 9+) | `Components/Layout/Header` | no |
| `Icon` | Inline SVG icon set (no icon package). | `name`: icon name; `size`: sm / md / lg; `title`: string | sizes sm, md, lg | `Components/Layout/Icon` | no |
| `PageShell` | Page frame: grey background, one centred column, room for the sticky bar. | `header`: node; `width`: narrow / medium / wide; `stickyCta`: node; `children`: node | narrow, medium, wide; with sticky CTA | `Components/Layout/PageShell` | no |
| `ProgressSteps` | Position in a multi-step flow, numbered or compact. | `steps`: ProgressStep[]; `current`: number; `variant`: steps / compact; `label`: string | done, current, upcoming; steps, compact | `Components/Layout/ProgressSteps` | no |
| `StickyCta` | Bottom bar on phones holding the one primary button; a normal row from 768 px. | `children`: node; `note`: node; `fixed`: boolean | default, with note, disabled, loading | `Components/Layout/StickyCta` | no |

## Commerce

| Component | What it is for | Main props (name: values) | States | Story path | Market-dependent |
|---|---|---|---|---|---|
| `AddressSummary` | A saved address with an edit control. | `title`: string; `name`: string; `lines`: string[]; `editLabel`: string; `onEdit`: fn; `editHref`: string | default, without title, edit as link | `Components/Commerce/AddressSummary` | no |
| `CartSummary` | Order lines and totals. Breakdown by market: DE always, FR only when subsidised, CH and UK one sum. | `lines`: CartLine[]; `subtotal`: number; `delivery`: number; `serviceFee`: number; `discount`: number; `total`: number; `market`: DE / FR / CH / UK; `subsidised`: boolean; `language`: de / fr / en; `labels`: object | with breakdown, single sum, discount, free delivery | `Components/Commerce/CartSummary` | yes |
| `ConsultationTypeCard` | Radio card to choose text or video consultation. | `title`: string; `description`: node; `amount`: number; `points`: string[]; `badge`: node; `icon`: node; `market`: DE / FR / CH / UK | unselected, selected, disabled, focus | `Components/Commerce/ConsultationTypeCard` | yes |
| `CouponField` | Collapsed link that opens a code input. | `appliedCode`: string; `error`: string; `loading`: boolean; `defaultOpen`: boolean; `onApply`: fn; `onRemove`: fn; `labels`: object | collapsed, open, loading, error, applied | `Components/Commerce/CouponField` | no |
| `DeliveryOptionCard` | Radio card for one delivery method; can expand with a form or picker. | `title`: string; `deliveryTime`: string; `amount`: number; `carrierLogo`: node; `badge`: node; `disabledReason`: string; `market`: DE / FR / CH / UK; `children`: node | unselected, selected (expanded), disabled with reason, focus | `Components/Commerce/DeliveryOptionCard` | yes |
| `DoctorCard` | Radio card for choosing a doctor for a video consultation. | `doctorName`: string; `speciality`: string; `nextSlot`: string; `nextSlotLabel`: string; `avatar`: node | unselected, selected, without slot, disabled | `Components/Commerce/DoctorCard` | no |
| `DosageSelector` | Chips to pick the strength (25 mg, 50 mg, 100 mg). | `legend`: string; `options`: DosageOption[]; `value`: string; `onChange`: fn; `disabled`: boolean | nothing selected, selected, disabled option, disabled | `Components/Commerce/DosageSelector` | no |
| `PackSelector` | Pack sizes with price and price per unit. | `legend`: string; `options`: PackOption[]; `value`: string; `onChange`: fn; `unitLabel`: string; `market`: DE / FR / CH / UK | nothing selected, selected, disabled option | `Components/Commerce/PackSelector` | yes |
| `PaymentMethodsBanner` | Accepted payment marks; the list depends on the market. | `market`: DE / FR / CH / UK; `methods`: PaymentMethodId[]; `language`: de / fr / en; `hideTitle`: boolean | per market (DE, FR, CH, UK) | `Components/Commerce/PaymentMethodsBanner` | yes |
| `PharmacyCard` | A pharmacy for pick-up with its stock level. | `name`: string; `address`: node; `distance`: string; `stock`: in-stock / low / out-of-stock; `stockLabel`: string; `selected`: boolean; `onSelect`: fn | in stock, low stock, out of stock, selected | `Components/Commerce/PharmacyCard` | no |
| `PlanCard` | Radio card: one-time purchase or subscription. | `title`: string; `description`: node; `amount`: number; `oldAmount`: number; `unitNote`: node; `badge`: node; `bullets`: string[]; `market`: DE / FR / CH / UK | unselected, selected, disabled, focus | `Components/Commerce/PlanCard` | yes |
| `PriceTag` | A price in the market format, with old price and per-unit note. | `amount`: number; `oldAmount`: number; `unitNote`: node; `prefix`: node; `market`: DE / FR / CH / UK; `size`: md / lg | default, large, old price, "from" prefix | `Components/Commerce/PriceTag` | yes |
| `ProductCard` | Product tile with image and a select button. | `name`: string; `description`: node; `amount`: number; `oldAmount`: number; `image`: node; `selected`: boolean; `onSelect`: fn; `market`: DE / FR / CH / UK | default, selected | `Components/Commerce/ProductCard` | yes |
| `ProductRow` | Radio row of the product list on the choose-treatment page. | `title`: string; `note`: node; `amount`: number; `oldAmount`: number; `tag`: node; `tagTone`: neutral / premium; `outOfStock`: boolean; `market`: DE / FR / CH / UK | unselected, selected, out of stock, disabled, focus | `Components/Commerce/ProductRow` | yes |
| `StepsList` | "What happens next": numbered steps with a title and text. | `steps`: StepItem[]; `label`: string | default, titles only | `Components/Commerce/StepsList` | no |
| `TimeSlotPicker` | Day tabs and time buttons for a video appointment. | `days`: TimeSlotDay[]; `value`: string; `onChange`: fn; `activeDay`: string; `emptyText`: string | default, slot selected, unavailable slot, empty day | `Components/Commerce/TimeSlotPicker` | no |
| `TrustBadge` | Review badge: Trusted Shops (DE, FR), Trustpilot (UK), none (CH). | `market`: DE / FR / CH / UK; `rating`: number; `reviews`: number; `ratingLabel`: string; `ofLabel`: string | per market | `Components/Commerce/TrustBadge` | yes |
| `TrustBar` | Row of short reassurance points with icons. | `items`: TrustBarItem[]; `label`: string | default, three items | `Components/Commerce/TrustBar` | no |
| `UpsellBanner` | Promo block with one call to action; green, or orange for Care+. | `variant`: green / careplus; `title`: string; `text`: node; `ctaLabel`: string; `onCta`: fn; `icon`: node | green, Care+ | `Components/Commerce/UpsellBanner` | no |
| `CardRadioGroup` | Helper, not counted in the 68: the fieldset that groups radio cards (`ProductRow`, `PlanCard`, `DeliveryOptionCard`, `DoctorCard`, `ConsultationTypeCard`, `PackSelector`). | `legend`: string; `hideLegend`: boolean | legend visible, legend hidden | `Components/Commerce/ProductRow` | no |

## Account

| Component | What it is for | Main props (name: values) | States | Story path | Market-dependent |
|---|---|---|---|---|---|
| `AccountNav` | My Account menu: accordion on phones, sidebar from 1024 px. | `user`: AccountNavUser; `items`: AccountNavItem[]; `activeId`: string; `onNavigate`: fn; `variant`: responsive / mobile / sidebar; `defaultOpen`: boolean | closed, open, active item, sidebar | `Components/Account/AccountNav` | no |
| `AccountSectionHeader` | Page title block of a My Account page, with an optional action. | `title`: string; `description`: node; `action`: node; `headingLevel`: 1 / 2 / 3 | title only, with description, with action | `Components/Account/AccountSectionHeader` | no |
| `CarePlusPlanCard` | The weight-loss (Care+) plan in My Account; UK adds a weight-progress slot. | `planName`: string; `product`: string; `amount`: number; `market`: DE / FR / CH / UK; `renewalDate`: string; `status`: active / paused / cancelled; `weightProgress`: node; `onManage`: fn; `labels`: object | active, paused, cancelled | `Components/Account/CarePlusPlanCard` | yes |
| `KeyValueList` | Label and value rows (order, delivery, payment facts): `KeyValueList` holding `KeyValueRow`. | `KeyValueList.dividers`: boolean; `KeyValueRow.label`: node; `KeyValueRow.emphasis`: boolean | default, with dividers, long value wraps | `Components/Account/KeyValueList` | no |
| `LanguageToggle` | Deutsch / Français switch; draws nothing outside CH. | `value`: de / fr; `onChange`: fn; `market`: DE / FR / CH / UK | German, French, hidden outside CH | `Components/Account/LanguageToggle` | yes |
| `MessageBubble` | One chat message between customer and doctor. | `direction`: incoming / outgoing; `author`: string; `time`: string; `attachments`: MessageAttachment[] | incoming, outgoing, with attachments | `Components/Account/MessageBubble` | no |
| `OrderCard` | One order in the My Account list. | `title`: string; `orderNumber`: string; `date`: string; `status`: node; `amount`: number; `market`: DE / FR / CH / UK; `image`: node; `actionLabel`: string; `onAction`: fn | default, any status badge, without status | `Components/Account/OrderCard` | yes |
| `OrderStatusBadge` | The ten order statuses as a badge with a word; label text can be replaced for FR and EN. | `status`: waiting-prescription / in-review / approved / in-preparation / shipped / delivered / ready-for-pickup / cancelled / payment-failed / action-needed; `children`: node | one story per status (all ten, see `status`) | `Components/Account/OrderStatusBadge` | no |
| `OrderTracker` | Timeline of an order; vertical on the details page, horizontal strip in lists. | `steps`: TrackerStep[]; `variant`: vertical / horizontal; `label`: string; `stateLabels`: object | done, current, upcoming; vertical, horizontal | `Components/Account/OrderTracker` | no |
| `SubscriptionCard` | A treatment subscription with interval, next delivery and manage control. | `product`: string; `interval`: string; `nextDelivery`: string; `amount`: number; `market`: DE / FR / CH / UK; `status`: active / paused / cancelled; `statusNote`: node; `onManage`: fn; `labels`: object | active, paused, cancelled | `Components/Account/SubscriptionCard` | yes |
| `TaskCard` | A pending customer task: upload photo, verify ID, choose pharmacy. | `kind`: upload-photo / verify-id / choose-pharmacy; `title`: string; `description`: node; `status`: open / overdue / done; `dueLabel`: string; `ctaLabel`: string; `onCta`: fn | open, overdue, done | `Components/Account/TaskCard` | no |

## Notes

- **Props** are read from the TypeScript interfaces in `packages/ui/src/components/<Name>/<Name>.tsx`. Only the main props are listed; every prop has a JSDoc line in the file and in the Storybook controls. `fn` is a callback, `node` is anything React can render.
- **Market-dependent** is `yes` when the component takes a `market` prop that changes what it shows or draws. Components that only carry text, such as `OrderStatusBadge`, `OrderTracker`, `StepsList`, `TaskCard`, `MessageBubble`, `AccountNav` and `Accordion`, are `no`: the market changes their copy, which the screen passes in. What differs by market is in [../product/markets.md](markets.md).
- **Story path** is the Storybook title; the full tree is Foundations, Components (Actions, Forms, Feedback, Layout, Commerce, Account), Screens (Funnel, Account).
- Rules for using and writing components: [05-design-rules.md](design-rules.md) and `packages/ui/CONTRIBUTING.md`.

