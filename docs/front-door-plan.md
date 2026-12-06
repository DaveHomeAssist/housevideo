# housevideo.app → venue-onboarding front door: plan

Prepared Dec 6 2026 (ET) by the housevideo lane. **Planning only.** Nothing merged, deployed, re-run, or DNS-changed. Nothing touched on wst.housevideo.app or the content of walk / camera-sim.
Dave's brief (Dec 6 2026): *"Housevideo.app should become the frontdoor for the sales effort to onboard new venues to the ecosystem. FMP specific data currently there should migrate if unique to the fmp.housevideo.app subdomain, similar to the wst.housevideo.app situation."*

Branch: `matrix/front-door-plan` on `DaveHomeAssist/housevideo` (mockup at `plan/front-door/index.html`, this plan at `docs/front-door-plan.md`). It is not on `main`, so no Pages deploy.
Screenshots: `/home/box/Dave/matrix-sbd/housevideo-1206/screenshots-live/` and `screenshots-mockup/`.

## 0. Findings that change the plan

1. **`DaveHomeAssist/housevideo` is a generated mirror.** README: "Do not edit files here." `DaveHomeAssist/system-by-dave` (`scripts/domain-sites.json`, `scripts/stage_domain_sites.mjs`, `scripts/publish_domain_site.sh`, `docs/domain-sites.md`) overwrites everything except `.github/` and `README.md` on every release. Real implementation must land in **system-by-dave**, not in housevideo. The branch here is a review artifact only. Last publish: `a190778233ce`, 2026-12-01.
2. **The walk already moved out, and that is the pattern to copy.** `walk.housevideo.app` = repo `DaveHomeAssist/housevideo-walk` (GitHub Pages, CNAME file `walk.housevideo.app`, DNS `walk CNAME davehomeassist.github.io.`), site id `housevideo-walk` in `domain-sites.json`, with `movedTo` migration stubs at the old `housevideo.app/fmpwalk/` and `/fmp-walk/` routes (noindex, canonical, meta refresh + JS redirect keeping query/hash, saved-data transfer offer).
3. **wst is NOT the same hosting pattern.** `wst.housevideo.app` is a CNAME to `custom-domains.chatgpt.site` (Cloudflare, ChatGPT-hosted; source private repo `frozen-workspace` / sbd `apps/projctl`). It shares only the idea of "own subdomain per venue". For fmp. the GitHub-Pages walk pattern is the right mirror.
4. **`fmp.housevideo.app` does not exist yet**: DNS NXDOMAIN (checked via Cloudflare DoH; the box's own resolver returns a sandbox address 198.18.0.1 for every name so don't trust `getent` here), TLS fails. Nothing to break, nothing to migrate from.
5. **`/walk` is a 404 today.** The real paths are `/fmp/walk/` (redirect page → `walk.housevideo.app/fmpwalk/`), `/fmpwalk/`, `/fmp-walk/` (stubs → walk.). `/camera-sim` 301s to `/camera-sim/` and works. Apex `/` is a meta+JS redirect to `/fmp/`, so **today housevideo.app *is* the FMP hub**.
6. **Browser data is per origin.** FMP, Camera Shading Practice and the camera sim keep data in localStorage (`fmp*`, `shader.practice.*`, `fmp.training.v1`, `fmpCameraSim.*`) and IndexedDB `fmpPhotosV1`. Moving to `fmp.housevideo.app` strands it unless the existing transfer machinery (`transfer.html`, `js/domain-*.js`) is pointed at the new origin.
7. **Pages that look "general" are tied to `/fmp/`.** `switcher/guide/` loads CSS/JS from `/fmp/models/assets/*`, `/fmp/theme.js`, `/fmp/models/vendor/three.global.min.js`. Redirect stubs cannot serve CSS/JS, so this breaks the moment `/fmp/` leaves the apex. Shading Practice shares training memory with the FMP tools (`shader/fmp-training.js`).

## 1. Inventory of housevideo.app today (repo 452 commits, 143 files published, 35 MB)

