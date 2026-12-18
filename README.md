# JMLS Consulting Inc. (`jmlsconsulting.com`)

Official website for **JMLS Consulting Inc.** — Fractional & Interim CFO Advisory led by **John Scalise, CPA, CGA**.

## Architecture & Highlights
- **Multi-Page Structure** (split from the former single page; shared header/footer markup, one `styles.css` / `app.js`):
  - `/` — Home: hero, condensed value proposition, mandate interlude, explore teaser cards
  - `/about/` — John Scalise bio, career track record, testimonial
  - `/services/` — Advisory difference (comparison + differentiators), service pillars, engagement models & on-ramp sprints
  - `/faq/` — FAQ accordion with `FAQPage` structured data
  - `/contact/` — Discovery session form (`POST /api/contact`) and direct contact details
- **Design System**: Editorial C-suite financial advisory aesthetic featuring Deep Ocean Navy (`#053652`), Warm Burnished Gold (`#C5853B`), and Alabaster White (`#FFFFFF`) paired with *Cormorant Garamond* and *Plus Jakarta Sans*.
- **Modern Web Platform Capabilities**:
  - Responsive Navigation: inline horizontal menu on wide viewports, `popover="auto"` hamburger menu on narrow ones (`ResizeObserver` inline fit measurement + conditional `@oddbird/popover-polyfill` fallback), with static per-page `aria-current="page"`
  - Legacy single-page anchors (`/#about`, `/#what-we-do`, `/#models`, `/#faq`) gracefully redirect to their new pages via `app.js`
  - Scroll-Driven Shrinking Header (`animation-timeline: scroll(block root)` with `@supports` and JS scroll fallback)
  - Native `<details>` & `::details-content` Accordions with custom CSS mask markers and Invoker Commands (`command="--toggle-all"`)
  - Progressive `:user-invalid` Form Validation synchronized with `aria-invalid`, dynamic `aria-describedby`, and a polite ARIA live announcer
  - LCP Image Priority Optimization (`fetchpriority="high"` on the hero image; native `loading="lazy"` on below-the-fold photography)
- **Cloudflare Pages Function**: `POST /api/contact` (`functions/api/contact.js`) handling discovery session inquiries for `info@jmlsconsulting.com`.

## Deployment
Hosted on **Cloudflare Pages** (`jmlsconsulting-com-site.pages.dev`) and connected to custom domains `jmlsconsulting.com` and `www.jmlsconsulting.com`.
