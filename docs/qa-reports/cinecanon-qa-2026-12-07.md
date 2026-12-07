# CineCanon QA Sweep — 2026-12-07

**Method:** Code-based audit of `apps/web/` (branch `master`). Live HTTP crawling could not be performed from this environment — `cinecanon.com` is outside the session's allowed network domains. All findings derive from route structure, metadata declarations, sitemap source, component analysis, and git history. Where live status is cited, it is from the prior crawl (`cinecanon-qa-full-crawl-2026-05-21.md`).

**Previous reports:** `cinecanon-qa-2026-05-20.md`, `cinecanon-qa-full-crawl-2026-05-21.md`.

---

## Summary

| Category | Count |
|---|---|
| Pages with static routes (non-admin, non-auth) | ~90 |
| Distinct routes in `sitemap-core.xml` | 22 |
| **Critical (P0)** | 0 |
| **High (P1)** | 7 |
| **Medium (P2)** | 6 |
| Resolved from May 2026 sweep | 10 |

No P0 issues found in this sweep. The major concentrate is in sitemap crawl coverage (a large and growing body of indexable content is not reachable by crawlers) and policy violations in production server code (console.warn/error rather than Sentry, per CLAUDE.md).

---

## Resolved since May 2026

All P0 issues from the May 2026 sweep are confirmed fixed:

| Previous ID | Issue | Fix |
|---|---|---|
| P0-1 | `/dossiers` 404 | Route added (`app/dossiers/page.tsx`) |
| P0-2 | `/walkthroughs` 404 | Route added (`app/walkthroughs/page.tsx`) |
| P0-3 | `/sound/mixers` 404 | Route added (`app/sound/mixers/page.tsx`) |
| P0-4 | `/sound/designers` 404 | Route added (`app/sound/designers/page.tsx`) |
| P0-5 | `llms.txt` advertised `/api/v1/aeo/digest` (no extension) | Now consistently links `/api/v1/aeo/digest.xml` |
| P1-2 | Homepage missing `<link rel="canonical">` | Added (`alternates: { canonical: '/' }`) |
| P1-3 | Film meta descriptions untruncated (up to 416 chars) | `truncateForMeta(synopsis, 155)` applied across all film pages |
| P1-4 | Sitemap-films duplicate `<loc>` entries | Dedup Set added in `sitemap-films.xml/route.ts` |
| P1-6 | `/stunts/coordinators`, `/stunts/companies`, `/awards/cinematography` 404 | Routes added (or redirect pages added) |
| P2-3 | Crew sitemap hard-capped at 1,000 entries | Replaced with `limit: 50000` and filtered to indexable crew only |

---

## P1 — High

### P1-1: Sitemap coverage — 60+ indexable static pages not in any sitemap

**Where:** `app/sitemap-core.xml/route.ts`

`sitemap-core.xml` lists 22 URLs. The app has approximately 90 public, non-auth static routes. The following content-rich, indexed sections are **missing from all sitemaps** (sitemap-core, sitemap-films, sitemap-crew, sitemap-gear, sitemap-vfx):

**High-traffic sections (linked from every page via nav/footer):**
- `/awards` and sub-pages
- `/sound` and all sub-pages (`/sound/houses`, `/sound/adr-studios`, `/sound/effects`, `/sound/foley`, `/sound/post`, `/sound/mixers`, `/sound/designers`, `/sound/effects/libraries`)
- `/music` and sub-pages (`/music/composers`, `/music/scoring-stages`, `/music/orchestras`, `/music/supervisors`, `/music/supervision-agencies`, `/music/cue-guides`)
- `/editing` and sub-pages (`/editing/editors`, `/editing/walkthroughs`)
- `/production-design` and sub-pages
- `/costume-hair-makeup` and sub-pages
- `/references`
- `/about`, `/methodology`
- `/partnerships`, `/decisions`, `/dossiers`, `/walkthroughs`
- `/decades`, `/locations`, `/shots`
- All 12 "for-*" role landing pages (`/for-dps` through `/for-makeup-artists`)

**Phase 4 tools (recently shipped, per CLAUDE.md "In flight"):**
- `/tools/scoring-session-cost`
- `/tools/stunt-rig-picker`
- `/tools/hdr-target-picker`
- `/tools/anamorphic-vs-spherical`

**Other missing:**
- `/gear/rentals`, `/gear/compare`, `/crew/compare`, `/films/compare`
- `/vfx/shot-breakdowns`, `/vfx/title-houses`, `/vfx/volumes`
- `/societies`, `/equipment/specs`, `/queries`, `/lookbook`

Crawlers that discover these pages via internal links will process them, but there is no lastmod signal and no priority weighting. AI crawlers (Perplexity, ChatGPT, Gemini) that use sitemap paths as their primary discovery strategy will miss the entire Music, Sound, Editing, Production Design, and Costume/Hair/Makeup neighbourhoods.

