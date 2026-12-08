<!-- COPY of docs/design-handbook/01a-funnel-screens.md in gorelikroman/reboost-ds. Edit the source, then run Roman in your Pocket scripts/sync_pack.py. -->

# Funnel screens — every frame on `✅ READY TO DEV`, with its node id

> File **🇺🇸 Choose Treatment | Shipping | Payment** `42dzqhSYu8TNmywyhJJfOR`, page
> `✅ READY TO DEV` (`0:1`). Read from the live file on **2026-12-08**. The page, its lanes and
> its sections are described in [01-figma-map.md](figma-map.md) §3; this file is the lookup
> table. Link to a frame: `https://www.figma.com/design/42dzqhSYu8TNmywyhJJfOR/?node-id=<id with - for :>`.
>
> A row is one screen; `—` means that frame is not drawn. Names are the frame names without
> the `mobile` / `desktop` segment. The green `Top` banners and the grey `Note · …` frames are
> not listed. The twelve sections to the right of the lanes are in the map, §3.

## Weight Loss

The reference lane. Frame names start with the step: `Disq / mobile / FTB-A / medical-review`.

| Screen | Mobile 375 | Desktop |
|---|---|---|
| Disq / FTB-A / medical-review | `6125:34560` | `6125:34690` |
| Disq / FTB-A / contact | `6125:34603` | `6125:34767` |
| Disq / FTB-B / medical-review | `6125:34623` | `6125:34734` |
| Disq / FTB-B / contact | `6125:34655` | — |
| Treatment / FTB-A / plan | `6125:34790` | `6125:35046` |
| Treatment / why-recommendation | `6125:34559` | — |
| Treatment / FTB-A / doctor-choice | `6125:35290` | `6125:35362` |
| Treatment / FTB-B / plan | `6125:35435` | — |
| Treatment / RP / plan | `6125:35821` | `6125:36005` |
| Treatment / RP / plan (second row) | `6125:36137` | `6125:36248` |
| Treatment / RP / plan / out-of-stock | `6125:35949` · `6125:36192` | — |
| Treatment / RP / plan / more-medications | `6125:35877` | `6125:36062` |
| Treatment / plan-format / 2-options | `6125:38560` | `6125:39091` |
| Treatment / plan-format / 3-options | `6125:38541` | `6125:39071` |
| Treatment / plan-format / duration | `6125:38579` | `6125:39110` |
| Treatment / plan-format / duration / dup-candidate | `6125:38617` | `6125:39149` |
| Treatment / plan-format / monthly-info | `6125:38656` | `6125:38938` |
| Treatment / plan-format / titration-info | `6125:38796` | — |
| Treatment / plan-format / maintenance-info | `6125:38726` | — |
| Checkout · 1 Delivery / register | `6125:37591` | `6125:37728` |
| Checkout · 1 Delivery / login | `6125:37660` | — |
| Checkout · 1 Delivery / register · California | `6125:39315` | `6125:39241` |
| Checkout · 1 Delivery / medication | `6125:38118` | `6125:38282` |
| Checkout · 1 Delivery / saved-address | `6125:38202` | `6125:38421` |
| Checkout · 1 Delivery / doctor-selected | `6125:37819` | `6125:37916` |
| Checkout / address-select | `6125:38063` | — |
| Checkout / address-add | `6125:38099` | — |
| Checkout · 2 Payment / medication | `6459:42414` | `6459:42143` |
| Checkout · 2 Payment / saved-address | `6459:42897` | `6459:42638` |
| Checkout · 2 Payment / doctor-selected | `6459:43386` | `6459:43113` |
| Checkout · RP one screen / signed in + saved address | `6479:38201` | `6479:38070` |
| OC / confirmation | — | `6125:37432` |
| OC / FTB-A / monthly | `6125:36304` | — |
| OC / FTB-A / monthly / no-idv | `6125:37185` | — |
| OC / FTB-B / monthly | `6125:36460` | — |
| OC / RP / monthly | `6125:36605` | — |
| OC / FTB-A / 3-month | `6125:36750` | — |
| OC / FTB-B / 3-month | `6125:36895` | — |
| OC / RP / 3-month | `6125:37040` | — |
| OC / csat | `6125:37330` | — |
| Auth / password-reset / request | `6125:37798` | — |
| Auth / password-reset / sent | `6125:37809` | — |

