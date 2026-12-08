# Handoff — where the work stands and where to start

For the next agent. State as of 2026-12-08. The owner writes in Russian: answer in Russian,
briefly. Rule names, IDs and severity stay English.

## The system

One brain, pluggable products.

| Repository | Visibility | What |
|---|---|---|
| `gorelikroman/roman-in-your-pocket` | public | **The critic (the brain).** Product-neutral: no product or company is named anywhere, history included. Plugin `roman-in-your-pocket@roman-in-your-pocket`. English only (`scripts/check_skill.py` enforces it). Defines the pack standard and ships the tools that keep packs in order: `scripts/new_pack.py`, `check_pack.py`, `sync_pack.py`. |
| `gorelikroman/roman-in-your-pocket-products` | must be private (this one) | **Every product pack**, one marketplace: `plugins/roman-in-your-pocket-reboost`, `-drabc-app`, `-drabc-web`. Also the Testplane pilot, presentations, this note. |
| `gorelikroman/roman-in-your-pocket-pack-template` | public | A blank pack repository for other teams ("Use this template"). |
| `gorelikroman/reboost-ds` | private | Reboost design system; source of the Reboost pack. Renamed from `beluga-ds` on 2026-12-08; its Storybook is still served at `beluga-ds-storybook.vercel.app` (the Vercel project keeps the old name). Read-only for agents unless the owner asks. |
| `gorelikroman/drabc-app-ds` | private | Dr.ABC Application design system (React Native kit, Storybook); source of the app pack's `knowledge/`. |
| `gorelikroman/doktorabc-web-ds` | private | DoktorABC Web design system and product knowledge base; source of the web pack. Until 2026-12-08 the web pack lived there as its own marketplace; it moved here. |
| `gorelikroman/design-critic` | legacy | The repository the core was split from. Its history holds the Reboost layer. Superseded; keep it read-only. |

## Read first

1. roman-in-your-pocket `README.md` and `SKILL.md` — modes, language, product lookup, precedence.
2. roman-in-your-pocket `products/README.md` — layers, the pack standard, `source.json`, `knowledge/`.
3. This repository's `README.md` — the three packs, where to look in a pack, how to sync.
4. roman-in-your-pocket `notes/owner-decisions-2026-09-26.md` — the owner's decisions.
5. `visual-testing/README.md` — the Testplane pilot and its results.

## Settled rules

- **The core never names a product or a company.** Anything about Reboost, DoktorABC, the
  mobile app or our company goes to this repository.
- **Every pack lives here, in one shape.** Never keep a pack in a product's own repository. The
  design system stays in its repository; the pack carries copies listed in `source.json`.
- **Never edit `knowledge/`.** Edit the source and run the critic's `scripts/sync_pack.py`.
- **Before pushing:** `python3 ../roman-in-your-pocket/scripts/check_pack.py .` here;
  `python3 scripts/check_skill.py` in the core.
- The core lookup order: installed packs (`roman-in-your-pocket-<slug>:product-layer`), then the
  core's `products/*/`, then the working repository's `.roman-in-your-pocket/` (or the older
  `.design-critic/`). A product is never guessed: with no name and no repository layer,
  universal rules only.
- Reply in the language of the request; IDs, severity and state names stay English.

## Open work

1. **reboost-ds still calls the critic `design-critic`** (the owner's change; read-only for agents):
   `AGENTS.md`, `docs/design-handbook/20-design-critic-binding.md` and `README.md`, the skills
   `prd-to-figma`, `reboost-mockup`, `reboost-review`, and `reboost-setup`, which checks
   `~/.claude/skills/design-critic/` and sends people to the legacy repository. The Reboost pack
   says to read that name as Roman in your Pocket (§0).
2. **Dr.ABC app pack against the moved kit.** The kit is now the library file
   `cu7GVLBrTiJUVxo4F9AhSL`; the kit node ids in the pack's `design-decisions.md` §3 are still
   those of the screens file. Re-verify in Figma and update. `drabc-app-ds` `AGENTS.md` §5 says
   du-form while the pack decides formal Sie (CPY-1): the owner corrects one of them.
3. **DoktorABC Web pack is at 0.x**: every value was decided by delegation on 2026-12-01 and
   awaits the owner's review (`knowledge/system-decisions.md`).
4. **Browser extension** for QA and reviews: run roman-in-your-pocket `scripts/live-checks.js`
   on the open page, highlight findings, compare with the Figma frame, file a bug from
   `templates/bug-report.md`. The checks already ran on all 349 Reboost stories
   (`visual-testing/`).
5. **Testplane in reboost-ds CI**: move `visual-testing/` config and references into reboost-ds
   so both passes run on its pull requests (owner's change; read-only for agents).
6. **Demo page cuts**, proposed and not answered (`presentation/demo/critic-in-action.html`):
   drop “A button that doesn’t respond” and “A toast that eases in”; fix the ⌘K card with real
   keyboard input; default the Reduce Motion checkbox to on; merge the seven text-only QA cards
   into one checklist.
7. **A catalog citation to check** in the core: `lenses/09-motion-and-interaction.md` ·
   Motion gaps cites `N-08`, which is about layout shift, not appear and disappear transitions.

## What the owner values

- Plain words over terms; one idea per block; something visible or clickable.
- Depth shown with real numbers, real rule IDs and real script output; never invented rules.
- Material for every role: designer, developer, product manager, QA.
- One order: the same thing in the same place in every product.
