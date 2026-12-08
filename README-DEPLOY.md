# DEPLOY PACK — three sites, zero build step

Contents (keep the folder structure exactly):
- `index.html` — AXYL Digital & IT Solutions (the WOW Machine, root)
- `creatv/index.html` — CreaTV Media Group (all photos embedded)
- `crochet/index.html` — African Original Crochet Creations (all photos embedded)

Every picture lives inside the HTML files, so there is nothing else to upload.
Fonts load from Google when online and fall back gracefully offline.

## Option A — GitHub Pages (free, recommended, ~10 minutes)
1. github.com → free account → **New repository** named `axylstudio.github.io` (public).
   (Any other repo name also works; the sites then live at `/<repo-name>/...`.)
2. In the repo: **Add file → Upload files** → drag the THREE entries from this pack
   (`index.html`, the `creatv` folder, the `crochet` folder) → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch* → branch `main`, folder `/ (root)` → Save.
4. ±1 minute later, live:
   - https://axylstudio.github.io/
   - https://axylstudio.github.io/creatv/
   - https://axylstudio.github.io/crochet/
5. Put those URLs in every bio, GBP website field and email signature.

## Option B — Netlify Drop (no repo at all, ~2 minutes)
1. app.netlify.com/drop → drag THIS FOLDER (the one containing index.html) onto the page.
2. Instant `*.netlify.app` URL; rename the subdomain to `axylstudio` in site settings.
   The /creatv/ and /crochet/ sub-paths come along automatically.

## After go-live
- Google Search Console: add property → verify with HTML tag → submit all three URLs.
- CreaTV's WhatsApp (082 446 3834) and the graduation prices are already baked into his site;
  mom's site still shows "number lands at intake" until her intake lands — re-run
  `website/crochet/render_crochet.py` after setting her WA constant, then re-upload that one file.
- When CIPC registration lands: update footers with the registered company name.
- When funding lands: buy the `.co.za` domain (±R100–150/yr) and add it as a custom domain;
  old links keep working via redirects.

## Editing later
Each site regenerates from its render script in the workspace
(`website/creatv/render_creatv.py`, `website/crochet/render_crochet.py`,
`website/index.html` hand-edited) — re-upload only the file that changed.
