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
- **`software/shiftmule-yard/`** (ShiftMule Yard, Oracle Linux, the Solaris and
  AIX plan). A static page that links the site stylesheet and repeats the
  shell's header and footer by hand. It does **not** load the app bundle: the
  router has no such slug and would replace the page with its not-found view.
  Link to it with a plain `<a href>`, never a router link. If the header or
  footer changes in a new build, copy the change into this page. Its terminal
  panels are real output from the ShiftMule `lab/yard6` run of 2026-12-20.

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

## Triage on the software page (2026-12-20)

`/software` has a Triage section directly under ShiftMule. It was added by
hand, to both the prerendered `software/index.html` and the software chunk, as
the same markup twice: once as HTML and once as `jsx()` calls. Every chunk was
renamed again for the cache. Its figures come from the Proof page and its
one-page summary (`proof/load-test-3.pdf`, the soak of 2026-06-30) and from the
public repository `jimmershere/triage`; the dates and the description of the
work are Jimmer's. If the numbers on the Proof page change, change them here.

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
