# CineCanon QA Sweep — 2026-12-14

**Scope:** Code-static analysis of `https://cinecanon.com`, repo at `/home/user/bts`, branch `master`.
**Method note:** The live production host `cinecanon.com` is not reachable from this session's network
(proxy returns HTTP 403 for that host). All findings are derived from static analysis of the
Next.js app-router source tree, comparison with the two prior live-crawl reports dated 2026-05-20
and 2026-05-21, and git log since those sweeps. Live HTTP status codes could not be re-verified;
carry-over issues from previous reports are flagged as "unverified (assumed persistent)".

---

## Summary

| Metric | Value |
|---|---|
| Public page routes identified in repo | ~167 (`page.tsx` files, excluding admin) |
| Sitemap segments | 5 (core, films, crew, gear, vfx) |
| Prior full crawl (2026-05-21) status | 13,104/13,116 sitemap URLs returned 2xx |
| **P0 — Broken** | **2** |
| **P1 — Degraded** | **7** |
| **P2 — Polish** | **5** |

The site's core pages and all five sitemap segments remain structurally sound per the last crawl.
The primary new defect introduced since May 2026 is a broken logo URL in production JSON-LD
(commit `56ed559`, June 19 2026). Persistent issues from the prior sweep — 1,702 broken
`/_next/image` URLs and 36 console statements in production page code — are still present
in the codebase.

---

## P0 — Broken

### P0-1: Organization.logo URL is a 404 (broken structured data)

**File:** `apps/web/app/page.tsx:133`
**Introduced:** Commit `56ed559` (2026-06-19 — "SEO/AEO/GEO: enrich Organization schema")

The homepage's `WebSite` JSON-LD block sets:

```
logo: siteUrl() + '/icon-512.png',
```

No file at `/icon-512.png` exists anywhere in the repository. The Next.js App Router
icon convention generates `/icon.svg` (from `app/icon.svg`) and `/apple-icon.png`
(from `app/apple-icon.tsx`, 180x180 px), but nothing at `/icon-512.png`. Google's
Rich Results Test will report a broken `logo` URL for the `Organization` entity,
blocking Knowledge-Graph entity resolution and degrading AEO/GEO citation quality —
exactly the brand-promise harm CineCanon-Sentinel is designed to avoid.

**Fix:** Either create a 512x512 PNG at `apps/web/public/icon-512.png`, or change the
JSON-LD to reference `/icon.svg` (or the apple-icon route if a raster is required).

---

### P0-2: 1,702 broken `/_next/image` proxy requests (carry-over from 2026-05-21)

**Status:** Unverified (assumed persistent — no code change addresses this)

The 2026-05-21 full crawl found 1,702 of 2,340 probed images returning HTTP 400 or
network-error 0. All 400s had the form:

```
/_next/image?url=https%3A%2F%2Fimage.tmdb.org%2Ft%2Fp%2Fw1280%2F<hash>.jpg&w=3840&q=75
```

The `w=3840` parameter (the largest Next.js image breakpoint) is being requested for
TMDb source images whose CDN width is `w1280` — far below 3840px. When Next.js's
image optimizer requests the upscale from TMDb, TMDb returns a 400. Because no code
change to `ProductionCard`, `ProductionDetail`, or any image `sizes` attribute
addresses this since that crawl, the problem is assumed to persist. This affects
film-poster thumbnails across all film-list and detail pages.

---

## P1 — Degraded

### P1-1: Phase 4 tools missing from sitemap (crawl blind-spot)

**Files:** `apps/web/app/sitemap-core.xml/route.ts`

Four tools shipped as part of Phase 4 (noted in CLAUDE.md as "just landed") are
linked from the footer and are fully functional pages, but are absent from every
sitemap segment:

| Route | Page file exists | In any sitemap |
|---|---|---|
| `/tools/scoring-session-cost` | Yes | No |
| `/tools/stunt-rig-picker` | Yes | No |
| `/tools/hdr-target-picker` | Yes | No |
| `/tools/anamorphic-vs-spherical` | Yes | No |

