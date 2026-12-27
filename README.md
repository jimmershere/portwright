# portwright.io

Source + deploy pipeline for the **portwright.io** static site (private).

**Site build (2026-10):** `public/` holds the new Portwright studio site — a
TanStack Start/React SSR build authored in Grok App Builder, mirrored from the
draft host, then adapted for self-hosting: Grok builder hooks stripped
(extensions.js, project metas), PWA manifest rebranded, draft banners removed
from both SSR HTML and the hydration bundle, absolute URLs rewritten to
portwright.io, and JSX-cased attributes (charSet/crossOrigin/playsInline)
lowercased for htmlhint. Each route ships as `route/index.html`; nginx's
`try_files $uri $uri/ $uri.html` serves it with no config changes. The old
static site lives in git history and in `/root/portwright-backup-*.tar.gz` on
the droplet.

## Hand-written additions (2026-12)

Two things in `public/` are not part of the Grok build. Both are plain HTML on
purpose, so they need no source project and no change to the JavaScript bundle.

- **Announcement strip.** Every page starts its `<body>` with one
  `<aside data-site-alert="...">` holding a single link. It sits outside the
  React root, before the `<!--$-->` marker. React 19 skips elements it does
  not own in `<body>` when it hydrates, so the strip survives hydration and
  client-side navigation; this was checked in a real browser on all pages (no
  console errors). It uses only classes already in the site stylesheet. To
  change the message, edit the same `<aside>` in every `index.html`. To remove
  it, delete it from every `index.html`. A re-export from Grok App Builder will
  not contain it: add it back after mirroring.
- **`software/shiftmule-yard/`** (ShiftMule Yard, Oracle Linux, limited support
  for Solaris 11.4 and illumos since 2026-12-23, the AIX plan). A static page that links the site stylesheet and repeats the
  shell's header and footer by hand. It does **not** load the app bundle: the
  router has no such slug and would replace the page with its not-found view.
  Link to it with a plain `<a href>`, never a router link. If the header or
  footer changes in a new build, copy the change into this page. Its terminal
  panels are real output from the ShiftMule `lab/yard6` run of 2026-12-20 and,
  in the Solaris section, the `lab/sunos` run of 2026-12-21.

## Renamed: Local-81 is ShiftMule (2026-12-20)

The tool's page moved from `/software/local81` to `/software/shiftmule`. There
is still no source project, so the rename was made in the built output:

- The same text replacements were applied to the prerendered HTML **and** to
  the JavaScript (the product data in the main bundle, the software index
  chunk, the product-page chunk, and one line each in the capabilities and
  consulting chunks). Server HTML and client render must say the same thing or
  React logs a hydration error and re-renders.
- **Every JS chunk was given a new file name.** nginx serves `.js` with a
  seven-day cache, and chunks import each other by name, so an in-place edit
  would have left returning visitors running old code against new pages. If
  you ever edit a chunk by hand again, rename all of them and update the
  references in every `index.html` and in the chunks themselves.
- `software/local81/index.html` is now a small stub that forwards to the new
  page, so the old address works even without the server redirect. The real
  301s are in `ops/nginx-portwright-seo.conf`.
- The old emblem (`software/local81-emblem.png`) is gone from the repo. The
  deploy does not delete files, so anything removed here has to be removed on
  the droplet by hand.
- The old name appears nowhere in `public/`. It survives only as the path of
  the forwarding stub and in the redirect notes.
- One more place had to follow the rename, fixed later the same day: the
  router state embedded in `software/shiftmule/index.html` carries the route's
  match id, whose parts are separated by NUL bytes, so a plain text search for
  the old path misses it. With the old slug left there, the client did not
  recognise the server-rendered page whenever its script chunk arrived late,
  logged React error 418 and rebuilt the page. After any slug rename, check
  that id too.

## Triage on the software page (2026-12-20)

`/software` has a Triage section directly under ShiftMule. It was added by
hand, to both the prerendered `software/index.html` and the software chunk, as
the same markup twice: once as HTML and once as `jsx()` calls. Every chunk was
renamed again for the cache. Its figures come from the Proof page and its
one-page summary (`proof/load-test-3.pdf`, the soak of 2026-06-30) and from the
public repository `jimmershere/triage`; the dates and the description of the
work are Jimmer's. If the numbers on the Proof page change, change them here.

## Helm theme (2026-12-20)