**Reproduction:** Fetch `/sitemap.xml` → follow to `/sitemap-core.xml` → compare `<loc>` list against `app/` route tree.

**Fix:** Add a second sitemap segment (`sitemap-index.xml`) or extend `sitemap-core.xml/route.ts` to include all static section-index pages. Priority 0.8–0.9 for major sections, 0.7 for sub-pages.

---

### P1-2: `console.warn`/`console.error` in 34 production server files

**Where:** Multiple files in `apps/web/app/` and `apps/web/components/`

CLAUDE.md states: *"Don't add console.log or console.error in production code paths — use Sentry."* Grep finds 34 non-admin files using `console.warn` or `console.error` in server component paths:

Representative examples:
- `app/page.tsx:79` — `console.error('[homepage] listRecentlyResolvedCorrections failed', e)`
- `app/vfx/volumes/page.tsx:28` — `console.warn('[vp_volumes] table missing or query failed; rendering empty state', err)`
- `app/sound/adr-studios/[slug]/page.tsx:28` — `console.warn(e)` (bare, no context tag)
- `app/partnerships/page.tsx:24` — `console.warn('[partnerships] table missing or query failed', err)`
- `app/music/orchestras/[slug]/page.tsx:40` — `console.warn('[orchestras] detail query failed', err)`
- `app/api/search/nl/route.ts:78` — `console.error('theme embed failed, falling back...')`

The pattern is widespread: query-catch blocks that swallow errors into `console.warn` and return an empty-state render. This means degraded pages render silently without an alert in Sentry. If a DB table goes missing post-migration (the codebase has a pattern of null-projecting new columns during deploy windows), this will produce blank sections that look "working" but have zero data, with no Sentry event.

**Fix:** Replace all `console.warn`/`console.error` in server components with `import * as Sentry from '@sentry/nextjs'` + `Sentry.captureException(err, { extra: { context: '[vp_volumes] table missing' } })` as the error handler inside catch blocks, while still returning the empty state.

---

### P1-3: Empty `alt` on content images in production components

**Where:** `components/productions/MediaGallery.tsx:34`, `components/productions/ProductionDetail.tsx:888,931,979`, `components/ui/EvidenceGallery.tsx:29`, `app/films/[slug]/page.tsx:172`, `app/ask/page.tsx:254`, `app/crew/[slug]/page.tsx:848`, `app/gear/[manufacturer]/[series]/page.tsx:268`, `app/format/[slug]/page.tsx:96`, `app/gear/compare/page.tsx:196`

Fifteen `<Image alt="">` or `<img alt="">` occurrences across components that render film posters, production stills, and evidence photos. `alt=""` is correct only for purely decorative images; film posters and evidence frames are content images that require descriptive `alt` text.

Specific cases:
- `MediaGallery.tsx` renders film stills in a scroll-strip with `alt=""` — these are content images.
- `EvidenceGallery.tsx` renders cited evidence photos with `alt=""` — these back editorial claims and must be described.
- `ProductionDetail.tsx` three instances render thumbnails in related-film rows.

The `components/nav/UserMenu.tsx:52` and `components/people/FilmographyTable.tsx` instances using `alt=""` for 24px thumbnails are borderline decorative — lower priority.

**Fix:** Set `alt` to the film title / evidence description. For poster thumbnails where the title is immediately adjacent text, `alt=""` is acceptable (decorative role); document that choice with a comment so future audits don't re-flag it without context.

---

### P1-4: `/lookbook` publicly indexed with "coming soon" placeholder content

**Where:** `app/lookbook/page.tsx:39`

The `/lookbook` route is linked from the site footer ("Shots (palette)" group points to `/shots` but `/lookbook` appears as a navigation target in route-aware components) and has full metadata (`title: 'Lookbook — visual reverse search'`). The page renders with `eyebrow="Visual search · upload coming soon"` and explains the feature is not yet built. The page has no `robots: { index: false }` directive.

A "coming soon" page with no functional content that is indexed by Google/AI crawlers damages Helpful Content scores ("What is the content's purpose beyond search ranking?") and misleads AI engines citing the site for visual search capability.

**Fix:** Either add `robots: { index: false, follow: false }` until the feature ships, or redirect `/lookbook → /shots` (which does work today) until the SigLIP inference endpoint is available.

---

### P1-5: `stunts/schools/[slug]` renders an unfilled "phase 2" alumni section

**Where:** `app/stunts/schools/[slug]/page.tsx:149–155`

The school detail page renders a "Notable alumni" section with the text *"Performer-and-coordinator alumni are wired in once phase 2 of the stunt-people schema migration lands."* This is live, indexed placeholder text — the same kind of copy the confidence-grading brand promise is designed to avoid. If a user or AI crawler lands on a school page, they see an incomplete section with an internal roadmap note.