Google will not discover these pages unless it follows the footer link from an already-
indexed page. Add all four to `sitemap-core.xml` with `changefreq: 'monthly'` and
`priority: 0.6` (matching the existing tool entries).

---

### P1-2: 36 `console.warn` / `console.error` calls in production page files

**Method:** `grep -rn "console.warn|console.error" apps/web/app --include="*.tsx|*.ts"
(excluding admin/, node_modules/)`

CLAUDE.md explicitly prohibits `console.log` / `console.error` in production code
paths: "use Sentry". 36 instances remain, primarily in defensive catch blocks for
tables that may be missing during rolling deploys. While the data-loss risk is low,
these will surface in Vercel function logs and may leak table names or error strings.
Key locations:

- `app/page.tsx:79-80` — two `console.error` calls in homepage `Promise.all` fallbacks
- `app/editing/walkthroughs/page.tsx:19`
- `app/sound/effects/libraries/[slug]/page.tsx:32,40`
- `app/sound/adr-studios/[slug]/page.tsx:28`
- `app/sound/houses/page.tsx:41`
- `app/dossiers/[slug]/page.tsx:43`
- `app/vfx/volumes/[slug]/page.tsx:42` and `app/vfx/volumes/page.tsx:28`
- `app/vfx/title-houses/[slug]/page.tsx:37` and `app/vfx/title-houses/page.tsx:24`
- `app/production-design/works/page.tsx:19`
- `app/partnerships/[slug]/page.tsx:48` and `app/partnerships/page.tsx:24`
- `app/gear/rentals/[slug]/page.tsx:40`
- `app/api/search/nl/route.ts:78`

**Fix:** Replace `console.warn` / `console.error` with `Sentry.captureException` or
`Sentry.captureMessage` with appropriate severity.

---

### P1-3: 15 content images with empty `alt=""` (accessibility + SEO)

**Method:** `grep -rn 'alt=""' apps/web --include="*.tsx" (excluding admin/,
node_modules/)`

The following are content images (not purely decorative) carrying `alt=""`:

| File | Line | Context |
|---|---|---|
| `components/productions/MediaGallery.tsx` | 34 | Media gallery slide images |
| `components/productions/ProductionDetail.tsx` | 888, 931, 979 | Three inline production stills/keyframes |
| `components/ui/EvidenceGallery.tsx` | 29 | Claim evidence images |
| `app/vfx/[slug]/page.tsx` | 172 | VFX filmography poster thumbnails |
| `app/format/[slug]/page.tsx` | 96 | Format example poster |
| `app/ask/page.tsx` | 254 | Ask page result poster |

The following are arguably decorative (decorative or repeated) but should still
carry a meaningful `alt` for assistive technology:

| File | Line | Context |
|---|---|---|
| `components/nav/UserMenu.tsx` | 52 | Signed-in user avatar |
| `components/people/FilmographyTable.tsx` | 48 | Filmography row poster thumbnail |
| `components/vfx/VfxFilmography.tsx` | 28 | VFX filmography row poster |
| `app/gear/[manufacturer]/[series]/page.tsx` | 268 | Gear filmography row poster |
| `app/gear/compare/page.tsx` | 196 | Gear compare row poster |
| `app/crew/[slug]/page.tsx` | 848 | Crew filmography row poster |
| `components/ui/BrandLogo.tsx` | 78 | Brand logo used in gear/company headers |

**Fix for content images:** Provide descriptive alt text. For poster thumbnails used
only as visual row indicators (FilmographyTable, VfxFilmography, etc.), `alt=""` is
acceptable only when the production title is already in an adjacent visible element;
confirm that is always the case or add the title to alt.

---

### P1-4: `/stunts/schools/[slug]` detail pages with no index page and no nav entry

**Files:** `apps/web/app/stunts/schools/` (contains only `[slug]/page.tsx`)

Stunt school detail pages exist and are generated via `generateStaticParams`, but:
- No index page exists at `/stunts/schools/`
- The route is not linked from the footer nav
- It is not in any sitemap segment
- The page is not linked from the Top Nav Craft dropdown