Also in the lane, not screens: `Coupon — states` `6125:38514`, `CouponRow / applied`
`6125:38536`, `privacy` `6125:39200`, `help` `6125:39189`, component instances shown beside the
screens (`Overlays/Popup` `6125:34552`, `Forms/Combobox` `6125:38062`, `Forms/List`
`6125:36004` and `6125:36247`, `Core/Button` `6125:34453`), and frames still on auto names
(`Desktop - 15` `6125:34496`, `Frame 2085662695` `6125:34442`, `Frame 2085662631`
`6125:38016`, `Component 1` `6125:38420`, `Component 2` `6125:37590`).

## ED

The Disq and Treatment frames keep the Weight Loss names; the checkout frames start with the
category (`ED / mobile / Checkout · 1 Delivery / default`).

| Screen | Mobile 375 | Desktop |
|---|---|---|
| Disq / FTB-A / medical-review | `3672:165932` | `3672:165830` |
| Disq / FTB-A / contact | `3688:167844` | `3688:167712` |
| Disq / FTB-B / medical-review | `3688:168094` | `3688:167993` |
| Disq / FTB-B / contact | `3688:168193` | `3688:168253` (in the FTB-B row; the frame is named `… / FTB-A / contact`) |
| Treatment / FTB-A / plan | `3867:9981` | `3867:10109` |
| Treatment / FTB-A / plan (second pair) | `3867:19065` | `3867:18593` |
| Treatment / RP / plan | `3867:19676` | `3867:20630` |
| Treatment / RP / plan / more-medications | `3867:19731` | `3867:20710` |
| FTB-A - New to ED treatment | `2693:19285` | — |
| RP: Treatment working well | `2693:15904` | — |
| RP Subscription: Treatment working well | `2693:15972` | — |
| RP: Treatment not working / side effects | `2693:16032` | — |
| Quantity as-needed | `2700:13325` | — |
| Checkout · 1 Delivery / default | `2700:13423` | `2704:16193` |
| Checkout · 2 Payment / default | `6456:41369` | `6456:41159` |
| Checkout · RP one screen / signed in + saved address | `6479:38411` | `6480:39384` |

Also: popups `Overlays/Popup` `4382:20228` and `4382:20014`; frames on auto names `Desktop - 24` `2700:9637`, `Desktop -
59` `3755:26576`, `Frame 2085662810` `3755:26566`, `Desktop - 29` `2704:15891`, `Desktop - 70`
`3944:17563`.

## TRT

| Screen | Mobile 375 | Desktop |
|---|---|---|
| Disq / FTB-A / medical-review | `3882:60977` | `3882:60125` |
| Disq / FTB-A / contact | `3882:61029` | `3882:60211` |
| Disq / FTB-B / medical-review | `3882:61072` | `3882:60178` |
| Disq / FTB-B / contact | `3882:61051` | `3882:60234` (in the FTB-B row; the frame is named `… / FTB-A / contact`) |
| Treatment / FTB-A / plan | `3882:61230` | `3882:61469` |
| Treatment / FTB-A / plan (second pair) | `3882:61349` | `3882:60258` |
| Treatment / RP / plan | `3882:61104` | `3882:60373` |
| Treatment / RP / plan / more-medications | `3882:61159` | `3882:60426` |
| FTB-A - New to ED treatment (the frame keeps the ED name) | `3882:60822` | — |
| RP: Treatment working well | `3882:60657` | — |
| RP Subscription: Treatment working well | `3882:60717` | — |
| RP: Treatment not working / side effects | `3882:60772` | — |
| Quantity as-needed | `3882:60631` · `3905:65746` | — |
| Checkout · 1 Delivery / default | `3882:60489` | `3882:60022` |
| Checkout · 2 Payment / default | `6456:42404` | `6456:42233` |
| Checkout · RP one screen / signed in + saved address | `6479:38658` | `6480:39456` |