The site's look was reworked without touching its markup. All of it is one
hand-written stylesheet, `public/assets/portwright-brass-v1.css`, loaded after
the export's own `styles-*.css`. The export's CSS sits in cascade layers and
the theme file is unlayered, so the theme wins without `!important`. Its
header comment lists what each part does. (The file kept its first name; an
earlier brass-and-navy draft of it was never deployed.)

- **Palette.** Carolina blue ground (`#7bafd4`), navy type, sand bands, with
  starfish orange, sea green and a little pink as accents, and brass fittings.
  The header, the footer and the Yard page's terminal panels stay navy.
- **Tokens.** The theme overrides the export's seven colour tokens
  (`--color-ink`, `-panel`, `-line`, `-steel`, `-paper`, `-amber`,
  `-amber-ink`) and `--font-display`. There are two sets: the default (day) on
  `:root`, and a night set scoped to `header.sticky`, `footer.border-t` and
  `pre.yd-term`. To shift the palette, change those first.
- **Text on the blue has to be dark.** Orange, green and pink do not reach
  readable contrast on Carolina blue, so they are used for buttons, stones,
  rules and tags, and small text there is navy. Keep it that way.
- **Drawings.** The ship's wheel with a gear and a jewel at its hub (large in
  the first screen, small on the wordmark and on each pipe run), the stones at
  card corners, the chain under the header, the gauge and the starfish on the
  footer are inline SVG data URIs in the `:root` block. URL-decode one to edit
  it. The wheels turn slowly and stop for `prefers-reduced-motion`.
- Three facts live in **both** the prerendered HTML and the main JS chunk and
  must match, or React logs a hydration error: the theme `<link>` (right after
  the export stylesheet), the Google Fonts URL (Zilla Slab replaced Barlow
  Condensed), and the `theme-color` meta (`#7bafd4`). The two hand-written
  pages (`shiftmule-yard`, the `local81` stub) carry the same link and font
  URL.
- Every JS chunk was renamed for the seven-day cache. CSS is cached the same
  way: once this file has been deployed, any later edit needs a new name
  (`-v2`) in every reference (each `index.html` and the main chunk, then
  rename the chunks).
- To go back to the old look, remove the theme link from the HTML and the main
  chunk and restore the font URL and `theme-color` (`#0c1218`). Nothing else
  depends on it.
- A Grok re-export will not contain any of this: add the link, the font URL
  and the `theme-color` back after mirroring.
- `favicon.svg` and the manifest colours were updated to match. `og.jpg` and
  `__grok/icon-180.png` still show the old palette.

## Madd Hatchery replaces Appearance Unlimited (2026-12-20)

Appearance Unlimited is gone from the site at Jimmer's instruction (the shop's
site is going offline). `/work` is now the Madd Hatchery customer page, the
three merch cards on the home page are Madd Hatchery products, and the
Portrender summary no longer names AU2 as a hand-off. One sentence on
`/consulting` that described the account as a shop now describes a farm.

- Same method as the other hand edits: the new `/work` content was written
  twice from one data set, as HTML in `work/index.html` and as `jsx()` calls in
  the work chunk, then every chunk was renamed for the cache.
- Media is in `public/mh/` (logo, six merch designs, one reel, two story
  cards, two banners) and `public/merch/` (the three home cards).
  `public/au/` and the three old `public/merch/*.png` files are deleted from
  the repo. **The deploy does not delete files**, so `/au/*` and the old
  `/merch/*.png` stay reachable on the droplet until removed there by hand.
- Figures on the page come from the live catalog at
  `https://maddhatchery.com/api/products` on 2026-12-20: 35 merch products in
  stock (26 tees, 5 stickers, 3 bottles, 1 mug), tees $24.81. "Ships free in
  the US" is the live site's own claim. If the catalog changes, change the
  page.
- Merch art is the 2026 drop art from the `maddhatch` repo
  (`public/assets/img/drop-2026/`) set on the site's parchment colour. The
  reel is ClemTock's `out/ads/maddhatchery-reel.mp4` re-encoded to 720p. The
  story cards and banners are Portrender renders of 2026-12-13. The page says
  these were cut for the farm; it does not say where or whether they ran.

## Facebook and Instagram linked (2026-12-20)