**Fix:** Conditionally render the alumni section only when data exists; otherwise omit the section entirely rather than showing a "coming soon" block.

---

### P1-6: Inconsistent canonical URL format (relative vs. `siteUrl()`)

**Where:** 9 pages use bare relative paths; 80 use `siteUrl()`.

```
// Relative (9 pages):
alternates: { canonical: '/about' }          // app/about/page.tsx
alternates: { canonical: '/vfx' }            // app/vfx/page.tsx
alternates: { canonical: '/films' }          // app/films/page.tsx
alternates: { canonical: '/crew' }           // app/crew/page.tsx
alternates: { canonical: '/queries' }        // app/queries/page.tsx
// + 4 query sub-pages

// siteUrl() (80 pages):
alternates: { canonical: `${siteUrl()}/sound` }
alternates: { canonical: `${siteUrl()}/dossiers` }
// etc.
```

The root `layout.tsx` sets `metadataBase: new URL(siteUrl())`, so Next.js resolves relative canonicals correctly against `metadataBase`. The HTML output is identical. However, the inconsistency means:
1. Future maintainers will not know which pattern to follow.
2. If `metadataBase` is ever omitted or changed, the relative-canonical pages silently emit wrong URLs while the `siteUrl()` pages stay correct.

**Fix:** Standardise on one pattern. The `siteUrl()` explicit form is preferred for resilience.

---

### P1-7: `app/api/search/nl/route.ts` uses `console.error` in a production API route

**Where:** `app/api/search/nl/route.ts:78`

This route powers the natural-language search used by `/ask`. Errors during OpenAI embedding are swallowed with `console.error` rather than sent to Sentry. A degraded `/ask` experience (falling back to structural sort) would go unnoticed in production alerting.

**Fix:** Add `Sentry.captureException(e, { extra: { context: 'theme embed nl-search' } })` before the fallback log.

---

## P2 — Medium

### P2-1: Phase 4 tool descriptions below 120-char SEO minimum

| Tool | Description length | Current text |
|---|---|---|
| `/tools/stunt-rig-picker` | 91 chars | "Wire descent vs decelerator vs airbag — answer four questions, get a ranked recommendation." |

Three of the four Phase 4 tools have acceptable descriptions (121–148 chars). The stunt-rig-picker is 91 chars. At 91 characters Google may supplement with page body copy, which is unpredictable. A 120+ character description is preferred.

**Fix:** Extend the description to include the rig categories and use-case context, e.g. *"Wire descent vs decelerator vs airbag — answer four questions about action type, height, performer weight, and venue constraints to get a ranked recommendation with example films."* (175 chars — trim to taste).

---

### P2-2: `/about` description below 120-char SEO minimum

**Where:** `app/about/page.tsx:8`

Current: *"How CineCanon sources its data, what is hand-curated, what comes from TMDb, and how to read the technical metadata."* (115 chars)

**Fix:** Expand to ~130 chars: *"How CineCanon sources its data, what is hand-curated versus TMDb-imported, how citations are graded T7-1 through T7-7, and how to read the technical metadata."*

---

### P2-3: `/stunts` meta description 2 chars over the 160-char ceiling

**Where:** `app/stunts/page.tsx:22`

Current: *"Stunt coordinators, performers, schools and the companies that run modern action choreography. The most under-documented department in working cinema, catalogued."* (162 chars)

**Fix:** Trim to *"…the most under-documented department in cinema, catalogued."* (saves 2 chars — 160 exactly).

---

### P2-4: Short page titles ("Gear", "Stunts") after template expansion

**Where:** `app/gear/page.tsx:9`, `app/stunts/page.tsx:21`

The layout template produces `"Gear | CineCanon"` (16 chars) and `"Stunts | CineCanon"` (20 chars). The recommended minimum for a meaningful `<title>` is 30 characters. Google may rewrite these to something less specific. Compare: `"VFX Houses — Studios, Boutique & In-House Facilities | CineCanon"` = 65 chars (good).

**Fix:** Expand to match the pattern used by VFX and other sections:
- Gear → `"Gear — Cameras, Lenses, Lighting & Rental Houses"`
- Stunts → `"Stunts — Coordinators, Performers, Companies & Sequences"`

---

### P2-5: `_next/image` 400 flood for TMDb backdrop images (w1280 tier) — status unverified since May 2026

**Where:** Reported in `cinecanon-qa-full-crawl-2026-05-21.md` — 1,702 broken images across film pages.