Also: popup `Overlays/Popup` `4382:20293`; frames on auto names `Desktop - 62` `3882:60335`, `Desktop - 63` `3882:61560`,
`Frame 2085662817` `3882:61554`, `Desktop - 64` `3905:66339`, `Desktop - 60` `3882:59988`.

## Hair loss

| Screen | Mobile 375 | Desktop |
|---|---|---|
| Disq / FTB-A / medical-review | `3905:68061` | `3905:67063` |
| Disq / FTB-A / contact | `3905:68113` | `3905:67149` |
| Disq / FTB-B / medical-review | `3905:68156` | `3905:67116` |
| Disq / FTB-B / contact | `3905:68135` | `3905:67172` (in the FTB-B row; the frame is named `… / FTB-A / contact`) |
| Treatment / FTB-A / plan | `3905:68482` | `3905:67195` |
| Treatment / FTB-A / plan (second pair) | `3905:68318` | `3905:68647` |
| Treatment / RP / plan | `3905:68188` | `3905:67401` |
| Treatment / RP / plan / more-medications | `3905:68245` | `3905:67456` |
| FTB-A - New to ED treatment (the frame keeps the ED name) | `3905:67860` | — |
| RP: Treatment working well | `3905:67689` | — |
| RP Subscription: Treatment working well | `3905:67751` | — |
| RP: Treatment not working / side effects | `3905:67808` | — |
| Quantity as-needed | `3905:67663` | — |
| Checkout · 1 Delivery / default | `3905:67521` | `3905:66960` |
| Checkout · 2 Payment / default | `6456:43364` | `6456:43193` |
| Checkout · RP one screen / signed in + saved address | `6479:38876` | `6480:39517` |

Also: `Overlays/Popup` `4382:20358`, `Forms/List` `3905:68317`; frames on auto names
`Desktop - 68` `3905:67317`, `Desktop - 69` `3905:68783`, `Frame 2085662819` `3905:68777`, `Desktop - 65` `3905:66904`.

## Self-Care · Anti-Aging

Frame names start with `Self-care /`: `Self-care / mobile / FTB-A / CT · 3 options + all`.
`CT` is choose treatment.

| Screen | Mobile 375 | Desktop |
|---|---|---|
| FTB-A / medical-review + state | `5165:54514` | `5189:57441` |
| FTB-A / contact | `5165:54559` | `5189:57575` |
| FTB-A / state gate · not available | `5165:54581` | `5189:57646` |
| FTB-A / loading | `5189:57898` | `5189:57884` |
| FTB-A / CT · 3 options + all | `5163:54000` | `5189:98933` |
| FTB-A / CT · expanded (after Choose) | `5189:98402` | `5189:100895` |
| popup · choose a format | `5165:54851` | — |
| popup · consent for a switched product | `5165:54945` | — |
| popup · add a second product | `5165:54969` | — |
| FTB-B / medical-review + state | `5180:35542` | `5189:57740` |
| FTB-B / CT · expanded continuation | `5175:57718` | `5189:101467` |
| FTB-B / CT · state · current product differs from pick | `5175:59498` | — |
| RP / plan · renewal | `5165:55306` | `5189:103006` |
| RP / plan / more-options | `5189:102118` | `5189:103148` |
| RP / plan · not working or side effects | `5189:103485` | — |
| RP / plan · out of stock | `5165:55364` | — |
| Plan / test lab · optional blood test | `5165:54993` | `5189:102328` |
| Plan / monthly or 3-month (desktop: `plan-format / 2-options`) | `5165:55094` | `5203:58154` |
| Plan / popup · Monthly delivery (Plan summary) | `5203:58352` | `5203:58574` |
| Plan / popup · 3-month supply (Plan summary) | `5203:58427` | — |
| Checkout · 1 Delivery / default | `5165:55115` | `5189:102704` |
| Checkout · 1 Delivery / state · not available (KS, NM, WV) · antiAging | `5165:55198` | — |
| Checkout · 2 Payment / default | `6456:44377` | `6456:44153` |
| Checkout · RP one screen / signed in + saved address | `6479:39152` | `6479:39023` |

