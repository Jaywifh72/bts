# CineCanon QA Sweep — 2026-11-30

**Scope:** Live production site `https://cinecanon.com` — repo at `/home/user/bts`, branch `master`.

**Method note:** Direct HTTP access to `cinecanon.com` was blocked by the session proxy (403 — host not in allowlist). All findings below are therefore based on static analysis of the source code at HEAD. HTTP status confirmations, CDN asset checks, actual redirect-chain measurements, page-weight measurements, and live JSON-LD output were not possible. The previous sweep (2026-05-20) confirmed the live site's HTTP status for most routes; this report focuses on code-level regressions and new surfaces added since that sweep.

---

## Summary

| Metric | Count |
|---|---|
| Non-admin page routes in code | 133 |
| API routes in code | 27 |
| Total defects found | 20 |
| **P0 — Broken** | 2 |
| **P1 — Degraded** | 10 |
| **P2 — Polish** | 8 |

**Progress since 2026-05-20:** All five P0s and four of six P1s from the May sweep are fixed (index pages for `/dossiers`, `/walkthroughs`, `/sound/mixers`, `/sound/designers`; homepage canonical tag; meta-description truncation; sitemap dedup; `admin` link gated to signed-in users; redirect stubs for `/stunts/coordinators` and `/awards/cinematography`). New defects below are primarily regressions introduced by the Phase 3–4 feature additions (new sections, new tools) that have not been back-filled into the sitemap, and by a convention violation (console logging instead of Sentry) that spread across 10+ new pages.

---

## P0 — Broken

### P0-1 — `/icon-512.png` missing: Organization JSON-LD logo is a dead URL

**File:** `apps/web/app/page.tsx` line 133

The homepage WebSite + Organization JSON-LD block sets:

```
logo: siteUrl() + '/icon-512.png'
```

No file named `icon-512.png` exists anywhere in `apps/web/public/` or as a generated route. The only icon assets are `apps/web/app/icon.svg` (static SVG) and `apps/web/app/apple-icon.tsx` (dynamic 180×180 PNG via ImageResponse). Google's structured-data parser resolves the `logo` URL; a 404 there causes the Organization entity to fail validation and can suppress Knowledge Panel enrichment. Schema.org validators would flag this as a broken reference.

**Fix:** Either create a static `public/icon-512.png` from the brand mark SVG, or change the JSON-LD to reference an existing asset URL (e.g. the generated `/apple-icon` route, or add a 512×512 generator).

---

### P0-2 — `/stunts/schools` has no index page: URL returns 404

**File:** `apps/web/app/stunts/schools/` — contains only `[slug]/page.tsx`

The `/stunts/page.tsx` renders a list of stunt schools and links each one to `/stunts/schools/${s.slug}`. There is no `page.tsx` at the index level, so a user clicking "see all schools" or typing `/stunts/schools` directly gets a Next.js 404. The `/stunts` page shows a school count stat in the hero ("Schools: N") but provides no route to browse the full list.

This is structurally identical to the P0-1/P0-2 issues in the May sweep (dossiers/walkthroughs), which were subsequently fixed by adding index pages.

**Fix:** Add `apps/web/app/stunts/schools/page.tsx` that lists all stunt schools with links to their detail pages, mirroring the pattern used by `/stunts/companies/page.tsx`.

---

## P1 — Degraded

### P1-1 — 36 console.warn / console.error calls in production page code

CLAUDE.md explicitly prohibits: "Don't add console.log or console.error in production code paths — use Sentry."

36 occurrences exist across non-admin production pages, almost all in defensive catch blocks added with Phase 3–4 features. Examples:

- `apps/web/app/vfx/volumes/page.tsx:28` — `console.warn('[vp_volumes] table missing...')`
- `apps/web/app/decisions/page.tsx:36` — `console.warn('[decisions] table missing...')`
- `apps/web/app/partnerships/page.tsx:24` — `console.warn('[partnerships] table missing...')`
- `apps/web/app/gear/rentals/page.tsx:24` — `console.warn('[rental_houses] table missing...')`
- `apps/web/app/music/orchestras/page.tsx:24` — `console.warn('[recording_orchestras] table missing...')`
- `apps/web/app/page.tsx:79–80` — `console.error('[homepage] listRecently... failed')`
- And 30 more across sound, music, VFX, costume, dossiers, walkthroughs

The error information is swallowed by the server's stdout but never reaches Sentry, so an operator gets no alert when a migration-dependent table is missing in production. These should use `Sentry.captureException` with tagged context.

**Fix:** Replace all `console.warn` / `console.error` in non-admin page files with `Sentry.captureException(err, { tags: { module: '...' } })`. Run `grep -rn "console\." apps/web/app --include="*.tsx" | grep -v admin` to find them all.

---

### P1-2 — 10 pages render empty states due to pending DB migrations

The following pages have defensive catch blocks that silently render empty when their DB table does not exist. If migrations 0078–0087 have not all been applied to production, these pages show empty lists or placeholder text to real users:

| Page | Migration | Empty-state message |
|---|---|---|
| `/vfx/volumes` | 0078 (vp_volumes) | Shows no volumes; console.warn fires |
| `/vfx/title-houses` | 0084 (title_sequence_houses) | "Catalog seeds with migration 0084 + dispatch" |
| `/partnerships` | 0086 (practitioner_partnerships) | "Catalog seeds with migration 0086 + dispatch" |
| `/gear/rentals` | 0083 (rental_houses) | console.warn fires, empty list |
| `/music/orchestras` | 0083 (recording_orchestras) | "Orchestra catalog seeds with migration 0083" |
| `/costume-hair-makeup/effects-houses` | 0084 (makeup_effects_houses) | "Catalog seeds with migration 0084" |
| `/decisions` | 0087 (craft_decision_trees) | "Decision trees coming online — table not yet migrated" |
| `/sound/adr-studios` | unknown | console.warn, empty list |
| `/sound/effects/libraries` | unknown | console.warn, empty list |
| `/sound/houses` | unknown | console.warn, empty list |

The empty-state text is benign on a staging environment but is public-facing content on production. Users landing on `/decisions` from the footer see only: "Decision trees coming online — table not yet migrated on this environment."

**Fix:** Confirm migration status on production via `pnpm db:migrate` and verify all 0078–0087 tables exist. Where the data has not yet been seeded, the empty-state messaging should read "Coming soon" rather than referencing internal migration identifiers.

---

### P1-3 — 7 empty `alt=""` attributes on content images (not purely decorative)

Found across non-admin pages:

| File | Context |
|---|---|
| `app/vfx/[slug]/page.tsx:172` | Film poster thumbnail in VFX house page |
| `app/gear/[manufacturer]/[series]/page.tsx:268` | Film poster in gear filmography list |
| `app/crew/[slug]/page.tsx:848` | Film poster in crew filmography list |
| `app/format/[slug]/page.tsx:96` | Poster in films-by-format list |
| `app/ask/page.tsx:254` | Result poster in search results |
| `app/gear/compare/page.tsx:196` | Poster in comparison view |
| `admin` pages (excluded from scope) | — |

These are film-poster thumbnails surfaced alongside film titles, so they provide contextual information even as thumbnails. Setting `alt` to the film title (the companion text is already available as a variable in every case) is a WCAG 2.2 Level A requirement and also improves Google Image Search indexing.

The May 2026 report noted the same pattern for P1-1 (10 empty-alt posters on the homepage). The homepage and FilmCard component appear fixed, but the same pattern persists in gear, VFX, crew, and format detail pages.

---

### P1-4 — Sitemap index covers only ~25 static URLs; 50+ public routes omitted

The core sitemap (`/sitemap-core.xml`) covers 25 static URLs and format/query slugs. The four child sitemaps cover films, crew, gear, and VFX houses. However, the following sections are linked from the footer and navigation but appear in no sitemap:

**High-traffic section indexes** (linked from top nav / footer — these are the most important gaps):
- `/sound`, `/sound/post`, `/sound/effects`, `/sound/foley`, `/sound/adr-studios`, `/sound/effects/libraries`, `/sound/houses`, `/sound/mixers`, `/sound/designers`
- `/music`, `/music/composers`, `/music/scoring-stages`, `/music/orchestras`, `/music/supervisors`, `/music/cue-guides`
- `/editing`, `/editing/editors`, `/editing/walkthroughs`
- `/production-design`, `/production-design/designers`, `/production-design/works`
- `/costume-hair-makeup`, `/costume-hair-makeup/designers`, `/costume-hair-makeup/effects-houses`, `/costume-hair-makeup/costume-works`, `/costume-hair-makeup/makeup-works`
- `/awards`, `/awards/craft/cinematography` (and other craft sub-pages)
- `/dossiers`, `/walkthroughs`, `/decisions`, `/partnerships`
- `/references`, `/methodology`, `/about`
- `/lookbook`, `/shots`, `/decades`, `/locations`, `/societies`
- `/search`, `/equipment/specs`

**New Phase 4 tools** (added since the May sweep, also absent from sitemap):
- `/tools/scoring-session-cost`
- `/tools/stunt-rig-picker`
- `/tools/hdr-target-picker`
- `/tools/anamorphic-vs-spherical`

Google's budget for the core sitemap is 50,000 URLs per file; there is no technical reason these cannot be added. The llms.txt route references most of these sections by name, creating a signal mismatch: AI crawlers read them in llms.txt but can't find them via sitemap.

---

### P1-5 — 21 static public pages missing explicit `alternates.canonical` metadata

Next.js derives a canonical from `metadataBase` when `alternates.canonical` is absent, but explicit canonicals are more reliable, especially for pages that also appear in filter/search query-string variants. Missing on these index pages:

`/gear`, `/stunts`, `/stunts/people`, `/stunts/lineage`, `/stunts/sequences`, `/ask`, `/format`, `/societies`, `/films/compare`, `/crew/compare`, `/gear/compare`, `/search`, `/tools`, `/tools/frame-lines`, `/tools/loadout`, `/tools/coverage`, `/tools/cdl`, `/account`, `/bookmarks`, `/signin`, `/import/letterboxd`

---

### P1-6 — Lookbook page publicly displays "upload coming soon" text

`apps/web/app/lookbook/page.tsx` — PageHero eyebrow:

```
eyebrow="Visual search · upload coming soon"
```

The page is linked from the footer and sitemap is absent. It currently acts as a roadmap stub rather than a working feature. The `SigLIP-2 visual embeddings + HNSW index` description in the meta description (`description: 'Find shots that look like a reference still. SigLIP-2 visual embeddings + HNSW index over the curated keyframe corpus.'`) may confuse users who arrive expecting a working upload interface.

---

### P1-7 — 11 `<Image unoptimized>` on content thumbnails

Non-admin pages use `unoptimized` on 11 image components that render film-poster thumbnails in filmography lists. The `unoptimized` prop bypasses Next.js image optimization (WebP conversion, responsive sizing, CDN caching). The comment in `next.config.mjs` says this is intended for "keyframes from arbitrary CDNs" (production keyframe admin), but the same prop is applied to TMDb poster thumbnails in the crew, gear comparison, format, and VFX pages — these are from `image.tmdb.org` which is in `remotePatterns` and can be optimized.

| File | Usage |
|---|---|
| `app/crew/[slug]/page.tsx:848` | Filmography poster (56px) |
| `app/vfx/[slug]/page.tsx:172` | Related-film poster (64px) |
| `app/gear/[manufacturer]/[series]/page.tsx:268` | Gear filmography poster (36px) |
| `app/gear/compare/page.tsx` | Comparison poster |
| `app/format/[slug]/page.tsx` | Films-by-format poster |
| `app/ask/page.tsx` | Search result poster |
| + 5 more in stunt/compare views | Various thumbnails |

