# Roman in your Pocket products

Private companion to [roman-in-your-pocket](https://github.com/gorelikroman/roman-in-your-pocket):
the critic is the brain and names no product; this repository holds **every product pack** —
one plugin per product, all in one marketplace, all in one shape.

| Pack | Product | Follows |
|---|---|---|
| `roman-in-your-pocket-reboost` | Reboost: US telehealth funnel, questionnaires, My Account (responsive web) | `gorelikroman/reboost-ds` — `docs/design-handbook/` |
| `roman-in-your-pocket-drabc-app` | Dr.ABC Application: the DoktorABC mobile app (React Native) | the pack is the handbook; code kit and component map from `gorelikroman/drabc-app-ds` |
| `roman-in-your-pocket-drabc-web` | DoktorABC Web: the order funnel and My Account of the website | `gorelikroman/doktorabc-web-ds` — `docs/design-handbook/`, `docs/product/`, tokens |

Also here, because they name our products and so cannot live in the critic's repository:
`visual-testing/` (the Testplane pilot on the Reboost Storybook), `presentation/` (team decks
and the demo page), `HANDOFF.md` (where the work stands, for the next agent).

## Install

The critic itself, for everyone:

```bash
claude plugin marketplace add gorelikroman/roman-in-your-pocket
claude plugin install roman-in-your-pocket@roman-in-your-pocket
```

Then this marketplace once, and the packs of the products you work on (needs read access to
this repository):

```bash
claude plugin marketplace add gorelikroman/roman-in-your-pocket-products
claude plugin install roman-in-your-pocket-reboost@roman-in-your-pocket-products
claude plugin install roman-in-your-pocket-drabc-app@roman-in-your-pocket-products
claude plugin install roman-in-your-pocket-drabc-web@roman-in-your-pocket-products
```

Name the product in a request: "review the payment form in Reboost", "design the pause-plan
screen for the Dr.ABC app", "where is the payment refused screen on the DoktorABC website".
Without a pack the critic answers with universal rules only and says so in its first line.

For a whole repository's team, put both marketplaces and the product's pack into that
repository's `.claude/settings.json` (`extraKnownMarketplaces`, `enabledPlugins`; the block is
in the critic's README).

## What is in a pack

Every pack has the same files and `product.md` has the same eleven sections under the same
numbers, so whoever knows one pack can read the others. The standard is defined by the critic
(`products/README.md` · The pack standard) and checked by its `scripts/check_pack.py`.

```
plugins/roman-in-your-pocket-<slug>/
  .claude-plugin/plugin.json                 name, version
  skills/product-layer/SKILL.md              the product's names; the list of files below
  skills/product-layer/product.md            the passport, §0–§10
  skills/product-layer/design-decisions.md   the decisions log
  skills/product-layer/source.json           the repository and commit the pack follows; what it copies
  skills/product-layer/knowledge/            copies of the product's long documents
  skills/<other-skill>/                      a procedure only this product has (drabc-web: design-doktorabc-screen)
```

Where to look, in any pack:

| Question | Place |
|---|---|
| Where is what in Figma: the library, the product's files, pages, the handoff section | `product.md` §2 · `knowledge/figma-map.md` (every pack) |
| A particular screen and its node id | reboost: `knowledge/funnel-screens.md`, `screens-registry.md` · drabc-app: `knowledge/figma-map.md` · drabc-web: `knowledge/screens.md`, and `knowledge/figma-registry.md` for the page and section |
| Where is Storybook and how is it run; which entry shows which component | `product.md` §2, row "Component docs / Storybook" · `knowledge/storybook-map.md` (every pack) · `knowledge/component-map.md` (drabc-app, drabc-web) |
| Which component is which Figma node and which code | `knowledge/component-map.md` (drabc-app, drabc-web) · `knowledge/components.md` |
| Colours, type, spacing, radius, sizes, shadows — names and values | `product.md` §2 · `knowledge/tokens.*`, `typography.md`, `spacing.md` |
| Which component in which situation | `product.md` §4 |
| How a screen is assembled, which states a flow draws | `product.md` §5 · `knowledge/patterns.md`, `design-rules.md`, `flows.md` |
| What is never allowed | `product.md` §6 |
| How to work in the design file and in the code | `product.md` §9 · `knowledge/using-the-kit.md`, `code-conventions.md` (drabc-app) |
| What is decided, open, behind | `design-decisions.md` · `product.md` §8, §10 |

## Keeping packs current

The design systems stay in their own repositories; a pack carries copies so it works where
those repositories are not available. `source.json` in each pack lists the copies and records
the commit. With the repositories checked out side by side:

```bash
# what is behind (exit 1 when a pack is)
python3 ../roman-in-your-pocket/scripts/sync_pack.py plugins/roman-in-your-pocket-reboost   --source ../reboost-ds        --check
python3 ../roman-in-your-pocket/scripts/sync_pack.py plugins/roman-in-your-pocket-drabc-app --source ../drabc-app-ds     --check
python3 ../roman-in-your-pocket/scripts/sync_pack.py plugins/roman-in-your-pocket-drabc-web --source ../doktorabc-web-ds --check
```

Run the same command without `--check` to refresh a pack: it rewrites the copies in
`knowledge/`, the snapshot of the decisions log where the log lives in the source repository
(Reboost), the commit and the pack's version, and lists the chapters that changed. `product.md`
summarises those chapters in prose: update it by hand or ask the critic ("refresh the Reboost
layer from these chapters"). Then:

```bash
python3 ../roman-in-your-pocket/scripts/check_pack.py .
```

commit, push, and teammates run `claude plugin update <pack>@roman-in-your-pocket-products`.
Never edit a file in `knowledge/` here: edit its source and sync.

## Adding a product

In Claude Code with the critic installed, in this repository:

```
/roman-in-your-pocket:new-product <Product>
```

It asks for the names, owners, the design library, the token source and shipped screens, writes
`plugins/roman-in-your-pocket-<slug>/` from the template and lists the pack in
`.claude-plugin/marketplace.json`. Without Claude:
`python3 ../roman-in-your-pocket/scripts/new_pack.py . --product "<Product>" --names "<names>"`.
If the product keeps its design system in a repository, add `source.json` with the files to
copy and run the sync. A pack is never kept in the product's own repository: one marketplace,
one place to look.
