# Dunrobin Highland Distillery: Shopify theme

Working memory for Claude sessions. `README.md` has the brand, Search Console and
sign-up-sheet detail; this file holds what is not obvious from it.

**This repo is public.** Never commit stock figures, unlisted products, customer
data, personal emails or secrets, here or in commit messages.

## What it is

Custom Online Store 2.0 theme (Liquid, one CSS file, one JS file, no build step) for
a Scottish gin distillery in Golspie. Store: dunrobinhighlanddistillery.com, GBP, UK
delivery only. Founders Lizzie and Boban Costin. Nir develops; Lizzie edits content
in the Shopify theme editor. Voice: British English, "Add to bag", "Your bag".

## Deploying: `main` is the live site

- The published theme is `dunrobin-shopify-theme/main`, synced both ways with GitHub.
  **Merging to `main` publishes within minutes.** There is no staging theme.
- Theme editor saves come back as `shopify[bot]` commits on `main`, so fetch `main`
  before starting and again before merging.
- Work on a branch and merge by PR. Commit subjects are short, plain and imperative
  ("Add a Notify me button next to Sold out"), with a body saying why.
- **A bot sync can revert code.** `07c0c4e` (26 Oct 2026) undid most of `e2d7b42`: the
  `custom.preorder_note` metafield and the first-paragraph and use-description options
  are gone. That commit had `'{size}'` inside `{{ }}`, which Shopify refuses, and the sync
  then put the old file back. Do not assume a feature exists because a commit added it;
  read the current file.
- **Never put a brace inside `{{ }}`**, even in quotes: it ends the tag early and Shopify
  refuses the file. Do it in an `assign`. Neither theme check nor GitHub reports this;
  `tests/run.py` does.
- To check a deploy, compare the theme files' `checksumMd5` (Admin GraphQL,
  `theme.files`) with local `md5sum`. The theme's own `updatedAt` is not reliable.
  JSON templates can differ in formatting alone.

- The live site is readable with `curl` if the environment allows
  `dunrobinhighlanddistillery.com` (allowed on the Default environment, Dec 2026).

- **Shopify rejects invalid files silently on sync**: GitHub shows nothing and the old
  file stays live. `settings_schema.json` was refused this way from 12 Aug to 29 Dec 2026
  because `theme_name` was over 25 characters, so settings features built in that time
  were never seen working in the editor. To get the error, send the file as TEXT with `themeFilesUpsert` to an
  unpublished copy (ask first). Sending it as a URL hides the error.

## Who owns which files

- `templates/*.json`, `sections/*-group.json` and `config/settings_data.json` are
  edited by Lizzie in the editor. Make small targeted edits, keep her copy, and keep
  the `/* auto-generated */` banner (strip it before parsing as JSON).
- Everything else is code and changes here.

## Where things live

| Thing | Place |
| --- | --- |
| All styles | `assets/base.css`, ordered by commented blocks; 1rem = 10px; breakpoints 750px and 990px |
| All behaviour | `assets/global.js`, one IIFE of `initX()` functions called from `init()`; ones that must survive editor re-renders are also in the `shopify:section:load` handler |
| CSS variables from settings, titles, meta descriptions, noindex | `layout/theme.liquid` |
| Product page blocks, sticky bar, back-in-stock form | `sections/main-product.liquid` |
| JSON-LD | `snippets/structured-data.liquid` (Product markup is in `main-product`) |
| Interface text | `locales/en.default.json` (tests check every key) |
| Overlays | `snippets/`: `age-gate`, `christmas-popup`, `cart-drawer`, `shop-now-button`, `whatsapp-button`, `back-to-top` |

Pages: `index`, `collection` (`/collections/all`, "Our Collection"), `product` (the
70cl bottle), `product.gift-set` (gin and chocolates), `product.gift-tube` (a bottle in
a tube), `product.chocolates` (no gin), `page.about`, `page.visit`, `page.contact`, and `page` (now the
In the Press page, so do not treat it as a blank default), blog handle `news`.