## Self-Care · Test Lab

Mobile only.

| Screen | Mobile 375 |
|---|---|
| FTB-A / CT · labAnalysis · 3 panels + all | `5167:58781` |
| FTB-A / labAnalysis · how your test works | `5167:59484` |
| Checkout · 1 Delivery / labAnalysis · one-time test (no Plan) | `5167:59622` |
| Checkout · 1 Delivery / labAnalysis · state · lab near you (NY, NJ) | `5167:59872` |
| Checkout · 2 Payment / labAnalysis · one-time test (no Plan) | `6458:41447` |
| Checkout · 2 Payment / labAnalysis · state · lab near you (NY, NJ) | `6458:41671` |

## Self-Care · Metabolic Support

Mobile only; the rest of the flow is the Anti-Aging one.

| Screen | Mobile 375 |
|---|---|
| FTB-A / CT · state · video first visit (KS, NM, WV) · metabolicSupport | `5167:56584` |
| RP / test lab · 6-month blood test · metabolicSupport | `5167:58546` |
| Checkout · 1 Delivery / state · video first visit (KS, NM, WV) · metabolicSupport | `5167:58026` |
| Checkout · 1 Delivery / state · product not shipped to the state (CA tesamorelin) | `5167:58284` |
| Checkout · 2 Payment / state · video first visit (KS, NM, WV) · metabolicSupport | `6458:42409` |
| Checkout · 2 Payment / state · product not shipped to the state (CA tesamorelin) | `6458:42645` |
| Checkout · RP one screen / signed in + saved address | `6479:39293` |

## Menopause

Frame names start with `Menopause /`.

| Screen | Mobile 375 | Desktop |
|---|---|---|
| FTB-A / medical-review + state | `5218:58448` | `5218:58388` |
| FTB-A / contact | `5218:58528` | `5218:58508` |
| FTB-A / loading | `5218:58601` | `5218:58588` |
| FTB-A / CT · 3 options + all | `5242:107926` | `5242:107745` |
| FTB-A / CT · expanded (after Choose) | `5218:59347` | `5218:59062` |
| FTB-A / CT · expanded · state · picked the cream + vaginal add-on checked | `5226:105403` | — |
| popup · choose patch type | `5218:59692` | — |
| popup · why progesterone | `5218:59766` | — |
| popup · can't combine (different pharmacies) | `5238:66440` | — |
| popup · upload recent blood test results | `5238:66464` | — |
| FTB-B / medical-review + state | `5218:58657` | `5218:58610` |
| FTB-B / CT · continue current treatment | `5218:60095` | `5218:59810` |
| FTB-B / CT · state · current product not offered (gel) | `5218:60440` | — |
| RP / plan · renewal | `5218:60843` | `5218:60786` |
| RP / plan / more-options | `5218:61087` | `5218:60899` |
| RP / plan · not working or side effects | `5218:61274` | — |
| RP / plan · out of stock | `5218:61327` | — |
| RP / plan · higher dose requested | `5238:68078` | — |
| RP / test lab · testosterone every 3 months | `5218:61382` | — |
| Plan / test lab · required under 40 | `5218:61580` | `5218:61481` |
| Plan / test lab · testosterone (total T test; one panel if also under 40) | `5239:67204` | — |
| Plan / with testosterone (3-month only) | `5238:67032` | — |
| Plan / monthly or 3-month (desktop: `… (2 options)`) | `5218:61700` | `5218:61681` |
| Plan / popup · Monthly delivery (Plan summary) | `5218:61809` | `5218:61719` |
| Plan / popup · 3-month supply (Plan summary) | `5218:61879` | — |
| Checkout · 1 Delivery / default (plan = 1 order row) | `5218:62102` | `5218:62021` |
| Checkout · 1 Delivery / under 40 (plan + blood test) | `5238:67212` | — |
| Checkout · 1 Delivery / state · under 40, blood test can't ship (NY, NJ, RI) | `5218:62183` | — |
| Checkout · 1 Delivery / state · testosterone (video visit + blood test) | `5218:62376` | — |
| Checkout · 1 Delivery / state · testosterone not in address state (removed) | `5238:67474` | — |
| Checkout · 1 Delivery / state · video first visit (KS, NM, WV) | `5218:62289` | — |
| Checkout · 2 Payment / default (plan = 1 order row) | `6455:41145` | `6455:40919` |
| Checkout · 2 Payment / under 40 (plan + blood test) | `6455:41371` | — |
| Checkout · 2 Payment / state · testosterone (video visit + blood test) | `6455:41756` | — |
| Checkout · 2 Payment / state · testosterone not in address state (removed) | `6455:42042` | — |
| Checkout · 2 Payment / state · video first visit (KS, NM, WV) | `6455:42304` | — |
| Checkout · RP one screen / signed in + saved address | `6479:39570` | `6479:39440` |