The only way a user reaches a stunt school detail is via an internal link from
a stunt company page or stunt person page. This is orphaned content — the pages
exist and are valuable, but have zero entry points from outside the data graph.

**Fix:** Either add `/stunts/schools/page.tsx` as an index (like `/stunts/companies/page.tsx`)
and link it from the footer under "Stunts", or suppress `generateStaticParams` and
redirect `/stunts/schools/[slug]` to its parent company page until an index is built.

---

### P1-5: Many high-value section index pages absent from all sitemaps (carry-over)

**Status:** Unverified (assumed persistent)

`sitemap-core.xml` covers only the top ~31 URLs plus format slugs. The following
publicly linked, fully functional index pages do not appear in any of the five sitemap
segments and will be discovered only via crawler link-following:

Sound: `/sound`, `/sound/post`, `/sound/effects`, `/sound/foley`, `/sound/adr-studios`,
`/sound/effects/libraries`, `/sound/houses`, `/sound/mixers`, `/sound/designers`

Music: `/music`, `/music/composers`, `/music/scoring-stages`, `/music/orchestras`,
`/music/supervisors`, `/music/cue-guides`, `/music/supervision-agencies`

Other sections: `/editing`, `/editing/editors`, `/editing/walkthroughs`,
`/production-design`, `/production-design/designers`, `/production-design/works`,
`/costume-hair-makeup`, `/costume-hair-makeup/designers`, `/costume-hair-makeup/effects-houses`,
`/costume-hair-makeup/costume-works`, `/costume-hair-makeup/makeup-works`,
`/walkthroughs`, `/dossiers`, `/decisions`, `/partnerships`,
`/awards`, `/awards/craft/*`, `/locations`, `/decades`, `/societies`,
`/shots`, `/lookbook`, `/references`, `/methodology`, `/about`,
`/for-dps`, `/for-colorists`, `/for-gaffers`, `/for-coordinators`,
`/for-sound-mixers`, `/for-sound-designers`, `/for-composers`,
`/for-music-supervisors`, `/for-editors`, `/for-production-designers`,
`/for-costume-designers`, `/for-makeup-artists`,
`/gear/rentals`, `/vfx/volumes`, `/vfx/title-houses`, `/vfx/shot-breakdowns`,
`/stunts/companies`, `/stunts/people`, `/stunts/sequences`, `/stunts/lineage`,
`/stunts/rigging`, `/stunts/safety`

(The llms.txt file links most of these, so AI-engine crawlers will find them, but
Googlebot and Bingbot rely on sitemaps for comprehensive coverage.)

---

### P1-6: Crew page can emit metadata with no `description` for thin-bio pages that ARE indexed

**File:** `apps/web/app/crew/[slug]/page.tsx:80`

```tsx
description: person.biography ?? undefined,
```

The noindex gate fires when `hasBio = false AND hasCredits < 8`. A person with 8+
credits but no biography passes the index gate but emits `description: undefined`
to the metadata — meaning Google receives no meta description and must auto-generate
one from page content. For a list of film titles, this produces a poor SERP snippet.

**Fix:** When `biography` is null but `hasCredits >= 8`, synthesise a fallback
description from the person's primary role and credit count, e.g.:
`"{name} — {primaryRole} with {N} film credits in the CineCanon archive."` —
consistent with the pattern used for gear items and VFX houses.

---

### P1-7: `cinecanon.com` → `www.cinecanon.com` redirect still uses 307 Temporary (carry-over)

**Status:** Unverified (assumed persistent — no code change in repo for this)