DNS: `housevideo.app` A 185.199.108/109/110/111.153 (GitHub Pages), `www` CNAME `davehomeassist.github.io.` (301 → apex), NS Namecheap (`dns1/2.registrar-servers.com`), MX Namecheap email-forward. Pages: custom domain `housevideo.app`, HTTPS enforced, cert covers apex + www, expires 2027-02-15, `build_type: workflow`.

| # | Part | Files | Mark | Reason |
|---|------|-------|------|--------|
| 1 | `/` (index.html: redirect to `/fmp/`) | 1 | **General – replaced** | Becomes the front door. |
| 2 | `/fmp/` hub: operator workflow, 4 camera positions (`/fmp/camera/*`), `/fmp/build/` build & strike, `/fmp/guide/` bowl camera guide, `/fmp/house/` house board (+ CSV, site plan), `/fmp/gear/`, `/fmp/rig/`, `/fmp/ptz/` (+ SuperJoy guide), `/fmp/models/*` (ATEM HD8 ISO, CCU4, P240, three.js vendor), `fmp/*.js,css`, social card | 88 (17 HTML, 9.6 MB) | **FMP-specific → fmp.** | Freedom Mortgage Pavilion positions, house, bowl, rack. Owner: Genlock. |
| 3 | `/fmp/walk/` | 1 | **FMP-specific, already moved** | Redirect to `walk.housevideo.app/fmpwalk/`. Keep. |
| 4 | `/fmpwalk/`, `/fmp-walk/` | 2 | **FMP-specific, already moved** | Migration stubs → walk. (walk repo is separate). Keep until Dave retires old links. |
| 5 | `/fmp-index/` | 1 | **FMP-specific** | Old alias → `/fmp/`. Re-point to fmp. |
| 6 | `/camera-sim/` (+ offline single-file copy, og.png) | 7 (2 HTML, 2.3 MB) | **FMP-specific → fmp.** (Genlock owns) | Simulator is "BirdDog P240 · Camera 4 · catwalk" with an "approximate venue"; links to `/fmp/ptz/`; data keys `fmpCameraSim.*`. |
| 7 | `/shader/` + `/shader/practice.html` (+ worker, `fmp-training.js`) | 9 (2 HTML) | **FMP-coupled → fmp.** | Shares `fmp.training.v1` with FMP tools; deep-links `/fmp/rig/`, `/fmp/models/ccu4.html`. Has the only service worker (scope `/shader/`). |
| 8 | `/switcher/`, `/switcher/guide/` (+ offline guide) | 4 (3 HTML, 1.1 MB) | **Equipment reference, FMP-coupled → fmp.** (candidate to promote later) | Guide hot-loads `/fmp/*` CSS/JS; links `/fmp/house/#rack`. Content itself (ATEM HD8 ISO) is general. |
| 9 | `/ursa-broadcast-g2/` | 1 | **Equipment reference, lightly coupled → fmp.** (candidate to promote later) | Only links into `/fmp/rig/`, `/fmp/house/`. |
| 10 | `/backfocus/` (+ share image) | 2 | **Equipment reference, lightly coupled → fmp.** (candidate to promote later) | One link to `/fmp/`. |
| 11 | Shared chrome: `css/` (style, av-theme, fonts, sbd-public-nav, domain-move), `fonts/`, favicons, apple-touch-icon | ~15 | **General – stays, reused by front door** | The front-door mockup uses `/css/fonts.css` + the same tokens. Each site gets its own copy when staged. |
| 12 | Plumbing: `transfer.html`, `js/domain-*.js`, `404.html`, `robots.txt`, `sitemap.xml`, `CNAME`, `source.json`, `.nojekyll`, `.github/workflows/pages.yml` | ~14 | **General – stays, edited** | `transfer.html` and `domain-transfer-config.js` must now describe "move my saved FMP data to fmp."; `404.html` copy says "not part of FMP Video Operations"; sitemap lists only reference pages; robots disallow lines are all FMP paths. |

