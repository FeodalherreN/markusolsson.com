# Worklog

## 2026-12-31 — Ulna combat screenshots

- Replaced the two gameplay links with a keyboard-accessible image viewer.
  Updated the project copy, sharing descriptions and no-script gallery link.
- Captured Cinderwake in the dunes from `jaktlag-20261229/01-jaktlag.mp4`
  at 3.34 s (1280×800) and Urr the Hollow Voice from
  `bossar-20261229/02-varldens-bossar.mp4` at 23.54 s (1040×650).
  Both frames exclude the playtest captions.
- Lint and the production build passed. Tested image loading, touch controls,
  keyboard navigation and focus return in Chromium and WebKit at 320–1440 px.

## 2026-12-22 — Ulna on the portfolio

- Replaced the five-road illustration with the Stonebrook scene and wordmark
  from the Ulna website (ulna-web commit `e0d5461`). The portrait card and
  project banner share one responsive image.
- Linked two gameplay stills to their matching clips and added a link to the
  world atlas. Updated the project description and 1200×630 sharing image.
- Checked the production build in Chromium and WebKit from 320 to 1440 px
  and played both clips from the portfolio links.

## 2026-07-28 — Portfolio refresh

- Reworked the visual system around a stronger editorial hero, retained the
  portrait, and gave Ulna a more immersive featured-project presentation.
- Corrected the phone-sized hero hierarchy so the introduction comes first,
  followed by a compact portrait and Ulna row; tightened mobile navigation and
  vertical spacing without changing the desktop composition.
- Replaced the original Ulna gallery with current, publish-ready world art and
  gameplay captures from the official Ulna site.
- Rebuilt the experience timeline with semantic project-owned markup and
  improved scanning on desktop and mobile.
- Tightened the hero, About, Experience, Skills, and footer copy without
  changing roles, employers, dates, clients, or technology claims.
- Updated every Ulna link to <https://playulna.com/>.
- Added a new personal monogram favicon set and a new 1200×630 social preview.
- Expanded structured data with `WebSite`, `Person`, and `VideoGame` entities;
  refreshed the search/social copy, manifest, and sitemap date.
- Kept the Vue 2 and Azure Static Web Apps pipeline unchanged; verified the
  production build at 375 px, 768 px, and 1440 px with no horizontal overflow.

## 2026-07-13 — Original portfolio pass

### Ulna project

- Added a first-class Selected Work section and linked it from the primary
  navigation and hero.
- Presented Ulna as an actively developed 2D isometric MMORPG with its system
  boundaries made explicit: Rust and Bevy ECS for the engine and authoritative
  multiplayer server, Lua for content scripting, Python for deterministic
  generation and validation tooling, and Next.js on Vercel for the companion
  site.
- Added a prominent link to the Ulna site, now available at
  <https://playulna.com/>.
- Selected recent 1280×800 Stonebrook Market and Ashen Seal gameplay captures
  from the read-only Ulna review output, copied them into this repository, and
  converted them to optimized WebP assets (approximately 240 KB and 168 KB).

### Copy

- Reworked the hero and About copy around full-stack delivery, solution
  architecture, technical leadership, enterprise .NET work, and systems
  development.
- Tightened every experience entry without changing roles, companies, dates,
  clients, or technology claims.
- Replaced the empty Skills placeholder with a factual summary drawn from the
  existing experience history and the Ulna stack.
- Updated footer text and link labels to be more specific.

### Presentation

- Rebuilt the header as a compact identity/navigation area and added an
  optimized 36 KB WebP portrait while retaining the typographic identity mark.
- Moved Ulna directly below the hero so it reads as the flagship project.
- Introduced a consistent SCSS token system for color, type, spacing, radii,
  shadows, and responsive containers.
- Refined the dark palette, contrast, typography scale, focus states, buttons,
  cards, project gallery, timeline, skills grid, and footer.
- Removed the external Google font and Bootstrap stylesheet; the site now uses
  a fast system-font stack and its own SCSS only.
- Added reduced-motion handling and native dark color-scheme support.
- Verified layouts at 375 px, 768 px, and 1440 px without horizontal overflow.

### SEO and semantics

- Added a complete title, description, canonical URL, Open Graph metadata,
  Twitter card metadata, and a real 1200×630 social preview image using an Ulna
  gameplay capture.
- Replaced the default favicon with SVG, ICO, 32×32 PNG, Apple touch, 192×192,
  and 512×512 variants plus a web manifest.
- Added JSON-LD entries for Markus Olsson (`Person`) and Ulna
  (`SoftwareApplication`).
- Kept and verified `robots.txt`; corrected the sitemap namespace and added a
  last-modified date.
- Verified a single `h1`, ordered heading levels, section labels, descriptive
  links, and alt text for every content image.
- Expanded the initial `index.html` fallback with the essential name, role,
  Ulna description, and direct Ulna/GitHub links.
- Documented the client-rendering tradeoff in `README.md`.

### Validation

- Used Node 16.20.2 and npm 8.19.4, matching `.nvmrc` and the deployment
  workflow.
- `npm run lint` passes.
- `npm run build` passes without build warnings and produces the existing
  deployable `dist/` structure expected by Azure Static Web Apps.
- Verified the production output through a local HTTP server: all sections and
  images render, navigation anchors work, the browser console is clean, SEO
  assets return HTTP 200 with correct content types, and the Ulna site returns
  HTTP 200.
- Left `.github/workflows/blank.yml` unchanged; it continues to install with
  `npm ci`, build with Node 16, and upload `dist/`.

### Deferred recommendations

- The live Ulna site currently emits `https://ulna.gg` as its canonical and
  Open Graph URL when served from `playulna.com`. Correct that setting in the
  Ulna repository and redirect alternate hostnames to the preferred domain.
- Full build-time prerendering was not added. A browser-backed prerender step
  would introduce a Chromium dependency and additional failure modes into the
  current Vue CLI 4 / Node 16 deployment pipeline. The static fallback covers
  essential discovery without changing deployment behavior.
- A future migration to a modern statically rendered framework would make the
  complete portfolio available in the initial HTML response and is preferable
  to layering more build tooling onto this Vue 2 application.
- A separate dependency-upgrade project is recommended for Vue, Vue CLI, Node,
  and the legacy transitive dependency tree. It was intentionally kept out of
  this presentation and content pass.

### Pre-existing worktree state

- `package-lock.json` was already deleted in the local worktree when this work
  began. That user-owned deletion was preserved and was not included in these
  commits. The committed deployment history still contains `package-lock.json`,
  which the existing `npm ci` workflow requires.
- `src/assets/portrait.png` was also initially deleted, but that removal was
  later confirmed to be unintentional. The original is restored and retained;
  the page uses a smaller optimized WebP derivative.