Jimmer supplied both addresses. They are in the footer's "Found" list on every
page (the site-shell chunk and each `index.html`, plus the hand-written Yard
page), on `/socials` as two cards under "Connected", and in the channels line
on the home page. The "Not linked" section of `/socials` and the footer line
saying they were not linked are gone. The two links are written out in the
chunks, not read from the socials table in the main chunk.

## The "who we are" reel on the home page (2026-12-27)

The home page has a band directly under the first screen: a heading, two
sentences, and a 25-second vertical reel that plays when clicked.

- Media is in `public/reel/`: `portwright-who-we-are.mp4` (720x1280, 2.6 MB,
  a web encode of the 1080x1920 master) and the poster
  `portwright-who-we-are.jpg` (the frame at 9.3 s). The reel is built on the
  workstation in `/app/clemtock/reels/portwright-who-we-are` (`bash build.sh`);
  it is not built here. To replace it, re-encode the master and overwrite both
  files under the same names, or use new names and change them in both places
  below.
- The `<video>` has `preload="none"` and a poster, so a visit downloads the
  poster only. The film is fetched when someone presses play.
- Same method as the other hand edits: the band was written twice from one
  text, as HTML in `index.html` and as `jsx()` calls in the home chunk
  (`routes-*.js`), then every chunk was renamed for the cache. It uses only
  classes already in the export stylesheet, and a `<figure>` so the theme's
  plate and stones apply; no CSS changed.
- The figures in the text (31 minutes, 34 cents in generation fees, four
  images, one music cue) are Jimmer's, from the build log of 2026-12-27. The
  34 cents counts the image renders and the music take that was used; a second
  take that was not used is outside it.
- Checked in headless Chromium before the pull request: no console or
  hydration errors on any route, the band drawn by the script after a
  client-side navigation is identical to the server HTML, the film is not
  requested until play, and it plays.

## Layout

```
public/                 # what ships to portwright.io (HTML + assets)
  ai-it-alerts.html     # AI/IT security alerts editorial page
  assets/portwr-clem.png
tools/security-check.py # stdlib static security scan
.htmlhintrc             # HTML validation rules
.github/workflows/publish.yml
```

## Pipeline (`.github/workflows/publish.yml`)

```
push / PR to main
   ├─ validate   (htmlhint — syntactically correct?)
   └─ security   (tools/security-check.py — secrets / mixed-content / js: URIs)
                  ... continuous feedback; these NEVER deploy.

YOU click "Run workflow" (Actions → Publish portwright.io)   ← the gate
   ├─ validate   (re-run)
   ├─ security   (re-run)
   └─ deploy     rsync public/ → portwright.io droplet over SSH
```

- **You are the gate.** Deploy runs *only* on a manual trigger, so nothing
  publishes until you choose to. Because deploy depends on validate + security,
  a manual run still re-checks first — a change ships only when it is
  syntactically correct, clean, **and** you said go.
- Push/PR runs execute validate + security only — they never deploy.
- Deploy **skips gracefully** until the secrets below exist, so the pipeline is
  green from day one.

> Note: this manual gate is used because the repo is **private on the free
> plan**, where GitHub's "Approve and deploy" *environment* gate isn't
> available. On GitHub Pro this can be upgraded to that click-to-approve pause.

## One-time setup — repository secrets

Settings → Secrets and variables → Actions → **New repository secret**:

| Secret | Required | Meaning |
|---|---|---|
| `PORTWRIGHT_HOST` | yes | Droplet hostname or IP |
| `PORTWRIGHT_SSH_KEY` | yes | **Private** SSH key for the droplet (PEM) |
| `PORTWRIGHT_USER` | no | SSH user (default `root`) |
| `PORTWRIGHT_PATH` | no | Web root (default `/var/www/portwright`, the nginx docroot) |
| `PORTWRIGHT_KNOWN_HOSTS` | recommended | Pinned `known_hosts`; else `ssh-keyscan` (TOFU) |

## Search indexing

`public/robots.txt` and `public/sitemap.xml` ship with the site, and every page
has a `<link rel="canonical">` to its https apex address with no trailing slash.
The matching server-side redirects (www and trailing-slash to apex, old
`/local81` and `/software/local81` to `/software/shiftmule`) are in `ops/nginx-portwright-seo.conf` and are
applied by hand on the droplet, not by this pipeline.

## Local checks

```bash
npx --yes htmlhint --config .htmlhintrc "public/**/*.html"
python3 tools/security-check.py
```