Personas of choose treatment, `Menopause / mobile / FTB-A / CT · persona · …`, mobile only:

| Persona | Mobile 375 |
|---|---|
| hysterectomy (no progesterone) | `5227:64081` |
| patch adhesive allergy (cream) | `5227:64429` |
| side effects from skin estrogen (pill) | `5227:64777` |
| nicotine or clot history + skin side effects (vaginal only) | `5229:65050` |
| symptoms over 5 years (low dose) | `5229:65398` |
| low sex drive + testosterone | `5229:65746` |
| testosterone not in her state | `5229:66102` |
| age 35-39 (blood test first) | `5229:66456` |
| peanut allergy + uterus | `5229:66803` |

## Peptides

Frame names start with `Peptides /`.

| Screen | Mobile 375 | Desktop |
|---|---|---|
| FTB-A / medical-review + state | `6180:35799` | `6180:35917` |
| FTB-A / contact | `6180:35759` | `6180:35988` |
| FTB-A / state gate · not available | `6180:35779` | `6180:36008` |
| FTB-A / loading | `6180:36088` | `6180:36075` |
| FTB-A / CT · 3 options + all | `6180:38056` | `6180:36528` |
| FTB-A / CT · expanded (after Choose) | `6180:36097` | `6180:36743` |
| FTB-A / CT · state · video first visit (peptidesSync, states TBC) | `6182:39929` | — |
| FTB-B / medical-review + state | `6180:35870` | `6180:36028` |
| FTB-B / CT · expanded continuation | `6180:38267` | `6180:37114` |
| FTB-B / CT · state · current product differs from pick | `6180:38698` | — |
| RP / plan · renewal | `6180:39129` | `6180:37757` |
| RP / plan / more-options | `6180:37485` | `6180:37814` |
| RP / plan · not working or side effects | `6180:38003` | — |
| RP / plan · out of stock | `6180:39185` | — |
| Plan / monthly or 3-month (desktop: `plan-format / 2-options`) | `6180:39240` | `6180:39456` |
| Plan / popup · Monthly delivery (Plan summary) | `6180:39475` | `6180:39545` |
| Checkout · 1 Delivery / default | `6180:39259` | `6180:37673` |
| Checkout · 1 Delivery / state · not available (AL, AR, CA, MA, MS, NY, OH, SC) | `6180:39343` | — |
| Checkout · 1 Delivery / state · video first visit (peptidesSync, states TBC) | `6182:39641` | — |
| Checkout · 2 Payment / default | `6458:43611` | `6458:43387` |
| Checkout · 2 Payment / state · video first visit (peptidesSync, states TBC) | `6458:43957` | — |
| Checkout · RP one screen / signed in + saved address | `6479:39841` | `6479:39712` |
