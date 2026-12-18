# Changelog

All notable changes to the JMLS Consulting website. Statuses: `IN_PROGRESS`, `BUILT_LOCALLY_NOT_DEPLOYED`, `DEPLOYED`. Deployment target: Cloudflare Pages (`jmlsconsulting-com-site` → `jmlsconsulting.com`, `www.jmlsconsulting.com`).

## 2026-12-17 — Multi-page restructure (split single page into sections) — DEPLOYED

**Status:** DEPLOYED 2026-12-18 via `wrangler pages deploy` (deployment `5f911c2d.jmlsconsulting-com-site.pages.dev`, Production/`main`). Note: the Pages GitHub integration did not auto-build recent pushes, so deployments are currently done manually with wrangler. Verified live on `jmlsconsulting.com` and `www.jmlsconsulting.com`: all five routes return 200 and `POST /api/contact` responds with validation JSON.

### Changed
- Split the former single-page `index.html` (~1,100 lines) into five pages sharing one header/footer pattern, `styles.css`, and `app.js`:
  - `/` (Home): hero, condensed "Why JMLS" (pain points + callout), mandate interlude quote, new "Explore" teaser card grid linking to all other pages.
  - `/about/`: full John Scalise bio, career track record, portrait, testimonial, working-together CTA band.
  - `/services/`: "Advisory Difference" (conventional vs. JMLS comparison + five differentiators, moved from Home), What We Do pillars, triggers box, engagement models, on-ramp sprint accordions.
  - `/faq/`: FAQ accordion (unchanged content) with new `FAQPage` JSON-LD structured data; "session below" copy now links to `/contact/`.
  - `/contact/`: discovery session form + direct contact card (form still posts to `/api/contact`).
- Navigation: modern responsive menu on every page — inline horizontal links on wide viewports, accessible `popover="auto"` hamburger on narrow ones. Active page marked with static `aria-current="page"`. Logo/footer logo now link to `/`.
- Per-page `<title>`, meta description, canonical URL, and Open Graph tags; `FinancialService` JSON-LD retained on Home only.

### Added
- `app.js`: legacy single-page anchor migration — old URLs like `/#about`, `/#what-we-do`, `/#models`, `/#faq` redirect to the new pages when the anchor no longer exists on Home.
- `styles.css`: `.page-first` subpage top-offset (clears the fixed header) and `.explore-grid` / `.explore-card` teaser card styles (incl. navy CTA variant).

### Verified
- All five routes serve 200 locally (`py -m http.server`).
- No broken in-page anchors on any page; HTML tag balance checked; both JSON-LD blocks parse as valid JSON.