---

### P1-8 — Crew detail pages with no biography and < 8 credits emit no meta description

`apps/web/app/crew/[slug]/page.tsx` generateMetadata:

```typescript
description: person.biography ?? undefined,
```

When `person.biography` is null (most TMDb-imported crew), the description is omitted entirely. These pages are marked `noindex` correctly, but the absence of a description also means the OG card for any `crew/[slug]` page shared via link preview (Slack, Discord, Notion) shows no summary text, only the person name. The crew `noindex` gate is set at 8+ credits or 80+ char bio; the person may still receive link shares even if noindexed.

---

### P1-9 — Crew sitemap still capped at 50,000 people; bio-only people absent

`apps/web/app/sitemap-crew.xml/route.ts` filters by `credit_count >= 8` (the page's `hasCredits` threshold). The comment notes that "bio-only people (bio ≥80 chars but <8 credits) are a rare edge case and are still discoverable via internal links." These pages pass the `isIndexable` test in generateMetadata (they get indexed) but are excluded from the sitemap — a contradiction. Additionally, the query fetches `limit: 50000` with no guaranteed ordering, so the set of included crew is non-deterministic across sitemap refreshes.

---

### P1-10 — `decisions` page renders implementation note visible to end users

`apps/web/app/decisions/page.tsx` line 54:

```tsx
<p className="text-sm text-zinc-500">Decision trees coming online — table not yet migrated on this environment.</p>
```

This is an internal migration-status message rendered as the only page content when the `decision_trees` table does not exist. It is linked from the footer and from llms.txt. A real user or AI crawler visiting `/decisions` reads an internal engineering note instead of content.

---

## P2 — Polish

### P2-1 — 20+ pages with title tags under 30 characters (after `| CineCanon` template)

The layout template appends `| CineCanon` to all titles. The following raw title values, when rendered through the template, produce full titles well under the 30-character SEO floor:

| Raw title | Rendered title | Chars |
|---|---|---|
| `Sound` | Sound \| CineCanon | 16 |
| `Stunts` | Stunts \| CineCanon | 18 |
| `Foley` | Foley \| CineCanon | 17 |
| `Editing` | Editing \| CineCanon | 19 |
| `Editors` | Editors \| CineCanon | 19 |
| `References` | References \| CineCanon | 22 |
| `Post Sound` | Post Sound \| CineCanon | 22 |
| `ADR studios` | ADR studios \| CineCanon | 23 |
| `Sound houses` | Sound houses \| CineCanon | 24 |
| `Walkthroughs` | Walkthroughs \| CineCanon | 25 |
| `Craft Dossiers` | Craft Dossiers \| CineCanon | 26 |
| `Stunt lineage` | Stunt lineage \| CineCanon | 25 |
| `Stunt sequences` | Stunt sequences \| CineCanon | 27 |
| `Ask anything` | Ask anything \| CineCanon | 24 |
| `Compare films` | Compare films \| CineCanon | 25 |
| `Search` | Search \| CineCanon | 18 |
| `Sound Mixers` | Sound Mixers \| CineCanon | 25 |
| `Sound Libraries` | Sound Libraries \| CineCanon | 27 |
| `Stunt Companies` | Stunt Companies \| CineCanon | 27 |
| `Gear` | Gear \| CineCanon | 15 |

Preferred pattern for section index pages: `Sound — Mixers, Designers & Foley | CineCanon` (consistent with `/films`, `/crew`, `/vfx`).

---

### P2-2 — Inconsistent canonical URL strategy (relative vs absolute)

80 pages use `alternates: { canonical: \`${siteUrl()}/path\` }` (absolute). 13 pages use `alternates: { canonical: '/path' }` (relative). Both are valid because `metadataBase` is set in the root layout, but the inconsistency will confuse contributors. The repo should standardize on one approach (relative is simpler and correct).

---

### P2-3 — New Phase 4 tools not reflected in sitemap or llms.txt

Four tools shipped in Phase 4 (per CLAUDE.md "in flight") are linked from the `/tools` page but absent from the core sitemap and from the llms.txt "Tools" section:
- `/tools/scoring-session-cost`
- `/tools/stunt-rig-picker`
- `/tools/hdr-target-picker`
- `/tools/anamorphic-vs-spherical`

The `/tools` page (linked from primary nav) correctly lists all four, but AI crawlers following llms.txt would not discover them.

---

### P2-4 — `music/scores` and `music/cues` have no index pages

`apps/web/app/music/scores/[productionSlug]/page.tsx` and `apps/web/app/music/cues/[productionSlug]/[cueSlug]/page.tsx` exist as detail-only routes. No index page exists at `/music/scores` or `/music/cues`. These are not currently linked from the footer/nav, but they will return 404 if ever referenced.

---

### P2-5 — `awards/craft` has no index page

`apps/web/app/awards/craft/[craft]/page.tsx` handles individual craft award pages (e.g. `/awards/craft/cinematography`). No index page exists at `/awards/craft`. Not currently linked, so no active 404, but the route is structurally incomplete.

---

### P2-6 — `walkthrough/[slug]` title may be under 30 chars for short headlines

`apps/web/app/walkthroughs/[slug]/page.tsx` generateMetadata:

```typescript
title: `${w.headline} — ${w.production_title}`
```

For short walkthrough headlines (e.g. "Cold Open — Jaws (1975)"), this renders as a title under 30 chars before the `| CineCanon` template appends. Not severe, but worth watching as more walkthroughs are added.

---

### P2-7 — `for-*` landing pages for 12 professions are not in any sitemap

All 12 `/for-dps`, `/for-colorists`, `/for-gaffers`, etc. pages are linked from the footer but absent from every sitemap (core, films, crew, gear, VFX). These are high-intent landing pages specifically designed for GEO (AI search) traffic, making their sitemap absence a missed opportunity.

---

### P2-8 — `/lookbook` meta description references internal implementation details

The meta description for `/lookbook` reads: "Find shots that look like a reference still. SigLIP-2 visual embeddings + HNSW index over the curated keyframe corpus."

The technical stack (SigLIP-2, HNSW) is not meaningful to working professionals browsing the site. This description should be rewritten for the target audience (e.g. "Find shots that look like a reference still — browse by color palette now, visual upload coming soon").

---

## Appendix — URL × Status Table

Since live HTTP checks were not possible from this environment, statuses are derived from code analysis. Routes are marked:
- `200` — page.tsx exists and returns content
- `200R` — redirect-only page (server-side `redirect()`)
- `404` — no page.tsx in that path
- `200?` — page.tsx exists but may render empty if DB migration not applied

### Core navigation

```
200   /                                200   /music
200   /films                           200   /music/composers
200   /crew                            200   /music/scoring-stages
200   /gear                            200?  /music/orchestras        (migration 0083)
200   /vfx                             200   /music/supervisors
200   /awards                          200   /music/cue-guides
200   /references                      200   /editing
200   /ask                             200   /editing/editors
200   /tools                           200   /editing/walkthroughs
200   /about                           200   /production-design
200   /methodology                     200   /production-design/designers
200   /search                          200   /production-design/works
200   /bookmarks                       200   /costume-hair-makeup
200   /signin                          200   /costume-hair-makeup/designers
200   /sound                           200   /costume-hair-makeup/effects-houses
200   /sound/post                      200   /costume-hair-makeup/costume-works
200   /sound/effects                   200   /costume-hair-makeup/makeup-works
200   /sound/foley                     200   /dossiers
200   /sound/mixers                    200   /walkthroughs
200   /sound/designers                 200?  /decisions               (migration 0087)
200?  /sound/adr-studios               200?  /partnerships            (migration 0086)
200?  /sound/effects/libraries         200?  /gear/rentals            (migration 0083)
200?  /sound/houses                    200?  /vfx/volumes             (migration 0078)
200   /stunts                          200?  /vfx/title-houses        (migration 0084)
200   /stunts/people                   200   /vfx/shot-breakdowns
200R  /stunts/coordinators → /stunts/people
200   /stunts/companies                200   /lookbook
200   /stunts/lineage                  200   /shots
200   /stunts/sequences                200   /decades
200   /stunts/rigging                  200   /format
200   /stunts/safety                   200   /locations
404   /stunts/schools                  200   /societies
200   /queries                         200   /equipment/specs
200   /queries/alexa65-sphero          200   /partnerships (page exists)
200   /queries/dune-part-two-lenses    200R  /awards/cinematography → /awards/craft/cinematography
200   /queries/magic-hour-2023         200   /awards/craft/[craft]
```

### Tools

```
200   /tools
200   /tools/frame-lines
200   /tools/loadout
200   /tools/coverage
200   /tools/aces
200   /tools/cdl
200   /tools/scoring-session-cost
200   /tools/stunt-rig-picker
200   /tools/hdr-target-picker
200   /tools/anamorphic-vs-spherical
```

### For-role pages

```
200   /for-dps                200   /for-sound-mixers
200   /for-colorists          200   /for-sound-designers
200   /for-gaffers            200   /for-composers
200   /for-coordinators       200   /for-music-supervisors
200   /for-editors            200   /for-production-designers
200   /for-costume-designers  200   /for-makeup-artists
```

### Metadata files

```
200   /robots.txt       (Allow: /, Disallow: /admin/)
200   /sitemap.xml      (index → 5 child sitemaps)
200   /sitemap-core.xml (25 entries — missing 50+ routes)
200   /sitemap-films.xml
200   /sitemap-crew.xml (filtered: credit_count >= 8)
200   /sitemap-gear.xml
200   /sitemap-vfx.xml
200   /llms.txt
200   /digest.xml       (Atom feed)
200   /api/v1           (discovery doc)
```

### Key detail-page routes (code-verified)

```
200   /films/[slug]           (ISR 86400s; curated slugs pre-rendered at build)
200   /crew/[slug]            (force-dynamic; noindex when credits < 8 AND no bio)
200   /gear/[mfr]/[series]/[item]
200   /vfx/[slug]
200   /format/[slug]
200   /walkthroughs/[slug]
200   /dossiers/[slug]
200   /decisions/[slug]
200   /partnerships/[slug]
200   /stunts/companies/[slug]
200   /stunts/schools/[slug]  (detail works; /stunts/schools index = 404)
```

---

## What I'd Fix First

The two items with the highest risk-to-effort ratio are **P0-2** (the missing `/stunts/schools` index page — a one-file fix that closes a 404 on a navigable section of the site) and **P1-4** (the sitemap gap). The sitemap gap is the most strategically important: CineCanon's brand promise is GEO/AEO authority, and roughly 50 public sections — including all twelve `/for-*` landing pages explicitly designed for AI-search traffic, four new Phase 4 tools, and all the craft-department sub-indexes — are invisible to crawlers because they appear in no sitemap. Adding them to `sitemap-core.xml` takes under an hour and immediately gives Google and AI crawlers a complete picture of the site's depth. After that, replace the 36 `console.warn` / `console.error` calls in production pages with `Sentry.captureException` (P1-1) — these are suppressing real production errors silently — and fix the broken `/icon-512.png` Organization logo in the homepage JSON-LD (P0-1). The empty `alt=""` attributes on film-poster thumbnails in gear, VFX, crew, and format pages (P1-3) are the last high-ROI pass: they're accessibility failures and hurt Google Image Search for a site that depends on visual discovery.
