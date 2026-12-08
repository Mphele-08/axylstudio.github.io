# AXYL Digital & IT Solutions — web home

One crew, three storefronts, zero build step. This repository hosts the live static
sites of Axyl Digital & IT Solutions and its first two client pilots, served free on
GitHub Pages from the `main` branch root.

## What is live here

| Path | Site | What it does |
|---|---|---|
| `/` | **AXYL WOW Machine** | The agency storefront: eight public offers, the free 10–15 minute digital audit as lead magnet, written-quote-in-24-hours promise, WhatsApp CTA (060 423 1525). |
| `/creatv/` | **CreaTV Media Group** | Pilot #1 — wedding films, drone coverage, graduations and family archives in Ga-Moloi, Limpopo. Includes the interactive DATE CHECKER demo and the graduation-season specials (R2,000 crèche / R500 per child). WhatsApp 082 446 3834. |
| `/crochet/` | **African Original Crochet Creations** | Pilot #2 — handmade-to-order storefront: beanies, baby sets, blankets, doilies. Four-step ordering flow and house promises; WhatsApp number slots in at intake. |

## How it is built

- **No build step, no frameworks, no trackers.** Each site is a single self-contained
  `index.html`; every photograph is embedded as a data URI, so a page works even when
  forwarded as one file over WhatsApp and opened offline.
- **Generated, not hand-typed.** Pages render from Python + Pillow scripts in the Axyl
  workspace (`website/creatv/render_creatv.py`, `website/crochet/render_crochet.py`);
  prices, numbers and photos are constants at the top of each script. Edit, run, re-upload
  the one file that changed.
- **Type:** Inter + Inter Tight via Google Fonts, with graceful system-font fallback offline.
- **Weight:** root 25 KB, CreaTV ±1.05 MB, crochet ±761 KB — all comfortably inside
  free-tier hosting and mobile-data budgets.

## Brand systems on this repo

- **AXYL** — blue `#0066FF`, navy `#0B1F44`, paper `#F6F9FD`; lockup: bold AXYL +
  "DIGITAL & IT SOLUTIONS". Minimal and aesthetic; prices as R with comma thousands.
- **CreaTV Media Group** — ink `#070605`, pink `#F1099B`; the reworked camera-and-cut
  lockup by the owner; descriptor confirmed in writing as "media group" (pending final sign-off).
- **African Original Crochet Creations** — sienna `#6A4334` sampled from the owner's badge,
  on warm cream; stitch-dashed borders as the house line; badge artwork used as-is.

## Photography & honesty notes

- CreaTV gallery frames are from the owner's real shoots. Two cinematic stills (hero and
  editing suite) are clearly production imagery for atmosphere.
- Crochet product photos are **labelled placeholders** until the intake shoot replaces them
  with the owner's real pieces. Nothing on these pages misrepresents a client's work.
- Pilot sites are built under case-study agreements: unpaid builds in exchange for
  published case-study rights, with written confirmation of names and spellings pending.

## Deploy

GitHub Pages: branch `main`, folder `/ (root)`. Alternatively drag the upload pack into
Netlify Drop. Full click-path in `README-DEPLOY.md`. Custom `.co.za` domain is planned for
when funding lands; redirects will keep these URLs alive.

## Contact

- Axyl Digital & IT Solutions — WhatsApp 060 423 1525 (free audit first, quote in writing inside 24 hours)
- CreaTV Media Group — WhatsApp 082 446 3834
- African Original Crochet Creations — number lands at intake

© 2026 each business for its own content, marks and photographs. Site engineering and
templates © Axyl Digital & IT Solutions. All rights reserved.