## Behaviour to know before changing it

- **Age gate**: once per session, never in the theme editor. The Christmas popup opens
  only after it is accepted; `?xmas_popup=1` forces the popup.
- **Christmas popup**: `xmas_popup_link` also drives the floating Shop now button.
  The headline is baked into `assets/christmas-popup.jpg` (1200x1600).
- **Shop now and WhatsApp** share one corner; Shop now shows only while WhatsApp is
  off (it is). Neither appears on the cart page. Tests pin their z-index order.
- **Cart**: the drawer re-renders by fetching `/cart` and grafting its markup, so
  changes to cart page markup affect the drawer. Checkout is only on the cart page,
  behind the 18+ tick box; the drawer links there.
- **Product page**: the variant picker, sticky bar and notify form mirror the main
  button and price. The quantity input is tied to the form by id.
- **`{size}` and `{units}`** in the specification bar and detail rows are filled in by
  `main-product.liquid`: size from the product title, units from size x ABV. A row it
  cannot work out is hidden, so gin products need the size ("20cl") in the title.
- **Back in stock**: shown when the chosen variant is sold out. Creates a Shopify
  customer tagged `back-in-stock` and `back-in-stock-<handle>`, and also posts to a
  Google Apps Script sheet (`notify_sheet_url`). Nothing emails people automatically.
- **Hero**: a picked photo is never cropped; the band takes the image's ratio.
- **Shop page pictures** are square and trimmed to fill, by choice: Nir compared this with
  showing the whole picture (PR 34) on 29 Dec 2026 and kept it.
- **Blog posts** are pasted from Word; `initArticleBody` cleans them up client-side.
- **Search Console**: the verification tag in `theme.liquid` must stay.

## Facts to keep consistent

- Gin: 45% ABV, 70cl, 31.5 UK units (20cl is 9). Botanicals: juniper, lemon,
  coriander, clove, blackcurrant, angelica root, rose-scented pelargonium leaf.
  Never invent botanicals, tasting notes, awards or dates.
- Wee Gin Shop: Apr to Sep 10:00-17:00, Oct 10:30-16:30, closed Nov to Mar. Stated on
  the Visit page, in the gin page's FAQ and in `structured-data.liquid`; change all
  three. The blog post about the distillery's story gives hours too (edited in Shopify).
- Address and phone: footer and `structured-data.liquid`.
- Delivery: Royal Mail Tracked 48, UK only, adult signature. Repeated in the product,
  gift-set, collection and contact templates.
- Colours: `#1C348F`, `#101C50`, `#123620`. The `#263783` in the `base.css` header
  comment is out of date. Libre Baskerville throughout.

## Tests

```bash
python3 tests/run.py --fast   # structure only, instant; run after every change
python3 tests/run.py          # adds Shopify theme check
```

- Many checks match exact strings in Liquid, CSS and JS. If one fails after a
  deliberate change, update the check to the new intent; do not delete it.
- **Render and browser checks do not run in a cloud clone.** They need `.preview/`
  (gitignored, not in the repo) and Chrome at its macOS path, and are counted as
  passes when skipped. So "PASSED" here does not cover layout: say so, and check
  visual changes another way.
- To check layout from a cloud session, compare the live site with an unpublished copy
  in Playwright: open `/?preview_theme_id=<id>` once, and the cookie keeps the preview
  for later pages. Set `dunrobin:age-verified` and `dunrobin:xmas-popup-seen` to `true`
  in `sessionStorage` to skip the overlays.
- The pre-commit hook is off in a fresh clone: `git config core.hooksPath .githooks`.

## Open items (as of 29 Dec 2026; re-check before relying on them)

- An unpublished theme called "TEST settings file - safe to delete" was made while
  fixing the settings file (PR 51). It can only be deleted in the Shopify admin.
- The Christmas popup is still enabled and needs turning off after the season.