Only six pages are indexable (`index, follow`): `/switcher/`, `/switcher/guide/`, `/shader/`, `/shader/practice.html`, `/ursa-broadcast-g2/`, `/backfocus/` (the sitemap lists exactly these). Everything under `/fmp/` and `/camera-sim/` is noindex.

Contact email: the only address anywhere in the repo is `avbydave@gmail.com` (the FMP Gmail-send sender in `fmp/mail.js`). `DaveRobertson9353@gmail.com` does not appear.

Other repos/hosts: `walk.housevideo.app` (`housevideo-walk`, GitHub Pages, live, HTTP 200), `wst.housevideo.app` (ChatGPT-hosted, HTTP 200, noindex, nofollow – untouched), `avbydave.com` (`avbydave`).

Live screenshots (1440×900 and 390×844, full page): see §6.

## 2. Front-door design

Style reuse: warm paper `#eee8df`/`#fffcf7`, rust `#9e432b`, DM Serif Display headings, DM Sans body, JetBrains Mono kickers, 14px cards, dark mode via `prefers-color-scheme`. CSP-locked static HTML, no JS, skip link, 44px targets, no horizontal overflow at 390.

Page structure (`plan/front-door/index.html`):
1. Sticky header: House Video wordmark, anchors, **Talk to Dave** → `mailto:avbydave@gmail.com?subject=House%20Video%20venue%20onboarding`.
2. Hero: "Bring your venue into the House Video system." + one-paragraph pitch + two CTAs (email Dave / see venues live).
3. **What it is**: four parts that exist today (house reference, operator workflows, preshow walk, crew workspace).
4. **What a venue gets**: proposed scope list, with dashed placeholders for scope, number of positions, support terms. **Pricing is a placeholder; no number published.**
5. **How onboarding works**: four steps (hello → survey → build → handoff), flagged as a proposed process.
6. **Venues**: cards → `https://fmp.housevideo.app/` (+ preshow walk link to `walk.housevideo.app/fmpwalk/`), → `https://wst.housevideo.app/`, and a dashed "Your venue" card with the mailto.
7. CTA band: mailto + the address in text.
8. Footer: "by AV by Dave" → avbydave.com, contact `avbydave@gmail.com`.

Rules followed: only `avbydave@gmail.com`; no prices, venue names beyond the two live ones, testimonials, timelines or commitments invented; every guess is in a dashed `[ ]` box; a black "MOCKUP" banner and `noindex,nofollow` must be removed at ship.