The May 2026 full crawl found 1,702 `_next/image` optimizer requests for TMDb `w1280` backdrop images returning HTTP 400. These were all 84-byte responses (the Next.js error placeholder). The issue was not addressed in any subsequent commit visible in `git log`. The root cause is likely stale backdrop paths in the `poster_path` column pointing to TMDb images that have since been removed or whose paths have changed.

**This cannot be confirmed as fixed without a live re-crawl.**

Reproduce: fetch any film detail page, extract `<img>` tags that reference `/_next/image?url=https://image.tmdb.org/t/p/w1280/...`, and HEAD each one.

**Fix:** Run the full-crawl image probe script again. For failed paths, null out the backing DB column or re-import from TMDb.

---

### P2-6: `/lookbook` eyebrow reads "Visual search · upload coming soon" (visible copy)

**Where:** `app/lookbook/page.tsx:39`

The eyebrow label `"Visual search · upload coming soon"` renders in the hero as visible text on the production site. "Coming soon" language in body copy on a live page undermines the authority claim. This is a minor variant of P1-4 (which flags the deeper indexing problem). Even if the page is noindexed per P1-4, the copy should read the page's actual current capability (the palette grouping at `/shots`).

**Fix:** Change eyebrow to `"Visual search · palette browser"` and update the description to present `/shots` as the current working tool rather than a fallback for a not-yet-shipped feature.

---

## Appendix A — Route coverage vs. sitemap

### In sitemap-core.xml (22 URLs)

```
/                            /format (+ ~20 format slugs)
/films                       /ask
/crew                        /tools
/gear                        /tools/frame-lines
/vfx                         /tools/loadout
/stunts                      /tools/coverage
/stunts/people               /tools/aces
/stunts/sequences            /tools/cdl
/stunts/lineage              /queries/alexa65-sphero
/stunts/rigging              /queries/dune-part-two-lenses
/stunts/safety               /queries/magic-hour-2023
```

### Not in any sitemap (selected indexable public pages)

```
/about              /methodology         /references
/awards             /partnerships        /decisions
/sound              /sound/houses        /sound/adr-studios
/sound/effects      /sound/foley         /sound/post
/sound/mixers       /sound/designers     /sound/effects/libraries
/music              /music/composers     /music/scoring-stages
/music/orchestras   /music/supervisors   /music/cue-guides
/editing            /editing/editors     /editing/walkthroughs
/production-design  /production-design/designers /production-design/works
/costume-hair-makeup (+ 5 sub-pages)
/dossiers           /walkthroughs        /decades
/locations          /shots               /societies
/gear/rentals       /vfx/volumes         /vfx/title-houses
/vfx/shot-breakdowns /queries            /gear/compare
/for-dps            /for-colorists       /for-gaffers
/for-coordinators   /for-sound-mixers    /for-sound-designers
/for-composers      /for-music-supervisors /for-editors
/for-production-designers /for-costume-designers /for-makeup-artists
/tools/scoring-session-cost (Phase 4)
/tools/stunt-rig-picker     (Phase 4)
/tools/hdr-target-picker    (Phase 4)
/tools/anamorphic-vs-spherical (Phase 4)
```

### Intentionally noindex / utility (not in sitemap by design)

```
/search   /bookmarks   /account   /signin   /import/letterboxd
/admin/*  (gated, in robots.txt disallow)
```

---

## Appendix B — Code quality observations (not defects)

- **`suppressHydrationWarning`** on `<html>` and `<body>` — documented in CLAUDE.md as intentional for browser-extension compatibility.
- **`dynamic = 'force-dynamic'`** on `crew/[slug]/page.tsx` — documented inline; correct workaround for Next.js 16 static→dynamic mismatch.
- **RSC `"$undefined"` serialization tokens** — benign React Server Component wire format; documented as resolved in May 2026 report (P2-5 there).
- **Firecrawl v1 → v2 migration** — commit `8a1f851` (Nov 10, 2026) migrated `aeo-cycle.ts` before the Dec 10, 2026 v1 shutdown. No action needed.

---

## What I would fix first

The single highest-leverage fix is **P1-1 (sitemap gap)**. The site has shipped a complete second tier of content — Sound, Music, Editing, Production Design, Costume/Hair/Makeup, Partnerships, Decisions, Dossiers, Walkthroughs, and four new Phase 4 tools — but none of it is in `sitemap-core.xml`. AI crawlers (Perplexity, ChatGPT, Gemini) that use sitemaps as their primary discovery vector cannot index these sections at all; Google will eventually discover them via internal links but with no priority signal. A single afternoon pass to extend `sitemap-core.xml/route.ts` would bring 60+ quality pages into the crawl graph immediately. After that, **P1-2 (console.warn)** should be swept so that the query-failure silencing pattern across 34 files is replaced with Sentry calls — the site's correctness brand promise ("every claim cited") is undermined if entire sections silently empty themselves without alerting anyone.