The 2026-05-20 report flagged that apex → www redirects use `307 Temporary` instead
of `301 Permanent`. A `307` does not transfer link equity and forces every new crawler
hop to follow the redirect again. This is a Vercel project-level setting (not in the
repo's `next.config.mjs`), but it affects every sitemap URL since all sitemaps emit
apex-domain URLs (`https://cinecanon.com/...`).

---

## P2 — Polish

### P2-1: Inconsistent canonical URL format across page metadata

The codebase uses two different canonical formats:

- Absolute: `` `${siteUrl()}/path` `` — used by ~55 pages
- Relative: `'/path'` — used by 9 pages (`/`, `/films`, `/vfx`, `/crew`, `/about`,
  `/queries/*`)
- Relative without siteUrl: `/societies/${slug}` in `societies/[slug]/page.tsx`

Both forms resolve correctly against `metadataBase` in `layout.tsx`, but the
inconsistency creates a maintenance hazard: a future code change that moves
`metadataBase` or removes it would silently break the relative canonicals.
Standardise on `${siteUrl()}/path` throughout.

---

### P2-2: Short page titles on many section-index pages (below 30-char target)

With the `'%s | CineCanon'` template, the following static titles produce rendered
titles well below the recommended 30-char minimum for SERP display:

| Page | Static title | Rendered title | Chars |
|---|---|---|---|
| `/gear` | `'Gear'` | `Gear \| CineCanon` | 17 |
| `/music` | `'Music'` | `Music \| CineCanon` | 18 |
| `/sound` | `'Sound'` | `Sound \| CineCanon` | 18 |
| `/tools` | `'Tools'` | `Tools \| CineCanon` | 18 |
| `/awards` | `'Awards'` | `Awards \| CineCanon` | 20 |
| `/editing` | `'Editing'` | `Editing \| CineCanon` | 21 |
| `/walkthroughs` | `'Walkthroughs'` | `Walkthroughs \| CineCanon` | 26 |
| `/dossiers` | `'Dossiers'` | `Dossiers \| CineCanon` | 22 |
| `/references` | `'References'` | `References \| CineCanon` | 24 |
| `/search` | `'Search'` | `Search \| CineCanon` | 20 |

Pattern: each title should include a one-line descriptor, e.g. `'Gear — Cameras,
Lenses & Lighting'` → `'Gear — Cameras, Lenses & Lighting \| CineCanon'` (41 chars).

---

### P2-3: `generateMetadata` returns `{}` for 404-bound slugs on many dynamic routes

**Files:** `films/[slug]/page.tsx:72`, `crew/[slug]/page.tsx:55`, `films/[slug]/
loadout/page.tsx:21`, `references/[id]/page.tsx:14,16`, and others

When `getProductionWithFullDetail` returns null (unpublished/deleted slug), the page
calls `notFound()` in the render body — but `generateMetadata` has already returned
`{}`, meaning the 404 page renders with the layout's default title rather than
the not-found page's declared title `{ title: 'Film not found' }`. This is a minor
inconsistency between the per-route `not-found.tsx` metadata and the actual 404
metadata for a slug that never existed.

---

### P2-4: `/lookbook` page eyebrow reads "upload coming soon" (visible incomplete feature)

**File:** `apps/web/app/lookbook/page.tsx:39`

```tsx
eyebrow="Visual search · upload coming soon"
```

The page correctly discloses that the upload feature is in development. However,
"coming soon" in the hero eyebrow signals an incomplete product to AI crawlers
indexing the page via `/llms.txt`. The page body provides good context, but the
eyebrow is the first text AI scrapers will encounter.

**Fix:** Change the eyebrow to something that describes what works today, e.g.
`"Palette grouping — image upload in development"`.

---

### P2-5: Missing canonical tags on a large set of public pages

The following public page types do not set an explicit `alternates.canonical` in
their `generateMetadata` / `export const metadata`. They will be resolved by
`metadataBase`, but explicit canonicals are cleaner and provide documentation value:

- All `/gear/[manufacturer]`, `/gear/[manufacturer]/[series]`, `/gear/[manufacturer]/
  [series]/[item]` detail pages
- `/gear` index, `/gear/compare`, `/crew/compare`, `/films/compare`
- `/films/[slug]/loadout`, `/films/[slug]/scenes/[sceneSlug]`
- `/stunts` index + `/stunts/lineage`, `/stunts/people`, `/stunts/sequences`,
  `/stunts/companies/[slug]`, `/stunts/rigging/[slug]`, `/stunts/schools/[slug]`,
  `/stunts/sequences/[productionSlug]/[sequenceSlug]`
- `/format/[slug]`, `/format` index
- `/ask`, `/search`, `/bookmarks`, `/signin`, `/import/letterboxd`
- `/tools` index, `/tools/cdl`, `/tools/frame-lines`, `/tools/coverage`
- `/references/[id]`, `/societies` index, `/locations/[id]`

---

## Appendix — URL × Status Table

Since live crawling was not possible, this table synthesises the 2026-05-21 full crawl
(last known live state) with code-analysis results for new routes added since that date.

### From 2026-05-21 live crawl (13,116 sitemap URLs)

```
2xx   13,104   All five sitemap segments — films, crew, gear, vfx, core
3xx       1    One unknown redirect (not identified in report)
4xx       0    Zero 4xx page URLs
5xx       0    Zero 5xx page URLs
000      11    Network errors — 11 crew slugs (possible DB-timeout during crawl)
```

### New routes added since 2026-05-21 (confirmed present in repo)

```
200 (expected)  /tools/scoring-session-cost      — Phase 4, page file exists
200 (expected)  /tools/stunt-rig-picker           — Phase 4, page file exists
200 (expected)  /tools/hdr-target-picker          — Phase 4, page file exists
200 (expected)  /tools/anamorphic-vs-spherical    — Phase 4, page file exists
```

### Broken assets (from 2026-05-21 crawl, unresolved)

```
400   ~1,702   /_next/image?url=...tmdb...&w=3840&q=75   (film poster upscale requests)
000       3    /_next/image TMDb proxy timeouts
000       1    https://www.google.com/s2/favicons?sz=96&domain=87eleven.net
400       1    /icon-512.png (inferred — referenced in JSON-LD, file does not exist)
```

### Key metadata files (from 2026-05-20 live check, assumed unchanged)

```
200  /robots.txt          allow: /, disallow: /admin/, sitemap: apex URL
200  /sitemap.xml         sitemap-index pointing at 5 child sitemaps
200  /sitemap-core.xml    ~31 core URLs + format slugs
200  /sitemap-films.xml   ~553 curated film slugs
200  /sitemap-crew.xml    crew pages with credit_count >= 8 (after C1 fix in 56ed559)
200  /sitemap-gear.xml    gear manufacturer/series/item slugs
200  /sitemap-vfx.xml     VFX house slugs
200  /llms.txt            Dynamic hybrid (DB counts + static rubric)
200  /digest.xml          Atom 1.0 feed
200  /api/v1              Public API discovery doc
```

### Redirect chains (from 2026-05-20, unresolved at platform level)

```
307→200  cinecanon.com/* → www.cinecanon.com/*  (apex redirect — should be 301)
307→200  /stunts/coordinators → /stunts/people   (intentional, correct target)
307→200  /awards/cinematography → /awards/craft/cinematography  (intentional, correct)
```

---

## What I Would Fix First

**Fix P0-1 (broken Organization.logo) immediately** — it was introduced in a targeted SEO
improvement commit and undoes exactly the Knowledge-Graph improvement it was meant to deliver.
The fix is a single line: change `siteUrl() + '/icon-512.png'` to `siteUrl() + '/icon.svg'`
(which Next.js does serve at that path), or add a 512x512 PNG to `apps/web/public/`.
Once that is deployed, add the four Phase 4 tools to `sitemap-core.xml` (P1-1, one-line
additions) and replace the two `console.error` calls on the homepage `Promise.all` fallbacks
with `Sentry.captureException` (P1-2, homepage priority). Those three fixes are sub-hour
work collectively and close the most visible structured-data and observability gaps. The
persistent `/_next/image w=3840` breakage (P0-2) warrants a separate investigation:
run `next.config.mjs` `images.deviceSizes` to confirm whether 3840 is an intended breakpoint,
and if so, audit which poster source widths are small enough to cause TMDb 400s and
switch those call sites to `unoptimized` or a narrower `sizes` hint.