Caveats to resolve with Dave: the `fmp.` card link is dead until DNS exists; the WST card links a site that is `noindex,nofollow` (Projectionist's call whether to showcase); hero/scope/process copy is a draft.

How it ships: add a source dir in system-by-dave (e.g. `housevideo-home/index.html`) and set `landingPage` plus `home: "/"` on the `housevideo` site, the same mechanism `avbydave` uses (`landingPage: "av-home/index.html"`).

## 3. Migration plan

### 3.1 Where fmp.housevideo.app lives
**New repo `DaveHomeAssist/housevideo-fmp`** (GitHub Pages, workflow deploy), mirroring `housevideo-walk`: new site id `housevideo-fmp` in `scripts/domain-sites.json`, deploy-key secret `HOUSEVIDEO_FMP_DEPLOY_KEY`, published by `publish_domain_site.sh` before the apex changes. Same-repo subfolder is not an option: GitHub Pages serves one custom domain per repo, and `housevideo` already owns `housevideo.app`.

**Keep the `/fmp/` path prefix on the new host first** (`fmp.housevideo.app/fmp/...`, bare host redirects to `/fmp/`), exactly like walk kept `/fmpwalk/`. Then every root-relative link (`/fmp/...`, `/css/...`) keeps working and redirects are a 1:1 host swap. Dropping the prefix later is cosmetic and is a separate, bigger rewrite.

Moves to fmp.: `fmp/`, `fmp-index/`, `camera-sim/`, `shader/`, `switcher/`, `ursa-broadcast-g2/`, `backfocus/` (rows 2, 5–10). It also needs its own copy of `css/`, `fonts/`, favicons, `transfer.html`, `404.html`, robots, sitemap, CNAME (the stager already writes those per site).

### 3.2 DNS (needs Dave's yes; Sentinel watches)
Registrar/DNS host: Namecheap (`dns1.registrar-servers.com`).

| Type | Host | Value | TTL |
|------|------|-------|-----|
| CNAME | `fmp` | `davehomeassist.github.io.` | Automatic |

Same target as the existing `walk` and `www` records. No existing `fmp` record, no conflict with apex A records. No change to apex A/MX/TXT.
Optional hardening: verify `housevideo.app` at account level in GitHub Pages (TXT `_github-pages-challenge-DaveHomeAssist.housevideo.app`, none today).

### 3.3 GitHub Pages changes (all need Dave's EXECUTE)
Order matters, so the name is never pointing at an unclaimed Pages site (takeover risk) and the release gate does not stop:
1. Create `DaveHomeAssist/housevideo-fmp`, copy the walk repo's `.github/workflows/pages.yml` and README shape, add a deploy key and the `HOUSEVIDEO_FMP_DEPLOY_KEY` secret in system-by-dave.
2. system-by-dave: add the `housevideo-fmp` site to `domain-sites.json`; stager writes `CNAME` containing `fmp.housevideo.app`; first publish.
3. In the new repo's Pages settings set custom domain `fmp.housevideo.app` (also writable via API).
4. Add the DNS CNAME above. Wait for the certificate (typically minutes to about an hour), then enforce HTTPS.
5. Confirm `https://fmp.housevideo.app/fmp/` serves and matches the staged `source.json` digest. The publish script already fails the release on missing DNS/TLS before touching redirects.
6. Only then publish the apex change (front door plus redirect stubs).

Draft `domain-sites.json` change (untested, for review):
```jsonc
{ "id": "housevideo", "name": "House Video", "domain": "housevideo.app",
  "home": "/", "landingPage": "housevideo-home/index.html",
  "pages": [],
  "movedTo": { "fmp/": "housevideo-fmp", "fmp-index/": "housevideo-fmp", "camera-sim/": "housevideo-fmp",
               "shader/": "housevideo-fmp", "switcher/": "housevideo-fmp",
               "ursa-broadcast-g2/": "housevideo-fmp", "backfocus/": "housevideo-fmp",
               "fmpwalk/": "housevideo-walk", "fmp-walk/": "housevideo-walk" } },
{ "id": "housevideo-fmp", "name": "FMP Video Operations", "domain": "fmp.housevideo.app",
  "repository": "DaveHomeAssist/housevideo-fmp", "deployKeySecret": "HOUSEVIDEO_FMP_DEPLOY_KEY",
  "home": "/fmp/", "pages": ["fmp/","fmp-index/","camera-sim/","shader/","switcher/","ursa-broadcast-g2/","backfocus/"],
  "robotsDisallow": ["/404.html","/transfer.html","/fmp-index/","/fmp/","/camera-sim/"],
  "robotsAllow": ["/fmp/$","/fmp/*/$","/fmp/*.html$","/camera-sim/$","/camera-sim/*.html$"],
  "storage": { "keys": ["shader.practice.session.v1","shader.practice.theme.v1"], "prefixes": ["fmp"], "indexedDB": ["fmpPhotosV1"], "revision": 3 } }
```
`movedTo` today stubs a route's own `index.html`; it must be extended to stub every HTML file in a moved tree (≈31 files, below) plus a `/fmp/` catch-all in `404.html`. `keepPreviousAssets: ["camera-sim"]` on the current housevideo site must be reviewed (it exists so earlier camera-sim bundles keep working).

### 3.4 Redirect plan (GitHub Pages cannot send 301s)
Use the repo's own pattern: static noindex stub with `<link rel=canonical>` to the new URL, `meta refresh`, and JS `location.replace(newOrigin + path + search + hash)`, plus the saved-data transfer offer when the browser has FMP keys.

| Old URL (housevideo.app) | New target |
|---|---|
| `/` | front door (no redirect) |
| `/fmp/` and every page under it: `camera/`, `camera/{catwalk,front-of-house,pit-center,pit-stage-left}/`, `build/`, `guide/`, `house/`, `gear/`, `rig/`, `ptz/`, `ptz/SuperJoy-G1-Interactive-Guide.html`, `models/{atem-hd8-iso,ccu4,p240}.html` | same path on `https://fmp.housevideo.app` |
| `/fmp/walk/`, `/fmpwalk/`, `/fmp-walk/` | already `https://walk.housevideo.app/fmpwalk/` (keep) |
| `/fmp-index/` | `https://fmp.housevideo.app/fmp/` |
| `/camera-sim/` (+ `/camera-sim` 301, offline copy) | `https://fmp.housevideo.app/camera-sim/` (see 3.6) |
| `/shader/`, `/shader/practice.html` | same path on fmp. |
| `/switcher/`, `/switcher/guide/`, offline guide | same path on fmp. |
| `/ursa-broadcast-g2/`, `/backfocus/` | same path on fmp. |
| `/walk` (404 today) | optional: new stub → `walk.housevideo.app/fmpwalk/` |
| any other `/fmp/**` path | `404.html` JS maps `/fmp/*` → fmp. host (status stays 404; noindex) |
| non-HTML under old paths (CSV, images, JS) | not redirected; only pages reference them. Keep `fmp/fmp-social-card.png` and `camera-sim/og.png` on the apex for already-shared link previews. |

Also: (a) the old `shader/practice-worker.js` is registered at scope `/shader/` on the apex; it must be replaced by a **retiring worker** (like systembydave's `av-suite-worker.js`) or returning users keep seeing cached pages; (b) `systembydave.com/fmp/*` stubs currently point at `housevideo.app/fmp/*`, which would become a two-hop chain: re-point them straight to fmp. in the stager; (c) apex `robots.txt` drops the FMP rules and `sitemap.xml` drops the six reference URLs, both move to fmp.; (d) the stubs' saved-data transfer needs `sourceOrigins` to include `https://housevideo.app` on the fmp. site.

### 3.5 Hard-coded absolute links that will break or need rewriting
- **Canonical / og:url / og:image in every moved page**: 32 files hold `https://housevideo.app/...`, 92 of those are `.../fmp/...` (canonical, og:url, `fmp-social-card.png`). They keep working through stubs but would claim the wrong canonical host; the stager's `cutover` rewrite handles host swaps and must learn about the new site.
- **`fmp/camera-core.js`**: `REFERENCES` defaults at lines 20–23 (`https://housevideo.app/backfocus/`, `/fmp/gear/#g2`, `/fmp/build/`, `/fmp/ptz/`) and **line 186, a hostname allowlist `['housevideo.app','app.notion.com']`**. `fmp.housevideo.app` is rejected by that check until added. Genlock's code; flag it.
- **`switcher/guide/index.html`** loads `/fmp/...` CSS/JS (hard breakage if switcher stays on the apex and `/fmp/` leaves).
- `camera-sim/index.html` + offline copy, `fmp/index.html`, `fmp/ptz/index.html`: absolute `https://housevideo.app/camera-sim/` and `/fmp/ptz/`.
- `fmp/index.html`, `fmp-index`, `fmp/walk`: absolute `https://walk.housevideo.app/fmpwalk/` (fine, unchanged).
- **system-by-dave**: `apps/fmp-camera-sim/src/app/links.ts` (`SUITE_ORIGIN`), `apps/fmp-camera-sim/index.html` (canonical/og), `scripts/probe_camera_sim.mjs`, `verify_fmp_release.js`, `probe_switcher_guide.mjs`, `shader_practice_worker.test.js` (`SCOPE`), `apps/equipment-lab/src/splash.ts`, `make_camera_sim_og.mjs`; and `fmp-suite`'s exporter constants `PUBLIC_CAMERA_ROOT` / `PUBLIC_WALK_ROOT` (owned by fmp-suite).
- **External config**: the FMP Gmail send uses Google OAuth client `1055607889332-6seksmcrl…` and `fmp/notion-config.js` calls the Cloud Run Notion API; both need `https://fmp.housevideo.app` added to the authorized JavaScript origins / `FMP_ALLOWED_ORIGINS` (the walk cutover needed the same; docs gate it on `HOUSEVIDEO_WALK_AUTH_VERIFIED`). Without it FMP email/Notion save fail on the new host.
- **Printed/QR/bookmarked links and shared URLs** to `housevideo.app/fmp/...` rely on the stubs; keep stubs permanently.
- wst: a grep of system-by-dave found no WST page linking `housevideo.app/fmp` or `/camera-sim/`, so no change needed for Projectionist (re-check before ship).

### 3.6 Open sequencing
Phase 1: stand up fmp. (repo, Pages, DNS) with a full mirror, no apex change. Phase 2: apex swap (front door + stubs + retiring worker + transfer). Phase 3: update absolute links / canonicals, retire chains. camera-sim could stay on the apex untouched in phase 2 (zero risk, but its `/fmp/ptz/` links then hop through a stub); recommend moving it with FMP in phase 2, coordinated by Sgt Pepper with Genlock.

### 3.7 Verification (before any apex change)
Playwright crawl of every row in 3.4 on old host (stub → new, query + hash preserved), fmp. pages load with no console errors/CSP violations, saved-data transfer round-trip with a fixture profile (localStorage + `fmpPhotosV1`), `verify:domain-sites` and `manifest:housevideo` pass, OAuth/Notion origins confirmed, Sentinel watching the new CNAME.

## 4. Roles / who does what
- housevideo lane (me): plan, mockup, system-by-dave config PR once Dave says go (branch only).
- Genlock (via Sgt Pepper): approves moving FMP content, camera-sim, `camera-core.js` allowlist; do not edit content from here.
- Projectionist: owns wst.housevideo.app; only decision needed is whether the public card may link it.
- Dave's own EXECUTE: create repo/secret, Pages custom domain, DNS record, any merge/deploy.

## 5. Open questions for Dave
1. Move **all** of rows 2, 5–10 to fmp. (recommended), or promote the three equipment references (ATEM HD8 ISO guide, URSA Broadcast G2, Back Focus) to the front door as a general "reference library" (they are the only indexed pages)? Promoting means decoupling `switcher/guide` from `/fmp/` assets first.
2. camera-sim: move in phase 2 with FMP (recommended) or leave on the apex?
3. Keep the `/fmp/` path prefix on the new host (recommended) or clean URLs (`fmp.housevideo.app/camera/...`)?
4. Is walk to stay on `walk.housevideo.app`, or fold under fmp. later?
5. May the front door link WST publicly? (`noindex,nofollow` today, owned by Projectionist.)
6. Offer content: approve or rewrite the "what a venue gets" list and the four onboarding steps; **pricing, timeline, support terms, venue names, testimonials: none provided, all placeholders.**
7. Is `avbydave@gmail.com` the only CTA everywhere (including `mailto:` subject line "House Video venue onboarding")? Is a form wanted later (forms need a backend and a CSP change)?
8. Brand name on the front door: "House Video" (used in the mockup) vs keeping "FMP Video Operations" title on the apex.
9. DNS yes for the `fmp` CNAME, and who updates Google OAuth origins and `FMP_ALLOWED_ORIGINS`?
10. Should `/walk` get a stub to the walk site (404 today)?

## 6. Screenshots
`/home/box/Dave/matrix-sbd/housevideo-1206/screenshots-live/` (full page, `-desktop` 1440×900 viewport, `-mobile` 390×844): `home` (apex, lands on /fmp/), `fmp-hub`, `camera-sim`, `fmp-walk-redirect` (lands on walk.housevideo.app), `walk-subdomain`, `shader`, `switcher`, `ursa`, `backfocus`, `fmp-house`, `not-found-walk` (`/walk` 404). wst.housevideo.app was not screenshotted (not ours).
`/home/box/Dave/matrix-sbd/housevideo-1206/screenshots-mockup/`: `front-door-desktop.png`, `front-door-mobile.png` (full page), `fold-1440.png`, `fold-390.png` (first viewport).
